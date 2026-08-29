Planet Labs PBC Class A has a **two-sided 0.68 probability**, with an **80% uncertainty interval of 0.52–0.79**, of an absolute adjusted-close move of at least **15%** during **2026-09-02T20:00:00Z–2026-09-04T20:00:00Z**, because fiscal second-quarter 2027 results can reset growth, contract-conversion and margin expectations. {{claim:analysis-1:claim:forecast}}

The security is Planet Labs PBC Class A, ticker **PL on the NYSE**, a **USD-quoted stock** with canonical identifier **stock:ticker:NYSE:PL**. {{claim:analysis-1:claim:identity}}

## Current state and event evidence

The latest source-bounded adjusted close was **21.570000 USD at 2026-08-24T13:30:00.000Z**; this explicitly dated level is not presented as a current-session close. {{claim:analysis-1:claim:state}}

Planet scheduled its fiscal second-quarter 2027 earnings call for **September 3, 2026 at 21:00 UTC**. {{claim:analysis-1:claim:driver}}

The announced September 3 earnings row showed a **17.1% implied straddle as of 2026-08-29T17:26:38Z**. {{claim:analysis-1:claim:options}}

Table 1 consolidates the dated state, catalyst and forward magnitude evidence.

**Table 1. Planet Labs state and event evidence, as of 2026-08-29T17:26:38Z except where an earlier instant is stated.**

| Measure | Value | Exact as-of |
|---|---:|---|
| Latest source-bounded adjusted close | 21.570000 USD | 2026-08-24T13:30:00.000Z |
| Fiscal Q2 2027 earnings call | 21:00 UTC | 2026-09-03 |
| Announced-event implied straddle | 17.1% | 2026-08-29T17:26:38Z |
| Strong-move threshold | 15% absolute | 2026-09-02T20:00:00Z–2026-09-04T20:00:00Z |

## Why this case cleared the screen

The provider-resolved population contained **134 stock, bond-review and crypto candidates**; the event-driven method ranked calibrated absolute-move probabilities, required at least the **95th percentile** and **1.50 times** the positive **0.2666666667 base rate**, and admitted PL through the scheduled-earnings driver class. {{claim:analysis-1:claim:method}}

Across **30 resolved cases** inside **2026-01-16T14:30:00Z–2026-08-25T00:00:00Z**, the **Brier score was 0.1791666667**, better than the corpus-climatology benchmark of **0.1955555556**, and the same corpus's outcome mean was the **0.2666666667 base rate**. {{claim:analysis-1:claim:calibration}}

Table 2 lists the full source-bounded corpus used for those calibration figures; outcome 1 means the absolute move from the bounded pre-value to post-value was at least 15%.

**Table 2. Thirty PL adjusted-close observations used for calibration, resolving through 2026-08-24T13:30:00.000Z.**

| Obs. | Window start | Window end / resolved at | Pre USD | Post USD | Forecast p | Outcome |
|---:|---|---|---:|---:|---:|---:|
| 01 | 2026-01-16T14:30:00.000Z | 2026-01-26T14:30:00.000Z | 28.780001 | 25.870001 | 0.333333 | 0 |
| 02 | 2026-01-26T14:30:00.000Z | 2026-02-02T14:30:00.000Z | 25.870001 | 22.850000 | 0.375000 | 0 |
| 03 | 2026-02-02T14:30:00.000Z | 2026-02-09T14:30:00.000Z | 22.850000 | 24.020000 | 0.375000 | 0 |
| 04 | 2026-02-09T14:30:00.000Z | 2026-02-17T14:30:00.000Z | 24.020000 | 22.209999 | 0.166667 | 0 |
| 05 | 2026-02-17T14:30:00.000Z | 2026-02-24T14:30:00.000Z | 22.209999 | 24.709999 | 0.333333 | 0 |
| 06 | 2026-02-24T14:30:00.000Z | 2026-03-03T14:30:00.000Z | 24.709999 | 25.299999 | 0.375000 | 0 |
| 07 | 2026-03-03T14:30:00.000Z | 2026-03-10T13:30:00.000Z | 25.299999 | 25.400000 | 0.000000 | 0 |
| 08 | 2026-03-10T13:30:00.000Z | 2026-03-17T13:30:00.000Z | 25.400000 | 27.080000 | 0.000000 | 0 |
| 09 | 2026-03-17T13:30:00.000Z | 2026-03-24T13:30:00.000Z | 27.080000 | 31.830000 | 0.333333 | 1 |
| 10 | 2026-03-24T13:30:00.000Z | 2026-03-31T13:30:00.000Z | 31.830000 | 27.950001 | 0.333333 | 0 |
| 11 | 2026-03-31T13:30:00.000Z | 2026-04-08T13:30:00.000Z | 27.950001 | 36.549999 | 0.375000 | 1 |
| 12 | 2026-04-08T13:30:00.000Z | 2026-04-15T13:30:00.000Z | 36.549999 | 34.410000 | 0.333333 | 0 |
| 13 | 2026-04-15T13:30:00.000Z | 2026-04-22T13:30:00.000Z | 34.410000 | 39.470001 | 0.166667 | 0 |
| 14 | 2026-04-22T13:30:00.000Z | 2026-04-29T13:30:00.000Z | 39.470001 | 34.080002 | 0.375000 | 0 |
| 15 | 2026-04-29T13:30:00.000Z | 2026-05-06T13:30:00.000Z | 34.080002 | 39.689999 | 0.375000 | 1 |
| 16 | 2026-05-06T13:30:00.000Z | 2026-05-13T13:30:00.000Z | 39.689999 | 40.740002 | 0.333333 | 0 |
| 17 | 2026-05-13T13:30:00.000Z | 2026-05-20T13:30:00.000Z | 40.740002 | 42.660000 | 0.000000 | 0 |
| 18 | 2026-05-20T13:30:00.000Z | 2026-05-28T13:30:00.000Z | 42.660000 | 51.400002 | 0.166667 | 1 |
| 19 | 2026-05-28T13:30:00.000Z | 2026-06-04T13:30:00.000Z | 51.400002 | 43.529999 | 0.333333 | 1 |
| 20 | 2026-06-04T13:30:00.000Z | 2026-06-11T13:30:00.000Z | 43.529999 | 34.169998 | 0.333333 | 1 |
| 21 | 2026-06-11T13:30:00.000Z | 2026-06-18T13:30:00.000Z | 34.169998 | 28.230000 | 0.333333 | 1 |
| 22 | 2026-06-18T13:30:00.000Z | 2026-06-26T13:30:00.000Z | 28.230000 | 27.070000 | 0.333333 | 0 |
| 23 | 2026-06-26T13:30:00.000Z | 2026-07-06T13:30:00.000Z | 27.070000 | 30.860001 | 0.166667 | 0 |
| 24 | 2026-07-06T13:30:00.000Z | 2026-07-13T13:30:00.000Z | 30.860001 | 25.959999 | 0.375000 | 1 |
| 25 | 2026-07-13T13:30:00.000Z | 2026-07-20T13:30:00.000Z | 25.959999 | 22.150000 | 0.333333 | 0 |
| 26 | 2026-07-20T13:30:00.000Z | 2026-07-27T13:30:00.000Z | 22.150000 | 21.000000 | 0.375000 | 0 |
| 27 | 2026-07-27T13:30:00.000Z | 2026-08-03T13:30:00.000Z | 21.000000 | 21.530001 | 0.166667 | 0 |
| 28 | 2026-08-03T13:30:00.000Z | 2026-08-10T13:30:00.000Z | 21.530001 | 23.100000 | 0.000000 | 0 |
| 29 | 2026-08-10T13:30:00.000Z | 2026-08-17T13:30:00.000Z | 23.100000 | 24.379999 | 0.333333 | 0 |
| 30 | 2026-08-17T13:30:00.000Z | 2026-08-24T13:30:00.000Z | 24.379999 | 21.570000 | 0.166667 | 0 |

For citation clarity, the exact Table 2 observations are stated below. Observation 01 began at 28.780001 USD at 2026-01-16T14:30:00.000Z and resolved at 25.870001 USD at 2026-01-26T14:30:00.000Z. {{claim:analysis-1:claim:obs-01}} Observation 02 began at 25.870001 USD at 2026-01-26T14:30:00.000Z and resolved at 22.850000 USD at 2026-02-02T14:30:00.000Z. {{claim:analysis-1:claim:obs-02}} Observation 03 began at 22.850000 USD at 2026-02-02T14:30:00.000Z and resolved at 24.020000 USD at 2026-02-09T14:30:00.000Z. {{claim:analysis-1:claim:obs-03}} Observation 04 began at 24.020000 USD at 2026-02-09T14:30:00.000Z and resolved at 22.209999 USD at 2026-02-17T14:30:00.000Z. {{claim:analysis-1:claim:obs-04}} Observation 05 began at 22.209999 USD at 2026-02-17T14:30:00.000Z and resolved at 24.709999 USD at 2026-02-24T14:30:00.000Z. {{claim:analysis-1:claim:obs-05}} Observation 06 began at 24.709999 USD at 2026-02-24T14:30:00.000Z and resolved at 25.299999 USD at 2026-03-03T14:30:00.000Z. {{claim:analysis-1:claim:obs-06}} Observation 07 began at 25.299999 USD at 2026-03-03T14:30:00.000Z and resolved at 25.400000 USD at 2026-03-10T13:30:00.000Z. {{claim:analysis-1:claim:obs-07}} Observation 08 began at 25.400000 USD at 2026-03-10T13:30:00.000Z and resolved at 27.080000 USD at 2026-03-17T13:30:00.000Z. {{claim:analysis-1:claim:obs-08}} Observation 09 began at 27.080000 USD at 2026-03-17T13:30:00.000Z and resolved at 31.830000 USD at 2026-03-24T13:30:00.000Z. {{claim:analysis-1:claim:obs-09}} Observation 10 began at 31.830000 USD at 2026-03-24T13:30:00.000Z and resolved at 27.950001 USD at 2026-03-31T13:30:00.000Z. {{claim:analysis-1:claim:obs-10}} Observation 11 began at 27.950001 USD at 2026-03-31T13:30:00.000Z and resolved at 36.549999 USD at 2026-04-08T13:30:00.000Z. {{claim:analysis-1:claim:obs-11}} Observation 12 began at 36.549999 USD at 2026-04-08T13:30:00.000Z and resolved at 34.410000 USD at 2026-04-15T13:30:00.000Z. {{claim:analysis-1:claim:obs-12}} Observation 13 began at 34.410000 USD at 2026-04-15T13:30:00.000Z and resolved at 39.470001 USD at 2026-04-22T13:30:00.000Z. {{claim:analysis-1:claim:obs-13}} Observation 14 began at 39.470001 USD at 2026-04-22T13:30:00.000Z and resolved at 34.080002 USD at 2026-04-29T13:30:00.000Z. {{claim:analysis-1:claim:obs-14}} Observation 15 began at 34.080002 USD at 2026-04-29T13:30:00.000Z and resolved at 39.689999 USD at 2026-05-06T13:30:00.000Z. {{claim:analysis-1:claim:obs-15}} Observation 16 began at 39.689999 USD at 2026-05-06T13:30:00.000Z and resolved at 40.740002 USD at 2026-05-13T13:30:00.000Z. {{claim:analysis-1:claim:obs-16}} Observation 17 began at 40.740002 USD at 2026-05-13T13:30:00.000Z and resolved at 42.660000 USD at 2026-05-20T13:30:00.000Z. {{claim:analysis-1:claim:obs-17}} Observation 18 began at 42.660000 USD at 2026-05-20T13:30:00.000Z and resolved at 51.400002 USD at 2026-05-28T13:30:00.000Z. {{claim:analysis-1:claim:obs-18}} Observation 19 began at 51.400002 USD at 2026-05-28T13:30:00.000Z and resolved at 43.529999 USD at 2026-06-04T13:30:00.000Z. {{claim:analysis-1:claim:obs-19}} Observation 20 began at 43.529999 USD at 2026-06-04T13:30:00.000Z and resolved at 34.169998 USD at 2026-06-11T13:30:00.000Z. {{claim:analysis-1:claim:obs-20}} Observation 21 began at 34.169998 USD at 2026-06-11T13:30:00.000Z and resolved at 28.230000 USD at 2026-06-18T13:30:00.000Z. {{claim:analysis-1:claim:obs-21}} Observation 22 began at 28.230000 USD at 2026-06-18T13:30:00.000Z and resolved at 27.070000 USD at 2026-06-26T13:30:00.000Z. {{claim:analysis-1:claim:obs-22}} Observation 23 began at 27.070000 USD at 2026-06-26T13:30:00.000Z and resolved at 30.860001 USD at 2026-07-06T13:30:00.000Z. {{claim:analysis-1:claim:obs-23}} Observation 24 began at 30.860001 USD at 2026-07-06T13:30:00.000Z and resolved at 25.959999 USD at 2026-07-13T13:30:00.000Z. {{claim:analysis-1:claim:obs-24}} Observation 25 began at 25.959999 USD at 2026-07-13T13:30:00.000Z and resolved at 22.150000 USD at 2026-07-20T13:30:00.000Z. {{claim:analysis-1:claim:obs-25}} Observation 26 began at 22.150000 USD at 2026-07-20T13:30:00.000Z and resolved at 21.000000 USD at 2026-07-27T13:30:00.000Z. {{claim:analysis-1:claim:obs-26}} Observation 27 began at 21.000000 USD at 2026-07-27T13:30:00.000Z and resolved at 21.530001 USD at 2026-08-03T13:30:00.000Z. {{claim:analysis-1:claim:obs-27}} Observation 28 began at 21.530001 USD at 2026-08-03T13:30:00.000Z and resolved at 23.100000 USD at 2026-08-10T13:30:00.000Z. {{claim:analysis-1:claim:obs-28}} Observation 29 began at 23.100000 USD at 2026-08-10T13:30:00.000Z and resolved at 24.379999 USD at 2026-08-17T13:30:00.000Z. {{claim:analysis-1:claim:obs-29}} Observation 30 began at 24.379999 USD at 2026-08-17T13:30:00.000Z and resolved at 21.570000 USD at 2026-08-24T13:30:00.000Z. {{claim:analysis-1:claim:obs-30}}

## Mechanism, counter-case and falsifier

A material earnings or guidance surprise can revise growth, contract-conversion and margin expectations in either direction, and the **17.1%** implied straddle supports a plausible magnitude above the **15%** threshold. {{claim:analysis-1:claim:mechanism}}

The contrary case is equally explicit: the symmetric, time-sensitive options reading supplies no directional edge and does not guarantee a realized move of at least **15%**; results close to expectations or offsetting guidance could keep the move below threshold. {{claim:analysis-1:claim:counter}}

The forecast is falsified if the absolute adjusted-close change from the last close before **2026-09-02T20:00:00Z** to the first close at or after **2026-09-04T20:00:00Z** is below **15%**. {{claim:analysis-1:claim:falsifier}}

## What it means

Three findings carry the case: a dated earnings catalyst sits inside the event interval, options price a symmetric **17.1%** magnitude above the **15%** threshold, and the stated **0.68** probability is licensed by a **0.1791666667** Brier score that beats the **0.1955555556** benchmark. The verdict would weaken if the implied straddle fell materially below 15% before the event or if the earnings timing changed. The single observable to watch next is the first adjusted close at or after **2026-09-04T20:00:00Z** relative to the last close before **2026-09-02T20:00:00Z**.

This is a repricing-risk analysis, not a recommendation to buy or sell and not a price target.
