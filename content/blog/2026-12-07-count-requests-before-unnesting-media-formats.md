---
layout: post
title: Count API requests before unnesting media formats in DataFusion
date: 2026-12-07
author: Bo Zhang
categories: [python]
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

A request log often stores a list of results alongside each response. In a media API, one request can yield several video formats. If a dashboard counts the rows after expanding that list, one request can disappear from the report and another can be counted twice.

This example uses Apache DataFusion and a typed Arrow fixture to keep one row per request for the operational report. It then expands the same list for a separate report about media formats. I maintain EasyDown and used the documented media shape from the [EasyDown API documentation](https://easydown.org/docs/en/api) as the source for the synthetic examples. The fixture stores quality labels and statuses. It makes no API calls and contains no credentials or playback URLs.

AI assistance was used to prepare this article and its example. The example was run locally with the versions shown below.

## Model the difference between NULL and an empty list

At ingestion, preserve an empty list when the response explicitly provides zero formats. Use a NULL list when the response omits the formats field or it could not be read. Track both the HTTP status and the application-level result status so an HTTP 200 response can still be counted as a failed lookup.

In the example, the `qualities` column represents the quality labels from the format records. A list can contain a NULL element when a format exists but has no quality label. That is different from a NULL list, which means the format list is unknown.

## Run the fixture

Use Python 3.11 or later in a virtual environment and install the tested versions.

```sh
python -m pip install datafusion==55.0.0 pyarrow==26.0.1
```

Save this script as `request_grain.py` and run `python request_grain.py`.

```python
from datafusion import SessionContext
import pyarrow as pa

ctx = SessionContext()
ctx.from_arrow(
    pa.table(
        {
            "request_id": ["r1", "r2", "r3", "r4", "r5", "r6", "r7"],
            "http_status": [200, 200, 200, 429, 200, 200, 200],
            "result_status": [200, 200, 200, None, 200, 200, 503],
            "qualities": pa.array(
                [["1080p", "720p"], [], None, None, [None], ["360p"], None],
                type=pa.list_(pa.string()),
            ),
        }
    ),
    name="media_requests",
)

report = ctx.sql(
    """
    WITH classified AS (
      SELECT
        request_id,
        array_length(qualities) AS format_count,
        CASE
          WHEN (http_status IS DISTINCT FROM 200)
            OR (result_status IS DISTINCT FROM 200) THEN 'failed'
          WHEN qualities IS NULL THEN 'unknown_formats'
          WHEN array_length(qualities) = 0 THEN 'zero_formats'
          ELSE 'has_formats'
        END AS outcome
      FROM media_requests
    )
    SELECT
      COUNT(*) AS requests,
      COUNT(*) FILTER (WHERE outcome = 'failed') AS failed,
      COUNT(*) FILTER (WHERE outcome = 'unknown_formats') AS unknown_formats,
      COUNT(*) FILTER (WHERE outcome = 'zero_formats') AS zero_formats,
      COUNT(*) FILTER (WHERE outcome = 'has_formats') AS has_formats,
      COALESCE(
        SUM(format_count) FILTER (WHERE outcome = 'has_formats'), 0
      ) AS observed_formats
    FROM classified
    """
).to_pylist()[0]

assert report == {
    "requests": 7,
    "failed": 2,
    "unknown_formats": 1,
    "zero_formats": 1,
    "has_formats": 3,
    "observed_formats": 4,
}

flat = ctx.sql(
    """
    SELECT request_id, UNNEST(qualities) AS quality
    FROM media_requests
    WHERE http_status = 200 AND result_status = 200
    ORDER BY request_id, quality
    """
).to_pylist()
assert [row["request_id"] for row in flat] == ["r1", "r1", "r5", "r6"]
assert sum(row["quality"] is not None for row in flat) == 3

outer = ctx.sql(
    """
    SELECT request_id, unnest_outer(qualities) AS quality
    FROM media_requests
    ORDER BY request_id, quality
    """
).to_pylist()
assert len(outer) == 8
assert len({row["request_id"] for row in outer}) == 7

print(report)
```

The request report returns:

| Requests | Failed | Unknown formats | Zero formats | Has formats | Observed formats |
| --: | --: | --: | --: | --: | --: |
| 7 | 2 | 1 | 1 | 3 | 4 |

## Choose the input for each metric

Use the unexpanded request table for totals and failure rates. `array_length` preserves the distinction between an empty list and a NULL list. The element count also includes a format whose label is NULL. Counting non-NULL labels would miss that format.

Use `UNNEST` when the question is about individual formats, for example which quality labels occur most often. Rows with empty or NULL lists contribute no rows to that result. `unnest_outer` can preserve those request IDs for display by emitting a NULL value. It still produces two rows for the first request in the fixture. It also renders a NULL from an empty list and a NULL label similarly, so carry the original outcome into that view if the distinction matters.

The same method works when the Arrow table is replaced by a Parquet scan with the same nested schema. Check that the ingestion step keeps empty arrays and missing fields distinct before relying on the dashboard.
