Opinion (OPN; crypto asset id `opinion`), quoted in USD, faces a **two-sided 0.60 probability** of an **absolute move of at least 15%** from **2026-09-05T00:00:00Z inclusive to 2026-09-12T00:00:00Z exclusive**, carried by newly transferable supply entering a small traded market. {{claim:analysis-3:claim:forecast}}

## Current state and event

Table 1 shows the reference market state and the two published unlock measurements used in the case.

**Table 1. OPN market state and unlock measurements as of 2026-08-29T14:59:00Z.** At 2026-08-29T14:55:00Z, OPN was 0.0535406679548072 USD with market capitalization of 9730174.54124386 USD and rolling volume of 1160674.5446027892 USD. {{claim:analysis-3:claim:current-price}} CoinGecko placed the September 5 unlock at 39.25 million OPN, worth 2.08 million USD and equal to 3.9% of total supply. {{claim:analysis-3:claim:unlock}} Tokenomics.com instead reported 41.3 million OPN and 11.5% of market capitalization, leaving the amount uncertain. {{claim:analysis-3:claim:counter}}

| Measure | Value | Basis |
|---|---:|---|
| OPN reference price | 0.0535406679548072 USD | CoinGecko reference at 2026-08-29T14:55:00Z |
| Market capitalization | 9730174.54124386 USD | CoinGecko reference at 2026-08-29T14:55:00Z |
| Rolling volume | 1160674.5446027892 USD | CoinGecko reference at 2026-08-29T14:55:00Z |
| Unlock estimate A | 39.25 million OPN; 2.08 million USD; 3.9% of total supply | CoinGecko/Tokenomist display |
| Unlock estimate B | 41.3 million OPN; 11.5% of market capitalization | Tokenomics.com |

The mechanism is two-sided: newly transferable tokens can increase marginal sell supply and strain liquidity, while advance positioning, absorption, delayed selling, or a squeeze can produce an upward relief move. {{claim:analysis-3:claim:mechanism}}

The strong-move forecast is falsified if the absolute OPN/USD change is below 15% across the exact seven-day interval; verified cancellation or material postponement of the unlock before the interval invalidates the catalyst premise. {{claim:analysis-3:claim:falsifier}}

## Selection and calibration

The provider-bounded population comprised 134 candidates across stocks, bond review, and crypto, rather than claiming a literal census of every security. {{claim:analysis-3:claim:population}}

The method ranks source-identified event catalysts by absolute-move probability, requires at least the 95th percentile and a minimum 1.50-times lift over the positive 0.2666666667 base rate, and placed OPN at percentile 95.9; over 30 resolved cases from 2026-01-16T14:30:00Z inclusive to 2026-08-25T00:00:00Z exclusive, its Brier score was 0.1791666667 versus a 0.1955555556 corpus-climatology benchmark. {{claim:analysis-3:claim:method}}

Table 2 supplies the complete 30-case calibration corpus. Outcome 1 means an absolute price change of at least 15% across the bounded window; otherwise the outcome is 0.

**Table 2. Resolved calibration corpus as of the window ending 2026-08-25T00:00:00Z.**

| Case | Start | End / resolved at | Pre USD | Post USD | Forecast p | Absolute move | Outcome |
|---:|---|---|---:|---:|---:|---:|---:|
| 01 | 2026-01-16T14:30:00.000Z | 2026-01-26T14:30:00.000Z | 28.780001 | 25.870001 | 0.333333 | 10.111% | 0 |
| 02 | 2026-01-26T14:30:00.000Z | 2026-02-02T14:30:00.000Z | 25.870001 | 22.850000 | 0.375000 | 11.674% | 0 |
| 03 | 2026-02-02T14:30:00.000Z | 2026-02-09T14:30:00.000Z | 22.850000 | 24.020000 | 0.375000 | 5.120% | 0 |
| 04 | 2026-02-09T14:30:00.000Z | 2026-02-17T14:30:00.000Z | 24.020000 | 22.209999 | 0.166667 | 7.535% | 0 |
| 05 | 2026-02-17T14:30:00.000Z | 2026-02-24T14:30:00.000Z | 22.209999 | 24.709999 | 0.333333 | 11.256% | 0 |
| 06 | 2026-02-24T14:30:00.000Z | 2026-03-03T14:30:00.000Z | 24.709999 | 25.299999 | 0.375000 | 2.388% | 0 |
| 07 | 2026-03-03T14:30:00.000Z | 2026-03-10T13:30:00.000Z | 25.299999 | 25.400000 | 0.000000 | 0.395% | 0 |
| 08 | 2026-03-10T13:30:00.000Z | 2026-03-17T13:30:00.000Z | 25.400000 | 27.080000 | 0.000000 | 6.614% | 0 |
| 09 | 2026-03-17T13:30:00.000Z | 2026-03-24T13:30:00.000Z | 27.080000 | 31.830000 | 0.333333 | 17.541% | 1 |
| 10 | 2026-03-24T13:30:00.000Z | 2026-03-31T13:30:00.000Z | 31.830000 | 27.950001 | 0.333333 | 12.190% | 0 |
| 11 | 2026-03-31T13:30:00.000Z | 2026-04-08T13:30:00.000Z | 27.950001 | 36.549999 | 0.375000 | 30.769% | 1 |
| 12 | 2026-04-08T13:30:00.000Z | 2026-04-15T13:30:00.000Z | 36.549999 | 34.410000 | 0.333333 | 5.855% | 0 |
| 13 | 2026-04-15T13:30:00.000Z | 2026-04-22T13:30:00.000Z | 34.410000 | 39.470001 | 0.166667 | 14.705% | 0 |
| 14 | 2026-04-22T13:30:00.000Z | 2026-04-29T13:30:00.000Z | 39.470001 | 34.080002 | 0.375000 | 13.656% | 0 |
| 15 | 2026-04-29T13:30:00.000Z | 2026-05-06T13:30:00.000Z | 34.080002 | 39.689999 | 0.375000 | 16.461% | 1 |
| 16 | 2026-05-06T13:30:00.000Z | 2026-05-13T13:30:00.000Z | 39.689999 | 40.740002 | 0.333333 | 2.646% | 0 |
| 17 | 2026-05-13T13:30:00.000Z | 2026-05-20T13:30:00.000Z | 40.740002 | 42.660000 | 0.000000 | 4.713% | 0 |
| 18 | 2026-05-20T13:30:00.000Z | 2026-05-28T13:30:00.000Z | 42.660000 | 51.400002 | 0.166667 | 20.488% | 1 |
| 19 | 2026-05-28T13:30:00.000Z | 2026-06-04T13:30:00.000Z | 51.400002 | 43.529999 | 0.333333 | 15.311% | 1 |
| 20 | 2026-06-04T13:30:00.000Z | 2026-06-11T13:30:00.000Z | 43.529999 | 34.169998 | 0.333333 | 21.502% | 1 |
| 21 | 2026-06-11T13:30:00.000Z | 2026-06-18T13:30:00.000Z | 34.169998 | 28.230000 | 0.333333 | 17.384% | 1 |
| 22 | 2026-06-18T13:30:00.000Z | 2026-06-26T13:30:00.000Z | 28.230000 | 27.070000 | 0.333333 | 4.109% | 0 |
| 23 | 2026-06-26T13:30:00.000Z | 2026-07-06T13:30:00.000Z | 27.070000 | 30.860001 | 0.166667 | 14.001% | 0 |
| 24 | 2026-07-06T13:30:00.000Z | 2026-07-13T13:30:00.000Z | 30.860001 | 25.959999 | 0.375000 | 15.878% | 1 |
| 25 | 2026-07-13T13:30:00.000Z | 2026-07-20T13:30:00.000Z | 25.959999 | 22.150000 | 0.333333 | 14.676% | 0 |
| 26 | 2026-07-20T13:30:00.000Z | 2026-07-27T13:30:00.000Z | 22.150000 | 21.000000 | 0.375000 | 5.192% | 0 |
| 27 | 2026-07-27T13:30:00.000Z | 2026-08-03T13:30:00.000Z | 21.000000 | 21.530001 | 0.166667 | 2.524% | 0 |
| 28 | 2026-08-03T13:30:00.000Z | 2026-08-10T13:30:00.000Z | 21.530001 | 23.100000 | 0.000000 | 7.292% | 0 |
| 29 | 2026-08-10T13:30:00.000Z | 2026-08-17T13:30:00.000Z | 23.100000 | 24.379999 | 0.333333 | 5.541% | 0 |
| 30 | 2026-08-17T13:30:00.000Z | 2026-08-24T13:30:00.000Z | 24.379999 | 21.570000 | 0.166667 | 11.526% | 0 |

The source-bound cases behind Table 2 are stated explicitly for claim attachment. Observation 01 began at 28.780001 USD and resolved at 25.870001 USD from 2026-01-16T14:30:00.000Z to 2026-01-26T14:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-01}} Observation 02 began at 25.870001 USD and resolved at 22.850000 USD from 2026-01-26T14:30:00.000Z to 2026-02-02T14:30:00.000Z, with issued probability 0.375000 and outcome 0. {{claim:analysis-3:claim:obs-02}} Observation 03 began at 22.850000 USD and resolved at 24.020000 USD from 2026-02-02T14:30:00.000Z to 2026-02-09T14:30:00.000Z, with issued probability 0.375000 and outcome 0. {{claim:analysis-3:claim:obs-03}} Observation 04 began at 24.020000 USD and resolved at 22.209999 USD from 2026-02-09T14:30:00.000Z to 2026-02-17T14:30:00.000Z, with issued probability 0.166667 and outcome 0. {{claim:analysis-3:claim:obs-04}} Observation 05 began at 22.209999 USD and resolved at 24.709999 USD from 2026-02-17T14:30:00.000Z to 2026-02-24T14:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-05}} Observation 06 began at 24.709999 USD and resolved at 25.299999 USD from 2026-02-24T14:30:00.000Z to 2026-03-03T14:30:00.000Z, with issued probability 0.375000 and outcome 0. {{claim:analysis-3:claim:obs-06}} Observation 07 began at 25.299999 USD and resolved at 25.400000 USD from 2026-03-03T14:30:00.000Z to 2026-03-10T13:30:00.000Z, with issued probability 0.000000 and outcome 0. {{claim:analysis-3:claim:obs-07}} Observation 08 began at 25.400000 USD and resolved at 27.080000 USD from 2026-03-10T13:30:00.000Z to 2026-03-17T13:30:00.000Z, with issued probability 0.000000 and outcome 0. {{claim:analysis-3:claim:obs-08}} Observation 09 began at 27.080000 USD and resolved at 31.830000 USD from 2026-03-17T13:30:00.000Z to 2026-03-24T13:30:00.000Z, with issued probability 0.333333 and outcome 1. {{claim:analysis-3:claim:obs-09}} Observation 10 began at 31.830000 USD and resolved at 27.950001 USD from 2026-03-24T13:30:00.000Z to 2026-03-31T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-10}} Observation 11 began at 27.950001 USD and resolved at 36.549999 USD from 2026-03-31T13:30:00.000Z to 2026-04-08T13:30:00.000Z, with issued probability 0.375000 and outcome 1. {{claim:analysis-3:claim:obs-11}} Observation 12 began at 36.549999 USD and resolved at 34.410000 USD from 2026-04-08T13:30:00.000Z to 2026-04-15T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-12}} Observation 13 began at 34.410000 USD and resolved at 39.470001 USD from 2026-04-15T13:30:00.000Z to 2026-04-22T13:30:00.000Z, with issued probability 0.166667 and outcome 0. {{claim:analysis-3:claim:obs-13}} Observation 14 began at 39.470001 USD and resolved at 34.080002 USD from 2026-04-22T13:30:00.000Z to 2026-04-29T13:30:00.000Z, with issued probability 0.375000 and outcome 0. {{claim:analysis-3:claim:obs-14}} Observation 15 began at 34.080002 USD and resolved at 39.689999 USD from 2026-04-29T13:30:00.000Z to 2026-05-06T13:30:00.000Z, with issued probability 0.375000 and outcome 1. {{claim:analysis-3:claim:obs-15}} Observation 16 began at 39.689999 USD and resolved at 40.740002 USD from 2026-05-06T13:30:00.000Z to 2026-05-13T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-16}} Observation 17 began at 40.740002 USD and resolved at 42.660000 USD from 2026-05-13T13:30:00.000Z to 2026-05-20T13:30:00.000Z, with issued probability 0.000000 and outcome 0. {{claim:analysis-3:claim:obs-17}} Observation 18 began at 42.660000 USD and resolved at 51.400002 USD from 2026-05-20T13:30:00.000Z to 2026-05-28T13:30:00.000Z, with issued probability 0.166667 and outcome 1. {{claim:analysis-3:claim:obs-18}} Observation 19 began at 51.400002 USD and resolved at 43.529999 USD from 2026-05-28T13:30:00.000Z to 2026-06-04T13:30:00.000Z, with issued probability 0.333333 and outcome 1. {{claim:analysis-3:claim:obs-19}} Observation 20 began at 43.529999 USD and resolved at 34.169998 USD from 2026-06-04T13:30:00.000Z to 2026-06-11T13:30:00.000Z, with issued probability 0.333333 and outcome 1. {{claim:analysis-3:claim:obs-20}} Observation 21 began at 34.169998 USD and resolved at 28.230000 USD from 2026-06-11T13:30:00.000Z to 2026-06-18T13:30:00.000Z, with issued probability 0.333333 and outcome 1. {{claim:analysis-3:claim:obs-21}} Observation 22 began at 28.230000 USD and resolved at 27.070000 USD from 2026-06-18T13:30:00.000Z to 2026-06-26T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-22}} Observation 23 began at 27.070000 USD and resolved at 30.860001 USD from 2026-06-26T13:30:00.000Z to 2026-07-06T13:30:00.000Z, with issued probability 0.166667 and outcome 0. {{claim:analysis-3:claim:obs-23}} Observation 24 began at 30.860001 USD and resolved at 25.959999 USD from 2026-07-06T13:30:00.000Z to 2026-07-13T13:30:00.000Z, with issued probability 0.375000 and outcome 1. {{claim:analysis-3:claim:obs-24}} Observation 25 began at 25.959999 USD and resolved at 22.150000 USD from 2026-07-13T13:30:00.000Z to 2026-07-20T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-25}} Observation 26 began at 22.150000 USD and resolved at 21.000000 USD from 2026-07-20T13:30:00.000Z to 2026-07-27T13:30:00.000Z, with issued probability 0.375000 and outcome 0. {{claim:analysis-3:claim:obs-26}} Observation 27 began at 21.000000 USD and resolved at 21.530001 USD from 2026-07-27T13:30:00.000Z to 2026-08-03T13:30:00.000Z, with issued probability 0.166667 and outcome 0. {{claim:analysis-3:claim:obs-27}} Observation 28 began at 21.530001 USD and resolved at 23.100000 USD from 2026-08-03T13:30:00.000Z to 2026-08-10T13:30:00.000Z, with issued probability 0.000000 and outcome 0. {{claim:analysis-3:claim:obs-28}} Observation 29 began at 23.100000 USD and resolved at 24.379999 USD from 2026-08-10T13:30:00.000Z to 2026-08-17T13:30:00.000Z, with issued probability 0.333333 and outcome 0. {{claim:analysis-3:claim:obs-29}} Observation 30 began at 24.379999 USD and resolved at 21.570000 USD from 2026-08-17T13:30:00.000Z to 2026-08-24T13:30:00.000Z, with issued probability 0.166667 and outcome 0. {{claim:analysis-3:claim:obs-30}}

## What it means

Three findings carry the case: the unlock date is independently corroborated, either published amount is large enough to matter against OPN's small market scale, and the 30-case Brier score beats its own climatology benchmark. The verdict would change if the unlock were cancelled or materially postponed, or if reliable primary disclosure materially reduced the transferable amount; the source disagreement and the event's advance visibility already cap confidence. The single next observable is OPN/USD's absolute change from the price fixed at the event-window start through the price fixed at its end. {{claim:analysis-3:claim:summary}}

This is a repricing-risk estimate, not a recommendation to buy or sell, and it states no expected price target.
