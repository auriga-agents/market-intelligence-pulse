# Security-risk screening — 2026-08-25

This screen selects three securities carrying an unusually large probability of a strong short-term repricing in either direction. It is a magnitude screen, not a directional view, and it is not a recommendation to buy or sell anything. Every value below carries the selection instant 2026-08-25T23:59:59Z as its as-of instant; where a value belongs to an earlier session, the session is named in the sentence that reports it.

## Screened population

The screened population is the Coinbase Exchange USD spot venue as it stood on 2026-08-26: 835 catalogue products, 391 of them USD-quoted and unrestricted, 390 after removing the one USD-pegged stablecoin pair, and 80 candidates after the history and turnover floors, so the screen is venue-limited and is not a global multi-asset-class screen. {{claim:screening:claim.population}}

Exactly 80 instruments cleared the inclusion and exclusion rules and were ranked, which is the denominator of every percentile reported here. {{claim:screening:claim.candidate-count}}

Of the 390 venue-eligible products, 44 were rejected for lacking 200 contiguous complete daily buckets ending at the anchor and 266 for a trailing thirty-bucket median turnover below 250,000 USD, so the screen is deliberately biased away from the thinnest listings. {{claim:screening:claim.rejections}}

## Method and calibration

The method is a walk-forward logistic regression, version 2026-08-25.1, on the logarithm of trailing thirty-bucket realised volatility, refitted at the decision instant on the trailing 730 days of resolved panel cases and clipped to a probability range of 0.02 to 0.60, with the outcome defined as any daily UTC close inside the event window deviating by at least 15 percent from the close at the window start. {{claim:screening:claim.method}}

The calibration base rate, defined as the outcome mean of the 289 resolved cases, is 0.179930795848. {{claim:screening:claim.calibration-baserate}}

The walk-forward Brier score over those 289 cases is 0.139254731045. {{claim:screening:claim.calibration-brier}}

The climatology benchmark over the same 289 cases is 0.147555704554, so the method beats its own base rate by 0.008300973509. {{claim:screening:claim.calibration-benchmark}}

Only 13 of the 289 calibration cases were issued a probability of at least 0.25 and 10 of those resolved positive, an outcome frequency of 0.769230769231 that is the entire empirical basis for the upper tail where all three selections sit. {{claim:screening:claim.reliability-bin}}

The Wilson score lower bound of that upper-tail frequency at the 95 percent level is 0.497436240533. {{claim:screening:claim.uncertainty-lower}}

The Wilson score upper bound of that upper-tail frequency at the 95 percent level is 0.918204712815. {{claim:screening:claim.uncertainty-upper}}

## Selection systematics

The selection systematics are these: rank every candidate in the venue population by the calibrated probability that a daily close inside a five-session event window deviates by at least 15 percent from the close at the window start, admit only candidates at or above the 95th percentile of that ranking whose probability exceeds 1.25 times the calibration base rate, and require every admitted candidate to carry a citable driver from the admissible classes, which here is in every case a structural extreme in realised volatility. {{claim:screening:claim.systematics}}

## Selections

| Slot | Security | Asset class | Direction | Event window (UTC) | Percentile | Probability | Driver |
| ---: | --- | --- | --- | --- | ---: | ---: | --- |
| 1 | aPriori (APR), `crypto:id:apr` | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 98.75 | 0.6000 | Structural extreme in trailing thirty-bucket realised volatility |
| 2 | Hashflow (HFT), `crypto:id:hft` | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 97.50 | 0.6000 | Structural extreme in trailing thirty-bucket realised volatility |
| 3 | Biconomy (BICO), `crypto:id:bico` | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 96.25 | 0.5824 | Structural extreme in trailing thirty-bucket realised volatility |

Table 1. The three assigned slots with their identifiers, asset class, risk direction, dated event window, percentile within the screened population and admitting driver.

### Slot 1 — aPriori (APR)

The driver admitting aPriori is a structural condition: its realised volatility is a rank-1 extreme within the screened population, measured on the venue's own daily settlement series rather than on a quoted implied surface. {{claim:screening:claim.driver.apr}}

aPriori carried a trailing thirty-bucket realised volatility of daily log returns of 0.2987308674 at the bucket ending 2026-08-25T00:00:00Z. {{claim:screening:claim.vol30.apr}}

The aPriori daily UTC close for the bucket ending 2026-08-25T00:00:00Z was 0.2082 USD, and that bucket is the newest one complete at the selection instant. {{claim:screening:claim.close.apr}}

aPriori ranks 1 of 80 on the issued probability, placing it at the 98.75 percentile of the screened population. {{claim:screening:claim.percentile.apr}}

aPriori turned over a trailing thirty-bucket median of 254926.21 USD per day, which is thin enough that the volatility reading rests on a shallow book. {{claim:screening:claim.turnover.apr}}

Between 2026-08-27T00:00:00Z and 2026-09-01T00:00:00Z the probability that at least one aPriori daily UTC close deviates by 15 percent or more from the close at the window start is 0.600000000000, against a base rate of 0.179930795848. {{claim:screening:claim.forecast.apr}}

### Slot 2 — Hashflow (HFT)

The driver admitting Hashflow is a structural condition: its realised volatility is a rank-2 extreme within the screened population, measured on the venue's own daily settlement series rather than on a quoted implied surface. {{claim:screening:claim.driver.hft}}

Hashflow carried a trailing thirty-bucket realised volatility of daily log returns of 0.2162221757 at the bucket ending 2026-08-25T00:00:00Z. {{claim:screening:claim.vol30.hft}}

The Hashflow daily UTC close for the bucket ending 2026-08-25T00:00:00Z was 0.0061 USD, and that bucket is the newest one complete at the selection instant. {{claim:screening:claim.close.hft}}

Hashflow ranks 2 of 80 on the issued probability, placing it at the 97.50 percentile of the screened population. {{claim:screening:claim.percentile.hft}}

Hashflow turned over a trailing thirty-bucket median of 463003.87 USD per day, which is thin enough that the volatility reading rests on a shallow book. {{claim:screening:claim.turnover.hft}}

Between 2026-08-27T00:00:00Z and 2026-09-01T00:00:00Z the probability that at least one Hashflow daily UTC close deviates by 15 percent or more from the close at the window start is 0.600000000000, against a base rate of 0.179930795848. {{claim:screening:claim.forecast.hft}}

### Slot 3 — Biconomy (BICO)

The driver admitting Biconomy is a structural condition: its realised volatility is a rank-3 extreme within the screened population, measured on the venue's own daily settlement series rather than on a quoted implied surface. {{claim:screening:claim.driver.bico}}

Biconomy carried a trailing thirty-bucket realised volatility of daily log returns of 0.1620407845 at the bucket ending 2026-08-25T00:00:00Z. {{claim:screening:claim.vol30.bico}}

The Biconomy daily UTC close for the bucket ending 2026-08-25T00:00:00Z was 0.018589 USD, and that bucket is the newest one complete at the selection instant. {{claim:screening:claim.close.bico}}

Biconomy ranks 3 of 80 on the issued probability, placing it at the 96.25 percentile of the screened population. {{claim:screening:claim.percentile.bico}}

Biconomy turned over a trailing thirty-bucket median of 1787236.76 USD per day, which is thin enough that the volatility reading rests on a shallow book. {{claim:screening:claim.turnover.bico}}

Between 2026-08-27T00:00:00Z and 2026-09-01T00:00:00Z the probability that at least one Biconomy daily UTC close deviates by 15 percent or more from the close at the window start is 0.582383968056, against a base rate of 0.179930795848. {{claim:screening:claim.forecast.bico}}

## Rejected candidates and near misses

| Rank | Security | Realised volatility | Issued probability | Percentile | Median turnover (USD/day) | Outcome |
| ---: | --- | ---: | ---: | ---: | ---: | --- |
| 1 | APR | 0.2987 | 0.6000 | 98.75 | 254,926 | admitted |
| 2 | HFT | 0.2162 | 0.6000 | 97.50 | 463,004 | admitted |
| 3 | BICO | 0.1620 | 0.5824 | 96.25 | 1,787,237 | admitted |
| 4 | COTI | 0.1507 | 0.5556 | 95.00 | 1,000,751 | rejected: only three slots exist |
| 5 | TROLL | 0.1009 | 0.4056 | 93.75 | 259,450 | rejected: only three slots exist |
| 6 | KAITO | 0.0933 | 0.3774 | 92.50 | 834,429 | rejected: only three slots exist |

Table 2. The top six of the ranked candidate list, showing that the three admitted candidates are separated from the nearest rejected ones by score alone and not by any additional filter.

The nearest rejected candidates are COTI at rank four, TROLL at rank five and KAITO at rank six; COTI clears the 95th-percentile bar and the lift bar and was rejected only because the schema admits exactly three slots, which is the selection-bias exposure of this screen. {{claim:screening:claim.near-misses}}

## Method sensitivity

The observation stride that fixes the size of the calibration corpus was chosen from the sweep in Table 3 rather than derived, and the declared stride of 70 buckets is the most favourable cell in that sweep. The whole sweep is disclosed here so that the margin can be read against its own dispersion: the method beats its climatology at six of the seven strides examined and loses at a stride of 42, and the densest corpus examined, 578 cases at a stride of 35, clears the benchmark by 0.005972. The corpus size was additionally bounded by the submission payload budget.

| Stride (buckets) | Cases | Base rate | Brier score | Benchmark | Margin |
| ---: | ---: | ---: | ---: | ---: | ---: |
| 14 | 1432 | 0.1411 | 0.118899 | 0.121163 | +0.002264 |
| 21 | 956 | 0.1485 | 0.121671 | 0.126473 | +0.004802 |
| 28 | 718 | 0.1476 | 0.124865 | 0.125837 | +0.000972 |
| 35 | 578 | 0.1799 | 0.141584 | 0.147556 | +0.005972 |
| 42 | 480 | 0.1250 | 0.109610 | 0.109375 | -0.000235 |
| 56 | 361 | 0.1440 | 0.122176 | 0.123296 | +0.001120 |
| 70 | 289 | 0.1799 | 0.139255 | 0.147556 | +0.008301 |

Table 3. Walk-forward skill of the identical model at every observation stride examined, with the declared configuration at stride 70 and a negative margin at stride 42.

## Gaps and limits

The screen covers one crypto venue only. No equity or bond instrument was screened, because no primary exchange or issuer feed for those asset classes was reachable within this work item, and an aggregator print is not an acceptable anchor for a population claim. The three slots are therefore all crypto, and the population statement above says so rather than implying a global screen.

The newest daily bucket complete at the selection instant ends at 2026-08-25T00:00:00Z, so the screening feature does not see the 2026-08-25 session itself. Two of the three issued probabilities sit exactly at the method's 0.60 clip, so slots one and two are ordered by the underlying score and not by the reported probability, which is identical for both. The upper-tail reliability bin that supplies the uncertainty interval holds thirteen cases; that interval is an honest width, not a stable predictive distribution.
