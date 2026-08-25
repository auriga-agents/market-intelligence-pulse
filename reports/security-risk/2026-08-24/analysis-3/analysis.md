# Biconomy (BICO-USD) — repricing-risk analysis, 2026-08-24

## What is analysed and why

Slot 3 of the approved 2026-08-24 security-risk screening is Biconomy, traded as BICO-USD on Coinbase Exchange. {{claim:analysis-3:claim:slot-assignment}}

The instrument is an Ethereum-network ERC-20 asset, and the product is online and unrestricted at the venue with every figure quoted in US dollars. {{claim:analysis-3:claim:instrument-identity}}

This is an analysis of how *large* a move is likely, not of which way it goes. It is not a recommendation to buy or sell anything, and it states no price target.

## Where the price stands

The last complete daily close before the analysis instant is 0.018589 USD in the 2026-08-24 UTC bucket. {{claim:analysis-3:claim:close-2026-08-24}}

That is 36.6838 percent above the close of a month earlier. {{claim:analysis-3:claim:pct-change-30d}}

It is also a long way under where the asset traded a year ago, with a trailing twelve-month close range running from 0.011500 USD to 0.120200 USD. {{claim:analysis-3:claim:52w-range}}

Every figure in this analysis is a Coinbase Exchange USD value stated as of the 2026-08-24 UTC daily bucket. The 2026-08-25 bucket was still open when the analysis was made and is deliberately not used.

## The repricing case

**Mechanism.** A fifteen percent five-day move needs two things: enough realised volatility that such a move is inside the asset's normal range, and enough depth that the move is a repricing rather than a print in an empty book. BICO-USD has both.

Trailing realised volatility is 0.162041 over thirty buckets and 0.126739 over one hundred and twenty. {{claim:analysis-3:claim:volatility}}

Trailing median daily turnover is about 1.79 million USD against about 0.22 million USD in the month before, an expansion of roughly eight times. {{claim:analysis-3:claim:liquidity-expansion}}

That combination of a volatility extreme carried by real turnover is exactly the driver that admitted this security upstream, and it reproduces here on an independent retrieval. {{claim:analysis-3:claim:upstream-driver}}

**Conditions.** The mechanism fires while the depth persists. A book that has just absorbed eight times its prior month's flow reprices on new information instead of gapping on a single order, and it reprices in whichever direction that information points.

**Magnitude and direction.** The threshold that matters here is fifteen percent against the 2026-08-25 close, measured on each of the five daily closes from 2026-08-26 to 2026-08-30. Both directions are live and the analysis does not choose between them: a fall of that size would carry the close back towards the 0.0115 low of late July, a rise of that size would carry it back to roughly where it traded in mid-August.

The recent record shows how ordinary a move of that size has become for this asset, with 42 of the last 85 overlapping five-close windows already reaching it and the most recent resolved window reaching 19.861 percent. {{claim:analysis-3:claim:recent-hit-rate}}

**Horizon.** Five daily closes, 2026-08-26 through 2026-08-30 inclusive.

**Probability.** The probability of a move of at least fifteen percent on at least one of those five closes is 0.5545. {{claim:analysis-3:claim:forecast}}

The eighty percent band around that figure runs from 0.3967 to 0.6000, the upper bound truncated at the method's own probability cap. Against a base rate of 0.2522 for this instrument, that is a lift of about 2.2.

## Method and calibration

The probability comes from a walk-forward logistic model on the logarithm of trailing one-hundred-and-twenty-bucket realised volatility, refitted at every scored bucket on data that had already resolved. {{claim:analysis-3:claim:method}}

Over the 115 resolved observations of BICO-USD's own history between April 2022 and August 2026 the method scores a Brier of 0.1835234139. {{claim:analysis-3:claim:brier}}

The climatology benchmark over exactly the same 115 cases is 0.1885822306. {{claim:analysis-3:claim:benchmark-brier}}

The full corpus is submitted with this analysis, so both numbers can be recomputed rather than taken on trust.

## The case against

The margin over climatology is small, and the model has rarely spoken this loudly before. {{claim:analysis-3:claim:counter-calibration}}

The liquidity that makes the reading credible is also the part most likely to fade. {{claim:analysis-3:claim:counter-liquidity}}

No issuer or protocol primary document was retrieved for Biconomy within this work item, so nothing dated and scheduled underwrites the case; it rests on venue market structure alone. That limitation is recorded as an explicit gap rather than argued away.

## What would prove this wrong

The forecast is falsified if all five daily closes from 2026-08-26 to 2026-08-30 stay within fifteen percent of the 2026-08-25 close. Before that, three observables would each undercut it early: trailing thirty-bucket realised volatility falling back below about 0.10, trailing median daily turnover returning to the roughly 0.22 million USD of the prior month, or the daily close range narrowing to under five percent on three consecutive sessions. Each of those is measurable from the same venue endpoint this analysis reads, on the day it happens.
