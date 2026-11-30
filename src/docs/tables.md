---
title: Tables
description: Table structure
layout: layouts/page.njk
tags: docs
order: 2
---

## Overview

The RUM Archive specifies these types of tables:

* `page_loads`: Browser page load experiences
* `user_agent` and `asn`: Browser page load experiences, focused on [User Agent or network](#user-agent-and-asn)
* `resources`: Third party resource fetches

All tables are **partitioned** by the `DATE` column to assist with reducing the amount of data queried.  We [suggest](/docs/tips) you limit all queries to a specific date (or date range) to limit your BigQuery query costs.

## Page Loads

Page Loads represent browser navigation experiences, whether from a traditional Multi-Page App (MPA) or Single-Page App (SPA).  SPA navigations can be broken down into both Hard Navigations (the first navigation to the page) and Soft Navigations (in-page route changes).

Data is aggregated for each date.

### Schema

```sql
{% include "../../../samples/bigquery/schemas/create-table-page-loads.sql" %}
```

### Dimensions

The dimensions below are characteristics of the Page Load experience.

Not every [dataset](/datasets) populates every dimension.  Dimensions a dataset does not have data for are exported as
empty strings.

The _Cardinality_ column is an estimate from the largest value in either the mPulse or Cloudflare datasets.

<div class="table-container">

| Dimension                | Description                                                         | Example values                                          |      Cardinality | Datasets[<sup>_2_</sup>](#page-loads-dimensions-notes) |
|:-------------------------|:--------------------------------------------------------------------|:--------------------------------------------------------|-----------------:|:------------------------------------------------------:|
| `SOURCE`                 | Source of the data, e.g. provider                                   | `mpulse` `cloudflare`                                   |                1 |                         (both)                         |
| `SITE`                   | Site being measured                                                 | `example.com` `(multiple)`                              |                1 |                         (both)                         |
| `DATE`                   | Date of aggregation                                                 | `2022-01-01`                                            | (grows each day) |                         (both)                         |
| `DEVICETYPE`             | Device type                                                         | `Mobile` `Desktop` `Tablet`                             |                3 |                         (both)                         |
| `USERAGENTFAMILY`        | User Agent family                                                   | `Chrome` `Mobile Safari`                                |             ~100 |                         (both)                         |
| `USERAGENTVERSION`       | User Agent major version                                            | `124` `12` (Safari: `17.4`)                             |             ~600 |                         (both)                         |
| `USERAGENTENGINE`        | Browser engine family                                               | `Blink` `WebKit` `Gecko`                                |               ~3 |                           CF                           |
| `USERAGENTENGINEVERSION` | Browser engine major version                                        | `139` `18.5`                                            |             ~900 |                           CF                           |
| `DEVICEMODEL`            | Device model                                                        | `Apple iPhone` `Samsung Android 11`                     |            ~2000 |                           MP                           |
| `OS`                     | Operating System family                                             | `Android OS` `Windows` `iOS`                            |              ~30 |                         (both)                         |
| `OSVERSION`              | Operation System major version                                      | `10` `15` (iOS: `17.4`)                                 |             ~250 |                         (both)                         |
| `BEACONTYPE`             | Beacon type                                                         | `page view` `spa hard` `spa` `bfcache`                  |                4 |                         (both)                         |
| `COUNTRY`                | Country                                                             | `US` `GB` `GB`                                          |             ~230 |                         (both)                         |
| `VISIBILITYSTATE`        | Visibility state                                                    | `visible` `hidden` `partial`                            |                3 |                           MP                           |
| `NAVIGATIONTYPE`         | Navigation type                                                     | `navigate` `back forward` `reload` `back forward cache` |               ~9 |                         (both)                         |
| `PROTOCOL`               | HTTP protocol                                                       | `h2` `http/1.1` `h3`                                    |               ~6 |                         (both)                         |
| `IPVERSION`              | IP version                                                          | `IPv4` `IPv6`                                           |                3 |                           MP                           |
| `LANDINGPAGE`            | Landing page                                                        | `true` `false`                                          |                3 |                         (both)                         |
| `INDUSTRY`               | Industry of the site [<sup>_1_</sup>](#page-loads-dimensions-notes) | `Technology` `Shopping & Auctions` `Sports` `Unknown`   |               24 |                           CF                           |

</div>

<a name="page-loads-dimensions-notes"></a>
Notes:

1. `INDUSTRY` is set by the dataset provider based on its own categorization of the site.  The Cloudflare dataset uses
   Cloudflare's domain categories, and reports `Unknown` for any site it cannot confidently categorize.  Possible values are
   `Ads`, `Adult Themes`, `Always Blocked`, `Business & Economy`, `CIPA`, `Education`, `Entertainment`, `Government & Politics`,
   `Health`, `Internet Communication`, `Job Search & Careers`, `Miscellaneous`, `Real Estate`,
   `Religion`, `Safe for Kids`, `Shopping & Auctions`, `Society & Lifestyle`,
   `Sports`, `Technology`, `Travel`, `Vehicles`, `Violence`, `Weather` and `Unknown`.
2.  MP = [mPulse](/datasets/#akamai-mpulse-rum), CF = [Cloudflare](/datasets/#cloudflare-beacon-dataset).

### Timers and Metrics

The `BEACONS` column contains how many Page Loads that row represents.

Each Timer or Metric has 4 columns:

* `*HISTOGRAM` (JSON): [Histogram](/docs/methodology#histogram-format)
* `*AVG` (FLOAT64): Weighted average
* `*SUMLN` (FLOAT64): Sum of the natural logarithms
* `*COUNT` (INTEGER): Number of measurements taken for this timer or metric

Not every [dataset](/datasets) populates every Timer or Metric.  Those a dataset does not have data for are exported with
an empty `*HISTOGRAM`, a `NULL` `*AVG` and `*SUMLN`, and a `*COUNT` of `0`.

<div class="table-container">

| Timer or Metric                                                           | Column Name Prefix      | Datasets[<sup>_5_</sup>](#page-loads-timers-notes) |
|:--------------------------------------------------------------------------|:------------------------|:------------------------------------------------------:|
| Page Load Time                                                            | `PLT`                   |                         (both)                         |
| DNS                                                                       | `DNS`                   |                         (both)                         |
| TCP                                                                       | `TCP`                   |                         (both)                         |
| TLS                                                                       | `TLS`                   |                         (both)                         |
| Time to First Byte                                                        | `TTFB`                  |                         (both)                         |
| First Contentful Paint                                                    | `FCP`                   |                         (both)                         |
| Largest Contentful Paint                                                  | `LCP`                   |                         (both)                         |
| Round Trip Time                                                           | `RTT`                   |                           MP                           |
| Rage Clicks                                                               | `RAGECLICKS`            |                           MP                           |
| Cumulative Layout Shift (*1000)                                           | `CLS`                   |                         (both)                         |
| First Input Delay                                                         | `FID`                   |                           MP                           |
| Interaction to Next Paint                                                 | `INP`                   |                         (both)                         |
| Total Blocking Time                                                       | `TBT`                   |                           MP                           |
| Time to Interactive                                                       | `TTI`                   |                           MP                           |
| Redirect                                                                  | `REDIRECT`              |                         (both)                         |
| Unattributed Navigation Overhead                                          | `UNO`                   |                           MP                           |
| Transfer Size (bytes) [<sup>_1_</sup>](#page-loads-timers-notes)          | `TRANSFERSIZE`          |                           CF                           |
| Time to First Interim Response [<sup>_2_</sup>](#page-loads-timers-notes) | `INTERIMRESPONSE`       |                           CF                           |
| LCP: Resource Load Delay [<sup>_3_</sup>](#page-loads-timers-notes)       | `LCPLOADDELAY`          |                           CF                           |
| LCP: Resource Load Duration [<sup>_3_</sup>](#page-loads-timers-notes)    | `LCPLOADTIME`           |                           CF                           |
| LCP: Element Render Delay [<sup>_3_</sup>](#page-loads-timers-notes)      | `LCPRENDERDELAY`        |                           CF                           |
| INP: Input Delay [<sup>_4_</sup>](#page-loads-timers-notes)               | `INPINPUTDELAY`         |                           CF                           |
| INP: Processing Duration [<sup>_4_</sup>](#page-loads-timers-notes)       | `INPPROCESSINGDURATION` |                           CF                           |
| INP: Presentation Delay [<sup>_4_</sup>](#page-loads-timers-notes)        | `INPPRESENTATIONDELAY`  |                           CF                           |

</div>

<a name="page-loads-timers-notes"></a>
Notes:

1. `TRANSFERSIZE` is the [`transferSize`](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/transferSize)
   of the HTML document itself (in **bytes**, not milliseconds), so it reflects how much the browser had to download for
   the main document.
2. `INTERIMRESPONSE` is the time to
   [`firstInterimResponseStart`](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceNavigationTiming/firstInterimResponseStart),
   i.e. the first `1xx` informational response such as
   [`103 Early Hints`](https://developer.mozilla.org/en-US/docs/Web/HTTP/Reference/Status/103).  It is only measured for
   navigations that received an interim response.
3. The three `LCP*` sub-parts break Largest Contentful Paint down into the phases that produced it, as defined by the
   [`web-vitals` LCP attribution](https://github.com/GoogleChrome/web-vitals#lcpattribution) contract:
   `TTFB` + `LCPLOADDELAY` + `LCPLOADTIME` + `LCPRENDERDELAY` roughly equals `LCP` for a given page load.
4. The three `INP*` sub-parts break Interaction to Next Paint down into the phases that produced it, as defined by the
   [`web-vitals` INP attribution](https://github.com/GoogleChrome/web-vitals#inpattribution) contract:
   `INPINPUTDELAY` + `INPPROCESSINGDURATION` + `INPPRESENTATIONDELAY` equals `INP` for a given interaction.  Unlike the
   other paint and interaction timers, `0` is a **valid measurement** for these sub-parts (for example, an interaction
   with no JavaScript handler has a `0` Processing Duration), so zeros are kept rather than treated as "not measured".
5.  MP = [mPulse](/datasets/#akamai-mpulse-rum), CF = [Cloudflare](/datasets/#cloudflare-beacon-dataset).

## User Agent and ASN

The User Agent and ASN tables are focused versions of the [Page Loads](#page-loads) table that keep only a few
dimensions.  Splitting traffic across fewer dimensions means far more of it stays above the
[Minimum Count Threshold](/docs/methodology/#minimum-count-threshold), so these tables are more accurate when the
browser, operating system or network is the primary thing you are querying.

They are currently only published by the [Cloudflare BEACON](/datasets/#cloudflare-beacon-dataset) dataset:

* `rumarchive_user_agent`: Page Loads by browser and operating system
* `rumarchive_asn`: Page Loads by network (Autonomous System Number)

Data is aggregated for each date.

### Dimensions

<div class="table-container">

| Dimension                | Description                                     | Example values                       |      Cardinality | `rumarchive_user_agent` | `rumarchive_asn` |
|:-------------------------|:------------------------------------------------|:-------------------------------------|-----------------:|:-----------------------:|:----------------:|
| `SOURCE`                 | Source of the data, e.g. provider               | `cloudflare`                         |                1 |           Yes           |       Yes        |
| `SITE`                   | Site being measured                             | `(multiple)`                         |                1 |           Yes           |       Yes        |
| `DATE`                   | Date of aggregation                             | `2026-11-01`                         | (grows each day) |           Yes           |       Yes        |
| `COUNTRY`                | Country                                         | `US` `GB` `NL`                       |             ~230 |           Yes           |       Yes        |
| `USERAGENTFAMILY`        | User Agent family                               | `Chrome` `Mobile Safari`             |             ~100 |           Yes           |                  |
| `USERAGENTVERSION`       | User Agent major version                        | `124` `12` (Safari: `17.4`)          |             ~600 |           Yes           |                  |
| `USERAGENTENGINE`        | Browser engine family                           | `Blink` `WebKit` `Gecko`             |               ~3 |           Yes           |                  |
| `USERAGENTENGINEVERSION` | Browser engine major version                    | `139` `18.5`                         |             ~900 |           Yes           |                  |
| `OS`                     | Operating System family                         | `Android OS` `Windows` `iOS`         |              ~30 |           Yes           |                  |
| `OSVERSION`              | Operation System major version                  | `10` `15` (iOS: `17.4`)              |             ~250 |           Yes           |                  |
| `ASN`                    | Autonomous System Number of the user's network  | `13335` `1136`                       |         ~10,000s |                         |       Yes        |

</div>

### Timers and Metrics

The `BEACONS` column and the timer and metric columns are the same as the [Page Loads](#timers-and-metrics) table, and
are queried the same way (e.g. with `PERCENTILE_APPROX()`).

## Third-Party Resources

Third-Party Resources represent URLs (such as JavaScript, CSS, images, etc) have been seen across multiple websites and are third-party components such as libraries, analytics scripts, widgets, fonts, etc.

Data is aggregated for each date.


### Schema

```sql
{% include "../../../samples/bigquery/schemas/create-table-resources.sql" %}
```

### Dimensions

The dimensions below are characteristics of the Page Load experience.

The _Cardinality_ column is an estimate from the mPulse dataset.

<div class="table-container">

| Dimension          | Description                                                                                                | Example values                                                                 |      Cardinality |
|:-------------------|:-----------------------------------------------------------------------------------------------------------|:-------------------------------------------------------------------------------|-----------------:|
| `SOURCE`           | Source of the data, e.g. provider                                                                          | `mpulse`                                                                       |                1 |
| `SITE`             | Site being measured                                                                                        | `example.com` `(multiple)`                                                     |                1 |
| `DATE`             | Date of aggregation                                                                                        | `2022-01-01`                                                                   | (grows each day) |
| `URLGROUP`         | Group the URL belongs to                                                                                   | `https://thirdparty.com/analytics/*.js`                                        |              ~20 |
| `URL`              | Third-Party Resource URL                                                                                   | `https://thirdparty.com/analytics/v1.js`                                       |           < 1000 |
| `DEVICETYPE`       | Device type                                                                                                | `Mobile` `Desktop` `Tablet`                                                    |                3 |
| `USERAGENTFAMILY`  | User Agent family                                                                                          | `Chrome` `Mobile Safari`                                                       |             ~100 |
| `USERAGENTVERSION` | User Agent major version                                                                                   | `124` `12` (Safari: `17.4`)                                                    |             ~350 |
| `DEVICEMODEL`      | Device model                                                                                               | `Apple iPhone` `Samsung Android 11`                                            |            ~2000 |
| `OS`               | Operating System family                                                                                    | `Android OS` `Windows` `iOS`                                                   |              ~30 |
| `OSVERSION`        | Operation System major version                                                                             | `10` `15` (iOS: `17.4`)                                                        |              ~75 |
| `BEACONTYPE`       | Beacon type                                                                                                | `page view` `spa hard` `spa` `bfcache`                                         |                4 |
| `COUNTRY`          | Country                                                                                                    | `US` `GB` `GB`                                                                 |             ~230 |
| `PROTOCOL`         | HTTP protocol                                                                                              | `h2` `http/1.1` `h3`                                                           |              ~10 |
| `INITIATORTYPE`    | [Initiator Type](https://developer.mozilla.org/en-US/docs/Web/API/PerformanceResourceTiming/initiatorType) | `fetch` `link` `css` `iframe` `img` `xmlhttprequest` `beacon` `script` `other` |                9 |
| `ASSETTYPE`        | mPulse Asset Type                                                                                          | `img` `font` `html` `js` `bcn` `xhr` `css` `other`                             |                8 |

</div>

### Timers and Metrics

The `FETCHES` column contains how many resource fetches that row represents.

Each Timer or Metric has 4 columns:

* `*HISTOGRAM` (JSON): [Histogram](/docs/methodology#histogram-format)
* `*AVG` (FLOAT64): Weighted average
* `*SUMLN` (FLOAT64): Sum of the natural logarithms
* `*COUNT` (INTEGER): Number of measurements taken for this timer or metric

<div class="table-container">

| Timer or Metric    | Column Name Prefix |
|:-------------------|:-------------------|
| Total Time         | `TOTAL`            |
| DNS Time           | `DNS`              |
| TCP Time           | `TCP`              |
| TLS Time           | `TLS`              |
| Request Time       | `REQUEST`          |
| Response Time      | `RESPONSE`         |
| Time to First Byte | `TTFB`             |
| Download Time      | `DOWNLOAD`         |
| Redirect Time      | `REDIRECT`         |
| Cached             | `CACHED`           |
| Encoded Body Size  | `ENCODEDSIZE`      |
| Decoded Body Size  | `DECODEDSIZE`      |
| Transfer Size      | `TRANSFERSIZE`     |

</div>
