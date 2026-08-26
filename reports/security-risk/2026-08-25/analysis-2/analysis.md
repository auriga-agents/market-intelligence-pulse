# Hashflow (HFT-USD): a two-sided repricing-risk case for 27-31 August 2026

## Verdict

The risk in Hashflow's HFT-USD spot book on Coinbase Exchange is two-sided, not directional: the probability that its daily closing price ends at least 15 percent away from its reference close, up or down, on at least one of the five daily sessions from 2026-08-27 through 2026-08-31 is 0.169231, or roughly one chance in six, where the reference close is the close of the daily session beginning 2026-08-26 and the window runs from 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z. The mechanism that carries the case is a thin book still unwinding a violent flow episode: turnover in this pair rose more than a hundredfold in early August and has since drained back below its own admission floor, and a book that thin converts an ordinary change in order flow into an extraordinary percentage move in the closing price. {{claim:analysis-2:cl.fc}}

The instrument is the HFT-USD spot pair on Coinbase Exchange, quoted in US dollars, which the venue reported as online with all five of its trading-restriction flags false when the product record was retrieved on 2026-08-26. {{claim:analysis-2:cl.identity}}

Its last fully completed daily session before the decision instant of 2026-08-25T23:59:59Z, the session beginning 2026-08-24T00:00:00Z, closed at 0.00610 US dollars. {{claim:analysis-2:cl.close}}

## What the price has just done

Between the close of 2026-08-03 and the close of 2026-08-06 the pair rose from 0.0093 to 0.0302 US dollars, a gain of 224.731183 percent in three sessions. {{claim:analysis-2:cl.episode}}

From that 0.0302 peak close the pair has fallen back to 0.00610 US dollars at the 2026-08-24 close, a retracement of 79.801325 percent that has given back the entire advance and more. {{claim:analysis-2:cl.retrace}}

Measured against the highest daily close of the preceding 365 sessions, 0.0991 US dollars on 2025-09-05, the 2026-08-24 close of 0.00610 US dollars is 93.844601 percent lower, so the episode was a spike inside a long decline rather than a recovery. {{claim:analysis-2:cl.drawdown}}

Turnover has drained even faster than price: it fell from 27,754,309.32 US dollars in the 2026-08-06 session to 186,785.09 US dollars in the 2026-08-24 session, a decline of 99.327005 percent, and Table 1 traces the last ten completed sessions of that drain. {{claim:analysis-2:cl.turncollapse}}

That 186,785.09 US dollars of turnover in the 2026-08-24 session is below the 250,000 US dollar daily-turnover floor that admits a book to this screen at all, which means the most recent session already fails the liquidity test that the trailing median passes. {{claim:analysis-2:cl.turnover}}

The trailing thirty-session median turnover is 463,003.87 US dollars, comfortably above that 250,000 US dollar floor, but the median is carried by the early-August episode rather than by current activity. {{claim:analysis-2:cl.medturn}}

Table 1. Closing price and turnover in US dollars for the ten completed daily sessions ending with the session beginning 2026-08-24T00:00:00Z, as of 2026-08-25T23:59:59Z. Turnover is the session close multiplied by the session base volume, rounded to two decimals.

| Session (UTC date) | Close (USD) | Turnover (USD) |
| --- | --- | --- |
| 2026-08-15 | 0.00670 | 361,200.82 |
| 2026-08-16 | 0.00750 | 2,511,191.39 |
| 2026-08-17 | 0.00710 | 1,391,691.07 |
| 2026-08-18 | 0.00668 | 623,859.73 |
| 2026-08-19 | 0.00647 | 913,116.83 |
| 2026-08-20 | 0.00663 | 772,007.37 |
| 2026-08-21 | 0.00673 | 546,281.30 |
| 2026-08-22 | 0.00639 | 375,068.92 |
| 2026-08-23 | 0.00630 | 249,318.45 |
| 2026-08-24 | 0.00610 | 186,785.09 |

## How this book was selected

The screened population was 190 instruments observable at the decision instant across three legs: 80 US-dollar crypto books on Coinbase Exchange surviving a history and liquidity filter drawn from 835 listed products of which 391 are US-dollar-quoted, online and unrestricted, the 102 members of the Nasdaq-100 membership snapshot dated Aug 25, 2026, and the 8 nominal coupon tenors of the US Treasury par yield curve released for 2026-08-25 - and all four of those published counts were re-retrieved on 2026-08-26 and reproduce exactly. {{claim:analysis-2:cl.pop}}

The selection rule is a single cross-asset ranking rather than three separate ones: for every instrument the metric is the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at that instrument's last complete session, all 190 instruments are sorted once in descending order of that one metric, the three highest are taken, an admitted instrument must stand at or above the 95th percentile of the ranking, its issued probability must be at least 1.25 times the calibration base rate, and the only driver class exercised is the structural one - a trailing realised-volatility extreme - against an outcome defined as a close at least 15 percent away from the reference close on at least one of the five sessions in the window. {{claim:analysis-2:cl.method}}

Recomputed here from freshly retrieved daily candles, the metric for this book is 0.216222, which reproduces the value the ranking assigned to it to all six declared decimals. {{claim:analysis-2:cl.vol}}

That metric places the book at the 98.947368th percentile of the 190-instrument ranking, second highest of the 190 and far above the 95th-percentile admission threshold. {{claim:analysis-2:cl.pct}}

The same metric is also extreme against the book's own past: 0.216222 exceeds 1,349 of the 1,357 trailing thirty-session volatility readings in its own history since 2022-11-07, placing it at the 99.410464th percentile of itself. {{claim:analysis-2:cl.volpct}}

For scale, the median of those 1,357 readings is 0.051430, so the book is currently running at roughly 4.2 times its own typical volatility. {{claim:analysis-2:cl.medvol}}

## The calibration behind the number

The probability is issued from a resolved observation corpus of 331 cases drawn from a 119-instrument panel of crypto books, Nasdaq-100 equities and Treasury tenors over the window 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z, of which 17 resolved positive, an unconditional base rate of 0.051360. {{claim:analysis-2:cl.base}}

Over those same 331 cases the issued probabilities score a Brier value of 0.046858, the mean squared difference between the probability issued and the outcome realised. {{claim:analysis-2:cl.brier}}

The climatology benchmark - the same 0.051360 base rate scored against the same 331 outcomes - is 0.048722, so the issued probabilities beat their own benchmark by 0.001864, a real but narrow margin, and Table 2 sets both numbers out in full. {{claim:analysis-2:cl.bench}}

The probability itself is not a model output but a realised frequency: of the 65 corpus cases issued a probability of at least 0.10, 11 resolved positive, a frequency of 0.169231, and that is the number issued here. {{claim:analysis-2:cl.band}}

The two-sided 95 percent Wilson lower bound of that 11-in-65 frequency is 0.097212, which is still 1.89 times the 0.051360 base rate, so even the pessimistic end of the interval clears the required 1.25 times lift. {{claim:analysis-2:cl.wlo}}

The corresponding Wilson upper bound is 0.278164, so the honest reading of the case is a probability somewhere between roughly 9.7 and 27.8 percent, with 0.169231 as the point estimate and 3.2950 times the base rate as its central lift. {{claim:analysis-2:cl.whi}}

Table 2. The resolved observation corpus and the reliability band the probability is taken from, as of 2026-08-25T23:59:59Z. Every figure recomputes from the 331 submitted observations alone.

| Quantity | Value |
| --- | --- |
| Resolved cases | 331 |
| Positive outcomes | 17 |
| Base rate | 0.051360 |
| Brier score of issued probabilities | 0.046858 |
| Climatology benchmark at the base rate | 0.048722 |
| Skill margin | 0.001864 |
| Cases in the band at or above 0.10 | 65 |
| Positive outcomes in that band | 11 |
| Band frequency, the issued probability | 0.169231 |
| Wilson 95 percent lower bound | 0.097212 |
| Wilson 95 percent upper bound | 0.278164 |

## The repricing case

The mechanism is liquidity withdrawal after a flow shock. A micro-capitalisation book absorbed an enormous, almost certainly transient inflow in the first week of August, priced more than three times higher at its peak, and then lost both the flow and the price; what remains is a book whose realised volatility is still running at a multi-year extreme while its depth, proxied by daily turnover, has fallen back to and below the level at which the venue's quote increment of 0.00001 US dollars is a material fraction of a 0.00610 US dollar price. In that state a single ordinary-sized order does not walk through a deep book, it re-prices it, and the daily close is where that re-pricing happens to leave it. {{claim:analysis-2:cl.mech}}

The mechanism fires on a change of flow, not on a change of fundamentals, and the conditions are specific: any renewed inflow on the scale of the 2026-08-06 session, any forced unwind by a holder large relative to the 186,785.09 US dollars that changed hands on 2026-08-24, or a broad move in crypto beta transmitted into a book with no depth to absorb it. None of these conditions is dated, which is precisely why the case is expressed as a probability over a five-session window rather than as an event forecast. {{claim:analysis-2:cl.cond}}

The magnitude the mechanism supports is comfortably beyond the 15 percent threshold in either direction: at a trailing realised volatility of 0.216222 in daily logarithmic returns, a single session's one-standard-deviation move is about 21.6 percent, and the book has already delivered single-session closing moves of plus 66.85 percent and minus 57.62 percent inside the last thirty sessions. The threshold is therefore not an ambitious bar for this instrument; it is roughly one daily standard deviation, which is why the probability sits near one in six rather than near one in a hundred. {{claim:analysis-2:cl.mag}}

The book's own resolved history corroborates that reading and, if anything, argues the issued probability is conservative: applying exactly the same outcome definition to all 1,350 resolvable cases in HFT-USD's own record since 2022-11-07 gives 340 positives, an unconditional frequency of 0.251852. {{claim:analysis-2:cl.ownfreq}}

Restricting that same history to cases whose trailing thirty-session volatility stood in the book's own top decile, at or above 0.078460, gives 37 positives in 135 cases, a frequency of 0.274074 - higher again, and above the upper Wilson bound of the issued probability, as Table 3 shows. {{claim:analysis-2:cl.ownfreqtop}}

Both directions have their due, and the historical split is close to even with a downward tilt: of the 340 qualifying episodes in this book's history, 155 cleared the threshold only upward, 184 only downward, and 1 cleared it in both directions inside the same five sessions. {{claim:analysis-2:cl.dirsplit}}

Table 3. Outcome frequencies for HFT-USD under the same outcome definition, computed over the book's own daily record from 2022-11-07 to the session beginning 2026-08-24T00:00:00Z, as of 2026-08-25T23:59:59Z.

| Case set | Cases | Positive | Frequency |
| --- | --- | --- | --- |
| All resolvable cases | 1,350 | 340 | 0.251852 |
| Trailing volatility in the book's own top decile | 135 | 37 | 0.274074 |
| Cross-instrument band at or above 0.10, the issued probability | 65 | 11 | 0.169231 |

## Evidence against

Three things argue against the case, and none of them is cosmetic: the fitted walk-forward model that ranks these candidates sits at its own 0.60 ceiling for this book while the corpus band it lands in realises only 0.169231, so the model is demonstrably over-confident at the top of its range and its output is not used; the declared observation stride of 480 sessions carries the smallest skill margin, 0.001864, of the seven strides examined, so the calibration's edge over climatology is thin and grid-dependent; and no dated corporate, index or protocol event was identified inside the window, so the whole case rests on structure rather than on a scheduled catalyst. {{claim:analysis-2:cl.counter}}

The most immediate counter-evidence is the recent record itself: the five most recently resolved cases in this book, with reference closes from 2026-08-15 to 2026-08-19, all resolved negative, and the largest absolute move any of them produced was 13.73 percent - close to the 15 percent threshold but under it, five times running. The mechanism is real, but it has not fired for a week. {{claim:analysis-2:cl.recent}}

## What would prove this wrong

The single observable that falsifies the case is turnover, not price. If daily turnover in this book stays at or below the 186,785.09 US dollars of the 2026-08-24 session without a corresponding widening in daily closing ranges - that is, if the book goes quiet rather than thin - then the flow shock has fully dissipated, the trailing volatility reading of 0.216222 is a stale artefact of the early-August episode that will decay out of the thirty-session window in early September, and the probability should be marked back towards the 0.051360 unconditional base rate rather than held at 0.169231. Conversely, a single session with turnover back above the 2,511,191.39 US dollars of 2026-08-16 would confirm that the flow is still live and the case should be marked up. {{claim:analysis-2:cl.falsify}}

## What it means

Three findings carry this case. The book is at a genuine volatility extreme - 0.216222 on the ranking metric, second of 190 screened instruments and above 99.4 percent of its own history - but that extreme is backward-looking, manufactured entirely by four sessions in early August. Its own long record says the 15 percent threshold is cleared about a quarter of the time under conditions like these, 0.251852 unconditionally and 0.274074 in its own top volatility decile, which is why the cross-instrument figure of 0.169231 is presented as a conservative point estimate inside a 0.097212 to 0.278164 interval rather than as a precise number. And the direction is genuinely undetermined: 155 upward against 184 downward in its own history is not a signal, it is a coin with a slight tilt.

What would change the verdict is the decay of the feature itself. The early-August sessions that produced the 0.216222 reading roll out of the thirty-session window in early September; if no new flow arrives before then, the same procedure will not select this book again, and the probability belongs back near 0.051360.

The single observable to watch next is daily turnover in this book. It has fallen 99.327005 percent from its 2026-08-06 peak to 186,785.09 US dollars, already beneath the 250,000 US dollar floor that admitted it. If that number keeps falling, the case decays with it; if it jumps, the case is live.
