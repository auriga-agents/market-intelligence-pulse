# Security-risk screening — 2026-09-04

Slot 1 covers stock:ticker:NASDAQ:ADBE, a stock at rank 1 and percentile 100, and is direction two-sided with probability 0.24 of an absolute move of at least 5% (5 percent, threshold 5) over the dated horizon from 2026-09-04 to 2026-09-12, with a 0.95-level uncertainty interval from 0.14 to 0.34 and base rate 0.0666666666666667, and rise/fall is unlicensed because no out-of-sample, overlap-corrected directional calibration exists. {{claim:screening:cl.forecast1}}

Slot 2 covers stock:ticker:NYSE:ORCL, a stock at rank 2 and percentile 99.4764397905759, and is direction two-sided with probability 0.22 of an absolute move of at least 5% (5 percent, threshold 5) over the dated horizon from 2026-09-04 to 2026-09-12, with a 0.95-level uncertainty interval from 0.13 to 0.32 and base rate 0.0666666666666667, and rise/fall is unlicensed because no out-of-sample, overlap-corrected directional calibration exists. {{claim:screening:cl.forecast2}}

Slot 3 covers stock:ticker:NYSE:NVO, a stock at rank 3 and percentile 98.9528795811518, and is direction two-sided with probability 0.18 of an absolute move of at least 5% (5 percent, threshold 5) over the dated horizon from 2026-09-04 to 2026-09-22, with a 0.95-level uncertainty interval from 0.10 to 0.28 and base rate 0.0666666666666667, and rise/fall is unlicensed because no out-of-sample, overlap-corrected directional calibration exists. {{claim:screening:cl.forecast3}}

Adobe Inc. holds its Q3 FY2026 earnings call on September 10, 2026, following the CEO-transition announcement published on September 3, 2026, and that dated disclosure is the citable driver for slot 1. {{claim:screening:cl.driver1}}

The Adobe event may already be partly reflected in the price of stock:ticker:NASDAQ:ADBE and may resolve without an absolute move of at least 5 percent, and that possibility is the counter-evidence recorded for slot 1. {{claim:screening:cl.counter1}}

Oracle Corporation releases its Q1 FY2027 results after the market close on September 10, 2026 and discusses them on a 4:00 p.m. Central webcast, and that dated disclosure is the citable driver for slot 2. {{claim:screening:cl.driver2}}

The Oracle event may already be partly reflected in the price of stock:ticker:NYSE:ORCL and may resolve without an absolute move of at least 5 percent, and that possibility is the counter-evidence recorded for slot 2. {{claim:screening:cl.counter2}}

Novo Nordisk expects to introduce new Strategic Aspirations at its Capital Markets Day on September 21, 2026, and that dated disclosure is the citable driver for slot 3. {{claim:screening:cl.driver3}}

The Novo Nordisk event may already be partly reflected in the price of stock:ticker:NYSE:NVO and may resolve without an absolute move of at least 5 percent, and that possibility is the counter-evidence recorded for slot 3. {{claim:screening:cl.counter3}}

Table 1:
Selection parameters carried by each slot, all values visible.

| Slot | Rank | Percentile | Probability | Uncertainty lower | Uncertainty upper | Interval level | Base rate | Threshold percent |
| ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| 1 | 1 | 100 | 0.24 | 0.14 | 0.34 | 0.95 | 0.0666666666666667 | 5 |
| 2 | 2 | 99.4764397905759 | 0.22 | 0.13 | 0.32 | 0.95 | 0.0666666666666667 | 5 |
| 3 | 3 | 98.9528795811518 | 0.18 | 0.10 | 0.28 | 0.95 | 0.0666666666666667 | 5 |

Table 1 states each slot's rank, percentile, probability, uncertainty bounds, interval level, base rate and threshold.

## Selection systematics

At 2026-09-04T23:59:59Z the provider-bounded population comprised 191 stock, bond-tenor and crypto candidates, namely 80 Coinbase USD books, 102 Nasdaq-100 members, eight US Treasury tenors and Novo Nordisk, and it is not the entire global security master. {{claim:screening:cl.population}}

Version 1.0 ranks citable two-sided 5 percent move drivers, breaks ties by event proximity, admits the top 5 percent and requires 1.25 times base rate, and over 2026-08-05T00:00:00Z through 2026-09-04T23:59:59Z exclusive its 30 completed ETH-USD observations produced 2 hits, base rate 0.0666666666666667, Brier score 0.05228, benchmark 0.0622222222222222 and admission floor 0.0833333333333334. {{claim:screening:cl.method}}

Table 2:
Calibration corpus of 30 resolved ETH-USD observations with identifiers and derived outcomes, each row using its completed half-open UTC bucket, prior close, post close, USD unit, a two-sided greater-than-or-equal comparator and a 5 percent threshold.

| Observation id | UTC bucket start | UTC bucket end (exclusive) | Prior close USD | Post close USD | Issued probability | Outcome |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| e1 | 2026-08-05T00:00:00Z | 2026-08-06T00:00:00Z | 1868.39 | 1907.29 | 0.2 | 0 |
| e2 | 2026-08-06T00:00:00Z | 2026-08-07T00:00:00Z | 1907.29 | 1902.42 | 0.02 | 0 |
| e3 | 2026-08-07T00:00:00Z | 2026-08-08T00:00:00Z | 1902.42 | 1913.15 | 0.2 | 0 |
| e4 | 2026-08-08T00:00:00Z | 2026-08-09T00:00:00Z | 1913.15 | 1915.4 | 0.02 | 0 |
| e5 | 2026-08-09T00:00:00Z | 2026-08-10T00:00:00Z | 1915.4 | 1909.09 | 0.02 | 0 |
| e6 | 2026-08-10T00:00:00Z | 2026-08-11T00:00:00Z | 1909.09 | 1871.44 | 0.02 | 0 |
| e7 | 2026-08-11T00:00:00Z | 2026-08-12T00:00:00Z | 1871.44 | 1880.72 | 0.02 | 0 |
| e8 | 2026-08-12T00:00:00Z | 2026-08-13T00:00:00Z | 1880.72 | 1877.59 | 0.2 | 0 |
| e9 | 2026-08-13T00:00:00Z | 2026-08-14T00:00:00Z | 1877.59 | 1884.61 | 0.02 | 0 |
| e10 | 2026-08-14T00:00:00Z | 2026-08-15T00:00:00Z | 1884.61 | 1880.41 | 0.2 | 0 |
| e11 | 2026-08-15T00:00:00Z | 2026-08-16T00:00:00Z | 1880.41 | 1880.94 | 0.02 | 0 |
| e12 | 2026-08-16T00:00:00Z | 2026-08-17T00:00:00Z | 1880.94 | 1874.13 | 0.02 | 0 |
| e13 | 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | 1874.13 | 1911.94 | 0.02 | 0 |
| e14 | 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 1911.94 | 1916.72 | 0.02 | 0 |
| e15 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 1916.72 | 2251.69 | 0.2 | 1 |
| e16 | 2026-08-20T00:00:00Z | 2026-08-21T00:00:00Z | 2251.69 | 2326.35 | 0.02 | 0 |
| e17 | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 2326.35 | 2515.8 | 0.2 | 1 |
| e18 | 2026-08-22T00:00:00Z | 2026-08-23T00:00:00Z | 2515.8 | 2422 | 0.02 | 0 |
| e19 | 2026-08-23T00:00:00Z | 2026-08-24T00:00:00Z | 2422 | 2463.39 | 0.02 | 0 |
| e20 | 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 2463.39 | 2482.2 | 0.02 | 0 |
| e21 | 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 2482.2 | 2442.55 | 0.02 | 0 |
| e22 | 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 2442.55 | 2506.93 | 0.2 | 0 |
| e23 | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 0.02 | 0 |
| e24 | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 0.2 | 0 |
| e25 | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 0.02 | 0 |
| e26 | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 0.02 | 0 |
| e27 | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 0.02 | 0 |
| e28 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.29 | 2417.25 | 0.02 | 0 |
| e29 | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.25 | 2390.83 | 0.2 | 0 |
| e30 | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.83 | 2507.47 | 0.02 | 0 |

Each Table 2 row is asserted separately below, with its source-bound claim marker outside the table.

- Observation e1 moved ETH-USD from 1868.39 USD to 1907.29 USD across the completed bucket 2026-08-05T00:00:00Z to 2026-08-06T00:00:00Z, outcome 0. {{claim:screening:o1}}
- Observation e2 moved ETH-USD from 1907.29 USD to 1902.42 USD across the completed bucket 2026-08-06T00:00:00Z to 2026-08-07T00:00:00Z, outcome 0. {{claim:screening:o2}}
- Observation e3 moved ETH-USD from 1902.42 USD to 1913.15 USD across the completed bucket 2026-08-07T00:00:00Z to 2026-08-08T00:00:00Z, outcome 0. {{claim:screening:o3}}
- Observation e4 moved ETH-USD from 1913.15 USD to 1915.4 USD across the completed bucket 2026-08-08T00:00:00Z to 2026-08-09T00:00:00Z, outcome 0. {{claim:screening:o4}}
- Observation e5 moved ETH-USD from 1915.4 USD to 1909.09 USD across the completed bucket 2026-08-09T00:00:00Z to 2026-08-10T00:00:00Z, outcome 0. {{claim:screening:o5}}
- Observation e6 moved ETH-USD from 1909.09 USD to 1871.44 USD across the completed bucket 2026-08-10T00:00:00Z to 2026-08-11T00:00:00Z, outcome 0. {{claim:screening:o6}}
- Observation e7 moved ETH-USD from 1871.44 USD to 1880.72 USD across the completed bucket 2026-08-11T00:00:00Z to 2026-08-12T00:00:00Z, outcome 0. {{claim:screening:o7}}
- Observation e8 moved ETH-USD from 1880.72 USD to 1877.59 USD across the completed bucket 2026-08-12T00:00:00Z to 2026-08-13T00:00:00Z, outcome 0. {{claim:screening:o8}}
- Observation e9 moved ETH-USD from 1877.59 USD to 1884.61 USD across the completed bucket 2026-08-13T00:00:00Z to 2026-08-14T00:00:00Z, outcome 0. {{claim:screening:o9}}
- Observation e10 moved ETH-USD from 1884.61 USD to 1880.41 USD across the completed bucket 2026-08-14T00:00:00Z to 2026-08-15T00:00:00Z, outcome 0. {{claim:screening:o10}}
- Observation e11 moved ETH-USD from 1880.41 USD to 1880.94 USD across the completed bucket 2026-08-15T00:00:00Z to 2026-08-16T00:00:00Z, outcome 0. {{claim:screening:o11}}
- Observation e12 moved ETH-USD from 1880.94 USD to 1874.13 USD across the completed bucket 2026-08-16T00:00:00Z to 2026-08-17T00:00:00Z, outcome 0. {{claim:screening:o12}}
- Observation e13 moved ETH-USD from 1874.13 USD to 1911.94 USD across the completed bucket 2026-08-17T00:00:00Z to 2026-08-18T00:00:00Z, outcome 0. {{claim:screening:o13}}
- Observation e14 moved ETH-USD from 1911.94 USD to 1916.72 USD across the completed bucket 2026-08-18T00:00:00Z to 2026-08-19T00:00:00Z, outcome 0. {{claim:screening:o14}}
- Observation e15 moved ETH-USD from 1916.72 USD to 2251.69 USD across the completed bucket 2026-08-19T00:00:00Z to 2026-08-20T00:00:00Z, outcome 1. {{claim:screening:o15}}
- Observation e16 moved ETH-USD from 2251.69 USD to 2326.35 USD across the completed bucket 2026-08-20T00:00:00Z to 2026-08-21T00:00:00Z, outcome 0. {{claim:screening:o16}}
- Observation e17 moved ETH-USD from 2326.35 USD to 2515.8 USD across the completed bucket 2026-08-21T00:00:00Z to 2026-08-22T00:00:00Z, outcome 1. {{claim:screening:o17}}
- Observation e18 moved ETH-USD from 2515.8 USD to 2422 USD across the completed bucket 2026-08-22T00:00:00Z to 2026-08-23T00:00:00Z, outcome 0. {{claim:screening:o18}}
- Observation e19 moved ETH-USD from 2422 USD to 2463.39 USD across the completed bucket 2026-08-23T00:00:00Z to 2026-08-24T00:00:00Z, outcome 0. {{claim:screening:o19}}
- Observation e20 moved ETH-USD from 2463.39 USD to 2482.2 USD across the completed bucket 2026-08-24T00:00:00Z to 2026-08-25T00:00:00Z, outcome 0. {{claim:screening:o20}}
- Observation e21 moved ETH-USD from 2482.2 USD to 2442.55 USD across the completed bucket 2026-08-25T00:00:00Z to 2026-08-26T00:00:00Z, outcome 0. {{claim:screening:o21}}
- Observation e22 moved ETH-USD from 2442.55 USD to 2506.93 USD across the completed bucket 2026-08-26T00:00:00Z to 2026-08-27T00:00:00Z, outcome 0. {{claim:screening:o22}}
- Observation e23 moved ETH-USD from 2506.93 USD to 2511.67 USD across the completed bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 0. {{claim:screening:o23}}
- Observation e24 moved ETH-USD from 2511.67 USD to 2442.79 USD across the completed bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 0. {{claim:screening:o24}}
- Observation e25 moved ETH-USD from 2442.79 USD to 2457.68 USD across the completed bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0. {{claim:screening:o25}}
- Observation e26 moved ETH-USD from 2457.68 USD to 2416.86 USD across the completed bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0. {{claim:screening:o26}}
- Observation e27 moved ETH-USD from 2416.86 USD to 2467.29 USD across the completed bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0. {{claim:screening:o27}}
- Observation e28 moved ETH-USD from 2467.29 USD to 2417.25 USD across the completed bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, outcome 0. {{claim:screening:o28}}
- Observation e29 moved ETH-USD from 2417.25 USD to 2390.83 USD across the completed bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z, outcome 0. {{claim:screening:o29}}
- Observation e30 moved ETH-USD from 2390.83 USD to 2507.47 USD across the completed bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z, outcome 0. {{claim:screening:o30}}

Table 3:
Near misses retained to expose selection effects.

| Candidate | Asset class | Issued probability | Disposition |
| --- | --- | ---: | --- |
| BTC-USD | crypto | 0.075 | Below the 0.0833333333333334 lift floor |
| ETH-USD | crypto | 0.070 | Below the 0.0833333333333334 lift floor |
| US Treasury nominal tenor exposure | bond screen | 0.080 | Below the floor and excluded because no unique bond ISIN was established |

Table 3 records the rejected candidates rather than hiding them: BTC-USD at 0.075, ETH-USD at 0.070 and a US Treasury nominal tenor exposure at 0.080 all fell below the 0.0833333333333334 floor, and the tenor also lacked a unique bond ISIN. {{claim:screening:cl.nearmiss}}

This is a magnitude-risk screen, not a recommendation to buy or sell, and it states no price target as an expectation.
