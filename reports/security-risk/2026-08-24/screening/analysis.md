# Security-risk screening — 2026-08-24

## Decision

Three securities are selected for the 2026-08-24 screening slots, all from the crypto asset class: slot one aPriori (APR-USD), slot two Hashflow (HFT-USD), slot three Biconomy (BICO-USD). Each is scored for a two-sided repricing of at least 15 percent over the five UTC daily closes from 2026-08-26 to 2026-08-30 inclusive, measured against the 2026-08-25 daily close.

Slot one carries a probability of 0.6000 for aPriori. {{claim:screening:claim:forecast-apr}}

Slot two carries a probability of 0.6000 for Hashflow. {{claim:screening:claim:forecast-hft}}

Slot three carries a probability of 0.5689 for Biconomy. {{claim:screening:claim:forecast-bico}}

Each identifier resolves at the venue directory itself. {{claim:screening:claim:instrument-identity}}

This is a screen for the size of a possible move, not for its direction, and it is not a recommendation to buy or sell anything. No price target is stated or implied.

## Population

The screen ran on a single venue. The Coinbase Exchange product directory was enumerated at 2026-08-25T02:12:07Z; 389 USD spot products were unrestricted, 349 carried enough complete daily history through the 2026-08-24 UTC bucket, and 80 of those cleared the 250,000 USD trailing turnover floor to form the candidate set. {{claim:screening:claim:population}}

The commission asked for the global stock, bond and crypto universe. Only the crypto leg was executed, so these are the top three of a crypto-only distribution; that limitation is recorded as an explicit gap and not smoothed over in the population description.

## Method and calibration

Candidates are scored by a walk-forward single-feature logistic model on the log of trailing thirty-bucket realised volatility, refitted at every observation date on a rolling 730-day window and clipped to the range 0.02 to 0.60. {{claim:screening:claim:method}}

Over a 475-case resolved-observation corpus drawn from the five most liquid calibration assets between 2023-01-01 and the selection instant, the method scores a Brier of 0.1296264129 {{claim:screening:claim:brier}} against a climatology benchmark of 0.1315191136 at an outcome mean of 0.1557894737. {{claim:screening:claim:benchmark-brier}}

The margin is small, and honest about being small. It reverses sign at other observation strides, which is the single largest reason to treat these probabilities as ordinal rather than exact. {{claim:screening:claim:counter-calibration}}

## Slot 1 — aPriori (APR-USD), crypto, two-sided, 2026-08-26 to 2026-08-31

The admitting driver is a structural extreme measured at the venue: the highest trailing realised volatility in the candidate set, carried by a book that is emptying. {{claim:screening:claim:volatility-extreme}} Turnover contracted from roughly 5.10 million USD on 2026-08-15 to roughly 0.36 million USD on 2026-08-24. {{claim:screening:claim:liquidity-condition}}

The close was 0.5098 USD on 2026-08-14 {{claim:screening:claim:apr-close-2026-08-14}} and 0.1599 USD on 2026-08-15 {{claim:screening:claim:apr-close-2026-08-15}}, and it stood at 0.2082 USD on 2026-08-24. {{claim:screening:claim:apr-close-2026-08-24}}

Against the slot: that volatility reading rests on one session, and post-shock volatility mean-reverts. {{claim:screening:claim:counter-apr}}

## Slot 2 — Hashflow (HFT-USD), crypto, two-sided, 2026-08-26 to 2026-08-31

The admitting driver is a dated venue event with a deadline still ahead of the market: Binance ceased all HFT spot trading on 2026-08-17, withdrawals close on 2026-10-17, and residual balances after 2026-10-18 may be converted automatically. {{claim:screening:claim:hft-delisting}} The close was 0.0061 USD on 2026-08-24. {{claim:screening:claim:hft-close-2026-08-24}}

Against the slot: the shock is eight days old and turnover has fallen towards the candidate floor, which can damp realised moves rather than amplify them. {{claim:screening:claim:counter-hft}}

## Slot 3 — Biconomy (BICO-USD), crypto, two-sided, 2026-08-26 to 2026-08-31

The admitting driver is a volatility extreme that is carried by real turnover rather than by a thin book — roughly 1.79 million USD trailing median daily turnover, about seven times slot one. The close was 0.018589 USD on 2026-08-24. {{claim:screening:claim:bico-close-2026-08-24}}

Against the slot: it clears the fourth-ranked candidate by 0.026, a gap well inside the method's calibration error. {{claim:screening:claim:counter-bico}}

## What was rejected

The three names immediately below the cut were COTI-USD, TROLL-USD and KAITO-USD; the two deepest-liquidity high-volatility names, PUMP-USD and ENA-USD, were rejected on a materially lower trailing volatility rather than on judgment. {{claim:screening:claim:rejected-candidates}}
