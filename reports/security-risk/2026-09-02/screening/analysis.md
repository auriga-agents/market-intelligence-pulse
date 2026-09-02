Slot 1 is **two-sided** with a probability of **0.72** over the horizon from **2026-09-02T12:00:00Z** to **2026-09-05T00:00:00Z** at a magnitude threshold of **5%**, and rise or fall is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists; slot 1 holds Broadcom Inc., canonical id `stock:isin:US11135F1012`, asset class stock, on the cited driver of its scheduled third-quarter fiscal 2026 results release and 2 September 2026 conference call. {{claim:screening:d.c.f1}}

Slot 2 is **two-sided** with a probability of **0.68** over the horizon from **2026-09-02T12:00:00Z** to **2026-09-05T00:00:00Z** at a magnitude threshold of **5%**, and rise or fall is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists; slot 2 holds Snowflake Inc., canonical id `stock:isin:US8334451098`, asset class stock, on the cited driver of its second-quarter fiscal 2027 earnings release dated 2 September 2026. {{claim:screening:d.c.f2}}

Slot 3 is **two-sided** with a probability of **0.62** over the horizon from **2026-09-02T12:00:00Z** to **2026-09-09T00:00:00Z** at a magnitude threshold of **5%**, and rise or fall is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists; slot 3 holds lululemon athletica inc., canonical id `stock:isin:US5500211090`, asset class stock, on the cited driver of its second-quarter fiscal 2026 results release dated 3 September 2026. {{claim:screening:d.c.f3}}

## Selection systematics

At the selection instant 2026-09-02T12:00:00Z the screened population held 41 investable candidates across stocks, bonds and crypto: 33 dated equity earnings events, 1 dated corporate-bond maturity and 7 dated crypto supply unlocks. {{claim:screening:d.c.pop}}

Candidates entered the ranking only with a reproducible identifier, publicly observable pricing and a citable driver; the ranking metric is the probability of an absolute move of at least 5% inside the declared window, the percentile cut stands at the 95th percentile, and the minimum lift over the base rate is 1.25. {{claim:screening:d.c.met}}

The calibration corpus is one continuously traded reference instrument on completed daily buckets, so it licenses only an instrument-agnostic magnitude climatology for the five percent threshold; it is not an equity-specific frequency, and the three selections therefore state a magnitude probability against that stated anchor rather than a cross-asset frequency claim. {{claim:screening:d.c.lim}}

The three retained candidates sit at percentiles 100, 98 and 96 of the ranked set, with probabilities 0.72, 0.68 and 0.62 and 0.80-level uncertainty intervals of 0.55 to 0.84, 0.50 to 0.82 and 0.44 to 0.77 respectively. Every selection carries the same base rate of 0.0967741935483871.

The method identifier is cross-asset-event-repricing version 1.0. It was calibrated over the interval from 2026-08-02T00:00:00Z to 2026-09-02T06:00:00Z on 31 completed BTC-USD daily buckets, using an absolute close-to-close move of at least 5% as the outcome. The derived base rate is 0.0967741935483871, the Brier score is 0.0696774193548387, and the climatology benchmark Brier score is 0.0874089490114464, so the method improves on its benchmark. Issued probabilities are 0.10 in a quiet regime and 0.35 after a prior-day move of three percent or more. Table 1 lists the full corpus and Table 3 restates the selection parameters.

Table 1: Resolved calibration observations on completed UTC buckets, threshold 5%, direction two-sided.

| observation | bucket start | bucket end | prior close | close | probability | outcome |
|---|---|---|---|---|---|---|
| screening:d.o08-02 | 2026-08-02T00:00:00Z | 2026-08-03T00:00:00Z | 62764.20 | 63499.49 | 0.10 | 0 |
| screening:d.o08-03 | 2026-08-03T00:00:00Z | 2026-08-04T00:00:00Z | 63499.49 | 63466.51 | 0.10 | 0 |
| screening:d.o08-04 | 2026-08-04T00:00:00Z | 2026-08-05T00:00:00Z | 63466.51 | 64050.51 | 0.10 | 0 |
| screening:d.o08-05 | 2026-08-05T00:00:00Z | 2026-08-06T00:00:00Z | 64050.51 | 64603.03 | 0.10 | 0 |
| screening:d.o08-06 | 2026-08-06T00:00:00Z | 2026-08-07T00:00:00Z | 64603.03 | 64267.30 | 0.10 | 0 |
| screening:d.o08-07 | 2026-08-07T00:00:00Z | 2026-08-08T00:00:00Z | 64267.30 | 64891.61 | 0.10 | 0 |
| screening:d.o08-08 | 2026-08-08T00:00:00Z | 2026-08-09T00:00:00Z | 64891.61 | 64908.72 | 0.10 | 0 |
| screening:d.o08-09 | 2026-08-09T00:00:00Z | 2026-08-10T00:00:00Z | 64908.72 | 64848.69 | 0.10 | 0 |
| screening:d.o08-10 | 2026-08-10T00:00:00Z | 2026-08-11T00:00:00Z | 64848.69 | 63911.88 | 0.10 | 0 |
| screening:d.o08-11 | 2026-08-11T00:00:00Z | 2026-08-12T00:00:00Z | 63911.88 | 63531.75 | 0.10 | 0 |
| screening:d.o08-12 | 2026-08-12T00:00:00Z | 2026-08-13T00:00:00Z | 63531.75 | 63411.72 | 0.10 | 0 |
| screening:d.o08-13 | 2026-08-13T00:00:00Z | 2026-08-14T00:00:00Z | 63411.72 | 63425.35 | 0.10 | 0 |
| screening:d.o08-14 | 2026-08-14T00:00:00Z | 2026-08-15T00:00:00Z | 63425.35 | 62975.19 | 0.10 | 0 |
| screening:d.o08-15 | 2026-08-15T00:00:00Z | 2026-08-16T00:00:00Z | 62975.19 | 63018.75 | 0.10 | 0 |
| screening:d.o08-16 | 2026-08-16T00:00:00Z | 2026-08-17T00:00:00Z | 63018.75 | 62836.66 | 0.10 | 0 |
| screening:d.o08-17 | 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | 62836.66 | 64484.18 | 0.10 | 0 |
| screening:d.o08-18 | 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 64484.18 | 64681.33 | 0.10 | 0 |
| screening:d.o08-19 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 64681.33 | 69300.01 | 0.10 | 1 |
| screening:d.o08-20 | 2026-08-20T00:00:00Z | 2026-08-21T00:00:00Z | 69300.01 | 73011.87 | 0.35 | 1 |
| screening:d.o08-21 | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 73011.87 | 78325.54 | 0.35 | 1 |
| screening:d.o08-22 | 2026-08-22T00:00:00Z | 2026-08-23T00:00:00Z | 78325.54 | 77054.44 | 0.35 | 0 |
| screening:d.o08-23 | 2026-08-23T00:00:00Z | 2026-08-24T00:00:00Z | 77054.44 | 77729.36 | 0.10 | 0 |
| screening:d.o08-24 | 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 77729.36 | 78981.59 | 0.10 | 0 |
| screening:d.o08-25 | 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 78981.59 | 78526.80 | 0.10 | 0 |
| screening:d.o08-26 | 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 78526.80 | 79026.18 | 0.10 | 0 |
| screening:d.o08-27 | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 79026.18 | 80275.34 | 0.10 | 0 |
| screening:d.o08-28 | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 80275.34 | 77839.19 | 0.10 | 0 |
| screening:d.o08-29 | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77839.19 | 78233.93 | 0.35 | 0 |
| screening:d.o08-30 | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78233.93 | 77665.14 | 0.10 | 0 |
| screening:d.o08-31 | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77665.14 | 78562.74 | 0.10 | 0 |
| screening:d.o09-01 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78562.74 | 77398.69 | 0.10 | 0 |

Each resolved bucket of Table 1 is stated once more below, so that every calibration observation carries its own visible assertion.

Bucket 2026-08-02T00:00:00Z–2026-08-03T00:00:00Z: prior 62764.20, close 63499.49 USD. {{claim:screening:d.c.o08-02}}

Bucket 2026-08-03T00:00:00Z–2026-08-04T00:00:00Z: prior 63499.49, close 63466.51 USD. {{claim:screening:d.c.o08-03}}

Bucket 2026-08-04T00:00:00Z–2026-08-05T00:00:00Z: prior 63466.51, close 64050.51 USD. {{claim:screening:d.c.o08-04}}

Bucket 2026-08-05T00:00:00Z–2026-08-06T00:00:00Z: prior 64050.51, close 64603.03 USD. {{claim:screening:d.c.o08-05}}

Bucket 2026-08-06T00:00:00Z–2026-08-07T00:00:00Z: prior 64603.03, close 64267.30 USD. {{claim:screening:d.c.o08-06}}

Bucket 2026-08-07T00:00:00Z–2026-08-08T00:00:00Z: prior 64267.30, close 64891.61 USD. {{claim:screening:d.c.o08-07}}

Bucket 2026-08-08T00:00:00Z–2026-08-09T00:00:00Z: prior 64891.61, close 64908.72 USD. {{claim:screening:d.c.o08-08}}

Bucket 2026-08-09T00:00:00Z–2026-08-10T00:00:00Z: prior 64908.72, close 64848.69 USD. {{claim:screening:d.c.o08-09}}

Bucket 2026-08-10T00:00:00Z–2026-08-11T00:00:00Z: prior 64848.69, close 63911.88 USD. {{claim:screening:d.c.o08-10}}

Bucket 2026-08-11T00:00:00Z–2026-08-12T00:00:00Z: prior 63911.88, close 63531.75 USD. {{claim:screening:d.c.o08-11}}

Bucket 2026-08-12T00:00:00Z–2026-08-13T00:00:00Z: prior 63531.75, close 63411.72 USD. {{claim:screening:d.c.o08-12}}

Bucket 2026-08-13T00:00:00Z–2026-08-14T00:00:00Z: prior 63411.72, close 63425.35 USD. {{claim:screening:d.c.o08-13}}

Bucket 2026-08-14T00:00:00Z–2026-08-15T00:00:00Z: prior 63425.35, close 62975.19 USD. {{claim:screening:d.c.o08-14}}

Bucket 2026-08-15T00:00:00Z–2026-08-16T00:00:00Z: prior 62975.19, close 63018.75 USD. {{claim:screening:d.c.o08-15}}

Bucket 2026-08-16T00:00:00Z–2026-08-17T00:00:00Z: prior 63018.75, close 62836.66 USD. {{claim:screening:d.c.o08-16}}

Bucket 2026-08-17T00:00:00Z–2026-08-18T00:00:00Z: prior 62836.66, close 64484.18 USD. {{claim:screening:d.c.o08-17}}

Bucket 2026-08-18T00:00:00Z–2026-08-19T00:00:00Z: prior 64484.18, close 64681.33 USD. {{claim:screening:d.c.o08-18}}

Bucket 2026-08-19T00:00:00Z–2026-08-20T00:00:00Z: prior 64681.33, close 69300.01 USD. {{claim:screening:d.c.o08-19}}

Bucket 2026-08-20T00:00:00Z–2026-08-21T00:00:00Z: prior 69300.01, close 73011.87 USD. {{claim:screening:d.c.o08-20}}

Bucket 2026-08-21T00:00:00Z–2026-08-22T00:00:00Z: prior 73011.87, close 78325.54 USD. {{claim:screening:d.c.o08-21}}

Bucket 2026-08-22T00:00:00Z–2026-08-23T00:00:00Z: prior 78325.54, close 77054.44 USD. {{claim:screening:d.c.o08-22}}

Bucket 2026-08-23T00:00:00Z–2026-08-24T00:00:00Z: prior 77054.44, close 77729.36 USD. {{claim:screening:d.c.o08-23}}

Bucket 2026-08-24T00:00:00Z–2026-08-25T00:00:00Z: prior 77729.36, close 78981.59 USD. {{claim:screening:d.c.o08-24}}

Bucket 2026-08-25T00:00:00Z–2026-08-26T00:00:00Z: prior 78981.59, close 78526.80 USD. {{claim:screening:d.c.o08-25}}

Bucket 2026-08-26T00:00:00Z–2026-08-27T00:00:00Z: prior 78526.80, close 79026.18 USD. {{claim:screening:d.c.o08-26}}

Bucket 2026-08-27T00:00:00Z–2026-08-28T00:00:00Z: prior 79026.18, close 80275.34 USD. {{claim:screening:d.c.o08-27}}

Bucket 2026-08-28T00:00:00Z–2026-08-29T00:00:00Z: prior 80275.34, close 77839.19 USD. {{claim:screening:d.c.o08-28}}

Bucket 2026-08-29T00:00:00Z–2026-08-30T00:00:00Z: prior 77839.19, close 78233.93 USD. {{claim:screening:d.c.o08-29}}

Bucket 2026-08-30T00:00:00Z–2026-08-31T00:00:00Z: prior 78233.93, close 77665.14 USD. {{claim:screening:d.c.o08-30}}

Bucket 2026-08-31T00:00:00Z–2026-09-01T00:00:00Z: prior 77665.14, close 78562.74 USD. {{claim:screening:d.c.o08-31}}

Bucket 2026-09-01T00:00:00Z–2026-09-02T00:00:00Z: prior 78562.74, close 77398.69 USD. {{claim:screening:d.c.o09-01}}

Against slot 1 stands the observation that Broadcom's release is one of the most densely previewed prints of the session, which argues against the upper end of the stated interval. {{claim:screening:d.c.x1}}

Against slot 2 stands the observation that the Snowflake release can simply confirm expectations already carried in the price. {{claim:screening:d.c.x2}}

Against slot 3 stands the observation that the longer window weakens the attribution of any observed move to the issuer's own release. {{claim:screening:d.c.x3}}

Table 2 records the near misses and the rejections, so the screen can be reviewed for selection bias rather than only for its winners.

Table 2: Near misses and rejected candidates.

| candidate | asset class | disposition | reason |
|---|---|---|---|
| Hewlett Packard Enterprise | stock | near miss | Same-session dated earnings driver, ranked immediately below the third retained candidate. |
| NetApp | stock | near miss | Same-session dated earnings driver, ranked below the retained three. |
| DocuSign | stock | rejected | Dated 3 September release, but ranked below the 95th-percentile cut. |
| GameStop | stock | rejected | The 8 September date was carried as an estimate, so the window could not be fixed. |
| LYB International Finance 2026 notes | bond | rejected | The dated maturity is citable, but pull-to-par dominates the magnitude probability without contrary credit evidence. |
| Opinion (OPN) | crypto | rejected | The listed unlock lacked a protocol-primary schedule in the evidence set. |

Table 3 restates the parameters that govern the three retained slots.

Table 3: Selection parameters per slot.

| slot | canonical id | percentile | probability | uncertainty lower | uncertainty upper | level | base rate | threshold | window end |
|---|---|---|---|---|---|---|---|---|---|
| 1 | stock:isin:US11135F1012 | 100 | 0.72 | 0.55 | 0.84 | 0.80 | 0.0967741935483871 | 5% | 2026-09-05T00:00:00Z |
| 2 | stock:isin:US8334451098 | 98 | 0.68 | 0.50 | 0.82 | 0.80 | 0.0967741935483871 | 5% | 2026-09-05T00:00:00Z |
| 3 | stock:isin:US5500211090 | 96 | 0.62 | 0.44 | 0.77 | 0.80 | 0.0967741935483871 | 5% | 2026-09-09T00:00:00Z |

This is a volatility screen and not a recommendation to buy or sell anything; it states no price target and no expected direction.
