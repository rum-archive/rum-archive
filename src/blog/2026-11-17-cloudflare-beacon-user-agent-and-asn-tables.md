---
title: "Cloudflare BEACON: New User Agent and ASN Tables"
date: 2026-11-17
description: Two new focused tables in the Cloudflare BEACON dataset give more accurate data when the browser or network is the question you care about.
layout: layouts/blog.njk
tags: blog
author: Nic Jansma
toc: true
thumbnail: /assets/cloudflare-logo.svg
---

![Cloudflare Logo](/assets/cloudflare-logo.png)

Since we [announced](/blog/2026-09-28-cloudflare-open-web-performance-dataset/) the
[Cloudflare BEACON Dataset](/datasets/#cloudflare-beacon-dataset) in September, Cloudflare has been publishing roughly
4.5 billion aggregated page loads a day to the `rumarchive_page_loads` table.

Today we're announcing two **new tables** in the BEACON dataset, each built to answer one kind of question very well:

* `rumarchive_user_agent`: page load data by **browser** and **operating system**
* `rumarchive_asn`: page load data by **network** (Autonomous System Number, or ASN)

If you're asking "how does Safari 18 perform compared to Safari 17?" or "how fast is TTFB on this mobile carrier
compared to that one?", these tables will give you a more accurate answer than the main Page Loads table.

## Why separate tables?

The main `rumarchive_page_loads` table splits every page load across many [dimensions](/docs/tables#dimensions): device
type, browser, browser version, OS, OS version, country, industry, beacon type, navigation type, protocol, and more.
Each unique combination of those dimensions becomes one row.

That's great for flexibility, but it has a cost.  Like all RUM Archive datasets, BEACON applies a
[Minimum Count Threshold](/docs/methodology/#minimum-count-threshold): a row is only published if it has at least 5
page loads behind it.  The more dimensions a table has, the more finely the traffic is split, and the more rows fall
below that threshold and get dropped.

The long tail suffers most.  An older Safari version on a less common iOS release, in a smaller country, on a less common
navigation type, is likely to be split into many tiny rows that each fall below the threshold and disappear.

If we were to add a
high-cardinality dimension like ASN (there are tens of thousands of networks) to the Page Loads table, it could split all of the existing rows into 10,000+ smaller rows.  Many of those new rows would fall under the Minimum Count Threshold, and would be excluded from the published results.

That's why ASN isn't in the main Page Loads table at all.

The new tables flip the trade-off.  They keep only a few dimensions, so far fewer rows are needed and far more of the
traffic survives the threshold:


| Table                   | Dimensions                                                                                                                  |
| :---------------------- | :-------------------------------------------------------------------------------------------------------------------------- |
| `rumarchive_user_agent` | `DATE`, `COUNTRY`, `USERAGENTFAMILY`, `USERAGENTVERSION`, `USERAGENTENGINE`, `USERAGENTENGINEVERSION`, `OS` and `OSVERSION` |
| `rumarchive_asn`        | `DATE`, `COUNTRY`, `ASNUM`                                                                                                  |

## How they differ from the Page Loads table

Besides having fewer dimensions, the new tables are built differently from the main BEACON Page Loads table in two ways.

1. **They sample all of Cloudflare RUM, not just the top 10,000 websites.**  The main Page Loads table aggregates Cloudflare's top
10,000 RUM websites.  The User Agent and ASN tables sample traffic from **all** websites using Cloudflare RUM, which is
millions of websites.  That's a much broader view of the web, including smaller websites that would never make a top
10,000 list.

2. **They don't normalize traffic.**  In the main table, every website is capped at the same number of page loads so no
single large website dominates.  That's the right choice when you're asking "what's typical for a website?".  But when
you're asking "what share of page loads come from Firefox?" or "how many users are on this network?", you want the
**real** traffic mix, and capping the larger websites would distort it.  The User Agent and ASN tables keep traffic
levels as they are, so they better reflect what users actually experience across the web.

The result is a lot more data, in a lot fewer rows.  Taking statistics for a `2026-11-16`:

| Table                   |      Rows |     Page Loads |
| :---------------------- | --------: | -------------: |
| `rumarchive_page_loads` | 5,975,105 |  4,189,503,457 |
| `rumarchive_user_agent` |   316,127 | 20,269,791,600 |
| `rumarchive_asn`        |    54,795 | 20,337,972,100 |

The User Agent and ASN tables represent over **4x as many page loads** in about **1/20th and 1/110th of the rows**.

## When to use which

Use the User Agent or ASN table when the browser, OS or network is the **primary** thing you're asking about, and you
only need to slice it by date and country:

* Browser and OS market share, by country
* How quickly users adopt a new browser or OS release
* Performance differences between browser engines or browser versions
* Performance by ISP, mobile carrier or cloud network

Use the main `rumarchive_page_loads` table when you need the other dimensions, such as `DEVICETYPE`, `INDUSTRY`,
`NAVIGATIONTYPE` or `PROTOCOL`, or when you want each website weighted equally.

Don't add up page loads across the tables.  They're sampled differently, so each one should be queried on its own.

## Querying them

The schema follows the [Page Loads](/docs/tables#page-loads) table, minus the dimensions that were removed, so the
[querying guide](/docs/querying) and `PERCENTILE_APPROX()` work as usual.  Just change the table name.

### Browser share: Page Loads vs. User Agents table

```sql
-- use the rumarchive_page_loads table
SELECT  USERAGENTENGINE,
        SUM(BEACONS) AS BEACONS,
        ROUND(100 * SUM(BEACONS) / SUM(SUM(BEACONS)) OVER (), 1) AS PCT
FROM    `cf-open-web-performance.rumarchive.rumarchive_page_loads`
WHERE   DATE = "2026-11-18"
  AND   USERAGENTENGINE != ""
GROUP BY USERAGENTENGINE
ORDER BY BEACONS DESC
;

-- vs

-- use the rumarchive_user_agent table
SELECT  USERAGENTENGINE,
        SUM(BEACONS) AS BEACONS,
        ROUND(100 * SUM(BEACONS) / SUM(SUM(BEACONS)) OVER (), 1) AS PCT
FROM    `cf-open-web-performance.rumarchive.rumarchive_user_agent`
WHERE   DATE = "2026-11-18"
  AND   USERAGENTENGINE != ""
GROUP BY USERAGENTENGINE
ORDER BY BEACONS DESC
;
```

| Engine | Page Loads % | User Agent % |
| :----- | -----------: | -----------: |
| Blink  |         75.1 |         78.1 |
| WebKit |         23.0 |         19.7 |
| Gecko  |          1.9 |          2.2 |

The difference in reported populations between the two tables is small but noticable.  Remember, they pull from different populations (Top 10,000 Cloudflare RUM websites vs. all Cloudflare RUM websites) and sample differently (normalized to 10,000th site vs no normalization).

### Browser share by country

What share of page loads came from each browser engine in a sampling of countries?

```sql
SELECT  COUNTRY,
        USERAGENTENGINE AS ENGINE,
        SUM(BEACONS) AS BEACONS,
        ROUND(100 * SUM(BEACONS) / SUM(SUM(BEACONS)) OVER (PARTITION BY COUNTRY), 1) AS PCT
FROM    `cf-open-web-performance.rumarchive.rumarchive_user_agent`
WHERE   DATE = "2026-11-16"
  AND   COUNTRY IN ("US", "GB", "DE", "JP", "IN", "BR")
  AND   USERAGENTENGINE != ""
GROUP BY COUNTRY, USERAGENTENGINE
ORDER BY COUNTRY, BEACONS DESC
```

| COUNTRY | ENGINE |       BEACONS |    % |
| ------- | ------ | ------------: | ---: |
| BR      | Blink  |   818,245,000 | 81.1 |
| BR      | WebKit |   172,667,800 | 17.1 |
| BR      | Gecko  |    18,140,500 |  1.8 |
| DE      | Blink  |   199,825,700 | 62.6 |
| DE      | WebKit |    99,773,600 | 31.2 |
| DE      | Gecko  |    19,816,200 |  6.2 |
| GB      | Blink  |   222,184,000 | 60.5 |
| GB      | WebKit |   140,246,900 | 38.2 |
| GB      | Gecko  |     4,551,700 |  1.2 |
| IN      | Blink  | 1,634,372,700 |   91 |
| IN      | WebKit |   145,198,000 |  8.1 |
| IN      | Gecko  |    16,055,200 |  0.9 |
| JP      | Blink  |   383,552,100 | 56.6 |
| JP      | WebKit |   282,276,200 | 41.6 |
| JP      | Gecko  |    11,952,400 |  1.8 |
| US      | Blink  | 2,370,045,300 | 65.4 |
| US      | WebKit | 1,175,440,900 | 32.4 |
| US      | Gecko  |    79,024,500 |  2.2 |

### Safari LCP by version

How does Largest Contentful Paint vary across Mobile Safari versions?  Older versions are the long tail that the main
table drops, and this table keeps:

```sql
SELECT  USERAGENTVERSION AS VER,
        SUM(BEACONS) AS BEACONS,
        CAST(`cf-open-web-performance.rumarchive.PERCENTILE_APPROX`(
            ARRAY_AGG(LCPHISTOGRAM), [0.75], 100, false) AS INTEGER) AS LCP_P75
FROM    `cf-open-web-performance.rumarchive.rumarchive_user_agent`
WHERE   DATE = "2026-11-16"
  AND   USERAGENTFAMILY = "Mobile Safari"
GROUP BY USERAGENTVERSION
ORDER BY BEACONS DESC
LIMIT 10
```

| VER  |     BEACONS | LCP_P75 (ms) |
| ---- | ----------: | -----------: |
| 26.6 | 635,951,900 |        1,307 |
| 27.2 | 385,414,800 |        1,278 |
| 27   | 315,794,700 |        1,309 |
| 26.5 | 142,194,600 |        1,495 |
| 18.7 | 118,292,700 |        1,509 |
| 26.3 |  34,421,000 |        1,522 |
| 16.6 |  31,318,300 |        3,647 |
| 26.2 |  30,715,900 |        1,537 |
| 18.6 |  29,077,900 |        3,236 |
| 26.4 |  25,475,300 |        1,547 |

You may have spied some rows with version `16.x` or `18.x` -- Safari didn't [add LCP support until 26.2](https://caniuse.com/wf-largest-contentful-paint) so those are possibly bots, crawlers or other agents.

### TTFB by network

Which networks in the Netherlands have the fastest Time to First Byte?

```sql
-- Also uses the https://ipinfo.io/developers/ipinfo-lite-database public dataset
SELECT  ASNUM,
        (SELECT DISTINCT as_name FROM `rum-archive-research.ipinfo_lite.lite` WHERE asn = CONCAT('AS', ASNUM)) AS ASNAME,
        SUM(BEACONS) AS BEACONS,
        CAST(`cf-open-web-performance.rumarchive.PERCENTILE_APPROX`(
            ARRAY_AGG(TTFBHISTOGRAM), [0.75], 10, false) AS INTEGER) AS TTFB_P75
FROM    `cf-open-web-performance.rumarchive.rumarchive_asn`
WHERE   DATE = "2026-11-16"
  AND   COUNTRY = "NL"
GROUP BY ASNUM
ORDER BY BEACONS DESC
LIMIT   15
;
```

| ASNUM  | ASNAME                     |    BEACONS | TTFB_P75 (ms) |
| ------ | -------------------------- | ---------: | ------------: |
| 1136   | KPN B.V.                   | 25,760,000 |           493 |
| 33915  | Vodafone Libertel B.V.     | 25,021,200 |           492 |
| 39832  | Opera Norway AS            |  8,177,900 |           630 |
| 50266  | Odido Netherlands B.V.     |  7,543,500 |           486 |
| 49981  | WorldStream B.V.           |  4,967,000 |           570 |
| 31615  | Odido Netherlands B.V.     |  4,500,700 |           452 |
| 393406 | DigitalOcean, LLC          |  3,722,400 |           270 |
| 15435  | DELTA Fiber Nederland B.V. |  3,717,100 |           516 |
| 8075   | Microsoft Corporation      |  2,970,700 |           664 |
| 12876  | Scaleway SAS               |  2,848,200 |           859 |
| 205016 | HERN Labs AB               |  2,722,500 |           569 |
| 50077  | SYN LTD                    |  2,580,300 |         1,356 |
| 1103   | SURF B.V.                  |  2,433,000 |           451 |
| 7979   | Servers.com, Inc.          |  2,198,300 |         1,209 |
| 132817 | DZCRD Networks Ltd         |  2,186,400 |         1,366 |

For this result, we're cross-joining with the [ipinfo.io](https://ipinfo.io/developers/gcp-integration?ref=ipinfo.io) public BigQuery dataset to get `ASNAME`.

As always, filter on `DATE`.  It's the partitioning column and the easiest way to keep your BigQuery costs down.  See our
[tips](/docs/tips) for more.

## What's next

We're working on [aligning dimensions](https://github.com/rum-archive/rum-archive/issues/70) between the mPulse and
Cloudflare datasets, and considering new dimensions such as
[screen dimensions](https://github.com/rum-archive/rum-archive/issues/8) and
[device pixel ratio](https://github.com/rum-archive/rum-archive/issues/7).  Please share yor feedback about what is important to you!

If you build something with these tables, we'd love to hear about it.  And if you have RUM data of your own to share,
please [contribute](/contribute)!
