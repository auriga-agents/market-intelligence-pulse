# Security-risk analysis 1 — aPriori (APR-USD), 2026-08-24

## Assignment and instrument

The approved 2026-08-24 security-risk screening assigns aPriori (APR-USD) to slot one and admits it on a trailing thirty-bucket realised volatility of 0.2987 as of the 2026-08-24 bucket, which the screening records as the highest reading in the screened candidate set and which ranks the security first of the eighty screened candidates by model probability at the hundredth percentile. {{claim:analysis-1:claim:upstream}}

The analysed security is aPriori, venue symbol APR traded against USD as the spot product APR-USD on Coinbase Exchange, an Ethereum-network ERC-20 asset with the published contract address 0x5A9610919f5e81183823A2be4Bd1BeB2B4da2a20; its asset class is crypto and every figure in this analysis is quoted in USD on that venue. {{claim:analysis-1:claim:instrument}}

The security was not chosen here and was not inferred from the slot coordinate. This is an analysis of how far the price may move, not of which way it will go.

## Current state

The Coinbase Exchange APR-USD daily close for the 2026-08-24 UTC bucket, the last complete daily bucket before the as-of instant, is 0.2082 USD. {{claim:analysis-1:claim:close}}

The Coinbase Exchange APR-USD daily close for the 2026-08-14 UTC bucket is 0.5098 USD. {{claim:analysis-1:claim:close-0814}}

The Coinbase Exchange APR-USD daily close for the 2026-08-15 UTC bucket is 0.1599 USD. {{claim:analysis-1:claim:close-0815}}

The APR-USD daily close fell by 68.6348 percent from the 2026-08-14 UTC bucket to the 2026-08-15 UTC bucket. {{claim:analysis-1:claim:shock-pct}}

Trailing thirty-bucket realised volatility of APR-USD daily logarithmic returns is 0.2987 as of the 2026-08-24 UTC bucket. {{claim:analysis-1:claim:volatility}}

## The risk case

The repricing mechanism is a volatility extreme carried by a book that has emptied: with resting depth reduced roughly in proportion to the collapse in turnover, a given quantity of order flow displaces the daily settlement close much further than it would have before 2026-08-15, in whichever direction that flow arrives, so the configuration is two-sided and not directional. {{claim:analysis-1:claim:mechanism}}

Trailing thirty-bucket median daily turnover of APR-USD, computed as the daily close multiplied by the daily base volume, is 254,926 USD as of the 2026-08-24 UTC bucket. {{claim:analysis-1:claim:liquidity-median}}

APR-USD daily turnover fell by 92.8571 percent from 5,098,191 USD in the 2026-08-15 UTC bucket to 364,161 USD in the 2026-08-24 UTC bucket. {{claim:analysis-1:claim:liquidity-contraction}}

Within the trailing thirty-bucket window from 2026-07-26 through 2026-08-24 the thinnest APR-USD session is the 2026-07-31 bucket at approximately 29,876 USD of turnover, and fifteen of the thirty sessions trade below the 2026-08-23 bucket's approximately 260,266 USD, which is the sixteenth-smallest of the thirty; the 2026-08-23 bucket is the thinnest session since the 2026-08-15 repricing, across the nine sessions from 2026-08-16 through 2026-08-24. {{claim:analysis-1:claim:liquidity-structure}}

The magnitude the mechanism plausibly supports is at least the declared 15 percent threshold: the security has already repriced by 68.6348 percent in a single session inside the trailing thirty-bucket window, and its own realized history clears the 15 percent threshold in 128 of its 271 resolved five-close windows, so the threshold sits well inside the distribution this mechanism produces rather than at its edge. {{claim:analysis-1:claim:magnitude}}

The horizon is the five daily closes from 2026-08-26 through 2026-08-30 inclusive, measured against the 2026-08-25 UTC daily close, exactly as the approved screening defined this slot. The analysis does not move the goalposts it inherited.

## Both directions

Nothing in this case is directional: the same missing depth that lets a seller mark the close down lets a buyer mark it up. A reader looking for a view on where aPriori is going will not find one here. The product of this analysis is a probability that the price moves far, not a claim about the sign, and it contains no recommendation to buy or sell and no price target.

## Method and calibration

The estimator is a conditional tail frequency rather than a fitted curve. Candidates are described by one feature, the trailing thirty-bucket realised volatility of daily logarithmic closes, and a subject whose feature sits in the extreme tail is issued the realized strong-move frequency of the training pool's own extreme tail. The pool is drawn from a fixed liquidity panel.

The method's liquidity panel is the twelve most liquid Coinbase Exchange USD spot products with continuous daily venue history from 2022-06-01, excluding USD-pegged and wrapped-bitcoin products: BTC-USD, ETH-USD, SOL-USD, ZEC-USD, ADA-USD, LINK-USD, XLM-USD, DOGE-USD, LTC-USD, UNI-USD, AVAX-USD and FET-USD; XRP-USD, HYPE-USD, ONDO-USD and NEAR-USD rank inside the top twelve by turnover but are excluded because their venue history begins after 2022-06-01. {{claim:analysis-1:claim:panel}}

The unconditional strong-move frequency of the 8,688-observation training pool at the 2026-08-24 scoring bucket is 0.1599907919. {{claim:analysis-1:claim:pool-baserate}}

Of the 87 training-pool observations whose trailing thirty-bucket realised volatility is at or above 0.111572, the highest one percent of the pool, 44 resolved to a strong move, an anchor frequency of 0.5057471264. {{claim:analysis-1:claim:anchor-frequency}}

The largest trailing thirty-bucket realised-volatility feature anywhere in the training pool is 0.1415857230, measured on ZEC-USD at the 2025-10-22 bucket and re-measured from the venue candles at this resubmission. {{claim:analysis-1:claim:max-feature}}

The subject's feature of 0.298731 exceeds the largest feature in the whole training pool by more than a factor of two, so the issued probability is an extrapolation beyond the support of the fitted data rather than an interpolation inside it, and the anchor frequency is used as a floor-like estimate of the tail rather than as a fitted value at the subject's own volatility level. {{claim:analysis-1:claim:extrapolation}}

One independent check on that extrapolation is available, and it uses no model and no panel.

Across the 271 fully resolved observations of the declared outcome in APR-USD's own venue history since 2025-10-23, 128 resolved to a strong move, a model-free realized frequency of 0.4723247232. {{claim:analysis-1:claim:own-frequency}}

The two estimates are close enough to one another that the issued probability is stated at all, rather than withheld as unsupported extrapolation. The mapping is calibrated walk-forward, and the resolved observation corpus it is scored on is submitted in full with this analysis.

The walk-forward Brier score of the method over its 185-case resolved-observation corpus is 0.0916021408. {{claim:analysis-1:claim:brier}}

The climatology benchmark Brier score over the same 185-case corpus, scored at the corpus outcome mean of 0.1189189189, is 0.1047772096. {{claim:analysis-1:claim:benchmark}}

## The forecast

The probability that APR-USD moves at least 15 percent in absolute terms away from its 2026-08-25 UTC daily close on at least one of the five daily closes between 2026-08-26 and 2026-08-30 inclusive is 0.5057, with an 80 percent uncertainty interval of 0.4335 to 0.5744. {{claim:analysis-1:claim:forecast}}

## What would prove this wrong

An analysis that cannot say what would refute it is an opinion rather than an analysis, so the refutation conditions are fixed in advance.

The forecast is falsified in its own terms if none of the five daily closes from 2026-08-26 through 2026-08-30 differs from the 2026-08-25 close by at least 15 percent in absolute value. The mechanism behind it is falsified earlier and independently if APR-USD trailing thirty-bucket realised volatility falls below the 0.111572 anchor threshold before the event window opens, because the security would then no longer sit in the tail from which the estimate is drawn. {{claim:analysis-1:claim:falsifier}}

## Counter-evidence

The trailing volatility reading is dominated by the single 2026-08-15 session, and realised volatility after such a shock typically mean-reverts as the shock ages out of the thirty-bucket window, so the feature is likely to overstate the forward move probability; the 2026-08-15 return leaves the window on 2026-09-14, after the event window closes, but its influence decays with every quiet session before then. {{claim:analysis-1:claim:counter-meanreversion}}

A book this thin can suppress realised close-to-close moves as easily as amplify them: settlement closes are struck where flow arrives, and with turnover down more than ninety percent there may simply be too little flow to strike a materially different close on any given day. {{claim:analysis-1:claim:counter-liquidity}}

The measured walk-forward skill margin over climatology is only 0.0132 Brier, and the evaluation corpus is drawn from five large-capitalisation panel assets that contain no instrument resembling the subject in size or turnover, so the calibration establishes that the mapping is better than climatology on liquid majors and does not establish that it is well calibrated on a micro-capitalisation asset. {{claim:analysis-1:claim:counter-calibration}}

## Gaps

Three gaps are recorded with this submission and are not smoothed over in the argument: the evaluation corpus contains no instrument resembling the subject, no issuer or protocol primary document for aPriori was retrieved within the assignment lease, and the issued probability is an extrapolation beyond the support of the data the mapping is measured on.
