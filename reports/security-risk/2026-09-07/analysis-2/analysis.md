# Uniswap (UNI), 2026-09-07: a 46 percent eleven-day run meets a scheduled rate decision, and the question is how much repricing is left

## The verdict

The direction is two-sided, the probability is 0.70 with an 0.8-level interval running from 0.50 to 0.85, the dated horizon runs from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and the threshold is an absolute close-to-close move of at least 8% of the prior close, in either direction — that is 8 percent of the pre-value close of 6.85900000 USD for Uniswap (UNI), the USDT-quoted spot market on Binance Spot, crypto asset id uniswap, canonical identifier crypto:id:uniswap, asset class crypto, with every figure below stated in USDT. {{claim:analysis-2:fcast-k}} The mechanism that carries the case is throughput: Uniswap protocol fees are routed into a programmatic UNI burn, so UNI is a claim on decentralised-exchange throughput rather than a pure governance token; when crypto-wide turnover jumps, expected burn and expected fee flow reprice together with it, and the same lever works in reverse when turnover contracts. A rise or fall verdict is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the repricing is forecast, and never its sign. Nothing below is a recommendation to buy or sell, and no price target is stated or implied.

## Where the price stands

The last completed UTC daily bucket ran from 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z and closed at 6.85900000 USD, against a prior close of 7.29500000 USD. {{claim:analysis-2:uni-close-k}}

Across the eleven completed UTC daily buckets from 2026-08-28T00:00:00Z to 2026-09-08T00:00:00Z the market moved 46.4347 percent close to close, from a prior close of 4.68400000 USD on the bucket ending 2026-08-28T00:00:00Z to 6.85900000 USD. {{claim:analysis-2:uni-trail-k}}

That run was not a smooth drift: the single completed bucket from 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z added 13.9531 percent, from 6.18500000 USD to 7.04800000 USD. {{claim:analysis-2:uni-up-k}}

The most recent completed bucket went the other way, a change of -5.9767 percent from 7.29500000 USD to 6.85900000 USD, which is why the case is framed on magnitude rather than on sign. {{claim:analysis-2:uni-down-k}}

Turnover expanded with the price: daily quote-asset volume in the same market rose 688.3289 percent, from 14496002.48049000 USD in the completed bucket ending 2026-08-27T00:00:00Z to 114276171.60080000 USD in the completed bucket ending 2026-09-03T00:00:00Z. {{claim:analysis-2:uni-vol-k}} Table 1 collects these five figures; every one of them is measured on a completed half-open UTC bucket, and the bucket that was still running when this analysis was fixed was discarded.

Table 1: current state of the USDT-quoted Uniswap (UNI) spot market on Binance Spot, all values measured on completed half-open UTC buckets ending no later than 2026-09-08T00:00:00Z.

| Quantity | Bucket start (UTC) | Bucket end, exclusive | Pre-value | Post-value | Result |
| --- | --- | --- | --- | --- | --- |
| Last completed close | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 7.29500000 USD | 6.85900000 USD | 6.85900000 USD |
| Trailing eleven-day move | 2026-08-28T00:00:00Z | 2026-09-08T00:00:00Z | 4.68400000 USD | 6.85900000 USD | 46.4347% |
| Largest single-bucket rise in the run | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 6.18500000 USD | 7.04800000 USD | 13.9531% |
| Most recent single-bucket move | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 7.29500000 USD | 6.85900000 USD | -5.9767% |
| Daily turnover expansion | 2026-08-26T00:00:00Z | 2026-09-03T00:00:00Z | 14496002.48049000 USD | 114276171.60080000 USD | 688.3289% |

## The repricing case

Uniswap protocol fees are routed into a programmatic UNI burn, so UNI is a claim on decentralised-exchange throughput rather than a pure governance token; when crypto-wide turnover jumps, expected burn and expected fee flow reprice together with it, and the same lever works in reverse when turnover contracts. {{claim:analysis-2:mech-k}}

That mechanism fires under two conditions, and both are observable rather than assumed. The first is a turnover condition: because protocol fees accrue to the burn in proportion to volume, the token reprices when decentralised-exchange activity changes level, not when it is merely high, and the 688.3289 percent turnover expansion inside the trailing window is the evidence that a level change is under way. The second condition is a dated macro event.

The Federal Open Market Committee meets on 15 and 16 September 2026 and publishes its policy decision on 2026-09-16, which falls inside the event window 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z and is the one dated, scheduled driver in the horizon. {{claim:analysis-2:cat-k}} That catalyst matters here precisely because it is two-sided. A policy decision that lands easier than priced tends to lift risk assets and lift decentralised-exchange turnover with them, which feeds the burn; a decision that lands tighter than priced drains the same channel. In a market that has just moved 46.4347 percent in eleven days and 13.9531 percent in a single bucket, both readings of the same event produce a move well past the 8 percent threshold, which is the honest reason the direction stays two-sided rather than a hedge.

On magnitude, the mechanism plausibly supports a move of roughly 10 to 30 percent over the horizon rather than a marginal one: within the trailing window this market produced single-bucket moves of 13.9531 percent and -5.9767 percent, and the eleven-day run itself was 46.4347 percent, so an 8 percent eleven-day threshold sits low against the realised distribution of this regime and is cleared by the ordinary daily variation of the last two weeks, not only by a shock. The horizon is the dated interval from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and nothing in this case extends past that end.

Three observables would prove this wrong, and they are stated so that they can be checked without any further judgement. If Uniswap (UNI) closes the completed UTC window 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z within 8 percent of its pre-value close of 6.85900000 USD in either direction, this forecast is wrong at its own threshold. If daily quote-asset turnover in the USDT-quoted Uniswap (UNI) spot market falls back to the pre-run level of about 14496002.48049000 USD per completed UTC daily bucket and stays there, the turnover mechanism behind this case is not operating. If the largest single completed UTC daily bucket move inside the event window stays below 4 percent in both directions, the volatility regime the selection rests on has ended.

## How this security was selected

The population this security was drawn from is a provider-limited cross-asset watchlist of 141 instruments — 50 USDT-quoted crypto markets on Binance Spot and 91 US-listed equities and exchange-traded funds — and it is deliberately not a global screen of every investable security. {{claim:analysis-2:pop-k}}

Within that population the metric is the absolute close-to-close move over the eleven completed UTC daily buckets ending at the selection instant, the ranking rule is that metric in descending order, admission requires a place at or above the 95th percentile, and the probability attached to each candidate comes from a class-by-tier map fitted on 30 resolved observations: crypto below 8 percent 0.55, crypto at or above 8 percent 0.70, listed equity below 8 percent 0.10, listed equity at or above 8 percent 0.30. {{claim:analysis-2:met-k}}

Applied to this market, that rule produced population rank 3 of 141 and the 98.571429th percentile — percentile equals 141 minus the population rank, divided by 140, times one hundred — and the admitting driver class is a structural condition, an extreme in realised volatility, reinforced by a scheduled event with a known date inside the horizon. {{claim:analysis-2:sel-k}} The probability floor is the arithmetic that matters: the minimum lift over the base rate is 1.25, the corpus base rate is 0.433333, so a candidate must reach 0.541667 to be admitted at all, and the fitted high-move crypto cell assigns 0.70. The calibration that licenses that number is a sample size of 30 resolved observations, a Brier score of 0.192083, a climatology benchmark score of 0.245556 and a calibration base rate of 0.433333.

## The calibration corpus

The outcome of a resolved observation is binary and derives without rounding: the absolute close-to-close change, multiplied by one hundred, is compared with the prior close multiplied by the 8 percent threshold, and equality counts as a hit. Table 2 lists all 30 resolved observations, from which the base rate of 0.433333, the Brier score of 0.192083 and the climatology benchmark of 0.245556 are recomputed; each row is stated again as its own sentence below the table, because a claim marker cannot attach inside a table cell.

Table 2: the 30 resolved observations of the calibration window 2026-07-26T00:00:00Z to 2026-09-07T23:59:59Z, each on a completed half-open UTC bucket.

| # | Observation id | Instrument | Class | Bucket start (UTC) | Bucket end, exclusive | Prior close | End close | Move | Issued p | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | analysis-2:o01 | BTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 64323.61000000 | 64532.10000000 | 0.3241% | 0.55 | 0 |
| 2 | analysis-2:o02 | BTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 64532.10000000 | 77845.87000000 | 20.6312% | 0.55 | 1 |
| 3 | analysis-2:o03 | ETH/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1904.10000000 | 1913.60000000 | 0.4989% | 0.55 | 0 |
| 4 | analysis-2:o04 | ETH/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1913.60000000 | 2442.80000000 | 27.6547% | 0.55 | 1 |
| 5 | analysis-2:o05 | SOL/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 72.70000000 | 76.02000000 | 4.5667% | 0.55 | 0 |
| 6 | analysis-2:o06 | SOL/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 76.02000000 | 104.15000000 | 37.0034% | 0.55 | 1 |
| 7 | analysis-2:o07 | XRP/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1.03510000 | 1.00300000 | -3.1011% | 0.55 | 0 |
| 8 | analysis-2:o08 | XRP/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1.00300000 | 1.38380000 | 37.9661% | 0.55 | 1 |
| 9 | analysis-2:o09 | DOGE/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.06909000 | 0.07041000 | 1.9106% | 0.55 | 0 |
| 10 | analysis-2:o10 | DOGE/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.07041000 | 0.08524000 | 21.0623% | 0.55 | 1 |
| 11 | analysis-2:o11 | ADA/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.20120000 | 0.17430000 | -13.3698% | 0.70 | 1 |
| 12 | analysis-2:o12 | ADA/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.17430000 | 0.20310000 | 16.5232% | 0.70 | 1 |
| 13 | analysis-2:o13 | AVAX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 6.44100000 | 6.35200000 | -1.3818% | 0.55 | 0 |
| 14 | analysis-2:o14 | AVAX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 6.35200000 | 7.30800000 | 15.0504% | 0.55 | 1 |
| 15 | analysis-2:o15 | LINK/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 8.19600000 | 9.54300000 | 16.4348% | 0.55 | 1 |
| 16 | analysis-2:o16 | LINK/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 9.54300000 | 11.43300000 | 19.8051% | 0.70 | 1 |
| 17 | analysis-2:o17 | BNB/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 592.39000000 | 605.80000000 | 2.2637% | 0.55 | 0 |
| 18 | analysis-2:o18 | BNB/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 605.80000000 | 691.47000000 | 14.1416% | 0.55 | 1 |
| 19 | analysis-2:o19 | LTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 45.45000000 | 44.57000000 | -1.9362% | 0.55 | 0 |
| 20 | analysis-2:o20 | LTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 44.57000000 | 49.33000000 | 10.6798% | 0.55 | 1 |
| 21 | analysis-2:o21 | DOT/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.82200000 | 0.76200000 | -7.2993% | 0.55 | 0 |
| 22 | analysis-2:o22 | DOT/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.76200000 | 0.84900000 | 11.4173% | 0.55 | 1 |
| 23 | analysis-2:o23 | TRX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.32720000 | 0.33130000 | 1.2531% | 0.55 | 0 |
| 24 | analysis-2:o24 | TRX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.33130000 | 0.34130000 | 3.0184% | 0.55 | 0 |
| 25 | analysis-2:o25 | ORCL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 146.6500 | 150.8500 | 2.8640% | 0.10 | 0 |
| 26 | analysis-2:o26 | MU | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1011.7500 | 932.8600 | -7.7974% | 0.30 | 0 |
| 27 | analysis-2:o27 | AAPL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 305.5900 | 319.7000 | 4.6173% | 0.10 | 0 |
| 28 | analysis-2:o28 | NVDA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 225.0100 | 217.5500 | -3.3154% | 0.10 | 0 |
| 29 | analysis-2:o29 | TSLA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 339.3000 | 348.7500 | 2.7851% | 0.10 | 0 |
| 30 | analysis-2:o30 | SPY | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 772.6700 | 769.3500 | -0.4297% | 0.10 | 0 |

Row 1 of Table 2 resolves BTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 64323.61000000 USD to an end close of 64532.10000000 USD, a move of 0.3241 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o01k}}

Row 2 of Table 2 resolves BTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 64532.10000000 USD to an end close of 77845.87000000 USD, a move of 20.6312 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o02k}}

Row 3 of Table 2 resolves ETH/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1904.10000000 USD to an end close of 1913.60000000 USD, a move of 0.4989 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o03k}}

Row 4 of Table 2 resolves ETH/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1913.60000000 USD to an end close of 2442.80000000 USD, a move of 27.6547 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o04k}}

Row 5 of Table 2 resolves SOL/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 72.70000000 USD to an end close of 76.02000000 USD, a move of 4.5667 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o05k}}

Row 6 of Table 2 resolves SOL/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 76.02000000 USD to an end close of 104.15000000 USD, a move of 37.0034 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o06k}}

Row 7 of Table 2 resolves XRP/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1.03510000 USD to an end close of 1.00300000 USD, a move of -3.1011 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o07k}}

Row 8 of Table 2 resolves XRP/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1.00300000 USD to an end close of 1.38380000 USD, a move of 37.9661 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o08k}}

Row 9 of Table 2 resolves DOGE/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.06909000 USD to an end close of 0.07041000 USD, a move of 1.9106 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o09k}}

Row 10 of Table 2 resolves DOGE/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.07041000 USD to an end close of 0.08524000 USD, a move of 21.0623 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o10k}}

Row 11 of Table 2 resolves ADA/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.20120000 USD to an end close of 0.17430000 USD, a move of -13.3698 percent against the 8 percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-2:o11k}}

Row 12 of Table 2 resolves ADA/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.17430000 USD to an end close of 0.20310000 USD, a move of 16.5232 percent against the 8 percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-2:o12k}}

Row 13 of Table 2 resolves AVAX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 6.44100000 USD to an end close of 6.35200000 USD, a move of -1.3818 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o13k}}

Row 14 of Table 2 resolves AVAX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 6.35200000 USD to an end close of 7.30800000 USD, a move of 15.0504 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o14k}}

Row 15 of Table 2 resolves LINK/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 8.19600000 USD to an end close of 9.54300000 USD, a move of 16.4348 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o15k}}

Row 16 of Table 2 resolves LINK/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 9.54300000 USD to an end close of 11.43300000 USD, a move of 19.8051 percent against the 8 percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-2:o16k}}

Row 17 of Table 2 resolves BNB/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 592.39000000 USD to an end close of 605.80000000 USD, a move of 2.2637 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o17k}}

Row 18 of Table 2 resolves BNB/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 605.80000000 USD to an end close of 691.47000000 USD, a move of 14.1416 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o18k}}

Row 19 of Table 2 resolves LTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 45.45000000 USD to an end close of 44.57000000 USD, a move of -1.9362 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o19k}}

Row 20 of Table 2 resolves LTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 44.57000000 USD to an end close of 49.33000000 USD, a move of 10.6798 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o20k}}

Row 21 of Table 2 resolves DOT/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.82200000 USD to an end close of 0.76200000 USD, a move of -7.2993 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o21k}}

Row 22 of Table 2 resolves DOT/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.76200000 USD to an end close of 0.84900000 USD, a move of 11.4173 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-2:o22k}}

Row 23 of Table 2 resolves TRX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.32720000 USD to an end close of 0.33130000 USD, a move of 1.2531 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o23k}}

Row 24 of Table 2 resolves TRX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.33130000 USD to an end close of 0.34130000 USD, a move of 3.0184 percent against the 8 percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-2:o24k}}

Row 25 of Table 2 resolves ORCL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 146.6500 USD to an end close of 150.8500 USD, a move of 2.8640 percent against the 8 percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-2:o25k}}

Row 26 of Table 2 resolves MU over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1011.7500 USD to an end close of 932.8600 USD, a move of -7.7974 percent against the 8 percent threshold, with issued probability 0.30 and derived outcome 0. {{claim:analysis-2:o26k}}

Row 27 of Table 2 resolves AAPL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 305.5900 USD to an end close of 319.7000 USD, a move of 4.6173 percent against the 8 percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-2:o27k}}

Row 28 of Table 2 resolves NVDA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 225.0100 USD to an end close of 217.5500 USD, a move of -3.3154 percent against the 8 percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-2:o28k}}

Row 29 of Table 2 resolves TSLA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 339.3000 USD to an end close of 348.7500 USD, a move of 2.7851 percent against the 8 percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-2:o29k}}

Row 30 of Table 2 resolves SPY over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 772.6700 USD to an end close of 769.3500 USD, a move of -0.4297 percent against the 8 percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-2:o30k}}

## The counter-case

The case against this forecast is not decoration, and one part of it is strong enough to cap the probability rather than merely qualify it. {{claim:analysis-2:ce-k}}

Spelled out, the four objections are these. The trailing move is realised, not implied, so the repricing may already have occurred rather than lie ahead. The high-move crypto cell of the fitted corpus holds only three resolved observations, so the 0.70 tier probability is thinly supported. The tier signal is flat to inverted across the low-move cells of the corpus, so its monotonicity is asserted, not demonstrated. The probability map is fitted and scored on the same 30 resolved observations, so the Brier score of 0.192083 against a benchmark of 0.245556 is an in-sample fit and not an out-of-sample track record.

## What this does not establish

The probability map is fitted and scored on the same 30 resolved observations, so the reported improvement over climatology is in-sample; no prospectively issued forecast log exists for this method, and no out-of-sample, overlap-corrected directional calibration is installed, which is exactly why the direction stays two-sided. The listed-equity leg of the corpus is anchored on a consolidated-tape aggregator rather than on a primary exchange feed, and the redistribution terms of both price providers were read from their public terms rather than confirmed by a separate licence enquiry. The fee-and-burn mechanism is taken from the protocol issuer's own governance document; the live on-chain parameter state of that fee switch was not independently verified here, so the mechanism is stated as the protocol's documented design rather than as a measured current fee rate.

## What it means

Three findings carry this case. The market has just repriced 46.4347 percent in eleven completed UTC daily buckets on a 688.3289 percent expansion in daily turnover, which is a level change in activity and not a drift. The token's documented design converts that activity into supply reduction, so the throughput channel is a real transmission path rather than a narrative one. And a dated policy decision sits inside the horizon, which supplies a scheduled reason for the next repricing without supplying its sign.

What would change the verdict is a collapse back to the quiet regime: turnover returning to roughly 14496002.48049000 USD per completed daily bucket, with daily moves under 4 percent in both directions, would remove the structural condition the 0.70 probability rests on and pull the estimate back toward the 0.433333 base rate. The single observable to watch next is daily quote-asset turnover in this market on each completed UTC daily bucket through 2026-09-19T00:00:00Z: it is the mechanism's own meter, it is published per bucket, and it moves before the price does.
