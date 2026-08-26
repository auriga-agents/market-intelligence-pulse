# aPriori (APR-USD): a two-sided 15 percent repricing risk into 2026-08-31

## Verdict

The risk in aPriori, traded as the APR-USD spot book on Coinbase Exchange, is **two-sided**: the price is as likely to be driven sharply down as sharply up, and the estimate is that with probability **0.420000** at least one daily close between 2026-08-27 and 2026-08-31 will sit **at least 15 percent** away, in absolute terms, from the reference close of the daily bucket completing 2026-08-27T00:00:00Z. The mechanism is order-book thinness: a book that ordinarily turns over about a quarter of a million US dollars a day was pushed up 179 percent and back down 69 percent within three daily buckets earlier this month, and nothing about its depth has changed since. This is an assessment of how far the price may move, not a recommendation to buy or sell, and no price target is stated.

The security analysed is aPriori, traded as the APR-USD spot book on Coinbase Exchange, a crypto asset whose every quoted figure here is stated in US dollars, carrying the canonical identifier crypto:id:apr-usd and the venue ticker APR on COINBASE. {{claim:analysis-1:cl.instrument}}

The probability that the closing price of APR-USD moves at least 15 percent in absolute terms away from its reference close, in either direction, on at least one of the five daily buckets from 2026-08-27 through 2026-08-31, is 0.420000. {{claim:analysis-1:cl.fc}}

## Where the price stands

The last complete daily close of APR-USD at the decision instant of 2026-08-25T23:59:59Z is 0.2082 US dollars, on the daily bucket beginning 2026-08-24T00:00:00Z and completing 2026-08-25T00:00:00Z. {{claim:analysis-1:cl.anchor}}

Table 1 sets out the ten complete daily buckets ending at that anchor, and the swings inside it are the plainest statement of the case: two of those ten closes moved more than 20 percent against the previous close.

Table 1. APR-USD daily closes and turnover, the ten complete UTC daily buckets ending 2026-08-24, as of 2026-08-25T00:00:00Z. Turnover is the bucket close multiplied by its base volume.

| Bucket (UTC) | Close (USD) | Change vs previous close | Turnover (USD) |
| --- | --- | --- | --- |
| 2026-08-15 | 0.1599 | -68.63% | 5098191.25 |
| 2026-08-16 | 0.1953 | +22.14% | 5101989.45 |
| 2026-08-17 | 0.1843 | -5.63% | 2144969.87 |
| 2026-08-18 | 0.1993 | +8.14% | 2124723.63 |
| 2026-08-19 | 0.1981 | -0.60% | 1115056.37 |
| 2026-08-20 | 0.1822 | -8.03% | 759804.92 |
| 2026-08-21 | 0.2200 | +20.75% | 1196145.63 |
| 2026-08-22 | 0.2026 | -7.91% | 633043.84 |
| 2026-08-23 | 0.1941 | -4.20% | 260266.19 |
| 2026-08-24 | 0.2082 | +7.26% | 364160.64 |

The trailing 30-bucket median daily turnover of the book is 254926.21 US dollars. {{claim:analysis-1:cl.turnover}}

## The repricing case

The mechanism that carries the case is order-book thinness: a book whose ordinary daily turnover is a few hundred thousand US dollars absorbed a concentrated flow, tripled and fully retraced inside three daily buckets, and the same thinness remains in place. {{claim:analysis-1:cl.mechanism}}

In the daily bucket beginning 2026-08-12T00:00:00Z the close rose 179.340446 percent, from 0.2062 to 0.576 US dollars, on a base volume of 11724235.5 APR. {{claim:analysis-1:cl.spike}}

Three buckets later, in the bucket beginning 2026-08-15T00:00:00Z, the close fell 68.634759 percent, from 0.5098 to 0.1599 US dollars, returning the book below its pre-impulse close of 0.2062 US dollars. {{claim:analysis-1:cl.collapse}}

The condition under which the mechanism fires is therefore a single concentrated order, in either direction, against a book of this depth -- no corporate action, no protocol event and no scheduled disclosure is needed, which is precisely why the direction is two-sided rather than directional. The magnitude the mechanism plausibly supports is well beyond the 15 percent threshold: the same book has delivered a 179 percent bucket and a 69 percent bucket inside the last fortnight, and five of its trailing 30 closes moved at least 15 percent against the preceding close. The horizon is the five daily buckets from 2026-08-27 through 2026-08-31 inclusive.

The falsifier is exact and dated. If every one of the five daily closes from 2026-08-27 through 2026-08-31 settles within 15 percent of the reference close, the call is wrong; and if daily turnover keeps decaying towards the pre-impulse level of a few tens of thousands of US dollars while the daily close range narrows below 10 percent, the mechanism has switched off before the window even matures.

Measured over the 30 logarithmic daily closing returns ending at that bucket, the realised volatility of APR-USD is 0.298731. {{claim:analysis-1:cl.feature}}

That value is the highest of the 80 Coinbase Exchange USD spot books admitted at the decision instant, ahead of HFT-USD at 0.216222 and BICO-USD at 0.162041. {{claim:analysis-1:cl.rank}}

## How the security was selected, and how the probability was set

The screened population is 190 instruments observed at a single instant across three legs: 80 Coinbase Exchange USD spot crypto books that survive a history and liquidity filter, the 102 members of the Nasdaq-100 snapshot dated Aug 25, 2026, and the 8 nominal US Treasury par coupon tenors from one year to thirty years. One metric is computed for every one of them -- the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at that instrument's last complete daily observation -- they are sorted once in descending order of it, and the top three are taken. Every one of those counts and figures was recomputed here from freshly retrieved sources and reproduced exactly.

Across the full ranked population of 190 instruments the security stands at the 99.473684th percentile, clearing the 95th-percentile admission threshold. {{claim:analysis-1:cl.pctile}}

The driver that admitted this security is structural rather than event-driven: it is a trailing realised-volatility extreme, and no dated corporate or protocol catalyst was identified inside the window 2026-08-27 to 2026-08-31. {{claim:analysis-1:cl.driver}}

The probability is not taken from the ranking. It is set by analogy: pool every observation of a comparison panel of 42 Coinbase Exchange USD spot books that carry at least 1000 daily buckets, keep only those that had already resolved by the anchor bucket, take the 1000 of them whose realised volatility is closest to this instrument's own on a logarithmic scale, and issue the share of that analogue set which went on to move at least 15 percent. That rule is mechanical, it uses no information dated after the anchor bucket, and it is the same rule the calibration below replays.

The probability issued for a move of at least 15 percent is 0.420000, the realised outcome frequency of the 420 positive cases among the 1000 nearest analogue observations. {{claim:analysis-1:cl.prob}}

The two-sided 95 percent Wilson lower bound of that analogue frequency is 0.389773. {{claim:analysis-1:cl.wlo}}

Its two-sided 95 percent Wilson upper bound is 0.450840. {{claim:analysis-1:cl.whi}}

The unconditional frequency of the same outcome across all 77134 observations of the 42-book comparison panel is 0.197423. {{claim:analysis-1:cl.pooled}}

That issued 0.420000 stands at 2.13 times the 0.197423 panel base rate, comfortably above the 1.25 minimum lift the method requires, and the 250000 US dollar liquidity floor that admits a book to the screened population is cleared by the 254926.21 US dollar median turnover stated above.

## Calibration

The estimator is replayed causally over the five years from 2021-08-25T00:00:00Z to the decision instant, on a grid staggered so that panel members do not share a sampling calendar and consecutive cases of one instrument share no input data, and it is scored against the climatology of its own corpus. Table 2 states the result.

Replayed causally over a staggered grid, the estimator yields a 570-case calibration corpus whose own outcome base rate is 0.180702. {{claim:analysis-1:cl.corpusbase}}

Over those 570 cases the probabilities the estimator would have issued score a Brier value of 0.144665. {{claim:analysis-1:cl.brier}}

The climatology benchmark at that same base rate scores 0.148049 over the identical 570 cases. {{claim:analysis-1:cl.bench}}

The estimator therefore beats its own climatology by 0.003384, and Table 2 states the whole result together.

Table 2. Calibration of the replayed estimator over the window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, as of 2026-08-25T23:59:59Z. The outcome is 1 when at least one of the five closes after the reference close differs from it by at least 15 percent in absolute terms.

| Quantity | Value |
| --- | --- |
| Resolved cases | 570 |
| Corpus outcome base rate | 0.180702 |
| Brier score of the issued probabilities | 0.144665 |
| Brier score of the climatology benchmark | 0.148049 |
| Margin in favour of the estimator | +0.003384 |

## Evidence against this call

The margin in Table 2 is small, and it is not stable across every way of sampling the same history, as Table 3 shows.

That margin is thin and grid-dependent: replayed unchanged at strides of 60, 90, 120, 150, 180 and 240 buckets the margin is +0.004714, +0.007212, +0.003384, -0.001046, +0.006346 and +0.008120, so one of the six examined cells is negative and the declared cell is neither the best nor the worst. {{claim:analysis-1:cl.stride}}

Table 3. Sensitivity of the calibration to the observation stride, as of 2026-08-25T23:59:59Z. The declared stride is 120 buckets.

| Stride (buckets) | Cases | Base rate | Brier score | Benchmark | Margin |
| --- | --- | --- | --- | --- | --- |
| 60 | 1140 | 0.172807 | 0.138231 | 0.142945 | +0.004714 |
| 90 | 762 | 0.185039 | 0.143588 | 0.150800 | +0.007212 |
| 120 (declared) | 570 | 0.180702 | 0.144665 | 0.148049 | +0.003384 |
| 150 | 457 | 0.188184 | 0.153817 | 0.152771 | -0.001046 |
| 180 | 383 | 0.185379 | 0.144667 | 0.151013 | +0.006346 |
| 240 | 286 | 0.192308 | 0.147206 | 0.155325 | +0.008120 |

Against that, turnover has since fallen 94.607552 percent from the 6753159.65 US dollars of the impulse bucket to the 364160.64 US dollars of the anchor bucket, so the flow that produced the round trip has largely gone. {{claim:analysis-1:cl.turndecay}}

The declared metric is also carried by very few buckets: recomputed over the same 30 returns with the two largest-magnitude returns removed it falls to 0.083305, a little over a quarter of the headline 0.298731. {{claim:analysis-1:cl.featureex}}

A second reference population points the same way as the analogue set: across the 270 eligible buckets of the retrieved series of this instrument itself, 127 realise the outcome, a frequency of 0.470370, though those buckets overlap day by day and are not independent cases. {{claim:analysis-1:cl.aprfreq}}

This analysis issues a materially higher probability than the 0.169231 the upstream screening carried for the same security, because that figure is the frequency of one wide reliability band holding every case issued at least 0.10, whereas the probability here is conditioned on where the feature value of this instrument itself actually sits. {{claim:analysis-1:cl.divergence}}

## What it means

Three findings carry this call. The book is thin enough that a single concentrated order reprices it by double digits, and it demonstrably did so twice this month. Conditioned on a realised volatility as extreme as this one, 42 percent of comparable observations went on to breach the 15 percent threshold within five daily closes, and this instrument's own history breaches it more often still, at 47 percent. And the estimator that issues that 42 percent beats the climatology of its own five-year replay, though only narrowly.

What would change the verdict is the decay of the impulse regime. The realised-volatility reading rests on two buckets out of thirty, and turnover has already fallen back by more than 94 percent from the impulse. If that decay continues, the feature will fall towards the 0.083305 that the same window yields without those two buckets, and the analogue set the probability is drawn from will no longer be the right reference population.

The single observable to watch next is daily turnover in the APR-USD book. It is the variable that made the August round trip possible and the one that has moved most since; if it stabilises near the 250000 US dollar floor rather than continuing to fall, the thinness argument stands into the window, and if it keeps decaying, the case weakens ahead of any price confirmation.
