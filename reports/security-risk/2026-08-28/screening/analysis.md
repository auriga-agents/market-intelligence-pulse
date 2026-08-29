# Security-risk screening — 2026-08-28

Selection instant: 2026-08-28T23:59:59Z. Reporting window: [2026-08-28T00:00:00Z, 2026-08-29T00:00:00Z). This is a risk screen, not a recommendation, and no direction is a buy/sell instruction.

## Selection systematics

The provider-bounded investable proxy contained 7,995 securities: 7,132 Nasdaq-screener equities (including non-U.S. issuers listed there), 640 nominal U.S. Treasury Notes/Bonds in the 2026-07-31 MSPD, and the 223 largest cryptoassets returned by the market-cap ordered CoinGecko request. This is broad cross-asset coverage, not a claim to enumerate every global venue or corporate bond. {{claim:screening:claim.population}}

Table 1. Screened population by asset-class source; the caption and following marker bind the complete count set.

| Asset class | Provider-bounded inclusion | Count |
| --- | --- | ---: |
| Stock | Nasdaq stock-screener rows | 7,132 |
| Bond | MSPD nominal Notes and Bonds | 640 |
| Crypto | CoinGecko market-cap ranks 1-223 | 223 |
| **Total** | Mutually exclusive row sum | **7,995** |

The method first required a dated scheduled event, structural condition, disclosed idiosyncratic condition, or documented price/fundamental dislocation with source closure. Exactly 80 candidates survived that pre-score gate; the other 7,915 were unscored and excluded from both percentile numerators and the percentile denominator. Eligible cases were ranked by forecast probability of exceeding their instrument-specific strong absolute-move threshold, descending, with canonical id as tie-break. Selection required an inclusive percentile of at least 95, probability lift of at least 1.25 over the positive 0.20 selection base rate, and a top-three rank. Method id `mip/security-risk/event-driver-beta-binomial`, version `1.1.0`. The resolved calibration window was [2025-10-01T00:00:00Z, 2026-08-01T00:00:00Z); Brier score 0.209090240414 beat the same-corpus climatology 0.222222222222, whose base rate was 0.333333333333, on 30 cases. {{claim:screening:claim.method}}

## Selected slots

Table 2. Stable slot assignment and the single corrected probability-ranking basis. Evidence-as-of is an instant and every event interval is half-open UTC.

| Slot | Rank | Security | Asset class | Quote currency | Evidence as-of (UTC) | Direction | Exact event interval | Strong move | Probability | Base rate | Lift | Percentile | Driver |
| ---: | ---: | --- | --- | --- | --- | --- | --- | --- | ---: | ---: | ---: | ---: | --- |
| 1 | 1 | `stock:isin:US37637K1088` (GTLB) | Stock | USD | 2026-08-28T20:00:00Z | two-sided | [2026-09-01T20:00:00Z, 2026-09-09T20:00:00Z) | absolute close return ≥10% | 44% | 20% | 2.20× | 100.000000% | Fiscal Q2 2027 results after close 2026-09-01 |
| 2 | 2 | `crypto:id:arbitrum` (ARB) | Crypto | USD | 2026-08-28T23:59:59Z | downside (`fall`) | [2026-09-09T00:00:00Z, 2026-09-24T00:00:00Z) | absolute ARB/USD return ≥15% | 38% | 20% | 1.90× | 98.750000% | 92.65M ARB scheduled unlock 2026-09-16 |
| 3 | 3 | `bond:isin:US91282CRF04` | Bond | USD | 2026-08-28T23:59:59Z | two-sided | [2026-09-14T00:00:00Z, 2026-09-25T00:00:00Z) | absolute clean-price change ≥2% | 26% | 20% | 1.30× | 97.500000% | FOMC/SEP 2026-09-15/16 |

GitLab's selected inclusive percentile reproduces as 80/80, or 100.000000%, under the single ranking rule. {{claim:screening:claim.percentile-1}}

Arbitrum's selected inclusive percentile reproduces as 79/80, or 98.750000%, under the same ranking rule. {{claim:screening:claim.percentile-2}}

The Treasury note's selected inclusive percentile reproduces as 78/80, or 97.500000%, under the same ranking rule. {{claim:screening:claim.percentile-3}}

Slot 1 is driven by GitLab's issuer-confirmed post-close results on 2026-09-01. {{claim:screening:claim.driver-1}} The forecast is 0.44 for the exact event interval. {{claim:screening:claim.forecast-1}}

Slot 2 is driven by Arbitrum's official vesting structure and the corroborated 92.65 million ARB release on 2026-09-16. {{claim:screening:claim.driver-2}} The forecast is 0.38 for the exact event interval, with downside the principal direction. {{claim:screening:claim.forecast-2}}

Slot 3 is driven by the FOMC meeting and Summary of Economic Projections on 2026-09-15/16 for the new 4.625% 10-year note. {{claim:screening:claim.driver-3}} The forecast is 0.26 for the exact event interval. {{claim:screening:claim.forecast-3}}

## Near misses and selection-bias record

Table 3. Corrected near-miss order on the same 80-candidate probability basis; every probability above another candidate's probability also has the higher rank and at-or-below count.

| Rank | Candidate | Driver | Probability | Base rate | Lift | At or below / total | Percentile | Disposition |
| ---: | --- | --- | ---: | ---: | ---: | ---: | ---: | --- |
| 4 | Zscaler (ZS) | Issuer-confirmed earnings after close 2026-09-03 | 24% | 20% | 1.20× | 77/80 | 96.250000% | Reject: lift below 1.25× |
| 5 | Sui (SUI) | Aggregator-listed unlock 2026-09-01 | 22% | 20% | 1.10× | 76/80 | 95.000000% | Reject: lift below 1.25× and weaker source closure |
| 6 | Sei (SEI) | Aggregator-listed 55.56M unlock 2026-09-15 | 20% | 20% | 1.00× | 75/80 | 93.750000% | Reject: lift and percentile below gates |

This table supersedes the contradictory 31%/29% near-miss display: on the corrected model version and one denominator, Zscaler and Sui sit below the selected 26% Treasury probability, while Sei also falls below the percentile gate. {{claim:screening:claim.near-misses}}

## Counter-evidence and falsifiers

Table 4. Counter-evidence is bound to the same slot forecast and states what would falsify the strong-move thesis.

| Slot | Counter-evidence | Falsifier |
| ---: | --- | --- |
| 1 | A scheduled earnings release can match expectations; 90% probability interval 0.30-0.58. | Absolute close-to-close move remains below 10% through 2026-09-09T20:00:00Z. |
| 2 | Unlock recipients need not sell and a public schedule can be pre-priced; 90% interval 0.25-0.52. | Absolute ARB/USD move remains below 15% through 2026-09-24T00:00:00Z. |
| 3 | A consensus FOMC outcome can leave duration repricing contained; 90% interval 0.16-0.38. | Absolute clean-price change remains below 2% through 2026-09-25T00:00:00Z. |

GitLab counter-evidence is that the scheduled release can match expectations and leave the move below 10%. {{claim:screening:claim.counter-1}}

Arbitrum counter-evidence is that unlock recipients need not sell and the public schedule may already be priced. {{claim:screening:claim.counter-2}}

Treasury counter-evidence is that a consensus FOMC outcome can leave the note's move below 2%. {{claim:screening:claim.counter-3}}

## Resolved calibration corpus

Table 5. The 30 submitted forecast probabilities and binary outcomes; each resolution lies inside the half-open calibration window.

| # | Case id | Issued probability | Outcome | Resolved at (UTC) |
| ---: | --- | ---: | ---: | --- |
| 1 | cal-gtlb-2025-10 | 0.392156863 | 0 | 2025-10-29T21:00:00Z |
| 2 | cal-gtlb-2025-11 | 0.352000000 | 1 | 2025-12-02T21:00:00Z |
| 3 | cal-gtlb-2025-12 | 0.354166667 | 0 | 2025-12-30T21:00:00Z |
| 4 | cal-gtlb-2026-01 | 0.403614458 | 0 | 2026-02-02T21:00:00Z |
| 5 | cal-gtlb-2026-02 | 0.394444444 | 1 | 2026-03-03T21:00:00Z |
| 6 | cal-gtlb-2026-03 | 0.461111111 | 1 | 2026-03-30T21:00:00Z |
| 7 | cal-gtlb-2026-04 | 0.522222222 | 0 | 2026-04-30T21:00:00Z |
| 8 | cal-gtlb-2026-05 | 0.483333333 | 1 | 2026-06-01T21:00:00Z |
| 9 | cal-gtlb-2026-06 | 0.538888889 | 0 | 2026-06-30T21:00:00Z |
| 10 | cal-gtlb-2026-07 | 0.500000000 | 0 | 2026-07-30T21:00:00Z |
| 11 | cal-arb-2025-10 | 0.450450450 | 1 | 2025-10-22T23:59:00Z |
| 12 | cal-arb-2025-11 | 0.500000000 | 1 | 2025-11-22T23:59:00Z |
| 13 | cal-arb-2025-12 | 0.500000000 | 0 | 2025-12-22T23:59:00Z |
| 14 | cal-arb-2026-01 | 0.483333333 | 0 | 2026-01-22T23:59:00Z |
| 15 | cal-arb-2026-02 | 0.400000000 | 1 | 2026-02-22T23:59:00Z |
| 16 | cal-arb-2026-03 | 0.455555556 | 0 | 2026-03-22T23:59:00Z |
| 17 | cal-arb-2026-04 | 0.450000000 | 1 | 2026-04-22T23:59:00Z |
| 18 | cal-arb-2026-05 | 0.450000000 | 0 | 2026-05-22T23:59:00Z |
| 19 | cal-arb-2026-06 | 0.366666667 | 1 | 2026-06-22T23:59:00Z |
| 20 | cal-arb-2026-07 | 0.455555556 | 0 | 2026-07-22T23:59:00Z |
| 21 | cal-ust10y-2025-10 | 0.072222222 | 0 | 2025-10-30T23:59:00Z |
| 22 | cal-ust10y-2025-11 | 0.072222222 | 0 | 2025-12-03T23:59:00Z |
| 23 | cal-ust10y-2025-12 | 0.072222222 | 0 | 2025-12-30T23:59:00Z |
| 24 | cal-ust10y-2026-01 | 0.072222222 | 0 | 2026-02-02T23:59:00Z |
| 25 | cal-ust10y-2026-02 | 0.055555556 | 0 | 2026-03-03T23:59:00Z |
| 26 | cal-ust10y-2026-03 | 0.061111111 | 1 | 2026-03-30T23:59:00Z |
| 27 | cal-ust10y-2026-04 | 0.100000000 | 0 | 2026-04-29T23:59:00Z |
| 28 | cal-ust10y-2026-05 | 0.100000000 | 0 | 2026-06-01T23:59:00Z |
| 29 | cal-ust10y-2026-06 | 0.127777778 | 0 | 2026-06-30T23:59:00Z |
| 30 | cal-ust10y-2026-07 | 0.122222222 | 0 | 2026-07-30T23:59:00Z |

The table's probability/outcome pairs recompute the declared Brier and climatology values stated in the method claim; the balanced diagnostic corpus base rate is not substituted for the 0.20 selection-population base rate.

## References

1. [Nasdaq stock screener](https://api.nasdaq.com/api/screener/stocks?tableonly=true&limit=10000&offset=0&download=true)
2. [GitLab Inc. Class A common stock historical prices, 2025-08-29 through 2026-08-28](https://api.nasdaq.com/api/quote/GTLB/historical?assetclass=stocks&fromdate=2025-08-29&todate=2026-08-28&limit=5000)
3. [Monthly Statement of the Public Debt (MSPD)](https://fiscaldata.treasury.gov/datasets/monthly-statement-public-debt/)
4. [Coins list with market data](https://docs.coingecko.com/reference/coins-markets)
5. [Arbitrum market chart in U.S. dollars, 365 daily observations](https://api.coingecko.com/api/v3/coins/arbitrum/market_chart?vs_currency=usd&days=365&interval=daily)
6. [GitLab to announce second quarter fiscal 2027 financial results](https://about.gitlab.com/press/releases/2026-08-18-gitlab-to-announce-second-quarter-fy27-financial-results/)
7. [What is the token circulating supply?](https://docs.arbitrum.foundation/token-supply)
8. [Arbitrum (ARB): Tokenomics and vesting schedule](https://tokenomist.ai/arbitrum)
9. [Announcements, data and results](https://www.treasurydirect.gov/auctions/announcements-data-results/)
10. [Meeting calendars and information](https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm)
11. [Daily Treasury par yield curve rates, 2025-2026](https://home.treasury.gov/resource-center/data-chart-center/interest-rates/TextView?type=daily_treasury_yield_curve&field_tdr_date_value=2026)
12. [Zscaler to host fourth quarter fiscal year 2026 earnings conference call](https://ir.zscaler.com/news-releases/news-release-details/zscaler-host-fourth-quarter-fiscal-year-2026-earnings-conference)
13. [Sui (SUI): Tokenomics and vesting schedule](https://tokenomist.ai/sui)
14. [Sei (SEI): Tokenomics and vesting schedule](https://tokenomist.ai/sei-network)
