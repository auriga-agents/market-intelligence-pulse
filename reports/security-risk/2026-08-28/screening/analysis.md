# Security-risk screening — 2026-08-28

## Selection systematics

The provider-limited initial population contained 47,332 primary stock listings with reported market capitalization, 170,161 bond venue listings and 3,131 market-cap-bearing crypto spot listings, or 220,624 listing records in total. Venue duplication remains in the initial count, so this is broad worldwide provider coverage rather than a deduplicated census of every investable security. {{claim:screening:claim.population}}

**Table 1. Provider-limited initial population at the 2026-08-28 23:59:59 UTC selection freeze.**

| Asset class | Listing records | Provider boundary |
| --- | ---: | --- |
| Stock | 47,332 | TradingView primary listings with reported market capitalization |
| Bond | 170,161 | TradingView global bond venue listings; duplicate venues possible |
| Crypto | 3,131 | TradingView spot listings with reported market capitalization; duplicate pairs possible |
| Total | 220,624 | Listing-level, not unique-security, count |

Candidates were admitted only when a dated event, documented structural condition, disclosed idiosyncratic discontinuity or stated anchor dislocation was source-addressable. The catalyst score ranked proximity, structural pressure, discontinuity strength, liquidity and primary-source quality; the final gate required a unique canonical instrument, at least the 95th percentile and at least 1.25 times a positive base rate. The frozen calibration window was 2026-02-05 00:00 UTC through 2026-08-28 00:00 UTC: 30 resolved BTCUSDT seven-day cases produced a Brier score of 0.110522, better than the corpus-climatology benchmark of 0.115556, with base rate 0.133333. {{claim:screening:claim.method}}

## Selected slots

**Table 2. Stable slot assignments and forecast parameters. Probabilities are repricing probabilities, not investment recommendations.**

| Slot | Canonical security | Asset class | Direction | Event interval (UTC) | Strong-move threshold | Probability | 80% uncertainty | Base rate | Percentile |
| ---: | --- | --- | --- | --- | ---: | ---: | --- | ---: | ---: |
| 1 | stock:isin:US37637K1088 | Stock | two-sided | 2026-08-28 23:59:59 to 2026-09-04 20:00 | 8% | 44% | 29%-60% | 13.33% | 100.00000 |
| 2 | crypto:id:arbitrum | Crypto | downside | 2026-08-28 23:59:59 to 2026-09-19 00:00 | 10% | 38% | 23%-54% | 13.33% | 99.99955 |
| 3 | bond:isin:US91282CRF04 | Bond | two-sided | 2026-08-28 23:59:59 to 2026-09-19 00:00 | 1.5% | 26% | 17%-38% | 13.33% | 99.99909 |

### Slot 1 — GitLab Inc. Class A

GitLab will report fiscal Q2 2027 results after the U.S. close on September 1, following a quarter in which it disclosed a 14% workforce reduction, exits from 22 countries and approximately $19 million of Q2 restructuring charges. {{claim:screening:claim.gitlab-event}}

Counter-evidence is material: GitLab had already published Q2 guidance and reported 23% year-over-year Q1 revenue growth, reducing the genuinely new information set. {{claim:screening:claim.gitlab-counter}}

The forecast is a 44% probability of an absolute move of at least 8%, with two-sided risk; it is falsified if no close in the half-open event interval differs from the selection-instant close by at least 8%. {{claim:screening:claim.gitlab-forecast}}

### Slot 2 — Arbitrum

The official vesting documentation establishes a monthly cadence anchored to the 16th; Tokenomist corroborates September 16 as the next date, while marking its 92.65 million ARB amount estimate pending verification. {{claim:screening:claim.arb-schedule}}

Counter-evidence is unusually direct: the amount is not yet verified and Tokenomist reports low seven-day volatility after previous ARB unlocks. {{claim:screening:claim.arb-counter}}

The forecast is a 38% probability of a downside move of at least 10%; it is falsified if ARB never closes 10% or more below the selection-instant USD spot reference during the half-open event interval. {{claim:screening:claim.arb-forecast}}

### Slot 3 — 4.625% U.S. Treasury note due 2036

The selected benchmark note, ISIN US91282CRF04, was issued August 17 with a 4.625% coupon and a 4.683% auction high yield. {{claim:screening:claim.treasury-instrument}}

Its admitting driver is the September 15-16 FOMC projections meeting. {{claim:screening:claim.fomc-event}}

Counter-evidence cuts both ways: July's 9-3 vote to hold and solid-activity language can suppress surprise, while three dissents for a hike preserve a two-sided tail. {{claim:screening:claim.treasury-counter}}

The forecast is a 26% probability of an absolute clean-price move of at least 1.5%; it is falsified if no evaluated close in the half-open event interval is at least 1.5% away from the selection-instant clean-price reference. {{claim:screening:claim.treasury-forecast}}

## Near misses

**Table 3. Candidates that cleared the dated-driver gate but were rejected before slot assignment.**

| Candidate | Asset class | Dated driver | Rejection reason |
| --- | --- | --- | --- |
| PVH Corp. | Stock | Q2 results after close, 2026-09-02 | No comparable disclosed operating discontinuity in the retrieved primary release |
| Zscaler, Inc. | Stock | Q4 results after close, 2026-09-03 | Scheduled event cleared, but discontinuity strength ranked below GitLab |
| 5.125% U.S. Treasury bond due 2056, CUSIP 912810UW6 | Bond | Same 2026-09-15/16 FOMC meeting | Rejected to avoid duplicating one rates thesis across two duration points |

These exclusions were fixed before the three slots were frozen. {{claim:screening:claim.near-misses}}

## Calibration corpus

**Table 4. Resolved walk-forward observations. Outcome equals 1 when the absolute BTCUSDT seven-day close-to-close return reached 8%; probabilities were issued from the matching prior-state rate in the preceding 20 cases with Beta(1,1) smoothing.**

| # | Case id | Forecast probability | Outcome | Resolved at (UTC) |
| ---: | --- | ---: | ---: | --- |
| 1 | btc7d-2026-01-29 | 0.210526316 | 1 | 2026-02-05T00:00:00Z |
| 2 | btc7d-2026-02-05 | 0.200000000 | 0 | 2026-02-12T00:00:00Z |
| 3 | btc7d-2026-02-12 | 0.277777778 | 0 | 2026-02-19T00:00:00Z |
| 4 | btc7d-2026-02-19 | 0.222222222 | 0 | 2026-02-26T00:00:00Z |
| 5 | btc7d-2026-02-26 | 0.210526316 | 0 | 2026-03-05T00:00:00Z |
| 6 | btc7d-2026-03-05 | 0.157894737 | 0 | 2026-03-12T00:00:00Z |
| 7 | btc7d-2026-03-12 | 0.150000000 | 0 | 2026-03-19T00:00:00Z |
| 8 | btc7d-2026-03-19 | 0.150000000 | 0 | 2026-03-26T00:00:00Z |
| 9 | btc7d-2026-03-26 | 0.150000000 | 0 | 2026-04-02T00:00:00Z |
| 10 | btc7d-2026-04-02 | 0.150000000 | 0 | 2026-04-09T00:00:00Z |
| 11 | btc7d-2026-04-09 | 0.100000000 | 0 | 2026-04-16T00:00:00Z |
| 12 | btc7d-2026-04-16 | 0.095238095 | 0 | 2026-04-23T00:00:00Z |
| 13 | btc7d-2026-04-23 | 0.095238095 | 0 | 2026-04-30T00:00:00Z |
| 14 | btc7d-2026-04-30 | 0.095238095 | 0 | 2026-05-07T00:00:00Z |
| 15 | btc7d-2026-05-07 | 0.095238095 | 0 | 2026-05-14T00:00:00Z |
| 16 | btc7d-2026-05-14 | 0.095238095 | 0 | 2026-05-21T00:00:00Z |
| 17 | btc7d-2026-05-21 | 0.095238095 | 0 | 2026-05-28T00:00:00Z |
| 18 | btc7d-2026-05-28 | 0.095238095 | 1 | 2026-06-04T00:00:00Z |
| 19 | btc7d-2026-06-04 | 0.333333333 | 0 | 2026-06-11T00:00:00Z |
| 20 | btc7d-2026-06-11 | 0.150000000 | 0 | 2026-06-18T00:00:00Z |
| 21 | btc7d-2026-06-18 | 0.150000000 | 0 | 2026-06-25T00:00:00Z |
| 22 | btc7d-2026-06-25 | 0.100000000 | 0 | 2026-07-02T00:00:00Z |
| 23 | btc7d-2026-07-02 | 0.095238095 | 0 | 2026-07-09T00:00:00Z |
| 24 | btc7d-2026-07-09 | 0.095238095 | 0 | 2026-07-16T00:00:00Z |
| 25 | btc7d-2026-07-16 | 0.095238095 | 0 | 2026-07-23T00:00:00Z |
| 26 | btc7d-2026-07-23 | 0.095238095 | 0 | 2026-07-30T00:00:00Z |
| 27 | btc7d-2026-07-30 | 0.095238095 | 0 | 2026-08-06T00:00:00Z |
| 28 | btc7d-2026-08-06 | 0.095238095 | 0 | 2026-08-13T00:00:00Z |
| 29 | btc7d-2026-08-13 | 0.095238095 | 1 | 2026-08-20T00:00:00Z |
| 30 | btc7d-2026-08-20 | 0.333333333 | 1 | 2026-08-27T00:00:00Z |

The 30 rows above are exactly the corpus used for the declared Brier score, benchmark, base rate and sample size. {{claim:screening:claim.method}}

## Limitations

The calibration corpus is crypto-only and is transferred to stock and bond catalyst probabilities with deliberately wide uncertainty intervals. The listing-level population also contains venue duplicates. For ARB, the official cadence fixes the date but the aggregator's exact amount remains pending verification; the selection does not depend on accepting that amount as official.

This screening identifies repricing risk, not directionally certain outcomes, and is neither a recommendation to buy or sell nor a price target.
