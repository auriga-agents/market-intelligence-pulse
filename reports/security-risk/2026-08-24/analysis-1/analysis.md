# aPriori (APR-USD) — repricing-risk analysis, 2026-08-24

## What is being analysed

Screening slot one of the approved 2026-08-24 security-risk screening is aPriori, traded as APR-USD on the Coinbase Exchange spot venue and quoted in US dollars. {{claim:analysis-1:claim:instrument}}

The security was not chosen here. It was assigned by the approved screening, whose admitting driver was venue market structure rather than a dated scheduled event, and every statement below that rests on that assignment names the upstream record it derives from. {{claim:analysis-1:claim:upstream}}

This is an analysis of how large a move is plausible and of what would prove the case wrong. It is not a recommendation to buy or sell anything, and it states no price target.

## Where the price stands

The last complete daily bucket at the analysis as-of instant is 2026-08-24, and its close is 0.2082 USD. {{claim:analysis-1:claim:close-0824}} The 2026-08-25 UTC session was still open while this analysis was written, so no close exists for it yet and none is quoted here.

The level only makes sense against what happened ten days earlier. The 2026-08-14 close was 0.5098 USD. {{claim:analysis-1:claim:close-0814}} The 2026-08-15 close was 0.1599 USD. {{claim:analysis-1:claim:close-0815}} That is a single-session repricing of -68.6348 percent. {{claim:analysis-1:claim:shock}}

## The risk case

Trailing thirty-bucket realised volatility of daily logarithmic returns stands at 0.2987 as of the 2026-08-24 bucket, the highest reading in the screened candidate set. {{claim:analysis-1:claim:volatility}}

The mechanism that would move the price from here is order-book depletion after a discrete repricing event rather than the arrival of new information. {{claim:analysis-1:claim:mechanism}}

The condition that carries that mechanism is liquidity. Trailing median daily turnover is about 254,926 USD, barely above the screening floor, after a fall of roughly ninety-three percent from the 2026-08-15 session. {{claim:analysis-1:claim:liquidity}}

The magnitude the mechanism plausibly supports is set by what a book of this depth has actually done. Over the instrument's own listed history the unconditional frequency of a fifteen percent five-close move is 0.4704. {{claim:analysis-1:claim:anchor-b}} The horizon is dated and short: the five UTC daily closes from 2026-08-26 through 2026-08-30, measured against the 2026-08-25 close.

The case is two-sided by construction. Nothing in the evidence identifies a direction; it identifies a book in which either direction prints a larger number than it would have printed a fortnight ago.

## The probability, and why it is not the model's

The forecasting method is a walk-forward logistic model on the log of trailing realised volatility, refitted on a rolling 730-day window over a fixed twelve-asset venue panel, with an explicit rule for what to do when the subject sits outside the training support. {{claim:analysis-1:claim:method}}

The subject does sit outside it. Its volatility reading is higher than every observation the model was fitted on, and the fitted curve extrapolated to that point returns 0.7438 — a number recorded here and deliberately not issued, because a logistic evaluated beyond its support is an assumption about the tail, not a measurement of it. {{claim:analysis-1:claim:extrapolation}}

What can be measured instead is what comparable states actually did. The highest one percent of the training pool by volatility resolved into a strong move 0.4828 of the time. {{claim:analysis-1:claim:anchor-a}} The subject's own highest-volatility decile resolved into a strong move only 0.2593 of the time. {{claim:analysis-1:claim:anchor-c}}

The equal-weight mean of those three anchors is the issued probability: 0.4041 that APR-USD moves at least fifteen percent away from its 2026-08-25 close on at least one of the five closes from 2026-08-26 to 2026-08-30. {{claim:analysis-1:claim:forecast}} The band from 0.2593 to 0.4828 is the spread of the three anchors themselves; it is a dispersion band across estimators, not a sampling interval, and it is reported at an indicative level of 0.80.

That probability is materially below the 0.6000 the screening carried at its model cap. The disagreement is the point: the screening ranked, this analysis measured, and the measurement is lower.

## Calibration

Over 380 resolved observations on a fourteen-day stride between 2023-01-01 and the 2026-08-24 decision instant, the method scores a Brier of 0.1159106406. {{claim:analysis-1:claim:brier}} The climatology of that same corpus scores 0.1200207756. {{claim:analysis-1:claim:benchmark}}

The method therefore beats its own climatology at every observation stride tested, but by a margin that stays small in absolute terms. {{claim:analysis-1:claim:counter-calibration}}

That margin also does not survive restriction to the comparable half of the panel. {{claim:analysis-1:claim:counter-panel}} The reader should treat the issued number as a ranked, evidence-bound estimate, not as a validated probability.

## What argues against the case

Most of the volatility reading is one session. Removing the single largest return of the window drops the statistic from 0.2987 to 0.2065. {{claim:analysis-1:claim:volatility-jackknife}}

The instrument's own record does not support the driver in the direction the screen assumes: for APR-USD specifically, higher trailing volatility has been followed by fewer strong moves, not more, as the highest-volatility decile figure above shows.

The windows that have already run under the elevated reading mostly did not fire. {{claim:analysis-1:claim:post-shock}}

And the liquidity argument is not one-directional. {{claim:analysis-1:claim:counter-liquidity}}

## What would prove this wrong

An analysis that cannot say what would prove it wrong is an opinion, and this one is falsifiable on two counts, one inside the window and one structural. {{claim:analysis-1:claim:falsifier}}

## Gaps a reader should carry

No issuer or protocol primary document for aPriori was retrieved within this assignment, so the case rests entirely on venue market-data structure. The price basis is a single venue; there is no consolidated tape for this asset, and a move measured on Coinbase closes is not necessarily the move a holder elsewhere experienced. The evaluation panel was named rather than exhaustively derived, and the observation stride was inherited from the upstream screening rather than chosen out of sample.
