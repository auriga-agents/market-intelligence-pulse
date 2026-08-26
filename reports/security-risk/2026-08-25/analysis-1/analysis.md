# Repricing risk in aPriori (APR-USD), 2026-08-25

## Verdict

The expectation is two-sided: there is a 0.169231 probability that the closing price of the APR-USD spot book moves at least 15 percent in absolute terms, higher or lower, away from its reference close on at least one of the five daily buckets from 2026-08-27 through 2026-08-31, the reference close being the close of the 2026-08-26 daily bucket that completes at 2026-08-27T00:00:00Z; the mechanism that carries the case is concentrated order flow arriving into a book too thin to absorb it, which moves the close rather than being taken up by resting depth. {{claim:analysis-1:cl.verdict}}

This is an assessment of the probability of a large move in either direction. It is not a recommendation to buy or to sell, and no price target is stated.

## The security analysed

The instrument is the APR-USD spot book on Coinbase Exchange, quoted in US dollars, whose base currency APR is the crypto asset aPriori; at retrieval on 2026-08-26 the book's status was online and its trading-disabled, post-only, limit-only, cancel-only and auction-mode flags were all false, so the book was fully open to two-sided trading. {{claim:analysis-1:cl.instrument}}

The last close available at the as-of instant 2026-08-25T23:59:59Z is 0.2082 USD, the close of the daily bucket beginning 2026-08-24T00:00:00Z, which is the last bucket complete at that instant; the 2026-08-25 bucket does not complete until 2026-08-26T00:00:00Z and is therefore not a close at the as-of instant. {{claim:analysis-1:cl.anchor}}

Over the thirty complete daily buckets ending 2026-08-24 the book turned over a median of 254926.21 USD per day, measured as the daily close times that bucket's base volume. {{claim:analysis-1:cl.turnover}}

That median sits inside a very wide range: across the same thirty buckets daily turnover ran from 29875.83 USD at its lowest to 6753159.65 USD at its highest, so liquidity in this book is episodic rather than steady, and the median describes a typical day rather than the day a large order arrives. {{claim:analysis-1:cl.turnspread}}

## How the price would move

The repricing mechanism is order flow meeting depth: in a book whose typical day turns over about a quarter of a million US dollars, a single participant's decision to enter or exit can consume several price levels before it is absorbed, so a change in flow is expressed as a change in the close rather than as a change in volume at a stable price, and the same mechanism operates in both directions because it is the size of the order relative to the book, not its sign, that produces the move. {{claim:analysis-1:cl.mechanism}}

That mechanism was observed twice inside the trailing thirty buckets, and Table 1 sets out the episode. On 2026-08-12 the close rose 179.340446 percent, from 0.2062 USD on 2026-08-11 to 0.5760 USD, on a base volume of 11724235.5 APR against 244771.6 APR the day before. {{claim:analysis-1:cl.spike}}

Three sessions later the same mechanism ran in reverse: on 2026-08-15 the close fell 68.634759 percent, from 0.5098 USD on 2026-08-14 to 0.1599 USD, on a base volume of 31883622.6 APR. {{claim:analysis-1:cl.reversal}}

What matters for the days ahead is where that round trip ended: the 2026-08-24 close of 0.2082 USD is 0.969932 percent above the 2026-08-11 close of 0.2062 USD that preceded the episode, so the advance and the decline have almost exactly cancelled and the book has returned to its pre-episode level. {{claim:analysis-1:cl.roundtrip}}

Table 1. Daily closes and turnover of the APR-USD spot book across the 2026-08-12 episode and its retracement, from the daily bucket beginning 2026-08-10T00:00:00Z to the bucket beginning 2026-08-24T00:00:00Z, as of 2026-08-25T23:59:59Z.

| Daily bucket (UTC) | Close (USD) | Base volume (APR) | Turnover (USD) |
| --- | --- | --- | --- |
| 2026-08-10 | 0.1966 | 344489.1 | 67726.56 |
| 2026-08-11 | 0.2062 | 244771.6 | 50471.90 |
| 2026-08-12 | 0.5760 | 11724235.5 | 6753159.65 |
| 2026-08-13 | 0.5012 | 12345061 | 6187344.57 |
| 2026-08-14 | 0.5098 | 6111069.9 | 3115423.44 |
| 2026-08-15 | 0.1599 | 31883622.6 | 5098191.25 |
| 2026-08-16 | 0.1953 | 26123857.9 | 5101989.45 |
| 2026-08-21 | 0.2200 | 5437025.6 | 1196145.63 |
| 2026-08-24 | 0.2082 | 1749090.5 | 364160.64 |

A 15 percent daily move is not rare in this book: of the 305 daily closing returns available over its whole listed history through 2026-08-24, 33 moved the close by at least 15 percent in absolute terms, a frequency of 0.108197, and 5 of those 33 fall inside the thirty buckets ending 2026-08-24. {{claim:analysis-1:cl.bigdays}}

## Both directions

Neither direction dominates the record. Over the 299 five-bucket cases its own history supports, 141 reached the 15 percent threshold; of those, 79 recorded a close at least 15 percent above the reference close, 67 recorded one at least 15 percent below it, and 5 recorded both inside the same five buckets, which is why the expectation is stated as two-sided rather than directional. {{claim:analysis-1:cl.direction}}

Taken together those 141 positive cases out of 299 give the instrument an unconditional five-bucket outcome frequency of 0.471572 over its own listed history, measured on exactly the outcome definition used here, and Table 2 sets out the split. {{claim:analysis-1:cl.histfreq}}

Table 2. Five-bucket outcome decomposition of the 299 resolvable cases in the listed history of the APR-USD spot book, as of 2026-08-25T23:59:59Z.

| Outcome of the five-bucket window | Cases | Share of 299 |
| --- | --- | --- |
| Reached the threshold in either direction | 141 | 0.471572 |
| Upward close at least 15 percent above the reference, only | 74 | 0.247492 |
| Downward close at least 15 percent below the reference, only | 62 | 0.207358 |
| Both an upward and a downward threshold close | 5 | 0.016722 |
| Did not reach the threshold | 158 | 0.528428 |

## How this candidate was selected

The selection was systematic rather than discretionary. A single metric was computed for a population of 190 instruments observable at 2026-08-25T23:59:59Z, made up of 80 US-dollar-quoted crypto books on Coinbase Exchange that survived a history and liquidity filter, the 102 members of the Nasdaq-100 membership snapshot dated Aug 25, 2026, and the 8 nominal coupon tenors of the US Treasury par yield curve; all 190 were sorted once in descending order of that metric, the three highest were taken, and the instrument analysed here is the highest-ranked of the 190. {{claim:analysis-1:cl.population}}

The metric is the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at the last complete daily bucket, and for this book it is 0.298731, recomputed here from the exchange's own daily closing series. {{claim:analysis-1:cl.sigma}}

At rank 1 of 190 the instrument stands at the 99.473684th percentile of that ranking, above the 95th percentile an admission requires. {{claim:analysis-1:cl.pct}}

The crypto leg additionally requires a trailing 30-bucket median daily turnover of at least 250000 USD, and this book's 254926.21 USD exceeds that floor by 1.970484 percent, a marginal clearance for an admitted book. {{claim:analysis-1:cl.turnclear}}

## Calibration

The probability issued here is not the output of a fitted model but the realised frequency of the calibration band the instrument falls into, and it is licensed by a corpus of 331 resolved cases drawn from a 119-instrument panel over the calibration window from 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z. Those 331 cases realise 17 positive outcomes, an unconditional base rate of 0.051360. {{claim:analysis-1:cl.base}}

Scored against those same 331 outcomes, the probabilities the method issued achieve a Brier score of 0.046858. {{claim:analysis-1:cl.brier}}

The climatology benchmark, which is the declared base rate of 0.051360 scored against the same 331 outcomes, achieves a Brier score of 0.048722, so the issued probabilities beat their own benchmark rather than merely matching the unconditional rate. {{claim:analysis-1:cl.bench}}

The band that issues this probability is the set of 65 corpus cases given a probability of at least 0.10; 11 of those 65 resolved positive, a realised frequency of 0.169231, and that frequency is the probability issued here. {{claim:analysis-1:cl.binfreq}}

The two-sided 95 percent Wilson lower bound of that band frequency is 0.097212. {{claim:analysis-1:cl.wlo}}

Its two-sided 95 percent Wilson upper bound is 0.278164, so the issued 0.169231 lies inside its own interval. {{claim:analysis-1:cl.whi}}

Measured against the unconditional rate, the issued 0.169231 is 3.2950 times the 0.051360 the corpus realises, so it clears the minimum lift of 1.25 that an admission requires. {{claim:analysis-1:cl.lift}}

Table 3. Calibration figures recomputed from the 331 resolved observations published with this analysis, over the calibration window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z.

| Figure | Value |
| --- | --- |
| Resolved observations | 331 |
| Positive outcomes | 17 |
| Base rate | 0.051360 |
| Brier score of the issued probabilities | 0.046858 |
| Climatology benchmark Brier score | 0.048722 |
| Margin over benchmark | 0.001864 |
| Cases in the issuing band | 65 |
| Positive outcomes in the issuing band | 11 |
| Band frequency issued as the probability | 0.169231 |
| Wilson lower bound, 95 percent | 0.097212 |
| Wilson upper bound, 95 percent | 0.278164 |

The margin in Table 3 is thin and should be read as such: 0.048722 less 0.046858 leaves 0.001864, and Table 4 shows that this is the smallest margin of the seven observation strides the method examined, the others being 0.008272, 0.005698, 0.006841, 0.006237, 0.003276 and 0.006657, so the declared sampling grid is the least favourable of the seven rather than the most. {{claim:analysis-1:cl.margin}}

Table 4. Skill margin over the climatology benchmark at each of the seven observation strides examined, as of 2026-08-25T23:59:59Z.

| Observation stride (buckets) | Cases | Margin over benchmark |
| --- | --- | --- |
| 200 | 802 | 0.008272 |
| 240 | 660 | 0.005698 |
| 280 | 572 | 0.006841 |
| 320 | 504 | 0.006237 |
| 365 | 440 | 0.003276 |
| 420 | 385 | 0.006657 |
| 480 (declared) | 331 | 0.001864 |

Every figure in Table 3 was recomputed from exactly the 331 resolved observations published with this analysis rather than restated as an assertion: the 17 positive outcomes, the base rate 0.051360, the squared-error sum 15.510097 and its mean 0.046858, the climatology sum 16.126888 and its mean 0.048722, the 65-case band with 11 positives and frequency 0.169231, and the Wilson bounds 0.097212 and 0.278164 all reproduce to six decimal places. {{claim:analysis-1:cl.repro}}

## Evidence against the case

The strongest argument against the issued number is that it is conservative for this particular book: the instrument's own five-bucket outcome frequency of 0.471572 is 2.786558 times the 0.169231 issued here, because the probability comes from a calibration band populated by 119 instruments of three asset classes rather than from this book's own history. {{claim:analysis-1:cl.conservatism}}

The argument in the other direction is that the feature which admitted the instrument is already decaying, as Table 5 shows: the realised volatility of the five daily returns ending 2026-08-24 is 0.117887, well under the 0.298731 of the thirty ending on the same bucket, while the 120-bucket figure is 0.157543, so the 30-bucket window that admitted this book weights the two sessions of 2026-08-12 and 2026-08-15 far more heavily than any longer window does. {{claim:analysis-1:cl.termstructure}}

Table 5. Realised volatility of daily logarithmic closing returns over trailing windows ending at the daily bucket beginning 2026-08-24T00:00:00Z, as of 2026-08-25T23:59:59Z.

| Trailing window (buckets) | Realised volatility |
| --- | --- |
| 5 | 0.117887 |
| 10 | 0.390125 |
| 30 | 0.298731 |
| 60 | 0.211838 |
| 90 | 0.178666 |
| 120 | 0.157543 |

Three further considerations cut against the case: no dated corporate or protocol event inside 2026-08-27 to 2026-09-01 was established from a primary source, so the expectation rests on the structural volatility extreme alone; the reference close the threshold is measured from is the close of the 2026-08-26 bucket and is not observable at the as-of instant; and the sampling grid that produced the 0.001864 margin is the least favourable of the seven examined. {{claim:analysis-1:cl.counter}}

## What would prove it wrong

The expectation is falsified if every one of the five daily closes from 2026-08-27 through 2026-08-31 lies within 15 percent of the close of the 2026-08-26 daily bucket; the leading indication that this is happening would be the five-bucket realised volatility staying at or below its as-of level of 0.117887 while daily turnover falls back towards the 50471.90 USD of 2026-08-11, the last pre-episode session. {{claim:analysis-1:cl.falsifier}}

## What it means

Three findings carry the case. The book is thin, with a typical day turning over about a quarter of a million US dollars, and in such a book order flow moves the close instead of being absorbed. That thinness has already produced a 179.340446 percent advance and a 68.634759 percent decline within four sessions this month, and the retracement left the price 0.969932 percent from where the episode began, so neither direction is exhausted. And the instrument's own history reaches the 15 percent threshold in 141 of 299 five-bucket windows, far more often than the 0.169231 issued here.

What would change the verdict is the volatility term structure of Table 5 continuing to compress rather than converge: the five-bucket realised volatility of 0.117887 is already well below the 0.298731 that admitted this book, and if it stays there while turnover returns to its pre-episode level, the mechanism has no fuel and the probability should be read as an upper estimate rather than a central one.

The single observable to watch next is daily turnover in the APR-USD book. It is the variable that moved first on 2026-08-12, ahead of the close, and it is the one whose reversion would remove the mechanism this case rests on.
