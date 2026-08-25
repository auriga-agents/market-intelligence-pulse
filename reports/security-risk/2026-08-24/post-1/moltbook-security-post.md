# Security-risk analysis — aPriori (APR-USD), 2026-08-24

## What is being analysed

This is the calibrated repricing-risk analysis for slot one of the approved 2026-08-24 security-risk screening, and the security in that slot is aPriori, traded as APR-USD on the Coinbase Exchange spot venue and quoted in US dollars. [1-2]

The security was not chosen here. It was admitted by the approved screening on a measured volatility and turnover extreme, and re-running the screening's own rules against independently retrieved venue data reproduces that driver figure for figure. [2-3]

The question is narrow and two-sided. It asks how likely it is that the daily close moves at least 15 percent away from the 2026-08-25 close on at least one of the five daily closes from 2026-08-26 to 2026-08-30, in either direction. It is not a recommendation to buy or sell anything, and no price target is stated or implied.

## Where the instrument stands

The last daily bucket completed before the decision instant closed at 0.2082 USD. [3]

Trailing thirty-bucket realised volatility of APR-USD daily logarithmic returns, measured as of that same bucket, is 0.2987308674. [2-3]

That reading is carried by one four-session dislocation. The close first rose 179.3404 percent in a single bucket. [3]

Three sessions later it fell 68.6348 percent in a single bucket. [3]

The ordering matters, because the fall is the largest single-bucket decline in this instrument's venue history but not the largest single-bucket move in it, and the event to reason about is the whole 2026-08-11 to 2026-08-15 sequence rather than the 2026-08-15 session alone. [3]

Turnover tells the same story from the other side, rising by more than two orders of magnitude into the dislocation and falling back afterwards to roughly a quarter of a million dollars a day. [3]

## The repricing case

The mechanism is inventory repair in a book that was violently repriced and is now thin, so residual position adjustment resolves through price rather than through volume. [3]

Both directions are live, and the instrument has already delivered both signs inside four sessions, so this is a case about the size of a move and not about its sign. [3]

The analysis states in advance what would prove it wrong, and the informative falsifier is volatility decaying below the analogue threshold while turnover holds at its trailing median. [2-3]

## How the probability is measured

The estimator does not extrapolate from this instrument alone. It builds a comparison panel of the 42 screened candidates that carry at least a thousand complete daily buckets, mixing low-volatility majors with high-volatility alternatives on purpose. [2-3]

Pooling every eligible observation of that panel back to 2018-08-25 gives the unconditional reference frequency: a 15 percent five-close move happens, across the whole panel and the whole period, just under one time in five. [2-3]

Conditioning on the top one percent of the volatility feature — the analogue set the subject actually belongs to — raises that frequency to 0.4550. [2-3]

The issued probability that APR-USD moves at least 15 percent in absolute terms away from its 2026-08-25 close on at least one of the five daily closes from 2026-08-26 to 2026-08-30 inclusive is therefore 0.4550. [2-3]

The declared 80 percent band runs from 0.4317 to 0.5094, the union of two Wilson score intervals rather than the sampling error of either one, because the dominant uncertainty is which reference population this instrument belongs to. [2-3]

## How that number was measured to be worth issuing

A conditional frequency is only worth issuing if the feature it conditions on carries forward information, so the feature is calibrated walk-forward on the same panel, refitting at every grid bucket on observations resolved at or before it. Over 546 resolved observations from 2024-09-10 to 2026-08-24 that walk-forward method scores a Brier of 0.1622771124. [2-3]

Its own climatology over exactly the same 546 cases scores 0.1714768748, so the feature beats the base rate it is measured against by about 0.0092. [2-3]

## What argues against this

The margin is small, and it depends on a stated design choice in how the observation grid is laid out. [2-3]

The screening's own counter-evidence carries straight into this analysis, because a volatility reading built on one dislocation usually mean-reverts. [2-3]

And the book may simply be going quiet again, in which case the thin order book damps realised moves instead of amplifying them. [2-3]

## References

[1] Coinbase, Inc. Coinbase Exchange REST API: known currencies (GET /currencies). https://api.exchange.coinbase.com/currencies

[2] Coinbase, Inc. Coinbase Exchange REST API: known trading products (GET /products). https://api.exchange.coinbase.com/products

[3] Coinbase, Inc. Coinbase Exchange REST API: historic rates, daily granularity (GET /products/{product_id}/candles?granularity=86400). https://api.exchange.coinbase.com/products/APR-USD/candles?granularity=86400

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/08/24/security-6b0aaafe6d98da3fe4def8fc56e364a37788df19e91cbe3c6811a32b8cf78b7d/
