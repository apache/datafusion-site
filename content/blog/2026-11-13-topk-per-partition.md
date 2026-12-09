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

On a 10-million-row benchmark, DataFusion's partitioned Top-K operator found
the top two rows per group 3.08× to 5.32× faster than the sort-based plan.
[Benchmark results from PR #27197][#27197]

To compute the answer for a query like  "find the three best-selling products in each category", 
the engine must first rank the rows within each category, and 
return the top three rows in each category, discarding the rest. In SQL,
this can be written using the [`row_number` window function][row-number-docs] and a
filter:

```sql
SELECT * FROM (
  SELECT ROW_NUMBER() OVER ( -- 3. Number rows within each window partition
     PARTITION BY category   -- 1. Form a window partition for each category
     ORDER BY revenue DESC   -- 2. Order each window partition by revenue
   ) AS rn, *
  FROM sales
) WHERE rn <= 3;               -- 4. Keep the top 3 rows per window partition
```

Semantically, this query 

1. Divides `sales` into window partitions, one per distinct `category` (`PARTITION BY`).
2. Orders the rows within each window partition by `revenue` (`ORDER BY revenue DESC`).
3. Adds the row number (`1`, `2`, `3`, `4`, ...) as a new column (`ROW_NUMBER()`).
4. Removes all rows where `row_number` is greater than `3` (`WHERE rn <= 3`).

For example, given two window partitions (`category = 'books'` and `category =
'magazines'`) here are the rows that are returned after the filter:

| category    | revenue |      rn | returned? |
|-------------|--------:|--------:|-----------|
| `books`     |   `300` |     `1` | ✅        |
| `books`     |   `250` |     `2` | ✅        |
| `books`     |   `200` |     `3` | ✅        |
| `books`     |   `150` |     `4` |           |
| `books`     |   `100` |     `5` |           |
| `books`     |    `50` |     ... |           |
| `books`     |    `20` | `10000` |           |
| `magazines` |   `400` |     `1` | ✅        |
| `magazines` |   `300` |     `2` | ✅        |
| `magazines` |   `200` |     `3` | ✅        |
| `magazines` |   `100` |     `4` |           |
| `magazines` |   `100` |     ... |           |

A key observation is that only the top `3` rows for each window partition are
needed. Quickly deciding which rows to
discard, similarly to the [Top-K optimization][top-k] optimization, can significantly improve
performance for such queries.

## General Window Function Evaluation

DataFusion optimizes [sort-based window functions][window-evaluation]
using techniques described in [Cao et al. (VLDB 2012)][cao-window-functions] for
sort elimination and [Leis et al. (VLDB 2015, §3.3)][leis-window-functions]
for inter-partition parallelism.
The data is first repartitioned by hashing the `PARTITION BY`
keys, so all rows for a given window partition reach the same execution partition.<sup id="fn1">[1](#footnote1)</sup>
Each execution partition independently sorts its rows by the
`PARTITION BY` keys followed by the `ORDER BY` keys<sup id="fn2">[2](#footnote2)</sup>
and then evaluates the window function within each window partition.

The plan for the query above looks like this 

```text
ProjectionExec: *
  FilterExec: rn <= 3
    BoundedWindowAggExec: ROW_NUMBER() PARTITION BY [category] ORDER BY [revenue DESC]
      SortExec: expr=[category ASC, revenue DESC], preserve_partitioning=[true]
        RepartitionExec: partitioning=Hash([category], 16)
          DataSourceExec: table = sales
```

Visually:

<!-- Image source: https://docs.google.com/presentation/d/1FpfKZx1lya1yj9JoxrEpmvjiZd_HjmRYv0G0b3VWtLo --> 
<div class="text-center">
<img src="/blog/images/topk-per-partition/original-query-plan.svg" class="img-fluid w-100"
     alt="Read from bottom to top. Scan sales, hash by category into 16 execution partitions, and sort each independently. Number the rows within each category, keep rows with rn &lt;= 3, and project the result." />
</div>

**Figure 1** The plan first uses `RepartitionExec` to hash the rows by category into 
multiple execution partitions. Each execution partition sorts its rows in parallel by
`(category ASC, revenue DESC)`, so each category is clustered together and
ordered by descending `revenue`. [`ROW_NUMBER()`][row-number-source] starts at
1 for each category, and the filter keeps its first three rows.

Many operators in this plan do work that is discarded:

- `SortExec` sorts the entire dataset by `(category ASC, revenue DESC)`.
- `BoundedWindowAggExec` numbers every row, including the ones about to be
  discarded.
- `FilterExec` evaluates `rn <= 3` for all rows.

So for example, if the input has `N` = 10 million rows, 1,000 window partitions, and
`K = 3`, the plan sorts and numbers 10 million rows but keeps only 3,000.<sup
id="fn3">[3](#footnote3)</sup>

While wasteful for this example, the generic plan works for arbitrary sort based window functions and performs well as it
1) reuses DataFusion's fast concurrent repartitioning and sorting
2) avoids sorting entirely with pre-sorted inputs as
   described in [a previous post][ordering-analysis], and
3) works for arbitrary sized inputs thanks to [external sort][external-sort].

## Optimized Evaluation

To speed up this type of query, DataFusion now includes a specialized operator for this pattern called
[`PartitionedTopKExec`][partitioned-topk-source].  With the new operator, the plan becomes:

```text
ProjectionExec: *
  PartitionedTopKExec: fn=row_number, fetch=3, partition=[category], order=[revenue DESC], emit=[rn]
    RepartitionExec: partitioning=Hash([category], ...)
      DataSourceExec: table = sales
```

Again, visually:

<!-- Image source: https://docs.google.com/presentation/d/1FpfKZx1lya1yj9JoxrEpmvjiZd_HjmRYv0G0b3VWtLo --> 
<div class="text-center">
<img src="/blog/images/topk-per-partition/new-query-plan.svg" class="img-fluid w-100"
     alt="New plan, read from bottom to top. Scan sales and hash repartition by category. PartitionedTopKExec keeps the three highest-revenue rows per category and emits their row numbers as rn. ProjectionExec returns the requested columns." />
</div>

**Figure 2**: The optimized plan first reads and repartitions the unsorted data 
and then feeds it directly into `PartitionedTopKExec` which internally
keeps track of surviving rows in each window partition, 
assigning row numbers as it generates output ([#26133]).<sup id="fn4">[4](#footnote4)</sup>

The input for our example might arrive with the 10,000 books interleaved
with magazine sales as follows:

| category    | revenue | current `books` heap | action                       |
|-------------|--------:|----------------------|------------------------------|
| `books`     |   `100` | `[100]`              | Keep                         |
| `magazines` |   `100` | `[100]`              | —                            |
| `books`     |   `250` | `[100, 250]`         | Keep                         |
| `magazines` |   `300` | `[100, 250]`         | —                            |
| `books`     |   `200` | `[100, 200, 250]`    | Keep                         |
| `magazines` |   `100` | `[100, 200, 250]`    | —                            |
| `magazines` |   `200` | `[100, 200, 250]`    | —                            |
| `books`     |   `300` | `[200, 250, 300]`    | Keep `300` and evict `100`    |
| `magazines` |   `400` | `[200, 250, 300]`    | —                            |
| `books`     |   `150` | `[200, 250, 300]`    | Discard (`150` is below `200`) |
| …           |       … | …                    | …                            |
| `magazines` |    `90` | `[200, 250, 300]`    | —                            |
| `books`     |    `50` | `[200, 250, 300]`    | Discard (`50` is below `200`)  |
| `magazines` |    `80` | `[200, 250, 300]`    | —                            |
| …           |       … | …                    | …                            |

The `PartitionedTopKExec` operator uses a heap to track the current top values
for each window partition:

<!-- Image source: https://docs.google.com/presentation/d/1FpfKZx1lya1yj9JoxrEpmvjiZd_HjmRYv0G0b3VWtLo --> 
<div class="text-center mt-3">
<img src="/blog/images/topk-per-partition/books-heap.gif" class="img-fluid w-100"
     alt="In the books heap, 300 evicts 100, 200 becomes the root, and 150 is discarded. Beside it, the magazines heap holds 200 at the root with children 300 and 400 throughout." />
</div>

**Figure 3** Keeping the `books` heap updated as unsorted rows arrive. 
The heap starts with the
values `100`, `200`, and `250`. When `300` arrives, the smallest current
value (`100`) is evicted. When the next value (`150`), arrives, it is discarded
because it is smaller than the current root (`200`). Once the input is exhausted, the
operator emits the book revenues and `row_number` in descending order: `300`
(`rn = 1`), `250` (`rn = 2`), and `200` (`rn = 3`). Note the `magazines` heap is
updated in the same way.

If you appreciate more formal analysis, you will recognize this approach is
significantly better from an algorithmic complexity perspective:<sup
id="fn5">[5](#footnote5)</sup>

|           | Time         | Memory                                                   |
|-----------|--------------|----------------------------------------------------------|
| Original  | `O(N log N)` | `O(N)`<sup id="fn6">[6](#footnote6)</sup>                |
| Optimized | `O(N log K)` | `O(K × P × row_size)`<sup id="fn7">[7](#footnote7)</sup> |

## Enabling the Optimized Plan

This optimization is enabled by default in DataFusion 57.<sup id="fn8">[8](#footnote8)</sup>
You can enable it in versions 55 and 56 with the following setting:

```sql
SET datafusion.optimizer.enable_window_topn = true;
```

The optimization applies when the ranking function is `ROW_NUMBER`, `RANK`, or
`DENSE_RANK`, the window has a `PARTITION BY` clause, and the filter compares
the rank column to an integer literal.<sup id="fn9">[9](#footnote9)</sup>
Other window queries continue to use the
default sort-based plan. 

## Performance

How does the speedup change as the number of groups grows? Four H2O window
queries read the same 10 million rows from Parquet and use `ROW_NUMBER()` to
keep the two largest `v2` values in each group. Only the grouping key changes,
from `id3 % 100` to `id3 % 100000`. [Benchmark SQL][h2o-window-sql]

The PR that enabled the optimization by default for DataFusion 57 timed both
plans on the same binary on an Apple M4 Max. Each time is the median of five
`dfbench h2o` iterations. Speedup is the disabled time divided by the enabled
time. [PR #27197][#27197]

| Query | Window partitions | Disabled | Enabled | Speedup |
|-------|------------------:|---------:|--------:|--------:|
| Q14   |               100 | 190.8 ms | 35.9 ms |   5.32× |
| Q15   |             1,000 | 173.6 ms | 35.7 ms |   4.86× |
| Q16   |            10,000 | 149.7 ms | 33.0 ms |   4.54× |
| Q17   |           100,000 | 151.1 ms | 49.1 ms |   3.08× |

The project's benchmark runner also saw a speedup on Q17. On the same
10-million-row workload, its fastest run fell from 218.24 ms to 76.73 ms
(2.84×). [Benchmark runner results][h2o-window-ci]

Earlier versions struggled at 100,000 groups. A change in DataFusion 56 let
the heaps share storage and copy only the rows admitted from each batch. In
that PR's measurements at 100,000 groups, `ROW_NUMBER()` went from using
2.16× as much CPU as the sort plan to using about half. A follow-up applied
the same technique to `RANK()`. [PR #25730][#25730], [PR #25968][#25968]


## Acknowledgements

This feature was largely implemented by [@SubhamSinghal] across a long series of
PRs, with reviews from [@2010YOUY01] and [@kosiew]. [@jayzhan211] drove
the memory optimizations, and further contributions came from
[@saadtajwar], [@stuhood], [@viirya], and [@zhuqi-lucas]. 

## Future Work and Get Involved

The original feature request was filed in 2023 ([#6899]) and we have collected a
list of [Further Top-K optimizations for window partitions][#24060] for the
remaining improvements.

If you want to help, try running your queries on DataFusion 56 using
`datafusion.optimizer.enable_window_topn = true` and tell us how it goes. If you
see a regression please report it.

As always, we invite you to learn more by visiting the [DataFusion](https://datafusion.apache.org/index.html) project page, and join the
conversation on [GitHub](https://github.com/apache/datafusion/) or
[Slack or Discord](https://datafusion.apache.org/contributor-guide/communication.html).

## Appendix 1: Generalized Parallel Window Function Evaluation 

This example illustrates how DataFusion parallelizes the evaluation of arbitrary
window functions. Here `RepartitionExec` hashes the 100 categories into 16
execution partitions. Each execution partition sorts its own rows and evaluates
`ROW_NUMBER()` separately for each window partition it contains.

```sql
-- Write sales.parquet with 100 categories, 10,000 rows per category.
COPY (
    SELECT value AS sale_id,
           value % 100 AS category,
           (value * 7919) % 1000003 AS revenue
    FROM generate_series(1, 1000000)
) TO 'sales.parquet' STORED AS PARQUET;

CREATE EXTERNAL TABLE sales STORED AS PARQUET LOCATION 'sales.parquet';

-- Force standard sort-based plan for window
-- functions, not the new PartitionedTopKExec.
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
│    --------------------   │ <-- Keep the top three rows in each window
│         predicate:        │     partition.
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
│    BoundedWindowAggExec   │  <-- Number rows within each window partition.
│    --------------------   │      Each execution partition can run
│        mode: Sorted       │      independently.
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
│          SortExec         │   <--- Sort each execution partition 
│    --------------------   │        independently.
│ category@1 ASC NULLS LAST,│
│   revenue@2 DESC, sale_id │
│     @0 ASC NULLS LAST     │
└─────────────┬─────────────┘
┌─────────────┴─────────────┐
│      RepartitionExec      │   <--- Hash by category into 16 execution
│    --------------------   │        partitions.
│ partition_count(in->out): │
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

## Appendix 2: Specialized Top-K per Window Partition Operator

Using the same setup and query as in Appendix 1, but with the optimization enabled, the plan becomes:

```sql
SET datafusion.optimizer.enable_window_topn = true;
```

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
│    PartitionedTopKExec    │   <-- Keep the top K rows per window partition
│    --------------------   │       and emit their row numbers.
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
│      RepartitionExec      │   <--- Hash by category into 16 execution 
│    --------------------   │        partitions.
│ partition_count(in->out): │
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



## Appendix 3: Running the benchmark with datafusion-cli

From the `benchmarks` directory of an Apache DataFusion checkout, generate the
small H2O window dataset once. The generator uses `uv`. The following commands
use the `datafusion-cli` on your `PATH`.

```sh
datafusion-cli --version
./bench.sh data h2o_small_window_parquet
```

Run Q14–Q17 against the same Parquet file with the flag off and on. The CLI
fetches every row. `--maxrows 0` suppresses table display so printing up to
200,000 result rows does not dominate the timings.

```bash
setup="CREATE EXTERNAL TABLE large STORED AS PARQUET LOCATION 'data/h2o/J1_1e7_1e7_NA.parquet';"
for q in 14 15 16 17; do
    query=$(awk -v q="$q" '/^SELECT / {n++} n == q && !/^--/' queries/h2o/window.sql)
    for enabled in false true; do
        setting="SET datafusion.optimizer.enable_window_topn = $enabled;"
        datafusion-cli --format table --maxrows 0 -c "$setup" "$setting" \
            "$query" "$query" "$query" "$query" "$query" "$query" |
            awk '/row\(s\) fetched/ {rows=$1} /^Elapsed/ && rows > 0 && ++runs > 1 {print $2}' |
            sort -n | awk -v q="$q" -v flag="$enabled" '
                NR == 3 {median=$1}
                END {if (NR != 5) exit 1; print "Q" q, "enabled=" flag, median * 1000 " ms"}' || exit 1
    done
done
```

Each session warms up once and reports the median of the next five CLI elapsed
times. Divide the two medians for each query to compare with the PR. To inspect
the plan, run `datafusion-cli -c "$setup" "$setting" "EXPLAIN FORMAT INDENT $query"`
inside the inner loop. Look for `SortExec` and `BoundedWindowAggExec` with the
flag off and `PartitionedTopKExec` with it on.

<a id="footnote1"></a><sup>[1](#fn1)</sup> Database systems group , partition, and
shard data for different purposes, so overlap in terminology is almost inevitable.
In this post, we use the term **window partition** to mean the set of rows with the same SQL `PARTITION BY` values.
In our example, all books form one window partition and all magazines form another.
We use the term **execution partition** to mean a stream of data that a DataFusion operator can
process independently, which is controlled by the [`target_partitions` setting][target-partitions]
setting. For example, by default on a 16 core machine, DataFusion will use 16 execution partitions, 
each processed independently on a separate core.

<a id="footnote2"></a><sup>[2](#fn2)</sup> When a query has multiple window
functions, the [planner][window-planner] finds the minimum number of sort operations
required, including recognizing when one window's sort key is a prefix of another's
to reuse the same ordering. 

<a id="footnote3"></a><sup>[3](#fn3)</sup> In this post, we use **N**
to mean the number of input rows, **P** the number of window partitions,
and **K** the number of rows requested per window partition (3 in the example query).

<a id="footnote4"></a><sup>[4](#fn4)</sup> The new operator can be used for
`ROW_NUMBER`, `RANK`, and `DENSE_RANK`, though the bookkeeping for each differs
slightly.

<a id="footnote5"></a><sup>[5](#fn5)</sup> However, as in any database system, turning a
better algorithm into actually faster queries takes careful engineering.

<a id="footnote6"></a><sup>[6](#fn6)</sup> An in-memory sort keeps all `N` input rows.

<a id="footnote7"></a><sup>[7](#fn7)</sup> For `ROW_NUMBER()`, the operator retains
up to `K` rows for each of the `P` window partitions.

<a id="footnote8"></a><sup>[8](#fn8)</sup> In DataFusion 55 and 56, the
optimization is off by default because it may be slower for some queries.

<a id="footnote9"></a><sup>[9](#fn9)</sup> The optimizer rule in
[`window_topn.rs`][window-topn-source] defines the exact conditions for this optimization.

[cao-window-functions]: https://www.vldb.org/pvldb/vol5/p1244_yucao_vldb2012.pdf#page=2
[leis-window-functions]: https://www.vldb.org/pvldb/vol8/p1058-leis.pdf#page=4 "Efficient Processing of Window Functions in Analytical SQL Queries"
[window-evaluation]: https://datafusion.apache.org/blog/2025/04/19/user-defined-window-functions/#how-datafusion-evaluates-window-functions-quickly
[row-number-docs]: https://datafusion.apache.org/user-guide/sql/window_functions.html#row-number
[row-number-source]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/functions-window/src/row_number.rs#L115-L144
[external-sort]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/physical-plan/src/sorts/sort.rs#L131-L149
[top-k]: https://datafusion.apache.org/blog/2025/09/10/dynamic-filters/#background-topk-and-dynamic-filters
[ordering-analysis]: https://datafusion.apache.org/blog/2025/03/11/ordering-analysis/
[window-planner]: https://github.com/apache/datafusion/blob/56.0.0/datafusion/expr/src/logical_plan/builder.rs#L714-L743
[target-partitions]: https://datafusion.apache.org/user-guide/configs.html#:~:text=datafusion.execution.target_partitions
[partitioned-topk-source]: https://github.com/apache/datafusion/blob/main/datafusion/physical-plan/src/sorts/partitioned_topk.rs
[window-topn-source]: https://github.com/apache/datafusion/blob/main/datafusion/physical-optimizer/src/window_topn.rs
[h2o-window-sql]: https://github.com/apache/datafusion/blob/4ca40d9107fa760704e7717fe0fa542bd5ed6047/benchmarks/queries/h2o/window.sql#L121-L150
[h2o-window-ci]: https://github.com/apache/datafusion/pull/27197#issuecomment-6721235773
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
