# Security-risk analysis — Hashflow (HFT-USD), 2026-08-24

## What is being analysed

This is the repricing-risk analysis for the security the approved 2026-08-24 screening placed in slot 2, and the security was not chosen here. {{claim:analysis-2:claim:slot}}

The driver that admitted it is carried forward from the screening rather than re-invented. {{claim:analysis-2:claim:driver}}

The question is two-sided and about size, not direction: how likely is a move of at least 15 percent, up or down, on any of the five daily closes from 2026-08-26 to 2026-08-30, measured against the 2026-08-25 close. This is not a recommendation to buy or sell, and no price target is stated or implied.

## Where the price stands

The last complete venue close before this analysis was struck sits at less than two thirds of a US cent. {{claim:analysis-2:claim:close}}

The reference point for the delisting is the last close that completed before the notice was published, not the calendar day of the notice. {{claim:analysis-2:claim:anchor}}

The move since then is large and already realised. {{claim:analysis-2:claim:drawdown}}

## The event

The venue timetable is dated, public and still running. {{claim:analysis-2:claim:delisting}}

## The book

Trailing volatility remains high by the standards of the screened set. {{claim:analysis-2:claim:volatility}}

Turnover tells the opposite story: it spiked into the cessation, peaked at 913,116.83 USD on 2026-08-19, and has fallen monotonically across the five sessions since. {{claim:analysis-2:claim:liquidity}}

The last session is the thinnest of the post-cessation run. {{claim:analysis-2:claim:turnover}}

Against that, the thirty-bucket median is still several times the last session's turnover, which is the yardstick used later as a falsifier. {{claim:analysis-2:claim:median-turnover}}

## The mechanism, and what would fire it

A high-volatility asset in a draining book is a two-sided repricing configuration, and the delisting supplies the flow. {{claim:analysis-2:claim:mechanism}}

The catalysts that could fire the mechanism inside the window are unscheduled ones: a block liquidation by a holder migrating off Binance, a market-maker withdrawing quotes on the surviving venue, or a further venue announcement. The scheduled dates lie outside the window.

## Method and calibration

The forecast is not an opinion about Hashflow; it is a model output with a declared and reproducible calibration. {{claim:analysis-2:claim:method}}

Over the resolved observation corpus submitted with this analysis, the method scores better than the climatology of that same corpus. {{claim:analysis-2:claim:brier}}

The benchmark is the corpus's own climatology, so it cannot be inflated to make the score look skilled. {{claim:analysis-2:claim:benchmark}}

That climatology is scored at the corpus outcome mean, which is also the base rate the lift is measured against. {{claim:analysis-2:claim:base-rate}}

## The forecast

The issued probability and its lift over the base rate are stated together. {{claim:analysis-2:claim:forecast}}

The uncertainty band of 0.2424 to 0.5154 at the 80 percent level is the Wilson score interval of the realised outcome frequency among the nineteen corpus observations whose issued probability lies within 0.15 of this one. It is wide on purpose: the issued probability sits at the sparse upper edge of the corpus.

## The case against

The skill margin is real but small, and it does not survive every way of laying out the evaluation grid. {{claim:analysis-2:claim:counter-skill}}

The feature carrying the forecast is backward-looking and the recent path has been quiet. {{claim:analysis-2:claim:counter-decay}}

And the dated pressure points sit outside the window entirely. {{claim:analysis-2:claim:counter-timing}}

## What would prove this wrong

An analysis that cannot say what would refute it is an opinion. {{claim:analysis-2:claim:falsifier}}
