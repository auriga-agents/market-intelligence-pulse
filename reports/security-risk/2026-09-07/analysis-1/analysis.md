# 2026-09-08: Arbitrum after an 84 percent eleven-day rise — will the volatility that produced it persist through mid-September?

The direction is two-sided, the probability is 0.70, the dated horizon runs from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and the threshold is an absolute close-to-close move of at least 8% of the prior close. The instrument is Arbitrum (ARB), the USDT-quoted Binance Spot market carried under the canonical identifier crypto:id:arbitrum, asset class crypto, and the prior close that fixes the threshold is 0.16940000 USD, with every figure below stated in US dollars. The one mechanism that carries the case is stated in full: "A leveraged-positioning unwind: after a rise of 84.3308 percent over eleven completed daily buckets, derivatives exposure is concentrated on the long side, and any adverse move forces liquidation flow into thinned resting depth, which mechanically overshoots the eight-percent threshold inside a single daily bucket — as it already did in the bucket ending 2026-09-08T00:00:00Z, a fall of 10.5124 percent." A rise or fall verdict is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the repricing is forecast, never its sign. Stated as the forecast itself: over the completed UTC window from 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z the probability that Arbitrum's absolute close-to-close move reaches or exceeds 8% of that prior close, that is 8 percent, is 0.70, with an 80 percent interval running from a lower bound of 0.50 to an upper bound of 0.85, against a base rate of 0.433333. {{claim:analysis-1:k:forecast}}

## Where the market stands

The last completed observation is the UTC daily bucket that began 2026-09-07T00:00:00Z and ended 2026-09-08T00:00:00Z: Arbitrum closed at 0.16940000 USD against a prior close of 0.18930000 USD. That close is the pre-value from which the eight-percent threshold is measured. {{claim:analysis-1:k:arb-close}}

That single completed bucket was a fall of 10.5124 percent close to close, from 0.18930000 USD to 0.16940000 USD — so the threshold this analysis forecasts over eleven days was already cleared inside one day, immediately before the window opened. {{claim:analysis-1:k:arb-day-move}}

Across the eleven completed UTC daily buckets from 2026-08-28T00:00:00Z to 2026-09-08T00:00:00Z the market rose 84.3308 percent, from a prior close of 0.09190000 USD to 0.16940000 USD. {{claim:analysis-1:k:arb-11d-move}}

The largest single completed bucket inside that run was 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z, a rise of 34.3442 percent from a prior close of 0.13190000 USD to 0.17720000 USD. {{claim:analysis-1:k:arb-spike}}

The single most important fact in this case is a frequency, not a level: five of those eleven completed daily buckets — the buckets beginning 2026-08-31, 2026-09-02, 2026-09-03, 2026-09-05 and 2026-09-07 — moved at least 8 percent close to close on their own. The threshold is not an extreme for this instrument at this moment; it is its recent daily habit, and the event window is eleven such buckets long. {{claim:analysis-1:k:arb-8pct-count}}

Table 1 sets out those eleven buckets in full, each as a completed half-open UTC interval with its prior close, its end close and its close-to-close move.

Table 1: Arbitrum (ARB) USDT-quoted Binance Spot completed UTC daily buckets, 2026-08-28T00:00:00Z to 2026-09-08T00:00:00Z, as of 2026-09-08T00:00:00Z.

| Bucket start (UTC) | Bucket end, exclusive | Prior close (USD) | End close (USD) | Close-to-close move | At least 8% |
| --- | --- | --- | --- | --- | --- |
| 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.09190000 | 0.08780000 | -4.4614% | no |
| 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.08780000 | 0.08770000 | -0.1139% | no |
| 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.08770000 | 0.08430000 | -3.8769% | no |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.08430000 | 0.10940000 | 29.7746% | yes |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.10940000 | 0.11040000 | 0.9141% | no |
| 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 0.11040000 | 0.12410000 | 12.4094% | yes |
| 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 0.12410000 | 0.14100000 | 13.6180% | yes |
| 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 0.14100000 | 0.13190000 | -6.4539% | no |
| 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 0.13190000 | 0.17720000 | 34.3442% | yes |
| 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 0.17720000 | 0.18930000 | 6.8284% | no |
| 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 0.18930000 | 0.16940000 | -10.5124% | yes |

## What would move it, and what would prove this wrong

Two channels can carry the move, and they point in opposite directions, which is precisely why the direction is left open. The first is the unwind channel: "A leveraged-positioning unwind: after a rise of 84.3308 percent over eleven completed daily buckets, derivatives exposure is concentrated on the long side, and any adverse move forces liquidation flow into thinned resting depth, which mechanically overshoots the eight-percent threshold inside a single daily bucket — as it already did in the bucket ending 2026-09-08T00:00:00Z, a fall of 10.5124 percent." The second is the continuation channel: "A continuation of the same demand impulse: the order flow that lifted the market from 0.09190000 USD to 0.16940000 USD is still clearing thin resting liquidity, so a single bucket of the size already observed on 2026-09-05 — a rise of 34.3442 percent — clears the eight-percent threshold on its own." Both are visible in the same completed series: single-day moves of 34.3442 percent up and 10.5124 percent down were realised inside the eleven buckets to 2026-09-08T00:00:00Z. {{claim:analysis-1:k:mech}}

The conditions under which each fires are different. The unwind fires when leveraged long exposure meets an adverse move and forced selling meets thin resting depth; the continuation fires when incremental spot demand keeps arriving into that same thin book. The magnitude either mechanism plausibly supports is well above the eight-percent threshold — the realised distribution of the last eleven buckets contains moves of 29.7746 percent, 12.4094 percent, 13.6180 percent, 34.3442 percent and 10.5124 percent — and the horizon is the dated interval from 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z, no longer and no shorter.

Three things would prove this wrong, and they are stated so that each can be checked against the same public series. "The forecast is wrong if the absolute close-to-close move of Arbitrum over the completed UTC window from 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z finishes below 8 percent of the pre-value close of 0.16940000 USD."

"The mechanism is falsified before the window closes if no completed UTC daily bucket inside it moves as much as 4 percent close to close, because the crowded-positioning and thin-liquidity channel this case rests on cannot be operating at that level of realised volatility."

"The selection rule is falsified if this instrument finishes the window below 8 percent while the median instrument of the screened population reaches or exceeds it, because the high-move tier would then carry no lift over the corpus base rate of 0.433333 and the 0.70 would be unsupported by its own method."

The case against the call is as important as the case for it, and four counter-statements stand on the record. "The trailing move that drives the tier assignment is realised, not implied, so it may already have discharged the repricing rather than predict a further one." "The high-move crypto cell of the fitted corpus holds only three resolved observations, so the 0.70 tier probability is thinly supported." "The tier signal is flat to inverted across the low-move cells of the corpus, so its monotonicity is asserted, not demonstrated." "The probability is not fitted to this instrument: the same 0.70 is assigned to every high-move crypto candidate, so Arbitrum's own recent frequency of large daily moves neither raises nor lowers it." Taken together they mean the 0.70 is materially weaker evidence than a dated issuer catalyst or an implied-volatility surface would be, and the interval from 0.50 to 0.85 is wide for exactly that reason. {{claim:analysis-1:k:counter}}

## How this security was selected, and on what licence the 0.70 rests

The population from which it was selected is a provider-limited cross-asset watchlist of 141 instruments priced at 2026-09-08T00:00:00Z — 50 USDT-quoted Binance Spot crypto markets and 91 US-listed equities and exchange-traded funds — and it is deliberately not presented as a global screen of every investable security. {{claim:analysis-1:k:pop}}

The metric is the absolute close-to-close move over the eleven completed UTC daily buckets ending at the selection instant; the ranking rule is that metric in descending order; the admission line is the 95th percentile of the screened population; the minimum lift a candidate's probability must clear is 1.25 times the corpus base rate of 0.433333, that is 0.541667. Arbitrum ranks first of 141 at the 100th percentile with a trailing move of 84.3308 percent, which places it in the high-move crypto cell and assigns it 0.70 — a lift of 1.615 over the base rate. The calibration that licenses that number is a sample size of 30 resolved observations, a Brier score of 0.192083 against a climatology benchmark of 0.245556, on a calibration base rate of 0.433333 measured over 2026-07-26T00:00:00Z to 2026-09-08T00:00:00Z. {{claim:analysis-1:k:method}}

The driver class that admitted this candidate is a structural condition — an extreme in realised volatility — and it is joined inside the window by a scheduled event with a known date: "The Federal Open Market Committee meets on 15 and 16 September 2026, inside the event window, and its policy decision is the one scheduled, dated macro event capable of repricing the whole liquid crypto complex before 2026-09-19T00:00:00Z." The second catalyst is the position itself: "The positioning built during the 84.3308 percent run between 2026-08-28T00:00:00Z and 2026-09-08T00:00:00Z has to be either defended or liquidated inside the window, and both paths are large-move paths." The policy meeting is recorded as a dated driver and does not alter the tier probability; it changes the shape of the risk, not its assigned magnitude. {{claim:analysis-1:k:fomc}}

## The calibration corpus behind the probability

The probability is licensed by a corpus of 30 resolved observations, each a completed half-open UTC window with its prior close as pre-value and its end close as post-value. An observation resolves to one when the absolute close-to-close change, multiplied by one hundred, reaches or exceeds the prior close multiplied by the eight-percent threshold; equality is a hit. Thirteen of the thirty resolve to one, which fixes the base rate at 0.433333; the issued probabilities score a Brier score of 0.192083, and the same base rate applied as a constant forecast scores the climatology benchmark of 0.245556. Table 2 lists the corpus row by row, and each row is restated below with its own supporting record, because a value that sits only in a table cannot be checked.

Table 2: the 30 resolved observations that fix the base rate of 0.433333, the Brier score of 0.192083 and the benchmark of 0.245556, all windows completed and half-open in UTC.

| # | Observation id | Instrument | Class | Bucket start (UTC) | Bucket end, exclusive | Prior close | End close | Move | Issued p | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | analysis-1:o01 | BTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 64323.61000000 | 64532.10000000 | 0.3241% | 0.55 | 0 |
| 2 | analysis-1:o02 | BTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 64532.10000000 | 77845.87000000 | 20.6312% | 0.55 | 1 |
| 3 | analysis-1:o03 | ETH/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1904.10000000 | 1913.60000000 | 0.4989% | 0.55 | 0 |
| 4 | analysis-1:o04 | ETH/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1913.60000000 | 2442.80000000 | 27.6547% | 0.55 | 1 |
| 5 | analysis-1:o05 | SOL/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 72.70000000 | 76.02000000 | 4.5667% | 0.55 | 0 |
| 6 | analysis-1:o06 | SOL/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 76.02000000 | 104.15000000 | 37.0034% | 0.55 | 1 |
| 7 | analysis-1:o07 | XRP/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1.03510000 | 1.00300000 | -3.1011% | 0.55 | 0 |
| 8 | analysis-1:o08 | XRP/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1.00300000 | 1.38380000 | 37.9661% | 0.55 | 1 |
| 9 | analysis-1:o09 | DOGE/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.06909000 | 0.07041000 | 1.9106% | 0.55 | 0 |
| 10 | analysis-1:o10 | DOGE/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.07041000 | 0.08524000 | 21.0623% | 0.55 | 1 |
| 11 | analysis-1:o11 | ADA/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.20120000 | 0.17430000 | -13.3698% | 0.70 | 1 |
| 12 | analysis-1:o12 | ADA/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.17430000 | 0.20310000 | 16.5232% | 0.70 | 1 |
| 13 | analysis-1:o13 | AVAX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 6.44100000 | 6.35200000 | -1.3818% | 0.55 | 0 |
| 14 | analysis-1:o14 | AVAX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 6.35200000 | 7.30800000 | 15.0504% | 0.55 | 1 |
| 15 | analysis-1:o15 | LINK/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 8.19600000 | 9.54300000 | 16.4348% | 0.55 | 1 |
| 16 | analysis-1:o16 | LINK/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 9.54300000 | 11.43300000 | 19.8051% | 0.70 | 1 |
| 17 | analysis-1:o17 | BNB/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 592.39000000 | 605.80000000 | 2.2637% | 0.55 | 0 |
| 18 | analysis-1:o18 | BNB/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 605.80000000 | 691.47000000 | 14.1416% | 0.55 | 1 |
| 19 | analysis-1:o19 | LTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 45.45000000 | 44.57000000 | -1.9362% | 0.55 | 0 |
| 20 | analysis-1:o20 | LTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 44.57000000 | 49.33000000 | 10.6798% | 0.55 | 1 |
| 21 | analysis-1:o21 | DOT/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.82200000 | 0.76200000 | -7.2993% | 0.55 | 0 |
| 22 | analysis-1:o22 | DOT/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.76200000 | 0.84900000 | 11.4173% | 0.55 | 1 |
| 23 | analysis-1:o23 | TRX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.32720000 | 0.33130000 | 1.2531% | 0.55 | 0 |
| 24 | analysis-1:o24 | TRX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.33130000 | 0.34130000 | 3.0184% | 0.55 | 0 |
| 25 | analysis-1:o25 | ORCL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 146.6500 | 150.8500 | 2.8640% | 0.10 | 0 |
| 26 | analysis-1:o26 | MU | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1011.7500 | 932.8600 | -7.7974% | 0.30 | 0 |
| 27 | analysis-1:o27 | AAPL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 305.5900 | 319.7000 | 4.6173% | 0.10 | 0 |
| 28 | analysis-1:o28 | NVDA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 225.0100 | 217.5500 | -3.3154% | 0.10 | 0 |
| 29 | analysis-1:o29 | TSLA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 339.3000 | 348.7500 | 2.7851% | 0.10 | 0 |
| 30 | analysis-1:o30 | SPY | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 772.6700 | 769.3500 | -0.4297% | 0.10 | 0 |

Row 1 of Table 2, observation analysis-1:o01, resolves BTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 64323.61000000 USD to an end close of 64532.10000000 USD, a move of 0.3241 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o01k}}

Row 2 of Table 2, observation analysis-1:o02, resolves BTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 64532.10000000 USD to an end close of 77845.87000000 USD, a move of 20.6312 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o02k}}

Row 3 of Table 2, observation analysis-1:o03, resolves ETH/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1904.10000000 USD to an end close of 1913.60000000 USD, a move of 0.4989 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o03k}}

Row 4 of Table 2, observation analysis-1:o04, resolves ETH/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1913.60000000 USD to an end close of 2442.80000000 USD, a move of 27.6547 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o04k}}

Row 5 of Table 2, observation analysis-1:o05, resolves SOL/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 72.70000000 USD to an end close of 76.02000000 USD, a move of 4.5667 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o05k}}

Row 6 of Table 2, observation analysis-1:o06, resolves SOL/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 76.02000000 USD to an end close of 104.15000000 USD, a move of 37.0034 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o06k}}

Row 7 of Table 2, observation analysis-1:o07, resolves XRP/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1.03510000 USD to an end close of 1.00300000 USD, a move of -3.1011 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o07k}}

Row 8 of Table 2, observation analysis-1:o08, resolves XRP/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1.00300000 USD to an end close of 1.38380000 USD, a move of 37.9661 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o08k}}

Row 9 of Table 2, observation analysis-1:o09, resolves DOGE/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.06909000 USD to an end close of 0.07041000 USD, a move of 1.9106 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o09k}}

Row 10 of Table 2, observation analysis-1:o10, resolves DOGE/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.07041000 USD to an end close of 0.08524000 USD, a move of 21.0623 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o10k}}

Row 11 of Table 2, observation analysis-1:o11, resolves ADA/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.20120000 USD to an end close of 0.17430000 USD, a move of -13.3698 percent against the eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-1:o11k}}

Row 12 of Table 2, observation analysis-1:o12, resolves ADA/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.17430000 USD to an end close of 0.20310000 USD, a move of 16.5232 percent against the eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-1:o12k}}

Row 13 of Table 2, observation analysis-1:o13, resolves AVAX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 6.44100000 USD to an end close of 6.35200000 USD, a move of -1.3818 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o13k}}

Row 14 of Table 2, observation analysis-1:o14, resolves AVAX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 6.35200000 USD to an end close of 7.30800000 USD, a move of 15.0504 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o14k}}

Row 15 of Table 2, observation analysis-1:o15, resolves LINK/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 8.19600000 USD to an end close of 9.54300000 USD, a move of 16.4348 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o15k}}

Row 16 of Table 2, observation analysis-1:o16, resolves LINK/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 9.54300000 USD to an end close of 11.43300000 USD, a move of 19.8051 percent against the eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:analysis-1:o16k}}

Row 17 of Table 2, observation analysis-1:o17, resolves BNB/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 592.39000000 USD to an end close of 605.80000000 USD, a move of 2.2637 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o17k}}

Row 18 of Table 2, observation analysis-1:o18, resolves BNB/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 605.80000000 USD to an end close of 691.47000000 USD, a move of 14.1416 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o18k}}

Row 19 of Table 2, observation analysis-1:o19, resolves LTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 45.45000000 USD to an end close of 44.57000000 USD, a move of -1.9362 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o19k}}

Row 20 of Table 2, observation analysis-1:o20, resolves LTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 44.57000000 USD to an end close of 49.33000000 USD, a move of 10.6798 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o20k}}

Row 21 of Table 2, observation analysis-1:o21, resolves DOT/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.82200000 USD to an end close of 0.76200000 USD, a move of -7.2993 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o21k}}

Row 22 of Table 2, observation analysis-1:o22, resolves DOT/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.76200000 USD to an end close of 0.84900000 USD, a move of 11.4173 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:analysis-1:o22k}}

Row 23 of Table 2, observation analysis-1:o23, resolves TRX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.32720000 USD to an end close of 0.33130000 USD, a move of 1.2531 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o23k}}

Row 24 of Table 2, observation analysis-1:o24, resolves TRX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.33130000 USD to an end close of 0.34130000 USD, a move of 3.0184 percent against the eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:analysis-1:o24k}}

Row 25 of Table 2, observation analysis-1:o25, resolves ORCL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 146.6500 USD to an end close of 150.8500 USD, a move of 2.8640 percent against the eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-1:o25k}}

Row 26 of Table 2, observation analysis-1:o26, resolves MU over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1011.7500 USD to an end close of 932.8600 USD, a move of -7.7974 percent against the eight-percent threshold, with issued probability 0.30 and derived outcome 0. {{claim:analysis-1:o26k}}

Row 27 of Table 2, observation analysis-1:o27, resolves AAPL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 305.5900 USD to an end close of 319.7000 USD, a move of 4.6173 percent against the eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-1:o27k}}

Row 28 of Table 2, observation analysis-1:o28, resolves NVDA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 225.0100 USD to an end close of 217.5500 USD, a move of -3.3154 percent against the eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-1:o28k}}

Row 29 of Table 2, observation analysis-1:o29, resolves TSLA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 339.3000 USD to an end close of 348.7500 USD, a move of 2.7851 percent against the eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-1:o29k}}

Row 30 of Table 2, observation analysis-1:o30, resolves SPY over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 772.6700 USD to an end close of 769.3500 USD, a move of -0.4297 percent against the eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:analysis-1:o30k}}

## What this analysis does not establish

Four limits belong on the record. First, the calibration is in-sample: the probability map was fitted on the same 30 resolved observations against which its Brier score of 0.192083 is reported, so the improvement over the climatology benchmark of 0.245556 is a fit, not a track record, and no prospectively issued forecast log exists for this method. Second, the leveraged-positioning mechanism is argued from realised price behaviour alone — no open-interest, funding-rate or order-book depth series was retrieved from a primary venue, so the crowding it assumes is inferred from the shape of the price path rather than measured. Third, closes are quoted in USDT and recorded here in the US dollar unit; a stablecoin depeg would break that identity and no independent peg source was retrieved. Fourth, six of the thirty resolved observations are anchored on a consolidated-tape aggregator rather than a primary exchange feed, because no primary equity feed was reachable; the twenty-four crypto observations and every Arbitrum figure in this analysis are anchored directly on the venue's own daily candles, re-retrieved from that endpoint at the analysis instant.

## What it means

Three findings carry the case. The threshold is small relative to this instrument's current behaviour: five of the eleven completed daily buckets to 2026-09-08T00:00:00Z each moved at least 8 percent on their own, and the window is eleven such buckets long. The direction is genuinely open: the same eleven buckets contain a rise of 34.3442 percent and a fall of 10.5124 percent, and nothing in the licensed calibration distinguishes which side repeats. And the 0.70 is a class constant, not a fitted view of Arbitrum — it clears the admissibility floor of 0.541667 by construction, but it would read the same for any crypto market in the high-move tier.

What would change the verdict is a collapse in realised volatility rather than a move in either direction: eleven quiet buckets would falsify the mechanism even if the window outcome happened to fall the right way, and a run of buckets below 4 percent would be the first sign of it. A resolved out-of-sample, overlap-corrected calibration would change it in the other direction, by licensing a sign as well as a magnitude.

The single observable to watch next is the close of each completed UTC daily bucket against its predecessor, starting with the bucket ending 2026-09-09T00:00:00Z: one bucket of 8 percent or more resolves the window outcome on its own, and a sequence of buckets under 4 percent falsifies the mechanism before the window closes. None of this is a recommendation to buy or sell anything, and no price target is stated or implied.
