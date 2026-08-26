# APR-USD repricing risk, as of 2026-08-25

## The call

APR, the APR-USD spot book quoted in US dollars on Coinbase Exchange, is carried here as a two-sided repricing risk, and the mechanism is a book whose daily returns are currently dispersed far more widely than those of almost anything else screened alongside it while the value actually changing hands in it has collapsed, so that ordinary order flow is enough to move the price a long way in whichever direction it happens to push. The probability that the closing price moves at least 15 percent in absolute terms away from its reference close, in either direction, on at least one of the five daily closes from 2026-08-27 through 2026-08-31 - the window running from 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z - is 0.169231. {{claim:analysis-1:cl.forecast}}

That is a statement about the probability of a large move in either direction. It is not a recommendation to buy or sell anything, and no price target is stated anywhere below.

The mechanism is dispersion plus thinness: a book whose thirty most recent daily logarithmic closing returns have a sample standard deviation of 0.298731 needs no news to travel 15 percent, because a move of that size is roughly half of one standard deviation of its own daily return distribution, and with a trailing 30-bucket median daily turnover of only 254926.21 US dollars there is not enough resting depth for a single ordinary-sized order to be absorbed without repricing the book. {{claim:analysis-1:cl.mech}}

## Where the price stands

The last daily bucket complete at the decision instant of 2026-08-25T23:59:59Z is the bucket beginning 2026-08-24T00:00:00Z, and it closed at 0.2082 US dollars. {{claim:analysis-1:cl.anchor}}

The book's retrieved daily history runs to 306 contiguous complete daily buckets, from the bucket beginning 2025-10-23T00:00:00Z through that 2026-08-24 bucket, so the instrument has just over ten months of settled daily closes and no longer record exists to read. {{claim:analysis-1:cl.series}}

Table 1 sets out the ten most recent complete daily buckets, and three of the ten closes moved more than 20 percent against the previous close (2026-08-15 at -68.63 percent, 2026-08-16 at +22.14 percent, 2026-08-21 at +20.75 percent). {{claim:analysis-1:cl.impulses}}

Table 1. APR-USD daily closes, change against the previous close, and base volume, for the ten most recent complete daily buckets, as of 2026-08-25T23:59:59Z. Closes and volumes are quoted from the venue's daily candle series; the change column is computed from the two adjacent closes.

| Bucket (UTC day) | Close (USD) | Change vs previous close (%) | Base volume (APR) |
| --- | --- | --- | --- |
| 2026-08-15 | 0.1599 | -68.63 | 31883622.6 |
| 2026-08-16 | 0.1953 | +22.14 | 26123857.9 |
| 2026-08-17 | 0.1843 | -5.63 | 11638469.2 |
| 2026-08-18 | 0.1993 | +8.14 | 10660931.4 |
| 2026-08-19 | 0.1981 | -0.60 | 5628755 |
| 2026-08-20 | 0.1822 | -8.03 | 4170169.7 |
| 2026-08-21 | 0.2200 | +20.75 | 5437025.6 |
| 2026-08-22 | 0.2026 | -7.91 | 3124599.4 |
| 2026-08-23 | 0.1941 | -4.20 | 1340887.1 |
| 2026-08-24 | 0.2082 | +7.26 | 1749090.5 |

The single largest of those moves is the 2026-08-15 close, which fell 68.63 percent from the previous close of 0.5098 US dollars to 0.1599 US dollars. {{claim:analysis-1:cl.drop}}

The following bucket rebounded, rising 22.14 percent from 0.1599 US dollars to 0.1953 US dollars. {{claim:analysis-1:cl.reb1}}

Six buckets later the book rose again by 20.75 percent, from 0.1822 US dollars to 0.2200 US dollars, so the dispersion is not the single scar of one collapse but a repeated pattern of large moves in both directions. {{claim:analysis-1:cl.reb2}}

Across the whole 306-bucket history, 33 of the 305 measurable daily closes moved at least 15 percent in absolute terms against the previous close, which is the plainest statement of how routine a move of the size this analysis forecasts has been for this particular book. {{claim:analysis-1:cl.bigcount}}

Liquidity is going the other way while dispersion stays high: base volume in the book fell from 31883622.6 APR on the 2026-08-15 bucket to 1749090.5 APR on the 2026-08-24 bucket, a decay of roughly nineteen twentieths over ten sessions, which is what makes the thinness half of the mechanism a live condition rather than a background fact. {{claim:analysis-1:cl.liquidity}}

The trailing 30-bucket median daily turnover of the book, computed as the close times the base volume of each bucket, is 254926.21 US dollars. {{claim:analysis-1:cl.turnover}}

## The repricing case

The mechanism fires under two conditions, both currently present. The first is that realised dispersion stays near its present level: the trailing 30-bucket sample standard deviation of daily logarithmic closing returns is 0.298731. {{claim:analysis-1:cl.feature}}

The second condition is thinness, and it is the condition most likely to break the case in the benign direction: if turnover recovers towards the levels of mid-August, the same order flow moves the price less far, and the dispersion feeding the estimate decays mechanically as the large mid-August returns roll out of the trailing thirty-bucket window over the next three weeks.

The magnitude the mechanism supports is set by the book's own return distribution rather than by any view on value. A 15 percent move is about half of one standard deviation of the daily return distribution measured above, and moves several times that size have occurred inside the last ten buckets, so the threshold sits well inside the range the mechanism can produce; nothing here supports a claim about how much further than 15 percent a move would run, and none is made.

Both directions are genuinely open. The two largest recent impulses point opposite ways - one collapse of 68.63 percent and one rise of 22.14 percent on consecutive buckets - and the analysis therefore issues a two-sided call rather than a directional one; the same evidence that makes a fall plausible makes a rise plausible, and no asymmetry in the evidence base was found that would justify picking a side.

The case is falsified, in the sense that matters for a probability rather than for a point forecast, if the five daily closes from 2026-08-27 through 2026-08-31 all stay within 15 percent of the reference close while turnover recovers and realised dispersion falls back below roughly 0.10, because that combination would mean the dispersion signal did not carry forward even when it was at an extreme. {{claim:analysis-1:cl.falsify}}

The reference close the move is measured against is the close of the daily bucket beginning 2026-08-26T00:00:00Z, the bucket that completes at 2026-08-27T00:00:00Z, which is the start of the event window; it was therefore not observable at the decision instant, and no value in this analysis is presented as if it were. {{claim:analysis-1:cl.refclose}}

## How this security was selected

The population screened was 190 instruments observable at 2026-08-25T23:59:59Z across three legs - 80 US-dollar spot crypto books on Coinbase Exchange surviving a history and liquidity filter that narrowed 835 listed products to 391 US-dollar books that were online with all five trading-restriction flags false and then to 390 once US-dollar-pegged stablecoin and wrapped-bitcoin books were removed, the 102 members of the Nasdaq-100 membership snapshot dated Aug 25, 2026, and the 8 nominal coupon tenors of the Daily Treasury Par Yield Curve Rates release. {{claim:analysis-1:cl.pop}}

One metric was applied across all three legs and ranked once in descending order: the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at each instrument's last complete daily observation, with the three highest taken, subject to a candidate standing at or above the 95th percentile of the ranking and its issued probability being at least 1.25 times the calibration base rate; the driver class that admitted this candidate is the structural one, a trailing realised-volatility extreme, and no dated corporate or protocol event was part of its admission. {{claim:analysis-1:cl.method}}

Re-measuring that metric independently from the venue's published daily candle series reproduces 0.298731 for this book, so the reading that admitted it is reproducible from primary published data rather than merely asserted. {{claim:analysis-1:cl.feature-check}}

The same re-measurement gives 0.216222 for the second-ranked book, HFT-USD. {{claim:analysis-1:cl.sig2}}

It gives 0.162041 for the third-ranked book, BICO-USD. {{claim:analysis-1:cl.sig3}}

APR-USD's 0.298731 therefore exceeds the metric of both other admitted candidates, HFT-USD at 0.216222 and BICO-USD at 0.162041, and it is the highest reading of the 190-instrument ranking the screen produced. {{claim:analysis-1:cl.rank}}

That first place puts the book at the 99.473684th percentile of the 190-instrument ranking, comfortably above the 95th-percentile admission threshold. {{claim:analysis-1:cl.pct}}

## Calibration

The probability is not a model output. It is the realised outcome frequency of the reliability band this candidate falls into within a corpus of 331 resolved cases: 65 of those cases were issued a probability of at least 0.10, 11 of them resolved positive, and that frequency is 0.169231. {{claim:analysis-1:cl.binfreq}}

Those 331 resolved cases, drawn from a 119-instrument panel over the window from 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, realise an unconditional outcome base rate of 0.051360. {{claim:analysis-1:cl.base}}

The issued probabilities score a Brier value of 0.046858 over those 331 cases. {{claim:analysis-1:cl.brier}}

The climatology benchmark, that same base rate scored against the same 331 outcomes, is 0.048722, so the issued probabilities beat their own climatology and the forecast carries measurable skill rather than merely restating the unconditional rate. {{claim:analysis-1:cl.bench}}

The ratio of the issued 0.169231 to the 0.051360 base rate is 3.294996, so the candidate clears the declared minimum lift of 1.25 with a wide margin. {{claim:analysis-1:cl.lift}}

The uncertainty around the issued probability is the two-sided 95 percent Wilson interval of that band frequency, whose lower bound is 0.097212. {{claim:analysis-1:cl.wlo}}

The upper bound of that same interval is 0.278164, so the issued 0.169231 sits inside its own interval and the whole interval stays above the 0.051360 base rate. {{claim:analysis-1:cl.whi}}

Table 2 collects the calibration figures stated above, all measured over the same 331 resolved cases.

Table 2. Calibration of the issued probability over the resolved observation corpus, window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, as of 2026-08-25T23:59:59Z.

| Quantity | Value |
| --- | --- |
| Resolved cases in the corpus | 331 |
| Positive outcomes | 17 |
| Corpus base rate | 0.051360 |
| Brier score of the issued probabilities | 0.046858 |
| Climatology benchmark at the base rate | 0.048722 |
| Cases in the reliability band at or above 0.10 | 65 |
| Positive outcomes in that band | 11 |
| Band frequency, issued as the probability | 0.169231 |
| Wilson lower bound, two-sided 95 percent | 0.097212 |
| Wilson upper bound, two-sided 95 percent | 0.278164 |

## What the book's own history says

The corpus above is a cross-asset one, and this book's own history disagrees with it in an instructive direction. Applying the identical outcome definition to APR-USD alone gives 269 resolvable cases between the buckets beginning 2025-11-22T00:00:00Z and 2026-08-17T00:00:00Z, of which 126 resolved positive, an own-history frequency of 0.468401. {{claim:analysis-1:cl.ownfreq}}

The two-sided 95 percent Wilson lower bound of that own-history frequency is 0.409635. {{claim:analysis-1:cl.ownwlo}}

Its upper bound is 0.528058, so the book's own interval and the cross-asset band interval do not overlap at all, and Table 3 sets the two reference populations side by side. {{claim:analysis-1:cl.ownwhi}}

Table 3. The two reference populations from which a probability could be issued, as of 2026-08-25T23:59:59Z, under one identical outcome definition.

| Reference population | Cases | Positive | Frequency | Wilson 95 percent interval |
| --- | --- | --- | --- | --- |
| Cross-asset corpus band at or above 0.10 | 65 | 11 | 0.169231 | 0.097212 to 0.278164 |
| APR-USD own history | 269 | 126 | 0.468401 | 0.409635 to 0.528058 |

The analysis issues the lower of the two. The cross-asset band is the population whose skill has been demonstrated against a benchmark, while the own-history frequency rests on ten months of a single young book and cannot be shown to beat anything; issuing 0.169231 is therefore the conservative choice, and a reader should understand the 0.468401 as the reason the risk is more likely understated than overstated here.

## Evidence against the case

The strongest argument against the issued number is that it is issued from the wrong reference population, and the argument that it is issued from the right one is only that the right one has been calibrated. Beyond that, three things cut against the case: the fitted model that produced the underlying band placed this candidate at its own 0.60 upper clip while the band it falls into realises only 0.169231, so the model is over-confident at the top of its range and its output is deliberately not used; the observation stride declared for the corpus carries the smallest skill margin of the seven strides the screen examined, so the calibration's advantage over its benchmark is real but narrow; and no dated corporate or protocol catalyst was identified inside the event window, so the case rests on a structural dispersion extreme alone. {{claim:analysis-1:cl.counter}}

There is also an extrapolation problem at the top of the feature range. The highest trailing 30-bucket dispersion reading anywhere in this book's own 269 resolvable cases is 0.295555. {{claim:analysis-1:cl.featmax}}

The current reading of 0.298731 is above that maximum, so the decision instant sits outside the range of feature values over which this book's own outcome frequency was measured, and only three of the 269 own-history cases carried a reading of 0.20 or higher at all, of which one resolved positive - far too few to condition on. {{claim:analysis-1:cl.edge}}

## What it means

Three findings carry this case. The book's daily returns are dispersed at 0.298731, the highest reading of the ranking it was drawn from; a 15 percent move has occurred on 33 of its 305 measurable daily closes, so the threshold is not an unusual event for this instrument; and base volume in the book has fallen by roughly nineteen twentieths in ten sessions, which is what turns dispersion into fragility rather than merely into noise.

What would change the verdict is a recovery in traded volume without a corresponding fall in dispersion, or the opposite - a decay in dispersion as the mid-August impulses roll out of the trailing window while turnover stays where it is. The first would make the probability too high; the second would make it too low, because a thin book with a quiet recent tape is exactly the setup in which the next impulse is largest relative to the measured dispersion.

The single observable to watch next is the close of the daily bucket beginning 2026-08-26T00:00:00Z, because that close is the reference against which every one of the five event-window closes is measured, and it is the first datum in this analysis that does not yet exist.
