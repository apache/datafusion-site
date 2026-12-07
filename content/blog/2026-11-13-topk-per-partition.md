---
layout: post
title: Optimizing Top-K Per Group Queries in Apache DataFusion
date: 2026-11-13
author: <a href="https://github.com/Inf1mum">Vadim Lazuk</a>, <a href="https://github.com/alamb">Andrew Lamb</a> (InfluxData)
categories: [performance]
---

<!--
{% comment %}
Licensed to the Apache Software Foundation (ASF) under one or more
contributor license agreements.  See the NOTICE file distributed with
this work for additional information regarding copyright ownership.
The ASF licenses this file to you under the Apache License, Version 2.0
(the "License"); you may not use this file except in compliance with
the License.  You may obtain a copy of the License at

http://www.apache.org/licenses/LICENSE-2.0

Unless required by applicable law or agreed to in writing, software
distributed under the License is distributed on an "AS IS" BASIS,
WITHOUT WARRANTIES OR CONDITIONS OF ANY KIND, either express or implied.
See the License for the specific language governing permissions and
limitations under the License.
{% endcomment %}
-->

[TOC]

<style>
.main-content code {
    /* Keep SQL operators like <= visible as two characters when rendered. */
    font-variant-ligatures: none;
}
</style>

DataFusion 56 introduces a special operator for "Partitioned Top-K Queries"
which makes such queries up to 6.8x faster. 

An example query with this pattern
is "find the five best-selling products in each category". To compute this
value, a query engine must first rank the rows within each category, and then
return only the top three rows in each category, discarding the rest. In SQL
this can be written using the [`row_number` window function][row-number-docs] and a
filter:

```sql
SELECT * FROM (
  SELECT ROW_NUMBER() OVER ( -- 3. Output row number within partition
     PARTITION BY category   -- 1. Partition (group) rows by `category`
     ORDER BY revenue DESC   -- 2. Within each partition, order by `revenue`
   ) AS rn, *
  FROM sales
) WHERE rn <= 3;               -- 4. Filter all but the top 3 rows in each
```

Semantically, this query 

1. Divides `sales` into partitions each with a single distinct `category`  (`PARTITION BY`).
2. Orders the rows within each partition  by `revenue` (`ORDER BY revenue DESC`).
3. Adds the row number (`1`, `2`, `3`, `4`, ...) as a new column (`ROW_NUMBER()`).
4. Removes all rows where `row_number` is greater than `3` (`WHERE rn <= 3`).

For example, given two partitions (`category = 'books'` and `category =
'magazines'`) here are the rows that are returned after the filter:

category | revenue | rn | returned? |
---------|--------:|---:|-------|
books    |     300 |  1 | ✅
books    |     250 |  2 | ✅
books    |     200 |  3 | ✅
books    |     150 |  4 | 
books    |     100 |  5 | 
books    |      50 |  ... | 
books    |      20 |  10000 | 
magazines |     400 |  1 | ✅
magazines |     300 |  2 | ✅
magazines |     200 |  3 | ✅
magazines |     100 |  4 |
magazines |     100 |  ... |

This example points toward the key optimization: minimize work for rows that are 
discarded. Rather than sorting all 10,000 books, it is far more efficient to
track  the current top 3, similarly to the [Top-K optimization][top-k]
for `ORDER BY ... LIMIT`. The difference in this case is that we must track the top
items for each distinct `category`.

## The Default Plan Works in General, but Does Extra Work

DataFusion optimizes [sort-based window function evaluation][window-evaluation]
using the techniques from [Cao et al. (VLDB 2012)][cao-window-functions]. It
sorts the input on a single key made up of the `PARTITION BY` expressions
followed by the `ORDER BY` expressions.<sup id="fn1">[1](#footnote1)</sup>  and
then evaluates the window function within each partition, using hash
partitioning to parallelize the work across threads as described in [XXX paper from leis et al about hyper window functions]

In the example above, this means sorting by `(category ASC, revenue DESC)` which
puts each category's rows together, and then within each category the rows are
ordered highest revenue first. [`ROW_NUMBER()`][row-number-source] then simply
generates an incrementing value starting at 1 within each category.

This strategy works for any sort based window function and performs well as it
1) reuses DataFusion's highly optimized concurrent repartitioning and sorting (see section , 
2) avoids sorting entirely with pre-sorted inputs as 
described in [a previous post][ordering-analysis], and
3) works for arbitrary sized inputs as it uses DataFusion's optimized [external sort][external-sort].  

The plan for the query above looks like this 

```text
ProjectionExec
  FilterExec: rn <= 5
    BoundedWindowAggExec: ROW_NUMBER() PARTITION BY [category] ORDER BY [revenue DESC]
      SortExec: expr=[category ASC, revenue DESC]
        DataSourceExec
```

Visually:

<div class="text-center">
<img src="/blog/images/topk-per-partition/original-query-plan.svg" class="img-fluid"
     alt="Original plan, read from bottom to top. Scan sales, sort all rows by category and descending revenue, number every row within its category, keep rows with rn ≤ 5, and project the result." />
</div>

Many operators in this plan do work that subsequent operators discard. In particular:

- `SortExec` sorts the entire dataset by `(category, revenue)`.
- `BoundedWindowAggExec` numbers every row, including the ones about to be
  discarded.
- `FilterExec` evaluates `rn <= 5` for all rows

So for example, if the input `N` = 10 million rows, 1,000 groups, and `K = 3`, the plan sorts
all 10 million rows to keep 3,000.<sup id="fn2">[2](#footnote2)</sup>

## How It Works

DataFusion now has a specialized operator for this pattern called
[`PartitionedTopKExec`][partitioned-topk-source], which reads the unsorted input
only once, keeping the top `K` rows for each distinct partition key in a hash
map of bounded heaps. It emits the surviving rows grouped by partition and
ordered within each partition, assigning row numbers as it generates output
([#26133]).

With the new operator, the plan for the query above becomes (abridged):

```text
ProjectionExec
  PartitionedTopKExec: fn=row_number, fetch=3, partition=[category], order=[revenue DESC], emit=[rn]
    RepartitionExec: partitioning=Hash([category], ...)
      DataSourceExec
```

<div class="text-center">
<img src="/blog/images/topk-per-partition/new-query-plan.svg" class="img-fluid"
     alt="New plan, read from bottom to top. Scan sales and hash repartition by category. PartitionedTopKExec keeps the three highest-revenue rows per category and emits their row numbers as rn. ProjectionExec returns the requested columns." />
</div>

The hash repartition brings all rows for each category together.
`PartitionedTopKExec` then supplies the top three rows and their row numbers
directly to `ProjectionExec`.

For example using our previous example, given the unsorted input like 

```text
category | revenue
---------|--------
books    |  100
magazines     |   50
books    |  200
magazines     |  150
books    |  300
books    |  400
```

The operator keeps two heaps: `books` retains `{400, 300, 200}` and evicts or
skips and values lower than that, such as {100}. Similarly the heap for
`magazines` retains `{150, 50}`.

TODO IMAGE HERE

Computational complexity changes from **O(N log N)** time and **O(N)**
memory (the sort) to **O(N log K)** time and **O(K × P × row_size)** memory
(K retained rows for each of the P distinct groups).

The rewrite applies to the three SQL ranking functions — `ROW_NUMBER`,
`RANK`, and `DENSE_RANK` — each with slightly different bookkeeping:
`ROW_NUMBER` needs exactly K rows per group, `RANK` must also retain rows
tied with the row at the boundary (so a query can legitimately return more
than K rows per group), and `DENSE_RANK` tracks distinct order-by values
rather than rows. As of DataFusion 56 the operator also emits the rank
column itself ([#26133]), so the window operator can leave the plan
entirely.

## Using It

In DataFusion 55 and 56 the optimization is off by default; enable it with:

```sql
SET datafusion.optimizer.enable_window_topn = true;
```

The rewrite fires when the ranking function is `ROW_NUMBER`, `RANK`, or
`DENSE_RANK`, the window has a `PARTITION BY` clause, and the filter
compares the rank column to an integer literal (`rn <= K` retains K rows
per group, `rn < K` retains K−1). Any other window query uses the default
sort-based plan. The optimizer rule that implements this is
[window_topn.rs][window-topn-source] for anyone curious.

## Performance

Here is how much faster the new operator is. I re-ran the [h2o group-by]
benchmark's Q8 query (top-2 rows per group) on released DataFusion
**55.2.0**: 10M rows, in-memory data, min of 4 runs on a single desktop
machine.

| Partitions | Rows/partition | Enabled | Disabled | Enabled/Disabled |
| ---------: | -------------: | -------: | --------: | ---------------- |
| 100        | 100,000        |   79 ms |   342 ms | 0.23x (4.3x faster) |
| 1,000      | 10,000         |   92 ms |   610 ms | 0.15x (6.6x faster) |
| 5,000      | 2,000          |  124 ms |   848 ms | 0.15x (6.8x faster) |
| 10,000     | 1,000          |  159 ms |   885 ms | 0.18x (5.6x faster) |
| 20,000     | 500            |  205 ms |   791 ms | 0.26x (3.9x faster) |
| 50,000     | 200            |  416 ms |   500 ms | 0.83x (≈ parity)    |
| 60,000     | ~167           |  454 ms |   289 ms | 1.57x (regression)  |
| 100,000    | 100            |  699 ms |   530 ms | 1.32x (regression)  |
| 150,000    | ~67            |  944 ms |   566 ms | 1.67x (regression)  |

Up to about 10,000 partitions the new plan is 4–7x faster. Above 50,000
partitions performance gets worse: every distinct partition key adds a heap
and a hash-map entry, so very high-cardinality keys cost more than the sort
they replace — which is why the optimization is opt-in and the
[configuration documentation][datafusion.optimizer.enable_window_topn]
recommends it for low-cardinality partition keys.

<!-- TODO(alamb): question — you asked whether this was fixed in DataFusion
     56. The 56.0.0 changelog lists PartitionedTopK perf work ([#25730],
     [#25968]) but nothing identified as fixing the high-partition-count
     regression, so the post reports the measured 55.2.0 crossover and does
     not claim a 56 fix. Please confirm. -->

## Status

As of DataFusion 56.0.0 (released November 2026):

- `ROW_NUMBER`, `RANK`, and `DENSE_RANK` are all supported ([#23869]
  extended the rewrite to `DENSE_RANK` in 56), opt-in via
  `datafusion.optimizer.enable_window_topn`.
- The optimization is still **off by default** in 56.
- It will be **enabled by default in DataFusion 57**: [#27197] flipped the
  default (merged after the 56.0.0 branch cut), and the
  [enable-by-default EPIC][#24608] is closed.

## Remaining Work

- [Further "per partition" top-k optimizations][#24060] — the umbrella issue
  for the remaining improvements, with links to the individual tickets.

## Acknowledgements

This feature was implemented by [@SubhamSinghal] across a long series of
PRs, with reviews from [@2010YOUY01] and [@kosiew]. [@jayzhan211] drove
the memory optimizations, and further contributions came from
[@saadtajwar], [@stuhood], [@viirya], and [@zhuqi-lucas]. The original
feature request was filed in 2023 ([#6899]).

## Get Involved

- **Try it out**: run your "top N per group" queries with
  `datafusion.optimizer.enable_window_topn = true` on DataFusion 56 and
  compare `EXPLAIN ANALYZE` output. If you hit the high-partition-count
  regression, please report it.
- **Work on a [good first issue](https://github.com/apache/datafusion/issues?q=is%3Aissue+is%3Aopen+label%3A%22good+first+issue%22)**,
  or pick up one of the [remaining work](#remaining-work) items.
- Learn more by visiting the [DataFusion](https://datafusion.apache.org/index.html) project page, and join the
  conversation on [GitHub](https://github.com/apache/datafusion/) or
  [Slack or Discord](https://datafusion.apache.org/contributor-guide/communication.html).

## References

- Original feature request (2023): [#6899]
- Introducing `PartitionedTopKExec` and the `WindowTopN` rule (`ROW_NUMBER`): [#21479]
- `RANK` support: [#22885]
- `DENSE_RANK` support: [#23869]
- Shared encoder and memory reservation across partitions: [#23096]
- `RANK` memory from O(input) to O(K + ties): [#24591]
- Emit the rank column from the operator: [#26133]
- Enabled by default in 57: [#27197] / EPIC [#24608]
- This post's ticket: [#27233]

## Appendix 1: Generalized Parallel Window Function Evaluation 

This example illustrates how DataFusion parallelizes the evaluation of arbitrary
window functions. The data is first repartitioned to multiple cores using the
`RepartitionExec` operator, and each core sorts and  evaluates the window
function on its portion the data

```sql
-- Write sales.parquet with 100 categories, 10,000 rows per category.
COPY (
    SELECT value AS sale_id,
           value % 100 AS category,
           (value * 7919) % 1000003 AS revenue
    FROM generate_series(1, 1000000)
) TO 'sales.parquet' STORED AS PARQUET;

CREATE EXTERNAL TABLE sales STORED AS PARQUET LOCATION 'sales.parquet';

-- Force standard sort-based plan for window functions, not the new PartitionedTopKExec.
SET datafusion.optimizer.enable_window_topn = false;

EXPLAIN SELECT category, revenue, sale_id, rn
FROM (
    SELECT *, ROW_NUMBER() OVER (
        PARTITION BY category ORDER BY revenue DESC, sale_id
    ) AS rn
    FROM sales
) ranked
WHERE rn <= 3;
```

The resulting plan is as follows (read it from the bottom to the top).

```sql
physical_plan
┌───────────────────────────┐
│       ProjectionExec      │
│    --------------------   │
│     category: category    │
│      revenue: revenue     │
│                           │
│            rn:            │
│ row_number() PARTITION BY │
│ [sales.category] ORDER BY │
│     [sales.revenue DESC   │
│     NULLS FIRST, sales    │
│  .sale_id ASC NULLS LAST] │
│   RANGE BETWEEN UNBOUNDED │
│    PRECEDING AND CURRENT  │
│             ROW           │
│                           │
│      sale_id: sale_id     │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│         FilterExec        │
│    --------------------   │ <-- Remove all but the top 3 rows in each `OVER`
│         predicate:        │     partition
│ row_number() PARTITION BY │
│ [sales.category] ORDER BY │
│     [sales.revenue DESC   │
│     NULLS FIRST, sales    │
│  .sale_id ASC NULLS LAST] │
│   RANGE BETWEEN UNBOUNDED │
│    PRECEDING AND CURRENT  │
│          ROW <= 3         │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│    BoundedWindowAggExec   │  <-- Compute the window function (in parallel) 
│    --------------------   │      for each `OVER` partition (different than 
│        mode: Sorted       │      each target_partition)
│                           │
│        select_list:       │
│ row_number() PARTITION BY │
│ [sales.category] ORDER BY │
│     [sales.revenue DESC   │
│     NULLS FIRST, sales    │
│  .sale_id ASC NULLS LAST] │
│   RANGE BETWEEN UNBOUNDED │
│    PRECEDING AND CURRENT  │
│             ROW           │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│          SortExec         │   <--- Sort the data (in parallel) independently
│    --------------------   │        each core. 
│ category@1 ASC NULLS LAST,│
│   revenue@2 DESC, sale_id │
│     @0 ASC NULLS LAST     │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│      RepartitionExec      │   <--- this operator splits the input across
│    --------------------   │        into 16 distinct target_partitions across
│ partition_count(in->out): │        16 cores. 
│          16 -> 16         │
│                           │
│    partitioning_scheme:   │
│   Hash([category@1], 16)  │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│       DataSourceExec      │
│    --------------------   │
│         files: 16         │
│      format: parquet      │
└───────────────────────────┘
```

## Appendix 2: Specialized Top-K Per Partition Operator

Using the same setup and query as in Appendix 1, but with the optimization enabled, the plan becomes:
```sql
SET datafusion.optimizer.enable_window_topn = true;
````

```sql
physical_plan
┌───────────────────────────┐
│       ProjectionExec      │
│    --------------------   │
│     category: category    │
│      revenue: revenue     │
│                           │
│            rn:            │
│ row_number() PARTITION BY │
│ [sales.category] ORDER BY │
│     [sales.revenue DESC   │
│     NULLS FIRST, sales    │
│  .sale_id ASC NULLS LAST] │
│   RANGE BETWEEN UNBOUNDED │
│    PRECEDING AND CURRENT  │
│             ROW           │
│                           │
│      sale_id: sale_id     │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│    PartitionedTopKExec    │   <-- NEW operator that keeps the top K rows 
│    --------------------   │       per partition
│           emit:           │
│ [row_number() PARTITION BY│
│   [sales.category] ORDER  │
│   BY [sales.revenue DESC  │
│     NULLS FIRST, sales    │
│     .sale_id ASC NULLS    │
│     LAST] RANGE BETWEEN   │
│     UNBOUNDED PRECEDING   │
│      AND CURRENT ROW]     │
│                           │
│          fetch: 3         │
│       fn: row_number      │
│                           │
│           order:          │
│ [revenue@2 DESC, sale_id@0│
│       ASC NULLS LAST]     │
│                           │
│         partition:        │
│        [category@1]       │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│      RepartitionExec      │   <--- this operator splits the input across
│    --------------------   │        into 16 distinct target_partitions across
│ partition_count(in->out): │        16 cores (as before)
│          16 -> 16         │
│                           │
│    partitioning_scheme:   │
│   Hash([category@1], 16)  │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│       DataSourceExec      │
│    --------------------   │
│         files: 16         │
│      format: parquet      │
└───────────────────────────┘
```



<a id="footnote1"></a><sup>[1](#fn1)</sup> When a query has multiple window
functions, the [planner][window-planner] finds the minimum number of sort operations
required, including recognizing when one window's sort key is a prefix of another's
to reuse the same ordering. 

<a id="footnote2"></a><sup>[2](#fn2)</sup> In this post, we use **N**
to mean the number of input rows, **P** the number of distinct partitions (groups)
and **K** the number of rows kept per group (3 in the example query).

[cao-window-functions]: https://www.vldb.org/pvldb/vol5/p1244_yucao_vldb2012.pdf#page=2
[window-evaluation]: https://datafusion.apache.org/blog/2025/04/19/user-defined-window-functions/#how-datafusion-evaluates-window-functions-quickly
[row-number-docs]: https://datafusion.apache.org/user-guide/sql/window_functions.html#row-number
[row-number-source]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/functions-window/src/row_number.rs#L115-L144
[external-sort]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/physical-plan/src/sorts/sort.rs#L131-L149
[top-k]: https://datafusion.apache.org/blog/2025/09/10/dynamic-filters/#background-topk-and-dynamic-filters
[ordering-analysis]: https://datafusion.apache.org/blog/2025/03/11/ordering-analysis/
[window-planner]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/expr/src/logical_plan/builder.rs#L714-L743
[datafusion.optimizer.enable_window_topn]: https://datafusion.apache.org/user-guide/configs.html
[partitioned-topk-source]: https://github.com/apache/datafusion/blob/main/datafusion/physical-plan/src/sorts/partitioned_topk.rs
[window-topn-source]: https://github.com/apache/datafusion/blob/main/datafusion/physical-optimizer/src/window_topn.rs
[h2o group-by]: https://github.com/h2oai/db-benchmark
[#6899]: https://github.com/apache/datafusion/issues/6899
[#21479]: https://github.com/apache/datafusion/pull/21479
[#22885]: https://github.com/apache/datafusion/pull/22885
[#23096]: https://github.com/apache/datafusion/pull/23096
[#23869]: https://github.com/apache/datafusion/pull/23869
[#24591]: https://github.com/apache/datafusion/pull/24591
[#25730]: https://github.com/apache/datafusion/pull/25730
[#25968]: https://github.com/apache/datafusion/pull/25968
[#26133]: https://github.com/apache/datafusion/pull/26133
[#27197]: https://github.com/apache/datafusion/pull/27197
[#24608]: https://github.com/apache/datafusion/issues/24608
[#24060]: https://github.com/apache/datafusion/issues/24060
[#27233]: https://github.com/apache/datafusion/issues/27233
[@alamb]: https://github.com/alamb
[@SubhamSinghal]: https://github.com/SubhamSinghal
[@2010YOUY01]: https://github.com/2010YOUY01
[@kosiew]: https://github.com/kosiew
[@jayzhan211]: https://github.com/jayzhan211
[@saadtajwar]: https://github.com/saadtajwar
[@stuhood]: https://github.com/stuhood
[@viirya]: https://github.com/viirya
[@zhuqi-lucas]: https://github.com/zhuqi-lucas
