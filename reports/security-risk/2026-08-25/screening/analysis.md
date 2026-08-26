## Where the repricing risk sits

Three crypto assets quoted on Coinbase Exchange carry the largest measured repricing risk in the screened universe for 25 August 2026: APR-USD, HFT-USD and BICO-USD. Each is given a two-sided probability of 0.200000 that its price moves by at least 15 percent, in either direction, away from its close for the 2026-08-26 daily bucket, on any daily close from 2026-08-27T00:00:00Z up to but not including 2026-09-01T00:00:00Z. {{claim:screening:cl.fc1}}

The same probability and the same dated horizon apply to HFT-USD, whose last observed close before the decision was 0.0061 US dollars for the daily bucket dated 2026-08-24. {{claim:screening:cl.fc2}}

They apply equally to BICO-USD, whose last observed close before the decision was 0.018589 US dollars for the same dated bucket. {{claim:screening:cl.fc3}}

None of the three is a directional call. The direction is two-sided in every case, the threshold is a 15 percent absolute move, and the reference point is the first close after the decision instant; the last observed close for APR-USD before that reference was 0.2082 US dollars on the daily bucket dated 2026-08-24, which settled at 2026-08-25T00:00:00Z. {{claim:screening:cl.px1}}

The corresponding dated close for HFT-USD is 0.0061 US dollars. {{claim:screening:cl.px2}}

The corresponding dated close for BICO-USD is 0.018589 US dollars. {{claim:screening:cl.px3}}

## What was screened

The screen covered all three commissioned asset classes in one comparable pass and admitted 190 instruments: 80 crypto assets, 102 equities and 8 government bond tenors. The crypto leg began from the complete 835-product Coinbase Exchange listing, narrowed to 391 USD-quoted products free of every trading restriction, then to 389 after removing USD-pegged stablecoins and wrapped Bitcoin or Ether, and finally to 80 that carry at least 200 contiguous complete daily buckets ending with the bucket dated 2026-08-24 and a trailing thirty-bucket median turnover of at least 250,000 US dollars. The equity leg used the Nasdaq-100 membership published for 25 August 2026 with venue-official daily history through that session. The bond leg used the eight nominal coupon tenors of the official U.S. Treasury par yield curve, from one year to thirty years, priced as rolling par bonds from the published daily rates. {{claim:screening:cl.population}}

The equity population is deliberately narrower than the listed universe, and this is a bound of the screen rather than a property of the market. A wider pass over 6,752 U.S.-listed symbols was run and then discarded because the only consolidated daily series reachable at that breadth carried unreconciled corporate-action discontinuities that would have put spurious names at the top of the ranking. {{claim:screening:cl.broad}}

## How the three were chosen

One metric ranks every admitted instrument, whatever its asset class: the sample standard deviation, with an n minus one denominator, of its last thirty daily logarithmic closing returns, taken at the last daily bucket completed at or before the selection instant. The merged list is sorted once, in descending order, and the three highest values are taken. Each selection must stand at or above the 95th percentile of the combined universe, must carry a probability of at least 1.25 times the calibration base rate, and must rest on a citable driver from the admissible classes, which here is the structural condition of an extreme in realised volatility sustained on turnover above the liquidity floor. {{claim:screening:cl.method}}

The probability itself is not the raw model output. A walk-forward logistic model in the natural logarithm of the metric is fitted only on cases already resolved within the preceding 730 days, and the probability issued for each selection is the realised frequency of the model's top reliability band rather than its point estimate, which keeps the issued number inside the frequency actually observed for forecasts of that strength. That band holds 30 resolved cases, 6 of which realised a strong move, a frequency of 0.200000. {{claim:screening:cl.bin}}

The 95 percent Wilson interval around that frequency starts at 0.095051. {{claim:screening:cl.ulo}}

It reaches up to 0.373057, so the band is informative about the order of magnitude of the risk rather than about its exact level. {{claim:screening:cl.uhi}}

Across the calibration window the method scores a Brier value of 0.045436758075. {{claim:screening:cl.calib}}

The climatology benchmark computed over exactly the same resolved cases scores 0.046134067952, so the method beats the benchmark it is measured against, though by a narrow margin. {{claim:screening:cl.bench}}

The base rate against which every selection's lift is measured is 0.048484848485, the share of resolved cases that realised a strong move. At an issued probability of 0.200000 each selection carries a lift of about 4.1 times that base rate. {{claim:screening:cl.baserate}}

## The three selections

Table 1 sets out the three selections with their rank, percentile, metric value and dated horizon. The leading instrument is APR-USD, whose realised volatility of 0.298731 is the highest value anywhere in the combined universe. {{claim:screening:cl.vol1}}

The second is HFT-USD at 0.216222. {{claim:screening:cl.vol2}}

The third is BICO-USD at 0.162041. {{claim:screening:cl.vol3}}

Read against Table 1, the percentile column is what enforces the selection bar: APR-USD stands at the 99.473684th percentile of 190 instruments. {{claim:screening:cl.pct1}}

HFT-USD stands at the 98.947368th percentile. {{claim:screening:cl.pct2}}

BICO-USD stands at the 98.421053rd percentile. {{claim:screening:cl.pct3}}



| Rank | Instrument | Asset class | Direction | Metric | Percentile | Probability | Threshold | Event window |

| ---: | --- | --- | --- | ---: | ---: | ---: | ---: | --- |

| 1 | APR-USD | crypto | two-sided | 0.298731 | 99.473684 | 0.200000 | 15% | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z |

| 2 | HFT-USD | crypto | two-sided | 0.216222 | 98.947368 | 0.200000 | 15% | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z |

| 3 | BICO-USD | crypto | two-sided | 0.162041 | 98.421053 | 0.200000 | 15% | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z |



Table 1. The three selected securities, their rank in the combined 190-instrument screen and their dated horizon.

## What argues against each

The liquidity of the leading name is the weakest part of the case. APR-USD clears the turnover floor by roughly two percent, with a trailing thirty-bucket median daily turnover of 254926.21 US dollars, so a move of the stated size may not be reachable in size and part of the volatility that ranks it first may be a thin-book artefact. {{claim:screening:cl.ce1}}

Turnover is more comfortable further down the list: HFT-USD median daily turnover is 463003.87 US dollars. {{claim:screening:cl.turn2}}

BICO-USD is the most liquid of the three at 1787236.76 US dollars. {{claim:screening:cl.turn3}}

The APR-USD figure is the one at the floor. {{claim:screening:cl.turn1}}

Against all three, the driver is structural rather than dated: none carries a scheduled event inside the horizon, and a volatility condition can decay without any repricing at all. {{claim:screening:cl.ce2}}

The estimate is also weakly identified. The reliability band behind the issued probability holds only 30 resolved cases, its interval spans nearly a factor of four, and the whole corpus contains just 16 realised strong moves. {{claim:screening:cl.ce3}}

## What was rejected just below the line

Table 2 records the nearest misses. COTI-USD at rank four, the Nasdaq-100 equity NBIS at rank five and TROLL-USD at rank six were each rejected for one reason only, that three higher metric values existed; the highest-ranked bond, the thirty-year Treasury tenor, reached 0.006739 at rank 183, three orders of magnitude below the leader, which is the honest measure of how far the government bond curve sits from the repricing risk carried by the crypto names. {{claim:screening:cl.nearmiss}}



| Rank | Instrument | Asset class | Metric | Reason for rejection |

| ---: | --- | --- | ---: | --- |

| 4 | COTI-USD | crypto | 0.150722 | Three higher metric values |

| 5 | NBIS | stock | 0.105587 | Three higher metric values |

| 6 | TROLL-USD | crypto | 0.100935 | Three higher metric values |

| 183 | U.S. Treasury 30-year tenor | bond | 0.006739 | Far below the selection bar |



Table 2. Near misses and the highest-ranked bond in the combined screen.

## Sensitivity of the calibration

The spacing of the calibration grid is the one free parameter of the evaluation, and Table 3 discloses the whole sweep rather than the chosen cell alone. Every spacing tested leaves the method ahead of its benchmark; the declared spacing of 480 buckets is the second least favourable of the seven and was fixed before the scores were read, while the most favourable, a spacing of 280 buckets, would have shown a margin roughly seventeen times larger. The declared corpus is therefore not the flattering one.



| Grid spacing (buckets) | Resolved cases | Brier score | Benchmark | Margin |

| ---: | ---: | ---: | ---: | ---: |

| 200 | 790 | 0.036038 | 0.036533 | +0.000495 |

| 240 | 660 | 0.053885 | 0.063533 | +0.009648 |

| 280 | 571 | 0.053320 | 0.065145 | +0.011825 |

| 320 | 504 | 0.057278 | 0.064622 | +0.007344 |

| 365 | 427 | 0.048046 | 0.050963 | +0.002916 |

| 420 | 393 | 0.059461 | 0.068346 | +0.008885 |

| 480 | 330 | 0.045437 | 0.046134 | +0.000697 |



Table 3. Calibration margin at every grid spacing tested; the declared configuration is the 480-bucket row.

## What this is not

Nothing here is a recommendation to buy or sell, and no price target is stated or implied. The result is a two-sided probability that a large move occurs, in either direction, over a dated window.
