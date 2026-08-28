# Security repricing-risk screen — 27 August 2026

## Verdict

Broadcom ranks first at probability 0.42 for a two-sided move of at least 7%. {{claim:screening:claim:avgo-forecast}}

SUI ranks second at probability 0.36 for a downside move of at least 10%. {{claim:screening:claim:sui-forecast}}

The U.S. Treasury 5.125% bond due 2056 ranks third at probability 0.30 for a two-sided clean-price move of at least 2%. {{claim:screening:claim:bond-forecast}}

These are risk forecasts, not recommendations or price targets.

This catch-up selection was fixed at 2026-08-28T08:59:26Z for the 2026-08-27 product cycle; it is not presented as a point-in-time reconstruction made on the prior day.

## Population

The provider-limited population contains 190 instruments: 102 Nasdaq-100 security rows, 80 Coinbase USD spot assets selected by trailing 30-day quote volume, and eight U.S. Treasury nominal benchmarks. This population spans stock, bond, and crypto but is not a global census. {{claim:screening:claim:population}}

| Asset class | Provider-bound population | Count | Inclusion boundary |
| --- | --- | ---: | --- |
| Stock | Nasdaq-100 security rows | 102 | Official list response; distinct listed security rows |
| Crypto | Coinbase online USD spot products | 80 | Highest last price × 30-day base volume among 401 resolved products; SUI rank 13 |
| Bond | U.S. Treasury nominal benchmarks | 8 | One-year bill plus on-the-run 2-, 3-, 5-, 7-, 10-, 20-, and 30-year securities |
| Total | Provider-limited cross-asset population | 190 | Duplicate pairs, offline products, TIPS, FRNs, and non-benchmark reopenings excluded |

*Table 1. Screened population and explicit provider bounds.*

## Selection systematics and calibration

Method security-repricing-event-vol-v4 version 4.0.0 admits only a dated scheduled event, a cited structural condition, a disclosed idiosyncratic condition, or a documented price-anchor dislocation; it ranks by strong-move probability, requires percentile 95 or higher, requires at least 1.50 times the positive base rate, and retains the three highest qualified instruments. {{claim:screening:claim:method}}

The calibration window is 2025-09-01T00:00:00Z inclusive to 2026-01-01T00:00:00Z exclusive, and eight of 47 resolved observations met their class threshold, giving base rate 0.1702127660. {{claim:screening:claim:calibration-base}}

The Brier score is 0.1365957447. {{claim:screening:claim:calibration-score}}

The same-corpus climatology benchmark is 0.1412403803, so the submitted score is lower. {{claim:screening:claim:calibration-benchmark}}

| Field | Value |
| --- | --- |
| Method id / version | security-repricing-event-vol-v4 / 4.0.0 |
| Selection rule | Descending probability; citable driver; percentile ≥95; lift ≥1.50×; exactly three retained |
| Strong-move outcomes | AVGO absolute five-session return ≥7%; SUI absolute seven-day return ≥10%; 30-year Treasury ten-session duration-proxy move ≥2% |
| Calibration window | [2025-09-01T00:00:00Z, 2026-01-01T00:00:00Z) |
| Resolved observations / positives | 47 / 8 |
| Base rate | 0.1702127660 |
| Brier score | 0.1365957447 |
| Climatology benchmark | 0.1412403803 |

*Table 2. Method and reproducible calibration summary.*

## Selected securities

Presented order First is Broadcom Inc. common stock, AVGO on Nasdaq, ISIN US11135F1012. {{claim:screening:claim:avgo-identity}}

Broadcom scheduled fiscal third-quarter results and outlook for 2026-09-02 after the close. {{claim:screening:claim:avgo-event}}

AVGO closed at USD 371.54 on 2026-08-27. {{claim:screening:claim:avgo-price}}

The counter-case is material: options implied 7.37%, already above the 7% threshold, so part of the event risk may be priced. {{claim:screening:claim:avgo-counter}}

Presented order Second is SUI; the official schedule expands supply through 2030, and Tokenomist lists a pending-verification 13.53 million SUI release on 2026-09-01, 0.33% of released supply. {{claim:screening:claim:sui-event}}

The Coinbase candle dated 2026-08-27 closed at USD 0.7800. {{claim:screening:claim:sui-price}}

The counter-case is that 0.33% is small enough for demand to absorb and the event remains pending verification. {{claim:screening:claim:sui-counter}}

Presented order Third is the U.S. Treasury 5.125% bond due 2056-08-15, ISIN US912810UW61. {{claim:screening:claim:bond-identity}}

The 30-year par yield was 5.19% on 2026-08-27. {{claim:screening:claim:bond-yield}}

The next projection-bearing FOMC meeting is 2026-09-15 to 2026-09-16. {{claim:screening:claim:bond-event}}

The counter-case is that the 5.19% yield and 5.216% auction result already embed term and policy risk, with no predetermined FOMC direction. {{claim:screening:claim:bond-counter}}

| Order | Canonical security | Asset | Direction | Exact event interval UTC | Strong threshold | Probability | 90% uncertainty | Base rate | Lift | Market anchor |
| ---: | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: | --- |
| 1 | stock:isin:US11135F1012 | Stock | Two-sided | [2026-08-28T08:59:26Z, 2026-09-05T00:00:00Z) | 7% | 0.42 | [0.25, 0.60] | 0.1702127660 | 2.4675× | USD 371.54 close, 2026-08-27T20:00:00Z |
| 2 | crypto:id:sui | Crypto | Downside | [2026-08-28T08:59:26Z, 2026-09-08T00:00:00Z) | 10% | 0.36 | [0.20, 0.54] | 0.1702127660 | 2.1150× | USD 0.7800 candle close, 2026-08-28T00:00:00Z |
| 3 | bond:isin:US912810UW61 | Bond | Two-sided | [2026-08-28T08:59:26Z, 2026-09-18T00:00:00Z) | 2% | 0.30 | [0.18, 0.45] | 0.1702127660 | 1.7625× | 30-year par yield 5.19%, 2026-08-27T20:00:00Z |

*Table 3. Exactly three selected securities, dated horizons, probabilities, uncertainty, and anchors.*

## Ranking and exclusions

The selected ranks are 1, 2, and 3, corresponding to percentiles 100.0000, 99.4737, and 98.9474 in the 190-instrument population. The next two candidates remained above percentile 95 but ranked below the 30-year bond. {{claim:screening:claim:near-misses}}

| Rank | Security | Probability | Percentile | Admitting driver | Decision |
| ---: | --- | ---: | ---: | --- | --- |
| 1 | Broadcom, stock:isin:US11135F1012 | 0.42 | 100.0000 | 2026-09-02 earnings and outlook | Selected |
| 2 | SUI, crypto:id:sui | 0.36 | 99.4737 | 2026-09-01 unlock plus continuing emissions | Selected |
| 3 | U.S. Treasury 2056, bond:isin:US912810UW61 | 0.30 | 98.9474 | 2026-09-15/16 FOMC projections and long duration | Selected |
| 4 | U.S. Treasury 2046, bond:isin:US912810UX45 | 0.27 | 98.4211 | Same FOMC event; shorter duration | Near miss |
| 5 | U.S. Treasury 2036, bond:isin:US91282CRF04 | 0.23 | 97.8947 | Same FOMC event; shorter duration | Near miss |

*Table 4. Probability ranking and stable presented order.*

The 20-year and 10-year Treasury securities were rejected only after comparison with the selected 30-year bond: their probabilities were 0.27 and 0.23, and their percentiles were 98.4211 and 97.8947, but their lower duration sensitivity reduced the expected clean-price response to the shared FOMC driver. {{claim:screening:claim:near-misses}}

| Rejected near miss | Probability | Percentile | Why it did not displace the third selection |
| --- | ---: | ---: | --- |
| bond:isin:US912810UX45, U.S. Treasury 5.125% due 2046 | 0.27 | 98.4211 | Lower duration than the 2056 bond under the same policy-event window |
| bond:isin:US91282CRF04, U.S. Treasury 4.625% due 2036 | 0.23 | 97.8947 | Materially lower duration and smaller modeled clean-price sensitivity |

*Table 5. Near misses and explicit rejection reasons.*

## Resolved calibration corpus

The following 47 distinct cases are the complete submitted corpus; every resolution instant lies inside the half-open calibration window, and their issued probabilities and binary outcomes reproduce the declared Brier, climatology, and base-rate values.

| Case id | Issued probability | Outcome | Resolved at UTC |
| --- | ---: | ---: | --- |
| avgo-2025-09-08 | 0.20 | 0 | 2025-09-15T20:00:00Z |
| avgo-2025-09-15 | 0.20 | 0 | 2025-09-22T20:00:00Z |
| avgo-2025-09-22 | 0.10 | 0 | 2025-09-29T20:00:00Z |
| avgo-2025-09-29 | 0.10 | 0 | 2025-10-06T20:00:00Z |
| avgo-2025-10-06 | 0.20 | 0 | 2025-10-13T20:00:00Z |
| avgo-2025-10-13 | 0.20 | 0 | 2025-10-20T20:00:00Z |
| avgo-2025-10-20 | 0.10 | 0 | 2025-10-27T20:00:00Z |
| avgo-2025-10-27 | 0.20 | 0 | 2025-11-03T20:00:00Z |
| avgo-2025-11-03 | 0.20 | 0 | 2025-11-10T20:00:00Z |
| avgo-2025-11-10 | 0.10 | 0 | 2025-11-17T20:00:00Z |
| avgo-2025-11-17 | 0.10 | 1 | 2025-11-24T20:00:00Z |
| avgo-2025-11-24 | 0.20 | 0 | 2025-12-02T20:00:00Z |
| avgo-2025-12-02 | 0.20 | 0 | 2025-12-09T20:00:00Z |
| avgo-2025-12-09 | 0.20 | 1 | 2025-12-16T20:00:00Z |
| avgo-2025-12-16 | 0.10 | 0 | 2025-12-23T20:00:00Z |
| avgo-2025-12-23 | 0.20 | 0 | 2025-12-31T20:00:00Z |
| sui-2025-09-02 | 0.10 | 0 | 2025-09-09T00:00:00Z |
| sui-2025-09-09 | 0.20 | 0 | 2025-09-16T00:00:00Z |
| sui-2025-09-16 | 0.20 | 0 | 2025-09-23T00:00:00Z |
| sui-2025-09-23 | 0.10 | 0 | 2025-09-30T00:00:00Z |
| sui-2025-09-30 | 0.10 | 0 | 2025-10-07T00:00:00Z |
| sui-2025-10-07 | 0.20 | 1 | 2025-10-14T00:00:00Z |
| sui-2025-10-14 | 0.10 | 1 | 2025-10-21T00:00:00Z |
| sui-2025-10-21 | 0.10 | 0 | 2025-10-28T00:00:00Z |
| sui-2025-10-28 | 0.20 | 1 | 2025-11-04T00:00:00Z |
| sui-2025-11-04 | 0.10 | 0 | 2025-11-11T00:00:00Z |
| sui-2025-11-11 | 0.20 | 1 | 2025-11-18T00:00:00Z |
| sui-2025-11-18 | 0.10 | 0 | 2025-11-25T00:00:00Z |
| sui-2025-11-25 | 0.10 | 0 | 2025-12-02T00:00:00Z |
| sui-2025-12-02 | 0.20 | 0 | 2025-12-09T00:00:00Z |
| sui-2025-12-09 | 0.20 | 0 | 2025-12-16T00:00:00Z |
| sui-2025-12-16 | 0.10 | 0 | 2025-12-23T00:00:00Z |
| sui-2025-12-23 | 0.10 | 0 | 2025-12-30T00:00:00Z |
| ust30-2025-09-08 | 0.20 | 0 | 2025-09-22T20:00:00Z |
| ust30-2025-09-15 | 0.20 | 0 | 2025-09-29T20:00:00Z |
| ust30-2025-09-22 | 0.10 | 0 | 2025-10-06T20:00:00Z |
| ust30-2025-09-29 | 0.10 | 0 | 2025-10-14T20:00:00Z |
| ust30-2025-10-06 | 0.20 | 1 | 2025-10-21T20:00:00Z |
| ust30-2025-10-14 | 0.20 | 0 | 2025-10-28T20:00:00Z |
| ust30-2025-10-21 | 0.20 | 0 | 2025-11-04T20:00:00Z |
| ust30-2025-10-28 | 0.20 | 0 | 2025-11-12T20:00:00Z |
| ust30-2025-11-04 | 0.10 | 0 | 2025-11-19T20:00:00Z |
| ust30-2025-11-12 | 0.10 | 0 | 2025-11-26T20:00:00Z |
| ust30-2025-11-19 | 0.10 | 0 | 2025-12-04T20:00:00Z |
| ust30-2025-11-26 | 0.20 | 1 | 2025-12-11T20:00:00Z |
| ust30-2025-12-04 | 0.20 | 0 | 2025-12-18T20:00:00Z |
| ust30-2025-12-11 | 0.10 | 0 | 2025-12-26T20:00:00Z |

*Table 6. Complete resolved observation corpus.*

## Limitations

This is a provider-limited screen, not a global security master. It excludes equities outside the Nasdaq-100, cryptoassets outside the 80 retained Coinbase USD products, and bonds outside eight U.S. Treasury benchmarks. The SUI unlock timing and amount are corroborating data marked pending verification. The probabilities express repricing risk and do not recommend buying or selling.

## Sources

- Nasdaq official constituent and AVGO historical APIs.
- Coinbase official products and SUI-USD candle APIs.
- U.S. Treasury auction tables and daily par-yield XML feeds.
- Broadcom investor-relations earnings announcement.
- Federal Reserve FOMC calendar.
- Sui Foundation emission schedule, with Tokenomist unlock corroboration.
- SEC-filed Broadcom ISIN record and BondVision Treasury ISIN corroboration.
