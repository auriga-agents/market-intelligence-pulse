# Security screening for 2026-08-25

A screen of one venue's dollar-quoted crypto pairs for securities whose short-term repricing probability is unusually large in either direction. It is a probability statement about dispersion, not a view on direction and not a recommendation to buy or sell.

## Verdict

This screen selects three securities carrying an unusually large probability of a strong short-term repricing in either direction: aPriori at 0.6000, Hashflow at 0.6000 and Biconomy at 0.6000, each being the probability that at least one daily close of that asset deviates by 15 percent or more from its reference close in the five-session event window running from 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z. {{claim:screening:cl.verdict}}

## Screened population

The population is provider-limited rather than global: it is the dollar-quoted crypto pairs of a single venue, reduced from 835 listed pairs to 391 unrestricted dollar pairs, then to 390 after removing dollar-pegged and wrapped-asset proxies, then to 346 carrying at least 200 contiguous complete daily buckets, and finally to 80 candidates clearing the 250000 dollar trailing median turnover floor. {{claim:screening:cl.population}}

No listed equity or bond entered the population, so the covered asset class is crypto alone and every percentile in this report is a percentile of those 80 candidates.

## Method and calibration

Candidates are ranked by the sample standard deviation of their 30 most recent daily logarithmic closing returns, and the repricing probability is a two-parameter logistic in the natural logarithm of that statistic, refitted at each decision instant on the resolved cases of the preceding 730 days and clipped to the interval 0.02 to 0.60. {{claim:screening:cl.method}}

The calibration rests on 494 resolved cases, every one of which resolved inside the calibration window that opens 2023-01-01T00:00:00Z and closes 2026-08-25T23:59:59Z. {{claim:screening:cl.calib.n}}

The calibration base rate, defined as the outcome mean of that resolved corpus, is 0.1356275304. {{claim:screening:cl.calib.base}}

The method's Brier score over the corpus is 0.1102269862. {{claim:screening:cl.calib.score}}

The climatology benchmark scored against the same outcomes is 0.1172327034, so the method beats its own benchmark by 0.0070057172. {{claim:screening:cl.calib.bench}}

The margin is sensitive to how the evaluation grid is drawn: on a grid shared by every panel member the same corpus scores marginally worse than climatology, and only offsetting each panel member's grid by one further bucket produces a positive margin. {{claim:screening:cl.stagger}}

## Selections

Table 1 sets out the three selections in presented order with their identifiers, asset class, direction of risk, dated event window, issued probability and the driver that admitted each one.

| Presented order | Asset | Identifier | Asset class | Direction | Event window (UTC) | Issued probability | Admitting driver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| First | aPriori | APR | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.6000 | structural condition: trailing realised volatility at the 100.0000 percentile of the screened population |
| Second | Hashflow | HFT | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.6000 | structural condition: trailing realised volatility at the 98.7500 percentile of the screened population |
| Third | Biconomy | BICO | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.6000 | structural condition: trailing realised volatility at the 97.5000 percentile of the screened population |

Table 1: The three securities selected on 2026-08-25, with the dated event window 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z and the driver class that admitted each.

### First selection: aPriori (APR)

The trailing 30-bucket realised volatility of aPriori at the anchor bucket is 0.29873087 in daily logarithmic return units. {{claim:screening:cl.vol.apr}}

That places it at the 100.0000 percentile of the 80 screened candidates. {{claim:screening:cl.pct.apr}}

The dislocation behind that reading is visible in the venue's own record: the largest close-to-close change of aPriori in the 90 buckets ending at the anchor bucket is 179.3404 percent, in the bucket that opened 2026-08-12T00:00:00Z. {{claim:screening:cl.ce.move.apr}}

The probability that at least one daily close of aPriori deviates by 15 percent or more from its reference close within the event window is 0.6000, against a base rate of 0.1356275304, a lift of 4.4239 times. {{claim:screening:cl.fc.apr}}

Against that reading, the trailing 30-bucket median daily turnover of aPriori is 254926.2110 dollars, only just above the 250000 dollar admission floor, so its price series is thin and single trades can move the recorded close. {{claim:screening:cl.ce.turnover.apr}}

### Second selection: Hashflow (HFT)

The trailing 30-bucket realised volatility of Hashflow at the anchor bucket is 0.21622218 in daily logarithmic return units. {{claim:screening:cl.vol.hft}}

That places it at the 98.7500 percentile of the 80 screened candidates. {{claim:screening:cl.pct.hft}}

The dislocation behind that reading is visible in the venue's own record: the largest close-to-close change of Hashflow in the 90 buckets ending at the anchor bucket is 66.8508 percent, in the bucket that opened 2026-08-06T00:00:00Z. {{claim:screening:cl.ce.move.hft}}

The probability that at least one daily close of Hashflow deviates by 15 percent or more from its reference close within the event window is 0.6000, against a base rate of 0.1356275304, a lift of 4.4239 times. {{claim:screening:cl.fc.hft}}

### Third selection: Biconomy (BICO)

The trailing 30-bucket realised volatility of Biconomy at the anchor bucket is 0.16204078 in daily logarithmic return units. {{claim:screening:cl.vol.bico}}

That places it at the 97.5000 percentile of the 80 screened candidates. {{claim:screening:cl.pct.bico}}

The dislocation behind that reading is visible in the venue's own record: the largest close-to-close change of Biconomy in the 90 buckets ending at the anchor bucket is 80.6122 percent, in the bucket that opened 2026-06-19T00:00:00Z. {{claim:screening:cl.ce.move.bico}}

The probability that at least one daily close of Biconomy deviates by 15 percent or more from its reference close within the event window is 0.6000, against a base rate of 0.1356275304, a lift of 4.4239 times. {{claim:screening:cl.fc.bico}}

## Counter-evidence

All three issued probabilities sit exactly at the model's upper clip of 0.6000, so each is a censored value at the top of the admissible range rather than an interior estimate, and the ordering between the three carries no information. {{claim:screening:cl.ce.clip}}

Among the 34 corpus cases issued a probability of at least 0.25, 15 resolved positive, and the lower bound of the 95 percent Wilson interval on that frequency is 0.288835, well below the issued value. {{claim:screening:cl.ce.band.lower}}

The upper bound of the same interval is 0.605461, so the issued value sits at the very top of the band the realised evidence supports. {{claim:screening:cl.ce.band.upper}}

Realised volatility is also mean-reverting, and each admitting driver is a move that has already happened, so part of the elevated reading is backward-looking rather than predictive.

## Ranked candidates and near misses

Table 2 lists the top six ranked candidates with their percentile, issued probability and disposition, and shows how narrow the separation between the presented three and the near misses is.

| Rank | Asset | Trailing realised volatility | Percentile | Issued probability | Disposition |
| --- | --- | --- | --- | --- | --- |
| 1 | aPriori | 0.29873087 | 100.0000 | 0.6000 | presented |
| 2 | Hashflow | 0.21622218 | 98.7500 | 0.6000 | presented |
| 3 | Biconomy | 0.16204078 | 97.5000 | 0.6000 | presented |
| 4 | COTI | 0.15072235 | 96.2500 | 0.5933 | cleared every admission bar; not among the three presented |
| 5 | TROLL | 0.10093471 | 95.0000 | 0.4288 | cleared every admission bar; not among the three presented |
| 6 | KAITO | 0.09333462 | 93.7500 | 0.3973 | below the 95th percentile admission bar |

Table 2: The six highest-ranked candidates of the 80 screened on 2026-08-25, with the disposition of each.

The fourth-ranked candidate COTI carries a trailing realised volatility of 0.15072235, within seven percent of the third presented candidate. {{claim:screening:cl.nearmiss.coti}}

Only three selections are presented, and the fourth-ranked candidate COTI and the fifth-ranked candidate TROLL also cleared every admission bar, while the sixth-ranked candidate KAITO at the 93.7500 percentile did not clear the percentile bar. {{claim:screening:cl.nearmiss.rank}}

## Method sensitivity

Table 3 reports the same calibration recomputed at seven grid steps, which is the sensitivity a reader should weigh before treating the margin as settled.

| Grid step (daily buckets) | Resolved cases | Brier score (6 dp) | Benchmark Brier score (6 dp) | Margin (6 dp) |
| --- | --- | --- | --- | --- |
| 14 | 1231 | 0.119510 | 0.124266 | +0.004756 |
| 21 | 821 | 0.122405 | 0.126518 | +0.004112 |
| 28 | 620 | 0.130791 | 0.135276 | +0.004485 |
| 35 | 494 | 0.110227 | 0.117233 | +0.007006 |
| 42 | 416 | 0.112664 | 0.116494 | +0.003830 |
| 56 | 312 | 0.119034 | 0.123428 | +0.004394 |
| 70 | 247 | 0.131670 | 0.138439 | +0.006769 |

Table 3: Calibration recomputed across grid steps of 14 to 70 daily buckets over the same window and panel.

Across those seven grid steps the margin over climatology stays positive at every step, ranging from 0.0038 to 0.0070, and the declared step of 35 buckets is the most favourable of the seven. {{claim:screening:cl.sweep}}

## Gaps and limits

The population is one venue's dollar-quoted crypto pairs; no listed equity or bond was screened, so nothing in this report should be read as a global cross-asset ranking.

The calibration panel is thirteen long-listed assets that are larger and more liquid than the median candidate, and none of the three presented securities is in it, so the calibration is transferred across a liquidity gap rather than measured on the selected names.

The reliability band that sets the uncertainty rests on 34 cases, which is thin, and the corpus is limited to 494 cases by the 35-bucket grid step chosen to keep the evaluation sample decorrelated within this screen.

Every value in this report is stated as of 2026-08-25T23:59:59Z and derives from completed daily buckets available at that instant; no intraday or later value was used.
