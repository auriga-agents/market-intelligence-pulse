# APR-USD Repricing Risk, 2026-08-27 to 2026-08-31

## Verdict

The risk in APR-USD is two-sided, and the probability that its daily closing price moves at least 15 percent in absolute terms away from its reference close, in either direction, on at least one of the five daily buckets from 2026-08-27 through 2026-08-31 is 0.169231; the mechanism that carries the case is a book left thin by a dislocation whose realised volatility has not yet decayed. {{claim:analysis-1:cl.forecast}}

This is an assessment of the probability of a large move in either direction. It is not a recommendation to buy or sell anything, and no price target is stated or implied.

The security analysed is the APR-USD spot book on Coinbase Exchange, whose base asset is aPriori, ticker APR, an Ethereum-network token at contract address 0x5A9610919f5e81183823A2be4Bd1BeB2B4da2a20; the book is quoted in US dollars, and at the analysis instant of 2026-08-25T23:59:59Z it carried status online with its trading-disabled, post-only, limit-only, cancel-only and auction-mode flags all false. {{claim:analysis-1:cl.instrument}}

## Where the price stands

The venue trades continuously, so the daily bucket beginning 2026-08-25T00:00:00Z was still open at the analysis instant and no value is quoted from it; the last completed daily close is 0.2082 USD, the close of the bucket beginning 2026-08-24T00:00:00Z, and that close is the base of the volatility metric rather than the reference close of the event window. {{claim:analysis-1:cl.anchorclose}}

Table 1 sets out the ten most recent completed daily buckets, and on the most recent of them the low-to-high span, from 0.192 USD to 0.2142 USD, was 11.5625 percent of its low. {{claim:analysis-1:cl.span24}}

Table 1. The ten most recent completed daily buckets of the APR-USD book on Coinbase Exchange, prices in US dollars and volume in APR, as of 2026-08-25T23:59:59Z.

| Bucket start (UTC) | Low | High | Close | Base volume |
| --- | --- | --- | --- | --- |
| 2026-08-15T00:00:00Z | 0.1500 | 0.5422 | 0.1599 | 31883622.6 |
| 2026-08-16T00:00:00Z | 0.1450 | 0.2216 | 0.1953 | 26123857.9 |
| 2026-08-17T00:00:00Z | 0.1765 | 0.1984 | 0.1843 | 11638469.2 |
| 2026-08-18T00:00:00Z | 0.1808 | 0.2225 | 0.1993 | 10660931.4 |
| 2026-08-19T00:00:00Z | 0.1881 | 0.2105 | 0.1981 | 5628755.0 |
| 2026-08-20T00:00:00Z | 0.1761 | 0.1988 | 0.1822 | 4170169.7 |
| 2026-08-21T00:00:00Z | 0.1820 | 0.2272 | 0.2200 | 5437025.6 |
| 2026-08-22T00:00:00Z | 0.2006 | 0.2325 | 0.2026 | 3124599.4 |
| 2026-08-23T00:00:00Z | 0.1916 | 0.2043 | 0.1941 | 1340887.1 |
| 2026-08-24T00:00:00Z | 0.1920 | 0.2142 | 0.2082 | 1749090.5 |

That last span is the quiet end of a wide recent distribution: five of the ten buckets in Table 1 carry a low-to-high span of at least 15 percent of their low, a frequency of 0.500000, so a threshold-sized move is a routine event on this book rather than an exceptional one. {{claim:analysis-1:cl.spanfreq}}

The volatility that admitted this book is measured on the same bucket: the trailing 30-bucket sample standard deviation of daily logarithmic closing returns, measured at the bucket beginning 2026-08-24T00:00:00Z, is 0.298731. {{claim:analysis-1:cl.sigma}}

## The repricing case

The mechanism is a thin book in the immediate aftermath of a dislocation: the flow that repriced APR-USD twice within four buckets has fallen away while its realised volatility has not, so a comparable one-sided imbalance in either direction now moves the price by a multiple of the 15 percent threshold. {{claim:analysis-1:cl.mechanism}}

The first of those two moves was upward: the book closed 179.340446 percent higher on 2026-08-12, at 0.576 USD, than the 0.2062 USD at which it closed on 2026-08-11. {{claim:analysis-1:cl.spike}}

The second was downward and came three buckets later: the book closed 68.634759 percent lower on 2026-08-15, at 0.1599 USD, than the 0.5098 USD at which it closed on 2026-08-14. {{claim:analysis-1:cl.retrace}}

That gives both directions their due, and the magnitude the mechanism supports is set out in Table 2: 15 percent of the last completed close of 0.2082 USD is 0.031230 USD, an indicative band of 0.176970 USD to 0.239430 USD, while a single daily bucket at one standard deviation of the measured 0.298731 volatility is a move of roughly 34.8 percent upward or 25.8 percent downward, so the threshold sits inside the dispersion of one bucket rather than at the edge of five. {{claim:analysis-1:cl.magnitude}}

Table 2. Indicative threshold levels for a 15 percent absolute move in each direction, computed against the last completed close of 0.2082 USD as of 2026-08-25T23:59:59Z, and not against the reference close of the 2026-08-26 bucket, which was not observable at the analysis instant.

| Direction | Move from 0.2082 USD | Threshold level (USD) |
| --- | --- | --- |
| Downward | minus 15 percent | 0.176970 |
| Upward | plus 15 percent | 0.239430 |

The condition on which the mechanism turns is liquidity, and the book carries a trailing 30-bucket median daily turnover of 254926.21 USD over the 30 complete buckets ending at the bucket beginning 2026-08-24T00:00:00Z. {{claim:analysis-1:cl.turn}}

That median clears the 250000 USD liquidity floor the method requires of a crypto book by 1.970484 percent, the narrowest clearance an admitted book can have. {{claim:analysis-1:cl.turnclear}}

Thinness at that level cuts both ways, and this is the single most important qualification on the case: it amplifies the price impact of any given order, and it equally admits the possibility that the book simply goes quiet and prints small closes. {{claim:analysis-1:cl.liquidity}}

The case is settled on published data alone: it is wrong if every daily close from 2026-08-27 through 2026-08-31 lies within 15 percent of the close of the 2026-08-26 bucket, and it is weakened in advance if the trailing 30-bucket realised volatility measured at the 2026-08-31 bucket falls below 0.15 while daily turnover stays near the 250000 USD floor. {{claim:analysis-1:cl.falsifier}}

The level from which all of that is measured is the close of the daily bucket beginning 2026-08-26T00:00:00Z, the bucket completing at 2026-08-27T00:00:00Z which is the start of the event window, and it was therefore not observable at the analysis instant. {{claim:analysis-1:cl.refclose}}

## How this candidate was selected

The population ranked is 190 instruments at 2026-08-25T23:59:59Z: 80 Coinbase Exchange USD crypto books surviving a history and liquidity filter, the 102 members of the Nasdaq-100 snapshot dated Aug 25, 2026, and the 8 nominal US Treasury par tenors from one year to thirty years. {{claim:analysis-1:cl.pop}}

The method is one screen and not three: one metric, one descending ranking, one 95th-percentile admission threshold, one 250000 USD turnover floor on the crypto leg and one minimum lift of 1.25 over the calibration base rate are applied identically across crypto, equities and bonds. {{claim:analysis-1:cl.method}}

The metric is the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at each instrument's last complete daily observation; all 190 are sorted once in descending order of that single number and the ranking is cut at the top three. On that ranking APR-USD stands at the 99.473684th percentile, above the 95th-percentile admission threshold. {{claim:analysis-1:cl.pct}}

The driver class that admitted this candidate is structural rather than event-driven: a trailing realised-volatility extreme, with no dated event required or claimed.

The issued probability of 0.169231 is 3.294996 times the calibration base rate of 0.051360, clearing the required minimum lift of 1.25, and Table 3 sets out the selection systematics in full. {{claim:analysis-1:cl.lift}}

Table 3. The selection systematics that admitted this candidate, as of 2026-08-25T23:59:59Z.

| Element | Value |
| --- | --- |
| Screened population | 190 instruments: 80 crypto books, 102 equities, 8 bond tenors |
| Metric | Sample standard deviation, Bessel-corrected, of the 30 most recent daily logarithmic closing returns |
| Ranking rule | One descending sort of all 190 on that metric; the top three are taken in rank order |
| Percentile threshold | At or above the 95th percentile; this candidate stands at 99.473684 |
| Minimum lift | At least 1.25 times the calibration base rate; realised lift 3.294996 |
| Calibration result | Brier 0.046858 against a climatology benchmark of 0.048722 over 331 resolved cases |
| Driver class | Structural: a trailing realised-volatility extreme |

## Calibration

The calibration corpus holds 331 resolved cases drawn from a 119-instrument panel over the five years to 2026-08-25, and it realises an outcome base rate of 0.051360, that is 17 positive outcomes over 331 cases. {{claim:analysis-1:cl.base}}

Over exactly those 331 cases the issued probabilities score a Brier value of 0.046858. {{claim:analysis-1:cl.brier}}

The climatology benchmark computed at that same 0.051360 base rate over the same 331 outcomes scores 0.048722, so the issued probabilities beat their own benchmark by 0.001864, as Table 4 sets out. {{claim:analysis-1:cl.bench}}

Table 4. Calibration summary over the window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, every figure recomputed from the 331 resolved observations that accompany this analysis.

| Quantity | Value |
| --- | --- |
| Resolved cases | 331 |
| Positive outcomes | 17 |
| Base rate | 0.051360 |
| Brier score | 0.046858 |
| Climatology benchmark | 0.048722 |
| Margin over benchmark | 0.001864 |
| Cases issued at least 0.10 | 65 |
| Positive outcomes in that band | 11 |
| Band frequency | 0.169231 |
| Wilson 95 percent interval | 0.097212 to 0.278164 |

The probability issued here is not the fitted model output: the 65 corpus cases that were issued a probability of at least 0.10 realised 11 positive outcomes, a frequency of 0.169231, and that realised band frequency is the number carried into the verdict. {{claim:analysis-1:cl.binfreq}}

The two-sided 95 percent Wilson lower bound of that band frequency is 0.097212. {{claim:analysis-1:cl.wlo}}

Its upper bound is 0.278164, so the issued 0.169231 sits inside its own interval and the whole interval stays above the 0.051360 base rate. {{claim:analysis-1:cl.whi}}

## Evidence against the case

The evidence against the case is threefold: the fitted model sits at its own 0.60 clip while the corpus band it places this candidate in realises only 0.169231, the declared observation stride of 480 buckets carries the smallest skill margin of the seven strides examined at 0.001864, and no dated corporate, index or protocol event was established from a primary source inside the event window. {{claim:analysis-1:cl.counter}}

The ranking metric is also concentrated in one dislocation rather than spread across the window, and a realised volatility computed over a fixed trailing window decays mechanically as that episode leaves the window. {{claim:analysis-1:cl.concentration}}

The size of that concentration is measurable: removing the single largest absolute daily logarithmic return of the trailing window, the return of the bucket beginning 2026-08-15T00:00:00Z, lowers the metric from 0.298731 to 0.206541. {{claim:analysis-1:cl.sigmaex}}

Pointing the other way, the same outcome definition applied to this book's own 306-bucket history since its first daily bucket on 2025-10-23 resolves positive in 141 of 299 resolvable cases, a frequency of 0.471572. {{claim:analysis-1:cl.ownfreq}}

That is 2.786553 times the 0.169231 issued here, and the gap is not an arithmetic error but a property of the method: the issued figure is the realised frequency of a band of a 119-instrument cross-asset panel and is not conditioned on this instrument, so measured against this book's own record it is more likely to understate the risk than to overstate it. {{claim:analysis-1:cl.conservatism}}

## What it means

Three findings carry the case. The book stands at the 99.473684th percentile of a 190-instrument ranking on realised volatility, at 0.298731 measured at the 2026-08-24 bucket. It reached that rank through a genuine two-sided dislocation, plus 179.340446 percent on 2026-08-12 and minus 68.634759 percent on 2026-08-15, whose flow has since drained away and left a trailing median daily turnover of 254926.21 USD, only 1.970484 percent above the floor. And the calibration that licenses the 0.169231 figure beats its own climatology, 0.046858 against 0.048722 over 331 resolved cases, by a margin of 0.001864.

Two things would change the verdict. Five consecutive closes from 2026-08-27 through 2026-08-31 all inside 15 percent of the 2026-08-26 close would falsify it outright, and a trailing 30-bucket realised volatility below 0.15 measured at the 2026-08-31 bucket would remove the state the case rests on. A return of dislocation-scale turnover without a widening daily range would mean the book has deepened rather than thinned, and the mechanism would no longer apply.

The single observable to watch next is the close of the daily bucket beginning 2026-08-26T00:00:00Z, printed at 2026-08-27T00:00:00Z, because that close and not the 0.2082 USD printed on 2026-08-24 is the level from which every subsequent 15 percent is measured.
