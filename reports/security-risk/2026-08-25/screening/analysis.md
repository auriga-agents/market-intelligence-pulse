# Security-risk screening for 2026-08-25

This screen selects the three instruments that currently carry an unusually large probability of a strong repricing over a short horizon. It is not a recommendation, it states no price target, and the direction of every selection is two-sided.

## Population

The screened population is the venue-complete set of dollar-quoted crypto pairs listed as online and unrestricted on Coinbase Exchange, narrowed in four stages from 835 listed pairs to 80 candidates. {{claim:screening:cl.population}}

The population is venue-limited rather than global: no equity and no bond instrument entered this screen, and that limitation is recorded as a gap below.

A candidate is admitted only on a citable repricing driver. For all three selections the admitting driver class is a structural condition, an extreme in realised volatility measured on the venue's own daily candle series.

## Method and calibration

Candidates are ranked by trailing 30-bucket realised volatility, and the probability attached to a selection is the realised outcome frequency of the highest-cutoff reliability bin of the resolved calibration corpus that still holds at least 30 resolved cases. {{claim:screening:cl.method}}

Two admission bars separate a presented candidate from a near miss: a presented candidate must sit at or above the 95th percentile of the screened population by the ranking statistic, and it must carry an issued probability of at least 1.25 times the calibration base rate.

A case counts as a strong repricing when the largest absolute deviation of any daily close in the outcome window from the reference close reaches 15 percent, and the calibration base rate is the outcome mean of the resolved corpus itself, 0.163339382940. {{claim:screening:cl.q.base}}

Over the 551 resolved cases of the declared corpus the issued probabilities score a Brier score of 0.133997632918. {{claim:screening:cl.q.score}}

The climatology of that same corpus scores a benchmark Brier score of 0.136659628921, so the method beats its own climatology by 0.002662. {{claim:screening:cl.q.bench}}

Of the 31 corpus cases issued 0.35 or more, only 11 resolved positive, which is the frequency that is issued as the selections' probability and is well below the unclipped model output. {{claim:screening:cl.q.reliability}}

The 95 percent Wilson interval on that reliability frequency has a lower bound of 0.211167. {{claim:screening:cl.q.wlo}}

Its upper bound is 0.530520, and that interval is what the selections carry as their uncertainty. {{claim:screening:cl.q.whi}}

## Selections

Table 1. Slot assignment for 2026-08-25. Every event interval runs from 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z and every direction is two-sided.

| Slot | Instrument | Canonical id | Asset class | Percentile | Ranking statistic | Issued probability | Driver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | APR-USD | crypto:id:apr | crypto | 100.00 | 1.636216346853 | 0.354838709677 | Realised-volatility extreme, highest of the screened population |
| 2 | HFT-USD | crypto:id:hft | crypto | 98.75 | 1.184297630565 | 0.354838709677 | Realised-volatility extreme, second highest |
| 3 | BICO-USD | crypto:id:bico | crypto | 97.50 | 0.887533929247 | 0.354838709677 | Realised-volatility extreme, third highest |

Slot 1 is APR-USD, which carried the highest trailing 30-bucket realised volatility of the whole screened population at 1.636216346853. {{claim:screening:cl.q.vol1}}

That places APR-USD at the 100.00th percentile of the 80-pair candidate population. {{claim:screening:cl.q.pct1}}

Slot 2 is HFT-USD at a trailing 30-bucket realised volatility of 1.184297630565. {{claim:screening:cl.q.vol2}}

HFT-USD sits at the 98.75th percentile of the candidate population. {{claim:screening:cl.q.pct2}}

Slot 3 is BICO-USD at a trailing 30-bucket realised volatility of 0.887533929247. {{claim:screening:cl.q.vol3}}

BICO-USD sits at the 97.50th percentile of the candidate population. {{claim:screening:cl.q.pct3}}

Each slot carries the same issued probability of a strong repricing over the stated interval, because the reliability bin is the finest resolution the corpus supports at the top of the ranking. For slot 1 that forecast is stated for APR-USD. {{claim:screening:cl.fc1}}

The same forecast is stated for slot 2, HFT-USD. {{claim:screening:cl.fc2}}

The same forecast is stated for slot 3, BICO-USD. {{claim:screening:cl.fc3}}

## Counter-evidence and near misses

The probability model itself does not separate the first two slots, because the unclipped logistic value for both sat at the declared clip ceiling of 0.60. {{claim:screening:cl.f.clip}}

APR-USD is also the thinnest of the three by traded value, at a trailing 30-bucket median turnover of 254926.21098 dollars, only about 1.02 times the admission floor. {{claim:screening:cl.q.turn1}}

Table 2. Near misses and their disposition.

| Rank | Pair | Percentile | Ranking statistic | Unclipped model output | Disposition |
| --- | --- | --- | --- | --- | --- |
| 4 | COTI-USD | 96.25 | 0.825540321206 | 0.549393108871 | Above the 95th-percentile bar but outside the three available slots |
| 5 | TROLL-USD | 95.00 | 0.552842156894 | 0.399977176020 | At the 95th-percentile bar but outside the three available slots |
| 6 | KAITO-USD | 93.75 | 0.511214767149 | 0.372048345580 | Below the 95th-percentile admission bar |
| 7 | EUL-USD | 92.50 | 0.476920795950 | 0.347963709592 | Below the 95th-percentile admission bar |

The slot-3 boundary is narrow: only 0.026821 of unclipped model output separates BICO-USD from the first rejected candidate. {{claim:screening:cl.f.nearmiss}}

## Sensitivity

Table 3. Stride sensitivity of the calibration, with model, panel, window and outcome definition held fixed.

| Stride (buckets) | Resolved cases | Brier score | Benchmark Brier score | Margin |
| --- | --- | --- | --- | --- |
| 14 | 2732 | 0.137116 | 0.143397 | +0.006281 |
| 21 | 1824 | 0.139445 | 0.143590 | +0.004144 |
| 28 | 1369 | 0.141195 | 0.145523 | +0.004328 |
| 35 | 1096 | 0.139540 | 0.143305 | +0.003765 |
| 42 | 922 | 0.132431 | 0.136952 | +0.004521 |
| 56 | 692 | 0.131791 | 0.137601 | +0.005809 |
| 70 (declared) | 551 | 0.133998 | 0.136660 | +0.002662 |

The margin over climatology stays positive at all seven steps, and the declared step of 70 buckets is the least favourable of them. {{claim:screening:cl.sweep}}

Removing the per-member grid offset at stride 35 gives 1111 cases and a margin of +0.007291, so the staggered grid is not what produces the measured skill on this corpus. {{claim:screening:cl.stagger}}

## Gaps

Three gaps are recorded below: the venue-limited population, the absence of equity and bond coverage, and the thin support of the reliability bin that issues the selections' probability.
