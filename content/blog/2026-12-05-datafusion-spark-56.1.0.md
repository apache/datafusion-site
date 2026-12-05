---
layout: post
title: Apache DataFusion Spark 56.1.0 Released
date: 2026-12-05
author: pmc
categories: [subprojects]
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

The Apache DataFusion PMC is pleased to announce version 56.1.0 of [`datafusion-spark`], a library of
[Apache DataFusion] functions that behave the way [Apache Spark]'s functions do. Projects such as
[Apache DataFusion Comet] and [Sail] use it to run Spark SQL expressions natively.

This is the first release from the new [apache/datafusion-spark] repository. Every earlier version,
up to 56.0.0, was released as part of the main DataFusion repository. The release has 95 commits from
16 contributors, and adds 23 new functions. The [changelog] has the full list of changes.

This post covers why the crate moved, how we now test it against Spark on every pull request, the
changes that bring its design closer to Spark's, and the new functions.

[`datafusion-spark`]: https://crates.io/crates/datafusion-spark
[Apache DataFusion]: https://datafusion.apache.org
[Apache Spark]: https://spark.apache.org
[Apache DataFusion Comet]: https://datafusion.apache.org/comet/
[Sail]: https://github.com/lakehq/sail
[apache/datafusion-spark]: https://github.com/apache/datafusion-spark
[changelog]: https://github.com/apache/datafusion-spark/blob/v56.1.0/dev/changelog/56.1.0.md

## Why a new repository

Until this release, the `.slt` test files for `datafusion-spark` held expected results that came
from DataFusion, and nothing checked them against Spark. A reviewer had no way to confirm an
expected value without running Spark themselves. When people did run the tests on Spark by hand,
they kept finding differences, including tests that asserted the wrong value.

The fix is to run Spark in CI, but that did not fit the main DataFusion repository. Most
DataFusion contributors work on the core engine and have no reason to install Spark or debug a Spark
difference. If Spark tests ran in core CI, a DataFusion pull request could fail on a Spark test
that its author couldn't debug. It would also add a JVM and a PySpark install to a CI setup that we
are trying to make cheaper.

We discussed the options in [apache/datafusion-spark#87] and agreed to move the crate to its own
repository, following the same model as Comet and Ballista. In the new repository:

- **CI runs Spark.** The people who review pull requests here work with Spark and can debug a
  failure.
- **Releases are decoupled from DataFusion.** `datafusion-spark` used to ship only with each
  DataFusion release. It now releases from `main` as often as needed, so a fix or a new function
  does not have to wait for the next DataFusion major version.

We moved the code with `git filter-repo`, which kept its history. Each imported commit has an
`Original-commit:` trailer that points at the commit in apache/datafusion. Removing the crate from
the main repository ([apache/datafusion#27337]) also removed `datafusion-cli --spark`. Its
replacement is a new `datafusion-spark-cli` in this repository ([#326]), which always enables the
Spark SQL dialect and functions, and starts with ANSI mode on, as Spark 4 does:

```shell
cargo run -p datafusion-spark-cli
cargo run -p datafusion-spark-cli -- --ansi false
```

Spark's configuration now lives in this crate as a `ConfigExtension`, `SparkOptions` ([#98]),
rather than in `datafusion-common`. Its key is `spark.map_key_dedup_policy`, and the old
`datafusion.spark.map_key_dedup_policy` key still works with DataFusion 56.

[apache/datafusion-spark#87]: https://github.com/apache/datafusion-spark/issues/87
[apache/datafusion#27337]: https://github.com/apache/datafusion/pull/27337
[#326]: https://github.com/apache/datafusion-spark/pull/326
[#98]: https://github.com/apache/datafusion-spark/pull/98

### Versioning

The major version still matches the DataFusion version the crate is built against. 56.x depends on
DataFusion 56, and `datafusion-spark` moves to 57.0.0 when it moves to DataFusion 57. Between
DataFusion major versions, new functions and features go in minor releases (56.1.0, 56.2.0, ...) and
bug fixes in patch releases. A 56.x release must not break code that builds against an earlier
56.x release, and we check this with [`cargo-semver-checks`] before each release. A change that
makes a function's result match Spark counts as a bug fix, not a breaking change. The [versioning
policy] has the details.

There is a cost to this. Comet and Sail now need a separate `datafusion-spark` release, with its own
vote, after each DataFusion release before they can upgrade. Both projects also test DataFusion
before it is released. To keep that working, the plan is to keep a long-lived branch here that
follows DataFusion's development branch, as Comet and Ballista already do.

[`cargo-semver-checks`]: https://github.com/obi1kenobi/cargo-semver-checks
[versioning policy]: https://github.com/apache/datafusion-spark/blob/v56.1.0/dev/release/README.md#versioning

## Testing against Spark in CI

### The PySpark runner

The new [PySpark runner] runs the records in the `.slt` files on PySpark 4.2.0 and compares
Spark's result with the expected result in the file ([#54]). The files are written for DataFusion,
so the runner translates the few things that Spark spells differently. For example, `arrow_cast(x,
'Utf8View')` becomes `CAST(x AS STRING)`, `spark_cast(x, 'type')` becomes `CAST(x AS type)`, and
`CREATE TABLE` becomes `CREATE TEMPORARY VIEW`. It also passes the file's ANSI mode and session time
zone settings on to Spark. It skips records that Spark can't run, such as casts to unsigned integers
or calls to `arrow_typeof`, and gives a reason for each one.

Spark's results are formatted the same way the sqllogictest engine formats DataFusion's, so the two
can be compared as text. The runner reports each difference with its `file:line`, the query, the
expected result and Spark's result, and separates real differences from ones that only differ in
row order, decimal scale or the last floating-point digits.

An early full run, on 2,715 records, found 79 records where Spark returned different rows, 88
where Spark raised an error that the file didn't expect, and 25 where the file expected an error
and Spark returned a result.

[PySpark runner]: https://github.com/apache/datafusion-spark/blob/v56.1.0/crates/sqllogictest/scripts/README.md
[#54]: https://github.com/apache/datafusion-spark/pull/54

### Marking known differences

We couldn't fix every difference before turning the runner on in CI, and a run that always fails
hides any new difference. So each known difference is now marked with a comment directly above the
record ([#368]):

```text
# xfail spark: round on a DECIMAL keeps the input scale, Spark reduces the result scale (https://github.com/apache/datafusion-spark/issues/37)
query R
SELECT round(arrow_cast(2.5, 'Decimal32(9, 1)'), CAST(0 AS int));
----
3.0
```

The reason either links an issue or explains the difference. When we added the markers, the 260
records that differed from Spark broke down like this:

| Cause                                                                              | Records |
| ---------------------------------------------------------------------------------- | ------: |
| A bug, with a linked issue                                                         |     148 |
| Literal typing: Spark reads `1.5` as a `DECIMAL`, DataFusion as a `DOUBLE` ([#97]) |      63 |
| An intended difference, such as `stack` returning a list instead of rows           |      29 |
| A limitation of the runner                                                         |      14 |
| A test written in a way that Spark reads differently                               |       6 |

A marked record that now matches Spark is reported as `marked xfail, but Spark agrees`, so markers
are removed as the bugs are fixed.

[#368]: https://github.com/apache/datafusion-spark/pull/368
[#97]: https://github.com/apache/datafusion-spark/issues/97

### Running it on every pull request

With every known difference marked, the runner passes on `main`, and CI now runs it on every pull
request that changes an `.slt` file or the runner ([#369]). The job takes about two and a half
minutes. It fails if a record differs from Spark without a marker, or if a marked record now passes.
When it was turned on, 2,907 records matched Spark, 260 were marked as known differences, and 588
were skipped because Spark can't run them.

The other CI checks, including the sqllogictests in both modes described below, are now required
before a pull request can merge ([#371]). The PySpark job isn't a required check, because it only
runs when an `.slt` file or the runner changes, and a required check that doesn't run would block
the pull request.

[#369]: https://github.com/apache/datafusion-spark/pull/369
[#371]: https://github.com/apache/datafusion-spark/pull/371

### Testing the physical path

A Spark function in DataFusion can run in two ways. When every argument is a literal, the optimizer
folds the call while planning, using the function's `simplify()` if it has one. Otherwise the call
runs through `invoke_with_args()` during execution. Comet builds physical plans directly, so
`invoke_with_args()` is the only path it uses. Most `.slt` queries use only literals, such as
`SELECT expm1(CAST(0 AS INT))`, so they only tested the first path.

The sqllogictest runner now runs every file twice ([#316]): once with the default optimizer, and
once in an `evaluate` mode that turns off constant folding, so every call runs through
`invoke_with_args()`. The first run in `evaluate` mode found eight functions with no working
`invoke_with_args()` (`if`, `unix_date`, `date_diff`, `date_trunc`, `time_trunc`, `trunc`,
`add_months` and `base64`) and two bugs in that path. This release fixes `time_trunc` and both
bugs: `concat_ws` panicked when all of its arguments were scalars, and `make_dt_interval` returned
NULL from a result it declared as non-nullable. `add_months` and `base64` have been fixed on `main`
since the release, and the rest have open issues. Until a function is fixed, its records are marked
`skipif evaluate`.

[#316]: https://github.com/apache/datafusion-spark/pull/316

## Closer to Spark's design

Several of the differences the runner found come from rules that Spark applies in one place for
every function, such as casting arguments, finding a common type for several arguments,
and deciding whether a result can be NULL. In `datafusion-spark`, each function implemented its own
version of these rules, and the copies had drifted apart. This release adds shared versions of
these rules, ported from Spark, so that a fix lands once.

### Input types and implicit casts

Spark casts a function's arguments to the input types the function declares before it runs the
function. In `datafusion-spark`, each function listed the types it accepted in a hand-written
`Signature`, so it rejected some arguments that Spark casts, and returned DataFusion's error rather
than Spark's when it rejected one.

`SparkInputTypes` ([#350]) declares a function's input types the way Spark does, and ports Spark's
`implicitCast` rules for both ANSI mode on and off. It also returns Spark's errors, with the
SQLSTATE. `sha2`, which Spark declares as `(BINARY, INT)`, shows the difference:

| Query                                  | 56.0.0                                                | 56.1.0 and Spark 4.2.0                                                                                 |
| -------------------------------------- | ----------------------------------------------------- | ------------------------------------------------------------------------------------------------------ |
| `sha2('Spark', '256')`                 | `Function 'sha2' requires Int32, but received String` | the SHA-256 hash                                                                                       |
| `sha2('Spark', CAST(256.7 AS DOUBLE))` | `requires Int32, but received Float64`                | the SHA-256 hash                                                                                       |
| `sha2(CAST(1 AS INT), 256)`            | `requires Binary, but received Int32`                 | `[DATATYPE_MISMATCH.UNEXPECTED_INPUT_TYPE] The first parameter of sha2 requires the "BINARY" type ...` |
| `sha2('Spark')`                        | `Function 'sha2' expects 2 arguments but received 1`  | `[WRONG_NUM_ARGS.WITHOUT_SUGGESTION] The sha2 requires 2 parameters but the actual number is 1. ...`   |

`sha2`, `sha1` and `crc32` use it in this release, and more functions will move to it.

Functions that need one type for several arguments, such as `array_position`, `greatest` and
`array_remove`, now share a port of Spark's common-type rules, such as `findTightestCommonType`
([#345]). Writing the shared version fixed two `array_position` differences on the way.

[#350]: https://github.com/apache/datafusion-spark/pull/350
[#345]: https://github.com/apache/datafusion-spark/pull/345

### Nullability

Spark declares two properties on each expression: `nullable`, which says whether the result can be
NULL, and `nullIntolerant`, which says that a NULL argument always gives a NULL result. Spark's
`NullPropagation` rule uses the second to fold a call such as `pmod(col, NULL)` to NULL during
planning.

`SparkNullability` ([#389]) declares both, and about 60 functions use it. Each declaration names
the Spark expression it follows, so it can be checked against Spark's source. With this change, 13
functions that Spark marks as non-nullable for non-nullable arguments are no longer always
nullable, and calls with a NULL literal argument are folded during planning.

[#389]: https://github.com/apache/datafusion-spark/pull/389

### ANSI mode and `try_*` functions

Spark models a function's error behavior with an `EvalMode`: `Legacy` (ANSI mode off), `Ansi`, and
`Try`, which is the same as `Ansi` except that an invalid value returns NULL instead of an error.
`datafusion-spark` now has the same type ([#89]). Functions that passed a `bool` for ANSI mode can
move to it, and a `try_*` function can share its implementation with the plain one, as `parse_url`
and `try_parse_url` now do.

[#89]: https://github.com/apache/datafusion-spark/pull/89

### A Spark-compatible `CAST`

Comet implements Spark's `CAST` in its own code, and we have started porting it to this crate
([#88]). This release adds the framework that each cast will use ([#304]):

- `SparkError`, a typed error for Spark's error classes, such as `CAST_INVALID_INPUT` and
  `CAST_OVERFLOW`, with messages that match Spark 4.2.0's. Callers such as Comet can recover the
  error class without parsing the message.
- `SparkTimeZone`, which accepts the time zones Spark accepts, including Java short IDs such as
  `PST`, and resolves daylight-saving gaps and overlaps the way Java does.
- `spark_cast()`, the cast kernel, which takes an `EvalMode` and the session time zone.

`spark_cast(expr, 'type')` in SQL now parses any Spark type name, including `decimal(10, 2)`,
`timestamp_ntz` and `array<struct<a: int>>`, and calls the kernel ([#317]). A cast that hasn't
been ported yet returns a "not implemented" error, rather than falling back to Arrow's cast and
returning a result that differs from Spark's.

[#88]: https://github.com/apache/datafusion-spark/issues/88
[#304]: https://github.com/apache/datafusion-spark/pull/304
[#317]: https://github.com/apache/datafusion-spark/pull/317

### Division

`SELECT 1 / 2` used to return `0`, while Spark returns `0.5`. With the crate's `sql` feature
enabled, the Spark planner now plans `/` on non-decimal numbers as a Spark division that casts both
sides to `DOUBLE`. It returns NULL for a zero divisor with ANSI mode off, and raises an error with
ANSI mode on ([#66]).

[#66]: https://github.com/apache/datafusion-spark/pull/66

## New functions

This release adds 23 functions:

| Category      | Functions                                                                                   |
| ------------- | ------------------------------------------------------------------------------------------- |
| Array         | `array_insert`, `array_max`, `array_min`, `array_position`, `array_remove`                  |
| Math          | `bround`, `log1p`, `nanvl`, `positive`                                                      |
| Comparison    | `greatest`, `least`                                                                         |
| Date and time | `date_from_unix_date`, `dayname`, `dayofweek`, `make_date`, `make_time`, `timestamp_micros` |
| String        | `contains`, `find_in_set`                                                                   |
| Hashing       | `hash` (Murmur3)                                                                            |
| JSON          | `json_array_length`, `to_json`                                                              |
| Variant       | `is_variant_null`                                                                           |

There are also 23 bug fixes that make existing functions match Spark, including `pow`, `atan2`
with `-0.0`, `pmod`, `expm1` (which now uses fdlibm's algorithm, as Spark does), `unbase64`,
`encode`, `url_decode` and `format_string`.

Most functions are now documented with `#[user_doc]`, and the [function reference], which covers
125 functions, is generated from those docs. Each entry describes how the function differs from the
DataFusion built-in of the same name, if there is one.

[function reference]: https://github.com/apache/datafusion-spark/blob/v56.1.0/docs/functions/README.md

## Getting started

Add the crate alongside DataFusion 56. The `sql` feature is only needed for Spark's `/` in SQL:

```toml
[dependencies]
datafusion = "56"
datafusion-spark = { version = "56.1", features = ["core", "sql"] }
```

Then register the Spark functions after DataFusion's defaults, so that they replace the DataFusion
functions with the same name:

```rust
use datafusion::execution::SessionStateBuilder;
use datafusion::prelude::SessionContext;
use datafusion_spark::SessionStateBuilderSpark;

let state = SessionStateBuilder::new()
    .with_default_features()
    .with_spark_features()
    .build();
let ctx = SessionContext::new_with_state(state);

// `sha2` now has Spark semantics
let df = ctx.sql("SELECT sha2('Spark', 256)").await?;
```

## Thank you

Thank you to everyone who contributed to this release:

Andy Grove, compiler-segfault, Kazantsev Maksim, mattsu, Muhammad Umar Nadeem, Reda Araar,
Rishabh Bhardwaj, Ritesh17rb, Roopesh S, Sanghoon, Sergey Zhukov, Shaurya Jain, Subodh, Wali Ahed
Hussain, Xander and Yupsecous.

Thank you to Bhargava Vadlamani for serving as release manager, and to everyone who reviewed pull
requests, filed issues, and took part in the discussion about moving the crate.

## Get involved

There is plenty left to do. Open problems include porting the rest of Comet's `CAST`, fixing the
known differences marked in the test files, typing numeric literals the way Spark does ([#97]), and
supporting behavior that differs between Spark versions ([#16]). If you work with Spark and want to
help, see the [contributor guide] and the [open issues].

[#16]: https://github.com/apache/datafusion-spark/issues/16
[contributor guide]: https://github.com/apache/datafusion-spark/blob/main/CONTRIBUTING.md
[open issues]: https://github.com/apache/datafusion-spark/issues
