# Security screening for the week beginning 6 September 2026

Slot 1 is two-sided: the probability that Super Micro Computer, Inc. moves at least 10% either way between 2026-09-06 and 2026-09-13 is 0.4259. Rise and fall are unlicensed, because no out-of-sample, overlap-corrected directional calibration exists for this method. It is a stock, ticker SMCI on NASDAQ. The cited driver is a structural condition: 63 of its last 120 trailing seven-day windows moved at least 10 percent {{claim:screening:wsmci}}. Short interest stood at 91222919 shares at the 14 August 2026 settlement, 1.366506 days of average volume {{claim:screening:vsmci}}. The probability above is carried as a dated forecast for that exact window {{claim:screening:zsmci}}. No scheduled catalyst inside the window was confirmed against a primary disclosure, so the case rests on a structural condition that can decay {{claim:screening:ysmci}}.

Slot 2 is two-sided: the probability that Lucid Group, Inc. moves at least 10% either way between 2026-09-06 and 2026-09-13 is 0.3827. Rise and fall are unlicensed, because no out-of-sample, overlap-corrected directional calibration exists for this method. It is a stock, ticker LCID on NASDAQ. The cited driver is a structural condition: 56 of its last 120 trailing seven-day windows moved at least 10 percent {{claim:screening:wlcid}}. Short interest stood at 56287416 shares at the 14 August 2026 settlement, 6.206331 days of average volume {{claim:screening:vlcid}}. The probability above is carried as a dated forecast for that exact window {{claim:screening:zlcid}}. No scheduled catalyst inside the window was confirmed against a primary disclosure, so the case rests on a structural condition that can decay {{claim:screening:ylcid}}.

Slot 3 is two-sided: the probability that Micron Technology, Inc. moves at least 10% either way between 2026-09-06 and 2026-09-13 is 0.3765. Rise and fall are unlicensed, because no out-of-sample, overlap-corrected directional calibration exists for this method. It is a stock, ticker MU on NASDAQ. The cited driver is a structural condition: 55 of its last 120 trailing seven-day windows moved at least 10 percent {{claim:screening:wmu}}. Short interest stood at 30016025 shares at the 14 August 2026 settlement, 1.0 days of average volume {{claim:screening:vmu}}. The probability above is carried as a dated forecast for that exact window {{claim:screening:zmu}}. No scheduled catalyst inside the window was confirmed against a primary disclosure, so the case rests on a structural condition that can decay {{claim:screening:ymu}}.

## What was screened and how

The screened population is a 40-security cross-section: 32 US-listed equities whose venue publishes a settlement-dated short-interest record and whose average daily volume is at least 3,000,000 shares, plus 8 large US-dollar spot crypto markets. It is provider-limited, not a global screen, and holds no bond, because no bond with a comparably published daily closing series was retrieved here {{claim:screening:qa}}.

The metric is the shrunken realized frequency with which a security moves at least 10% in absolute terms between the two closes bounding a seven-day window. For each candidate the screen counted qualifying moves across the 120 trailing seven-day windows closing before the selection instant of 2026-09-05T17:45:00Z, then shrank that count towards a fixed prior of 6 qualifying windows in 42, so a short or noisy history cannot manufacture an extreme rank. Only the top of the distribution is eligible: the three selections sit at the 100, 97.5 and 95 percentile of the 40-security population. The declared minimum lift is 1.25 times the base rate, so an eligible probability must reach 0.2917; all three clear it. A candidate is admitted only on a citable driver, and the admissible classes are a dated scheduled event, a structural condition in volatility, positioning, short interest, funding or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor {{claim:screening:qb}}.

The base rate is the share of resolved observations whose absolute move reached the 10% threshold. Over the calibration window from 2026-07-18T00:00:00Z to 2026-09-05T12:00:00Z the corpus holds 30 resolved observations, of which 7 qualified, giving a base rate of 0.2333333333. Scored on those same cases the Brier score is 0.1678214407 against a climatology benchmark of 0.1788888889, so the method improves on always predicting the base rate, by a narrow margin that is itself a caution {{claim:screening:qc}}.

## The resolved observation corpus

Table 1 lists every resolved observation behind those figures. Each row is a completed half-open UTC bucket with its bucket start, exclusive bucket end, the prior close used as the pre-value, the close at the end, the probability issued beforehand, and the outcome derived from those bounded values. No running day appears.

Table 1: Resolved observation corpus, 30 completed seven-day UTC buckets across 5 securities, prior close as pre-value, derived binary outcome.

| Observation | Security | Bucket start | Bucket end | Prior close | Close | Probability | Outcome |
|-|-|-|-|-|-|-|-|
| n1 | SMCI | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 30.1 | 28.4 | 0.4012 | 0 |
| n2 | SMCI | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 28.4 | 31.13 | 0.4383 | 0 |
| n3 | SMCI | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 31.13 | 39.84 | 0.4506 | 1 |
| n4 | SMCI | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 39.84 | 37.24 | 0.4444 | 0 |
| n5 | SMCI | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 37.24 | 37.08 | 0.4444 | 0 |
| n6 | SMCI | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 37.08 | 39.59 | 0.4444 | 0 |
| n7 | LCID | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 6.3 | 7.38 | 0.3704 | 1 |
| n8 | LCID | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 7.38 | 7.04 | 0.3889 | 0 |
| n9 | LCID | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 7.04 | 6.22 | 0.4136 | 1 |
| n10 | LCID | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 6.22 | 5.51 | 0.4074 | 1 |
| n11 | LCID | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 5.51 | 5.01 | 0.3951 | 0 |
| n12 | LCID | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 5.01 | 4.68 | 0.3827 | 0 |
| n13 | MU | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 920.95 | 823.03 | 0.4321 | 1 |
| n14 | MU | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 823.03 | 877.57 | 0.4259 | 0 |
| n15 | MU | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 877.57 | 971.66 | 0.4198 | 1 |
| n16 | MU | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 971.66 | 966.78 | 0.3889 | 0 |
| n17 | MU | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 966.78 | 932.86 | 0.4074 | 0 |
| n18 | MU | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 932.86 | 1016.59 | 0.4012 | 0 |
| n19 | AAPL | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 333.02 | 308.91 | 0.0494 | 0 |
| n20 | AAPL | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 308.91 | 313.33 | 0.0494 | 0 |
| n21 | AAPL | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 313.33 | 305.93 | 0.0494 | 0 |
| n22 | AAPL | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 305.93 | 309.35 | 0.0494 | 0 |
| n23 | AAPL | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 309.35 | 319.7 | 0.0494 | 0 |
| n24 | AAPL | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 319.7 | 319.97 | 0.0494 | 0 |
| n25 | MSFT | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 381.7 | 464.72 | 0.0802 | 1 |
| n26 | MSFT | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 464.72 | 499.99 | 0.0926 | 0 |
| n27 | MSFT | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 499.99 | 495.4 | 0.1296 | 0 |
| n28 | MSFT | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 495.4 | 483.24 | 0.1235 | 0 |
| n29 | MSFT | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 483.24 | 513.53 | 0.1049 | 0 |
| n30 | MSFT | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 513.53 | 499.7 | 0.1049 | 0 |

Corpus rows in prose: SMCI 28.4 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 30.1 {{claim:screening:m1}}. SMCI 31.13 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 28.4 {{claim:screening:m2}}. SMCI 39.84 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 31.13 {{claim:screening:m3}}. SMCI 37.24 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 39.84 {{claim:screening:m4}}. SMCI 37.08 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 37.24 {{claim:screening:m5}}. SMCI 39.59 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 37.08 {{claim:screening:m6}}. LCID 7.38 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 6.3 {{claim:screening:m7}}. LCID 7.04 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 7.38 {{claim:screening:m8}}. LCID 6.22 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 7.04 {{claim:screening:m9}}. LCID 5.51 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 6.22 {{claim:screening:m10}}. LCID 5.01 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 5.51 {{claim:screening:m11}}. LCID 4.68 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 5.01 {{claim:screening:m12}}. MU 823.03 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 920.95 {{claim:screening:m13}}. MU 877.57 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 823.03 {{claim:screening:m14}}. MU 971.66 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 877.57 {{claim:screening:m15}}. MU 966.78 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 971.66 {{claim:screening:m16}}. MU 932.86 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 966.78 {{claim:screening:m17}}. MU 1016.59 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 932.86 {{claim:screening:m18}}. AAPL 308.91 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 333.02 {{claim:screening:m19}}. AAPL 313.33 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 308.91 {{claim:screening:m20}}. AAPL 305.93 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 313.33 {{claim:screening:m21}}. AAPL 309.35 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 305.93 {{claim:screening:m22}}. AAPL 319.7 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 309.35 {{claim:screening:m23}}. AAPL 319.97 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 319.7 {{claim:screening:m24}}. MSFT 464.72 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 381.7 {{claim:screening:m25}}. MSFT 499.99 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 464.72 {{claim:screening:m26}}. MSFT 495.4 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 499.99 {{claim:screening:m27}}. MSFT 483.24 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 495.4 {{claim:screening:m28}}. MSFT 513.53 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 483.24 {{claim:screening:m29}}. MSFT 499.7 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 513.53 {{claim:screening:m30}}.

## The three selections

Table 2 restates the selections in slot order. All three carry the same dated horizon, the same 10% threshold and the same two-sided direction.

Table 2: The three slot selections with percentile, probability, 0.9 uncertainty interval and the shared horizon and threshold.

| Slot | Security | Ticker | ISIN | Percentile | Probability | Low | High | Threshold | Start | End |
|-|-|-|-|-|-|-|-|-|-|-|
| 1 | Super Micro Computer, Inc. | SMCI | US86800U3023 | 100 | 0.4259 | 0.3627 | 0.4902 | 10 | 2026-09-06 | 2026-09-13 |
| 2 | Lucid Group, Inc. | LCID | US5494981039 | 97.5 | 0.3827 | 0.3209 | 0.4462 | 10 | 2026-09-06 | 2026-09-13 |
| 3 | Micron Technology, Inc. | MU | US5951121038 | 95 | 0.3765 | 0.3150 | 0.4399 | 10 | 2026-09-06 | 2026-09-13 |

## What was rejected

A screen reporting only its winners cannot be reviewed for selection bias, so Table 3 records the candidates ranked immediately behind the selections. Each ranked well above the population median on the same metric and was rejected only on the percentile cut, not because its driver was weaker in kind.

Table 3: Near misses, ranks 4 to 8 of 40, each rejected on the percentile cut alone.

| Rank | Security | Shrunken rate | Qualifying windows in 120 | Percentile | Reason |
|-|-|-|-|-|-|
| 4 | D-Wave Quantum Inc. | 0.3457 | 50 | 92.5 | Below the 95th percentile cut |
| 5 | MARA Holdings, Inc. | 0.3210 | 46 | 90 | Below the 95th percentile cut |
| 6 | Intel Corporation | 0.3086 | 44 | 87.5 | Below the 95th percentile cut |
| 7 | Moderna, Inc. | 0.3086 | 44 | 85 | Below the 95th percentile cut |
| 8 | Rigetti Computing, Inc. | 0.3086 | 44 | 82.5 | Below the 95th percentile cut |

## Limits

This is not a recommendation to buy or sell, and no price target is stated or implied. A two-sided probability says only that a large move is more likely than usual; it says nothing about direction. The population is provider-limited and contains no bond. The positioning evidence is dated 14 August 2026 and may have moved. The calibration corpus is small and recent, so the margin over the benchmark is thin.
