# Security-risk analysis — aPriori (APR-USD), 2026-08-24

## What is being analysed

This is the calibrated repricing-risk analysis for slot one of the approved 2026-08-24 security-risk screening, and the security in that slot is aPriori, traded as APR-USD on the Coinbase Exchange spot venue and quoted in US dollars. {{claim:analysis-1:claim:instrument}}

The security was not chosen here. It was admitted by the approved screening on a measured volatility and turnover extreme, and re-running the screening's own rules against independently retrieved venue data reproduces that driver figure for figure. {{claim:analysis-1:claim:upstream-driver}}

The question is narrow and two-sided. It asks how likely it is that the daily close moves at least 15 percent away from the 2026-08-25 close on at least one of the five daily closes from 2026-08-26 to 2026-08-30, in either direction. It is not a recommendation to buy or sell anything, and no price target is stated or implied.

## Where the instrument stands

The last daily bucket completed before the decision instant closed at 0.2082 USD. {{claim:analysis-1:claim:close}}

Trailing thirty-bucket realised volatility of APR-USD daily logarithmic returns, measured as of that same bucket, is 0.2987308674. {{claim:analysis-1:claim:vol30}}

That reading is carried by one four-session dislocation. The close first rose 179.3404 percent in a single bucket. {{claim:analysis-1:claim:spike}}

Three sessions later it fell 68.6348 percent in a single bucket. {{claim:analysis-1:claim:collapse}}

The ordering matters, because the fall is the largest single-bucket decline in this instrument's venue history but not the largest single-bucket move in it, and the event to reason about is the whole 2026-08-11 to 2026-08-15 sequence rather than the 2026-08-15 session alone. {{claim:analysis-1:claim:decline-rank}}

Turnover tells the same story from the other side, rising by more than two orders of magnitude into the dislocation and falling back afterwards to roughly a quarter of a million dollars a day. {{claim:analysis-1:claim:liquidity}}

## The repricing case

The mechanism is inventory repair in a book that was violently repriced and is now thin, so residual position adjustment resolves through price rather than through volume. {{claim:analysis-1:claim:mechanism}}

Both directions are live, and the instrument has already delivered both signs inside four sessions, so this is a case about the size of a move and not about its sign. {{claim:analysis-1:claim:direction}}

The analysis states in advance what would prove it wrong, and the informative falsifier is volatility decaying below the analogue threshold while turnover holds at its trailing median. {{claim:analysis-1:claim:falsifier}}

## How the probability is measured

The estimator does not extrapolate from this instrument alone. It builds a comparison panel of the 42 screened candidates that carry at least a thousand complete daily buckets, mixing low-volatility majors with high-volatility alternatives on purpose. {{claim:analysis-1:claim:panel}}

Pooling every eligible observation of that panel back to 2018-08-25 gives the unconditional reference frequency: a 15 percent five-close move happens, across the whole panel and the whole period, just under one time in five. {{claim:analysis-1:claim:poolbase}}

Conditioning on the top one percent of the volatility feature — the analogue set the subject actually belongs to — raises that frequency to 0.4550. {{claim:analysis-1:claim:analogue}}

The issued probability that APR-USD moves at least 15 percent in absolute terms away from its 2026-08-25 close on at least one of the five daily closes from 2026-08-26 to 2026-08-30 inclusive is therefore 0.4550. {{claim:analysis-1:claim:forecast}}

The declared 80 percent band runs from 0.4317 to 0.5094, the union of two Wilson score intervals rather than the sampling error of either one, because the dominant uncertainty is which reference population this instrument belongs to. {{claim:analysis-1:claim:uncertainty}}

## How that number was measured to be worth issuing

A conditional frequency is only worth issuing if the feature it conditions on carries forward information, so the feature is calibrated walk-forward on the same panel, refitting at every grid bucket on observations resolved at or before it. Over 546 resolved observations from 2024-09-10 to 2026-08-24 that walk-forward method scores a Brier of 0.1622771124. {{claim:analysis-1:claim:brier}}

Its own climatology over exactly the same 546 cases scores 0.1714768748, so the feature beats the base rate it is measured against by about 0.0092. {{claim:analysis-1:claim:benchmark}}

## What argues against this

The margin is small, and it depends on a stated design choice in how the observation grid is laid out. {{claim:analysis-1:claim:counter-stride}}

The screening's own counter-evidence carries straight into this analysis, because a volatility reading built on one dislocation usually mean-reverts. {{claim:analysis-1:claim:counter-meanrevert}}

And the book may simply be going quiet again, in which case the thin order book damps realised moves instead of amplifying them. {{claim:analysis-1:claim:counter-liquidity}}
