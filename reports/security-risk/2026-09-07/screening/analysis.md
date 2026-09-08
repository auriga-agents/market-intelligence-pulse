# Security-risk screening — selection instant 2026-09-08T00:00:00Z

## Verdicts

Slot 1 — Arbitrum (ARB), USDT-quoted spot market. The direction is two-sided, the probability is 0.70, the dated horizon runs from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and the threshold is an absolute close-to-close move of at least 8% of the prior close. A rise or fall verdict is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists, so only the magnitude of the repricing is forecast and never its sign. This is slot 1, canonical identifier crypto:id:arbitrum, asset class crypto, and the cited drivers are a structural extreme in realised volatility — a trailing eleven-day close-to-close move of 84.3308 percent to the selection instant, population rank 1 of 141 — together with the scheduled Federal Open Market Committee policy decision of 2026-09-16, which falls inside the event window. {{claim:screening:s1fk}}

Slot 2 — Uniswap (UNI), USDT-quoted spot market. The direction is two-sided, the probability is 0.70, the dated horizon runs from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and the threshold is an absolute close-to-close move of at least 8% of the prior close. A rise or fall verdict is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists, so only the magnitude of the repricing is forecast and never its sign. This is slot 2, canonical identifier crypto:id:uniswap, asset class crypto, and the cited drivers are a structural extreme in realised volatility — a trailing eleven-day close-to-close move of 46.4347 percent to the selection instant, population rank 3 of 141 — together with the scheduled Federal Open Market Committee policy decision of 2026-09-16, which falls inside the event window. {{claim:screening:s2fk}}

Slot 3 — Internet Computer (ICP), USDT-quoted spot market. The direction is two-sided, the probability is 0.70, the dated horizon runs from 2026-09-08T00:00:00Z inclusive to 2026-09-19T00:00:00Z exclusive, and the threshold is an absolute close-to-close move of at least 8% of the prior close. A rise or fall verdict is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists, so only the magnitude of the repricing is forecast and never its sign. This is slot 3, canonical identifier crypto:id:internet-computer, asset class crypto, and the cited drivers are a structural extreme in realised volatility — a trailing eleven-day close-to-close move of 21.5041 percent to the selection instant, population rank 6 of 141 — together with the scheduled Federal Open Market Committee policy decision of 2026-09-16, which falls inside the event window. {{claim:screening:s3fk}}

## Metric and counter-evidence

The screening metric behind slot 1 is the absolute close-to-close move of the Binance Spot USDT market over the eleven completed UTC daily buckets ending at the selection instant, and for this candidate it is 84.3308 percent. {{claim:screening:s1k}}

The counter-case against slot 1 is that the trailing move is realised rather than implied and may already have discharged the repricing, that the fitted high-move crypto cell rests on only three resolved observations, and that the tier signal is flat to inverted across the low-move cells. {{claim:screening:s1ek}}

The screening metric behind slot 2 is the absolute close-to-close move of the Binance Spot USDT market over the eleven completed UTC daily buckets ending at the selection instant, and for this candidate it is 46.4347 percent. {{claim:screening:s2k}}

The counter-case against slot 2 is that the trailing move is realised rather than implied and may already have discharged the repricing, that the fitted high-move crypto cell rests on only three resolved observations, and that the tier signal is flat to inverted across the low-move cells. {{claim:screening:s2ek}}

The screening metric behind slot 3 is the absolute close-to-close move of the Binance Spot USDT market over the eleven completed UTC daily buckets ending at the selection instant, and for this candidate it is 21.5041 percent. {{claim:screening:s3k}}

The counter-case against slot 3 is that the trailing move is realised rather than implied and may already have discharged the repricing, that the fitted high-move crypto cell rests on only three resolved observations, and that the tier signal is flat to inverted across the low-move cells. {{claim:screening:s3ek}}

## Selection systematics

The screened population is a provider-limited cross-asset watchlist of 141 instruments priced at the selection instant — 50 USDT-quoted Binance Spot crypto markets and 91 US-listed equities and exchange-traded funds — and it is deliberately not presented as a global screen of every investable security. {{claim:screening:popk}}

The metric is the absolute close-to-close move over the eleven completed UTC daily buckets ending at the selection instant; the ranking rule is that metric in descending order; the percentile threshold for admission is the 95th percentile of the screened population; the minimum lift over the base rate is 1.25; the calibration window runs from 2026-07-26T00:00:00Z inclusive to 2026-09-08T00:00:00Z exclusive and yields a Brier score of 0.192083 against a climatology benchmark of 0.245556 on a base rate of 0.433333 over 30 resolved observations; and the admissible driver classes are a scheduled event with a known date, a structural condition such as a volatility, positioning, funding or liquidity extreme, a disclosed idiosyncratic condition, and a documented dislocation from a stated fundamental anchor. {{claim:screening:metk}}

The outcome of a resolved observation is binary and derives without rounding: the absolute close-to-close change, multiplied by one hundred, is compared with the prior close multiplied by the eight-percent threshold, and equality counts as a hit. The base rate is the mean of those derived outcomes over the whole corpus, and every selection is scored against that same corpus base rate. Percentile is stated under a single rule throughout: for a candidate at population rank r in a screened population of 141 instruments, the percentile equals 141 minus r, divided by 140, times one hundred, so population rank 1 is 100, population rank 3 is 98.571429, population rank 6 is 96.428571, and population rank 8 — the last position that still clears the 95th-percentile admission line — is exactly 95. The three selected securities hold population ranks 1, 3 and 6 and occupy slots 1, 2 and 3 in that order, so the rank recorded on each selection is its ordering within the three retained candidates, while Table 1, Table 3 and the verdict paragraphs state the population rank. Table 1 lists the three selections, Table 2 lists the resolved observation corpus row by row, and Table 3 records the near misses and why they were rejected.

Table 1: the three selected securities at the 2026-09-08T00:00:00Z selection instant, ordered by population rank.

| Slot | Population rank | Percentile | Canonical id | Asset class | Direction | Horizon (UTC, half-open) | Threshold | Probability | Base rate | Trailing 11-day move |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 100 | crypto:id:arbitrum | crypto | two-sided | 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z | 8% | 0.70 | 0.433333 | 84.3308% |
| 2 | 3 | 98.571429 | crypto:id:uniswap | crypto | two-sided | 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z | 8% | 0.70 | 0.433333 | 46.4347% |
| 3 | 6 | 96.428571 | crypto:id:internet-computer | crypto | two-sided | 2026-09-08T00:00:00Z to 2026-09-19T00:00:00Z | 8% | 0.70 | 0.433333 | 21.5041% |

Table 2: the 30 resolved observations that fix the base rate of 0.433333, the Brier score of 0.192083 and the benchmark of 0.245556.

| # | Observation id | Instrument | Class | Bucket start (UTC) | Bucket end, exclusive | Prior close | End close | Move | Issued p | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | screening:o01 | BTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 64323.61000000 | 64532.10000000 | 0.3241% | 0.55 | 0 |
| 2 | screening:o02 | BTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 64532.10000000 | 77845.87000000 | 20.6312% | 0.55 | 1 |
| 3 | screening:o03 | ETH/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1904.10000000 | 1913.60000000 | 0.4989% | 0.55 | 0 |
| 4 | screening:o04 | ETH/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1913.60000000 | 2442.80000000 | 27.6547% | 0.55 | 1 |
| 5 | screening:o05 | SOL/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 72.70000000 | 76.02000000 | 4.5667% | 0.55 | 0 |
| 6 | screening:o06 | SOL/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 76.02000000 | 104.15000000 | 37.0034% | 0.55 | 1 |
| 7 | screening:o07 | XRP/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 1.03510000 | 1.00300000 | -3.1011% | 0.55 | 0 |
| 8 | screening:o08 | XRP/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1.00300000 | 1.38380000 | 37.9661% | 0.55 | 1 |
| 9 | screening:o09 | DOGE/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.06909000 | 0.07041000 | 1.9106% | 0.55 | 0 |
| 10 | screening:o10 | DOGE/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.07041000 | 0.08524000 | 21.0623% | 0.55 | 1 |
| 11 | screening:o11 | ADA/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.20120000 | 0.17430000 | -13.3698% | 0.70 | 1 |
| 12 | screening:o12 | ADA/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.17430000 | 0.20310000 | 16.5232% | 0.70 | 1 |
| 13 | screening:o13 | AVAX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 6.44100000 | 6.35200000 | -1.3818% | 0.55 | 0 |
| 14 | screening:o14 | AVAX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 6.35200000 | 7.30800000 | 15.0504% | 0.55 | 1 |
| 15 | screening:o15 | LINK/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 8.19600000 | 9.54300000 | 16.4348% | 0.55 | 1 |
| 16 | screening:o16 | LINK/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 9.54300000 | 11.43300000 | 19.8051% | 0.70 | 1 |
| 17 | screening:o17 | BNB/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 592.39000000 | 605.80000000 | 2.2637% | 0.55 | 0 |
| 18 | screening:o18 | BNB/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 605.80000000 | 691.47000000 | 14.1416% | 0.55 | 1 |
| 19 | screening:o19 | LTC/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 45.45000000 | 44.57000000 | -1.9362% | 0.55 | 0 |
| 20 | screening:o20 | LTC/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 44.57000000 | 49.33000000 | 10.6798% | 0.55 | 1 |
| 21 | screening:o21 | DOT/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.82200000 | 0.76200000 | -7.2993% | 0.55 | 0 |
| 22 | screening:o22 | DOT/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.76200000 | 0.84900000 | 11.4173% | 0.55 | 1 |
| 23 | screening:o23 | TRX/USDT | crypto | 2026-08-07T00:00:00Z | 2026-08-18T00:00:00Z | 0.32720000 | 0.33130000 | 1.2531% | 0.55 | 0 |
| 24 | screening:o24 | TRX/USDT | crypto | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 0.33130000 | 0.34130000 | 3.0184% | 0.55 | 0 |
| 25 | screening:o25 | ORCL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 146.6500 | 150.8500 | 2.8640% | 0.10 | 0 |
| 26 | screening:o26 | MU | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 1011.7500 | 932.8600 | -7.7974% | 0.30 | 0 |
| 27 | screening:o27 | AAPL | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 305.5900 | 319.7000 | 4.6173% | 0.10 | 0 |
| 28 | screening:o28 | NVDA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 225.0100 | 217.5500 | -3.3154% | 0.10 | 0 |
| 29 | screening:o29 | TSLA | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 339.3000 | 348.7500 | 2.7851% | 0.10 | 0 |
| 30 | screening:o30 | SPY | stock | 2026-08-18T00:00:00Z | 2026-08-29T00:00:00Z | 772.6700 | 769.3500 | -0.4297% | 0.10 | 0 |

Every row of Table 2 is bound to its own source-rooted quantitative claim, cited one row per paragraph below so that no claim marker sits inside a table cell.

Row 1 of Table 2 resolves BTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 64323.61000000 USD to an end close of 64532.10000000 USD, a move of 0.3241 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o01k}}

Row 2 of Table 2 resolves BTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 64532.10000000 USD to an end close of 77845.87000000 USD, a move of 20.6312 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o02k}}

Row 3 of Table 2 resolves ETH/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1904.10000000 USD to an end close of 1913.60000000 USD, a move of 0.4989 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o03k}}

Row 4 of Table 2 resolves ETH/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1913.60000000 USD to an end close of 2442.80000000 USD, a move of 27.6547 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o04k}}

Row 5 of Table 2 resolves SOL/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 72.70000000 USD to an end close of 76.02000000 USD, a move of 4.5667 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o05k}}

Row 6 of Table 2 resolves SOL/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 76.02000000 USD to an end close of 104.15000000 USD, a move of 37.0034 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o06k}}

Row 7 of Table 2 resolves XRP/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 1.03510000 USD to an end close of 1.00300000 USD, a move of -3.1011 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o07k}}

Row 8 of Table 2 resolves XRP/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1.00300000 USD to an end close of 1.38380000 USD, a move of 37.9661 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o08k}}

Row 9 of Table 2 resolves DOGE/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.06909000 USD to an end close of 0.07041000 USD, a move of 1.9106 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o09k}}

Row 10 of Table 2 resolves DOGE/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.07041000 USD to an end close of 0.08524000 USD, a move of 21.0623 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o10k}}

Row 11 of Table 2 resolves ADA/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.20120000 USD to an end close of 0.17430000 USD, a move of -13.3698 percent against an eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:screening:o11k}}

Row 12 of Table 2 resolves ADA/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.17430000 USD to an end close of 0.20310000 USD, a move of 16.5232 percent against an eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:screening:o12k}}

Row 13 of Table 2 resolves AVAX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 6.44100000 USD to an end close of 6.35200000 USD, a move of -1.3818 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o13k}}

Row 14 of Table 2 resolves AVAX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 6.35200000 USD to an end close of 7.30800000 USD, a move of 15.0504 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o14k}}

Row 15 of Table 2 resolves LINK/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 8.19600000 USD to an end close of 9.54300000 USD, a move of 16.4348 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o15k}}

Row 16 of Table 2 resolves LINK/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 9.54300000 USD to an end close of 11.43300000 USD, a move of 19.8051 percent against an eight-percent threshold, with issued probability 0.70 and derived outcome 1. {{claim:screening:o16k}}

Row 17 of Table 2 resolves BNB/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 592.39000000 USD to an end close of 605.80000000 USD, a move of 2.2637 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o17k}}

Row 18 of Table 2 resolves BNB/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 605.80000000 USD to an end close of 691.47000000 USD, a move of 14.1416 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o18k}}

Row 19 of Table 2 resolves LTC/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 45.45000000 USD to an end close of 44.57000000 USD, a move of -1.9362 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o19k}}

Row 20 of Table 2 resolves LTC/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 44.57000000 USD to an end close of 49.33000000 USD, a move of 10.6798 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o20k}}

Row 21 of Table 2 resolves DOT/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.82200000 USD to an end close of 0.76200000 USD, a move of -7.2993 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o21k}}

Row 22 of Table 2 resolves DOT/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.76200000 USD to an end close of 0.84900000 USD, a move of 11.4173 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 1. {{claim:screening:o22k}}

Row 23 of Table 2 resolves TRX/USDT over the completed half-open UTC window 2026-08-07T00:00:00Z to 2026-08-18T00:00:00Z, from a prior close of 0.32720000 USD to an end close of 0.33130000 USD, a move of 1.2531 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o23k}}

Row 24 of Table 2 resolves TRX/USDT over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 0.33130000 USD to an end close of 0.34130000 USD, a move of 3.0184 percent against an eight-percent threshold, with issued probability 0.55 and derived outcome 0. {{claim:screening:o24k}}

Row 25 of Table 2 resolves ORCL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 146.6500 USD to an end close of 150.8500 USD, a move of 2.8640 percent against an eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:screening:o25k}}

Row 26 of Table 2 resolves MU over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 1011.7500 USD to an end close of 932.8600 USD, a move of -7.7974 percent against an eight-percent threshold, with issued probability 0.30 and derived outcome 0. {{claim:screening:o26k}}

Row 27 of Table 2 resolves AAPL over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 305.5900 USD to an end close of 319.7000 USD, a move of 4.6173 percent against an eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:screening:o27k}}

Row 28 of Table 2 resolves NVDA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 225.0100 USD to an end close of 217.5500 USD, a move of -3.3154 percent against an eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:screening:o28k}}

Row 29 of Table 2 resolves TSLA over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 339.3000 USD to an end close of 348.7500 USD, a move of 2.7851 percent against an eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:screening:o29k}}

Row 30 of Table 2 resolves SPY over the completed half-open UTC window 2026-08-18T00:00:00Z to 2026-08-29T00:00:00Z, from a prior close of 772.6700 USD to an end close of 769.3500 USD, a move of -0.4297 percent against an eight-percent threshold, with issued probability 0.10 and derived outcome 0. {{claim:screening:o30k}}

Table 3: near misses and the reason each was rejected.

| Population rank | Instrument | Class | Trailing 11-day move | Fitted probability | Rejection reason |
| --- | --- | --- | --- | --- | --- |
| 2 | ChargePoint Holdings (CHPT) | stock | 70.81% | 0.30 | Below the 0.541667 admissibility floor; catalyst discharged on 2026-09-02. |
| 4 | Robinhood Markets (HOOD) | stock | 28.40% | 0.30 | Below the 0.541667 admissibility floor for listed equities. |
| 5 | Strategy (MSTR) | stock | 27.06% | 0.30 | Below the 0.541667 admissibility floor for listed equities. |
| 7 | Novavax (NVAX) | stock | 21.38% | 0.30 | Below the 0.541667 admissibility floor for listed equities. |
| 8 | Polkadot (DOT/USDT) | crypto | 20.66% | 0.70 | Admissible but ranked below the three retained crypto candidates. |
| 17 | Oracle Corporation (ORCL) | stock | 11.76% | 0.30 | Dated issuer catalyst on 2026-09-10, yet below the admissibility floor. |

ChargePoint Holdings ranked second on the metric and was still rejected, because its fitted listed-equity probability of 0.30 sits below the 0.541667 admissibility floor and its earnings catalyst of 2026-09-02 was discharged before the event window opened. {{claim:screening:nm2k}}

Oracle Corporation is the near miss that matters most for selection bias, because it carries the cleanest dated issuer catalyst in the whole screen — first-quarter fiscal 2027 results after the close on 2026-09-10 — and was still rejected on the same floor rather than on any doubt about the catalyst. {{claim:screening:nm1k}}

## What this screen does not establish

The probability map is fitted in-sample on the same 30 resolved observations against which it is scored, so the reported Brier improvement over climatology is an in-sample fit and not an out-of-sample track record. No prospectively issued forecast log exists for this method, and the trailing-move signal is flat to inverted across the low-move cells of the corpus, which is why the class term carries most of the discrimination. No bond cleared the bar: on a uniform eight-percent, eleven-day metric the probability of any investment-grade or sovereign bond meeting the threshold is far below the admissibility floor, so the bond leg of the universe was screened and returned nothing admissible rather than being omitted. Equity closes are anchored on an aggregator rather than a primary exchange feed, and the redistribution classification of both price providers was asserted from their public terms without a separate licence enquiry in this lease. None of this is a recommendation to buy or sell anything, and no price target is stated or implied.
