# Security-Risk Screening, 2026-08-25

## Verdict

Three instruments are selected, and all three carry the same issued probability of 0.169231 that their closing price moves at least 15 percent in absolute terms away from their reference close on at least one daily bucket inside the event window 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z, in either direction, so the direction of the risk is two-sided for each of them.

The 65 corpus cases issued a probability of at least 0.10 realised 11 positive outcomes, a frequency of 0.169231, and that realised frequency, rather than the fitted model output, is the probability issued for all three selections. {{claim:screening:cl.binfreq}}

Slot 1 is APR-USD, slot 2 is HFT-USD and slot 3 is BICO-USD, each admitted on a structural volatility extreme and each shown with its probability, percentile and metric value in Table 1 below. This is a screening decision about the probability of a large move in either direction; it is not a recommendation to buy or sell anything, and no price target is stated.

Table 1. The three selections, with slot, instrument, asset class, direction, dated event window, issued probability, percentile in the 190-instrument ranking, metric value and admitting driver.

| Slot | Instrument | Canonical id | Asset class | Direction | Event window (UTC) | Probability | Percentile | Metric | Driver |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | APR-USD | crypto:id:apr-usd | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.169231 | 99.473684 | 0.298731 | structural: trailing 30-bucket realised-volatility extreme |
| 2 | HFT-USD | crypto:id:hft-usd | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.169231 | 98.947368 | 0.216222 | structural: trailing 30-bucket realised-volatility extreme |
| 3 | BICO-USD | crypto:id:bico-usd | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | 0.169231 | 98.421053 | 0.162041 | structural: trailing 30-bucket realised-volatility extreme |

APR-USD carries a trailing 30-bucket realised volatility of 0.298731, the highest of the 190 screened instruments. {{claim:screening:cl.sig1}}

HFT-USD carries 0.216222 on the same metric, the second highest of the 190. {{claim:screening:cl.sig2}}

BICO-USD carries 0.162041 on the same metric, the third highest of the 190. {{claim:screening:cl.sig3}}

The first of those three values places APR-USD at the 99.473684th percentile of the ranking, above the 95th-percentile admission threshold. {{claim:screening:cl.pct1}}

The second places HFT-USD at the 98.947368th percentile of the same ranking. {{claim:screening:cl.pct2}}

The third places BICO-USD at the 98.421053th percentile of the same ranking. {{claim:screening:cl.pct3}}

The probability issued for APR-USD over the event window 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z is 0.169231, against a threshold of at least 15 percent absolute and in either direction. {{claim:screening:cl.fc1}}

The probability issued for HFT-USD over the same dated window and against the same 15 percent absolute threshold is 0.169231. {{claim:screening:cl.fc2}}

The probability issued for BICO-USD over the same dated window and against the same 15 percent absolute threshold is 0.169231. {{claim:screening:cl.fc3}}

## Reference close and anchor

The reference close against which each selected move is measured is the close of the 2026-08-26 daily bucket, the bucket that completes at 2026-08-27T00:00:00Z, which is the start of the event window, and it is therefore not yet observable at the selection instant. {{claim:screening:cl.refclose}}

The APR-USD anchor bucket, the daily bucket beginning 2026-08-24T00:00:00Z and the last one complete at the selection instant, closed at 0.2082 USD, and that anchor close is the base from which the volatility feature is read and not the reference close of the event window. {{claim:screening:cl.anchor1}}

## Population and method

The screened population is 190 instruments at the selection instant 2026-08-25T23:59:59Z, made up of three legs of 80 crypto books, 102 equities and 8 bond tenors: 835 listed Coinbase Exchange products narrow to 391 USD-quoted books that are online with all five trading-restriction flags false, to 390 once USD-pegged stablecoins and wrapped or tokenised bitcoin are removed, to 346 that carry at least 200 contiguous complete daily buckets ending at the 2026-08-24 bucket, and to 80 whose trailing 30-bucket median turnover reaches the 250000 USD liquidity floor; the equity leg is the 102 members of the Nasdaq-100 snapshot dated Aug 25, 2026; and the bond leg is the 8 nominal Treasury par tenors from one year to thirty years. {{claim:screening:cl.pop}}

The method is a single screen rather than three: one metric, the sample standard deviation with Bessel correction of the 30 most recent daily logarithmic closing returns ending at each instrument's last complete daily observation, is computed for all 190 instruments, which are then sorted once in descending order of that metric and cut at the top three, so that a selection must stand at or above the 95th percentile of the ranking and must clear a minimum lift of 1.25 times the calibration corpus base rate; the only admissible driver class exercised here is the structural one, a trailing realised-volatility extreme; the crypto leg additionally requires the 250000 USD trailing median turnover floor; the bond leg prices each tenor as a rolling par bond whose coupon is the previous session's par yield and whose price is taken at the current session's par yield on a semiannual convention; and the outcome the method forecasts is a move of at least 15 percent in absolute terms away from the reference close on at least one of the five daily buckets of the event window, calibrated to a Brier score of 0.046858 against a climatology benchmark of 0.048722. {{claim:screening:cl.method}}

APR-USD carries a trailing 30-bucket median daily turnover of 254926.21 USD, which is the narrowest clearance of the 250000 USD liquidity floor among the three selections. {{claim:screening:cl.turn1}}

## Calibration

The calibration corpus holds 331 resolved cases drawn on a staggered grid at a stride of 480 buckets from a 119-instrument panel of 20 crypto books, 91 Nasdaq-100 equities and 8 Treasury tenors, over the window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, and it realises an outcome base rate of 0.051360. {{claim:screening:cl.base}}

The issued probabilities score a Brier value of 0.046858 over those 331 cases. {{claim:screening:cl.brier}}

The climatology benchmark computed at the declared base rate over the same 331 outcomes scores 0.048722, so the issued probabilities beat their own benchmark by 0.001864, and Table 2 below sets out that margin at each of the seven observation strides examined. {{claim:screening:cl.bench}}

The reliability band used to issue the probability is composed of the 65 corpus cases that were issued a probability of at least 0.10, of which 11 resolved positive, giving the band frequency 0.169231 that is issued for all three slots; its two-sided 95 percent Wilson lower bound is 0.097212. {{claim:screening:cl.wlo}}

The upper bound of that same two-sided 95 percent Wilson interval is 0.278164, so the issued 0.169231 lies inside its own interval and clears the declared minimum lift of 1.25 against the 0.051360 base rate by a factor of 3.2950. {{claim:screening:cl.whi}}

Table 2. Stride sweep of the staggered observation grid; every cell is positive and the declared cell is the least favourable of the seven.

| Stride (buckets) | Cases | Base rate | Brier score | Benchmark | Margin |
| --- | --- | --- | --- | --- | --- |
| 200 | 802 | 0.062344 | 0.050185 | 0.058457 | +0.008272 |
| 240 | 660 | 0.050000 | 0.041802 | 0.047500 | +0.005698 |
| 280 | 572 | 0.080420 | 0.067112 | 0.073952 | +0.006841 |
| 320 | 504 | 0.059524 | 0.049744 | 0.055981 | +0.006237 |
| 365 | 440 | 0.054545 | 0.048294 | 0.051570 | +0.003276 |
| 420 | 385 | 0.057143 | 0.047220 | 0.053878 | +0.006657 |
| 480 (declared) | 331 | 0.051360 | 0.046858 | 0.048722 | +0.001864 |

## Rejections and near misses

The three instruments immediately below the cut, shown in Table 3, are COTI-USD at 0.150722, NBIS at 0.105587 and TROLL-USD at 0.100935, occupying ranks 4, 5 and 6 of 190, so the separation between slot 3 and the first rejection is narrow rather than clean. {{claim:screening:cl.nearmiss}}

Table 3. The near misses immediately below the selection cut.

| Rank | Instrument | Asset class | Metric | Reason for rejection |
| --- | --- | --- | --- | --- |
| 4 | COTI-USD | crypto | 0.150722 | ranked below the three-instrument cut |
| 5 | NBIS | stock | 0.105587 | ranked below the three-instrument cut |
| 6 | TROLL-USD | crypto | 0.100935 | ranked below the three-instrument cut |

The leading instrument's realised volatility is 44.33 times that of the highest-ranked bond, the 30-year par tenor, which stands at rank 183 of the 190 ranked instruments, so no bond came close to the cut. {{claim:screening:cl.ratio}}

The 30-year Treasury par tenor carries a trailing 30-bucket realised volatility of 0.006739 on the declared semiannual rolling par-bond convention. {{claim:screening:cl.bond30}}

That bond figure is convention-sensitive, as Table 4 sets out: the declared semiannual convention gives 0.006739 at the 30-year tenor, an otherwise identical annual-coupon convention gives 0.006703, and reading the published percentage points as decimal fractions instead collapses the par bond towards its perpetuity limit and turns the metric into the dispersion of the logarithmic par-yield change, giving 0.008577 at the 30-year and 0.009601 at the 10-year tenor and reversing the ordering of those two tenors. {{claim:screening:cl.bondconv}}

Table 4. Bond-leg metric under each pricing convention, over the 30 daily returns ending 2026-08-25.

| Tenor | Semiannual par bond (declared) | Annual par bond | Percentage points read as decimals |
| --- | --- | --- | --- |
| 10 Yr | 0.003550 | 0.003518 | 0.009601 |
| 30 Yr | 0.006739 | 0.006703 | 0.008577 |

## Evidence against the selection

The evidence against all three selections is common to them: the fitted walk-forward logistic sits at its own 0.60 clip for each of the three while the corpus band it places them in realises only 0.169231, the declared stride of 480 buckets carries the smallest margin of the seven strides examined, and no dated corporate or protocol catalyst was identified inside the event window for any of the three, so each rests on a structural volatility extreme alone. {{claim:screening:cl.counter}}
