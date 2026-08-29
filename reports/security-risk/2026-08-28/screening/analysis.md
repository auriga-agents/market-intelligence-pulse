# Security-risk screening — 2026-08-28

GitLab Inc. Class A opens the verdict with a 44% two-sided probability of an absolute move of at least 8% from 2026-08-28T23:59:59Z through 2026-09-04T20:00:00Z. {{claim:screening:claim.forecast-gitlab}}

Arbitrum follows with a 38% downside probability of a USD close decline of at least 10% from 2026-08-28T23:59:59Z through 2026-09-19T00:00:00Z. {{claim:screening:claim.forecast-arbitrum}}

The 4.625% U.S. Treasury note due 15 August 2036 carries a 26% two-sided probability of an absolute clean-price move of at least 1.5% from 2026-08-28T23:59:59Z through 2026-09-19T00:00:00Z. {{claim:screening:claim.forecast-treasury}}

Table 2 consolidates those submitted forecast parameters; selection systematics and evidence follow the verdict.

## Selection systematics

The provider-limited population summarized in Table 1 contained 7,995 candidates in all three required asset classes: 7,132 Nasdaq stock-screener rows, 401 online and trading-enabled Coinbase USD products, and 462 distinct U.S. Treasury CUSIPs issued by and outstanding after 28 August. The snapshots were retrieved at 2026-08-29T01:25:52Z as the closest available reconstruction of the 28 August close; this is not a claim to every local foreign listing, non-USD crypto venue, or non-U.S. bond. {{claim:screening:claim.population}}

**Table 1: Provider-bounded screened population reconstructed for the 28 August close.**

| Asset class | Provider boundary | Candidates | Snapshot as of (UTC) |
|---|---|---:|---|
| Stock | Nasdaq downloadable stock screener, including foreign issuers accessible through U.S. listings | 7,132 | 2026-08-29T01:25:52Z |
| Crypto | Coinbase products quoted in USD, status online, trading enabled | 401 | 2026-08-29T01:25:52Z |
| Bond | Distinct U.S. Treasury CUSIPs issued on/before and maturing after 2026-08-28 | 462 | 2026-08-29T01:25:52Z |
| Total | Non-overlapping provider rows across the three asset classes | 7,995 | 2026-08-29T01:25:52Z |

Method `mip-security-repricing-screen/v2.1.0` admitted only candidates with a cited scheduled, structural, disclosed idiosyncratic, or documented-dislocation driver; ranked the probability of crossing the class-specific strong-move threshold; required at least the 95th percentile and 1.25 times a positive class base rate; and selected the three highest distinct canonical instruments. The 30-case calibration window runs from 2024-03-24T00:00:00Z inclusive to 2026-08-28T23:59:59Z exclusive; its Brier score is 0.15625 versus a 0.19555555555555554 same-corpus climatology benchmark, with base rate 0.26666666666666666 and sample size 30. {{claim:screening:claim.method}}

## Ranked selections

Table 2 records the stable ranked selections and the forecast parameters discussed in the opening verdict.

**Table 2: Ranked selections and submitted forecast parameters.**

| Selection | Security | Asset class | Direction | Probability | 90% interval | Base rate | Strong threshold | Event interval (UTC) | Percentile |
|---:|---|---|---|---:|---|---:|---|---|---:|
| 1 | GitLab Inc. Class A (US37637K1088) | Stock | Two-sided | 44% | 30%-57% | 24% | 8% absolute move | 2026-08-28T23:59:59Z / 2026-09-04T20:00:00Z | 100.000000 |
| 2 | Arbitrum (`crypto:id:arbitrum`) | Crypto | Downside | 38% | 26%-50% | 26.666667% | 10% close decline | 2026-08-28T23:59:59Z / 2026-09-19T00:00:00Z | 99.987492 |
| 3 | 4.625% U.S. Treasury note due 2036 (US91282CRF04) | Bond | Two-sided | 26% | 18%-35% | 20% | 1.5% clean-price move | 2026-08-28T23:59:59Z / 2026-09-19T00:00:00Z | 99.974984 |

### Selection 1 — GitLab Inc. Class A

GitLab Class A is Nasdaq ticker GTLB and ISIN US37637K1088. The issuer scheduled fiscal Q2 2027 results after the U.S. close on 1 September 2026, placing a discrete earnings catalyst inside the short event interval. {{claim:screening:claim.gitlab-driver}}

The prior quarter's 23% revenue growth and explicit $272-$274 million Q2 revenue guidance can reduce surprise, while the disclosed 14% workforce reduction keeps the sign two-sided. {{claim:screening:claim.gitlab-counter}}

### Selection 2 — Arbitrum

Arbitrum's official four-year schedule starts monthly team, contributor, and investor unlocks on the 16th; the 16 September 2026 event is independently listed by Tokenomist. {{claim:screening:claim.arb-driver}}

Dividing the official 4.447 billion ARB scheduled allocation across 48 monthly periods gives 92,645,833.333333 ARB per equal period. {{claim:screening:claim.arb-unlock-amount}}

Transferability is not a forced sale, and the official supply page cautions that actual circulation can diverge from schedule estimates. {{claim:screening:claim.arb-counter}}

### Selection 3 — 4.625% U.S. Treasury note due 15 August 2036

The selected bond is the newly issued 4.625% Treasury note, CUSIP 91282CRF0 and ISIN US91282CRF04. {{claim:screening:claim.treasury-identity}}

Its event interval contains the 4 September employment report, 10 September PPI, 11 September CPI, and 15-16 September FOMC meeting, concentrating duration catalysts before the interval closes. {{claim:screening:claim.treasury-events}}

The note's 12 August auction drew a 2.53 bid-to-cover ratio, counter-evidence that demand and liquidity may dampen the move. {{claim:screening:claim.treasury-demand}}

## Near misses

Table 3 records the leading rejected candidates and why each failed the same evidence-and-score gate. These exclusions were fixed before the three selected securities were finalized. {{claim:screening:claim.near-misses}}

**Table 3: Leading candidates rejected before the ranked selections were finalized.**

| Candidate | Asset class | Model probability | Percentile | Strong threshold | Driver | Rejection reason |
|---|---|---:|---:|---:|---|---|
| Zscaler (NASDAQ:ZS) | Stock | 31% | 94.940000 | 8% absolute move | Fiscal Q4 2026 results after the 3 September close | Below the 95th-percentile gate |
| SUI | Crypto | 29% | 94.900000 | 10% absolute move | Aggregator-listed 13.53 million SUI release on 1 September | Primary dated schedule was not obtained; below percentile gate |
| 5.125% U.S. Treasury bond due 2056 (CUSIP 912810UW6) | Bond | 24% | 94.860000 | 2.5% clean-price move | Same payrolls/inflation/FOMC cluster | Below percentile gate at the deeper threshold |

## Calibration corpus

The outcome definition is one when the Coinbase ARB-USD daily candle labeled seven calendar dates after a monthly 16th unlock closes at least 10% below the candle labeled immediately before that unlock, and zero otherwise; the resolution instant is the target candle's end. Forecasts are 0.45 when the preceding seven-day close return is non-positive and 0.10 otherwise.

**Table 4: Resolved observation corpus for the declared calibration.**

| Observation | Forecast probability | Outcome | Resolved at (UTC) |
|---|---:|---:|---|
| arb-unlock-2024-03-16 | 0.45 | 1 | 2024-03-24T00:00:00Z |
| arb-unlock-2024-04-16 | 0.45 | 0 | 2024-04-24T00:00:00Z |
| arb-unlock-2024-05-16 | 0.45 | 0 | 2024-05-24T00:00:00Z |
| arb-unlock-2024-06-16 | 0.45 | 1 | 2024-06-24T00:00:00Z |
| arb-unlock-2024-07-16 | 0.10 | 0 | 2024-07-24T00:00:00Z |
| arb-unlock-2024-08-16 | 0.45 | 0 | 2024-08-24T00:00:00Z |
| arb-unlock-2024-09-16 | 0.10 | 0 | 2024-09-24T00:00:00Z |
| arb-unlock-2024-10-16 | 0.10 | 0 | 2024-10-24T00:00:00Z |
| arb-unlock-2024-11-16 | 0.10 | 0 | 2024-11-24T00:00:00Z |
| arb-unlock-2024-12-16 | 0.45 | 1 | 2024-12-24T00:00:00Z |
| arb-unlock-2025-01-16 | 0.10 | 0 | 2025-01-24T00:00:00Z |
| arb-unlock-2025-02-16 | 0.10 | 0 | 2025-02-24T00:00:00Z |
| arb-unlock-2025-03-16 | 0.45 | 0 | 2025-03-24T00:00:00Z |
| arb-unlock-2025-04-16 | 0.10 | 0 | 2025-04-24T00:00:00Z |
| arb-unlock-2025-05-16 | 0.10 | 0 | 2025-05-24T00:00:00Z |
| arb-unlock-2025-06-16 | 0.45 | 0 | 2025-06-24T00:00:00Z |
| arb-unlock-2025-07-16 | 0.10 | 0 | 2025-07-24T00:00:00Z |
| arb-unlock-2025-08-16 | 0.10 | 0 | 2025-08-24T00:00:00Z |
| arb-unlock-2025-09-16 | 0.45 | 1 | 2025-09-24T00:00:00Z |
| arb-unlock-2025-10-16 | 0.45 | 0 | 2025-10-24T00:00:00Z |
| arb-unlock-2025-11-16 | 0.45 | 1 | 2025-11-24T00:00:00Z |
| arb-unlock-2025-12-16 | 0.45 | 0 | 2025-12-24T00:00:00Z |
| arb-unlock-2026-01-16 | 0.10 | 1 | 2026-01-24T00:00:00Z |
| arb-unlock-2026-02-16 | 0.45 | 1 | 2026-02-24T00:00:00Z |
| arb-unlock-2026-03-16 | 0.10 | 0 | 2026-03-24T00:00:00Z |
| arb-unlock-2026-04-16 | 0.10 | 0 | 2026-04-24T00:00:00Z |
| arb-unlock-2026-05-16 | 0.45 | 1 | 2026-05-24T00:00:00Z |
| arb-unlock-2026-06-16 | 0.10 | 0 | 2026-06-24T00:00:00Z |
| arb-unlock-2026-07-16 | 0.10 | 0 | 2026-07-24T00:00:00Z |
| arb-unlock-2026-08-16 | 0.45 | 0 | 2026-08-24T00:00:00Z |

Table 4 is exactly the 30-observation corpus used for the declared Brier score 0.15625, benchmark 0.19555555555555554, base rate 0.26666666666666666, and sample size 30. {{claim:screening:claim.method}}

This screen identifies repricing risk, not a recommendation to buy or sell, and it supplies no expected price target.
