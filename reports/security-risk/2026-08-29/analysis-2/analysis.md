Asana, Inc. Class A (NYSE: ASAN) has **two-sided** repricing risk: a **0.65 probability** that its adjusted close moves at least **15% in absolute terms** during **2026-09-02T20:00:00Z to 2026-09-04T20:00:00Z**, with the fiscal Q2 2027 earnings-and-guidance reset as the mechanism. {{claim:analysis-2:claim:forecast}}

The security is Asana, Inc. Class A, ticker ASAN on the NYSE, a stock quoted in USD with canonical identifier `stock:ticker:NYSE:ASAN`. {{claim:analysis-2:claim:identity}}

## Current state and catalyst

ASAN's latest regular-market reference was **10.19 USD at 2026-08-28T20:00:02Z** in Yahoo Finance's NYSE-tagged feed; it is used as a stated reference, not described as an exchange-certified close. {{claim:analysis-2:claim:latest-price}}

Asana will release fiscal Q2 2027 results after the U.S. market close on **September 3, 2026**, followed by a webcast at **20:30 UTC**. {{claim:analysis-2:claim:event}}

Asana reported fiscal Q1 2027 revenue of **205.1 million USD**, up **9.5% year over year**, and guided fiscal Q2 revenue to **213–215 million USD** and non-GAAP operating income to **18–20 million USD** as of **May 28, 2026**. {{claim:analysis-2:claim:q1-state}}

Table 1 summarizes those issuer-reported operating reference points.

**Table 1. Asana operating reference points entering fiscal Q2 2027 results, as of 2026-05-28T00:00:00Z.**

| Measure | Reference |
|---|---:|
| Fiscal Q1 2027 revenue | 205.1 million USD |
| Fiscal Q1 2027 year-over-year revenue growth | 9.5% |
| Fiscal Q2 2027 revenue guidance | 213–215 million USD |
| Fiscal Q2 2027 non-GAAP operating-income guidance | 18–20 million USD |

## Magnitude and mechanism

Forward-looking options data indicated an approximately **17%** ASAN move around the **September 3, 2026** earnings release as of **2026-08-27T14:07:00Z**. {{claim:analysis-2:claim:forward-options}}

The September earnings release can create a two-sided repricing through a revenue-and-margin expectation reset, and the corrected **17%** forward options magnitude makes a **15% absolute move** mechanically plausible. {{claim:analysis-2:claim:mechanism}}

Table 2 separates the forward event estimate from the historical reliability evidence.

**Table 2. Options-based event evidence for the September 3 release, source updated 2026-08-27T14:07:00Z.**

| Evidence item | Value | Interpretation |
|---|---:|---|
| Forward September 3 move | approximately 17% | Magnitude signal for the coming event |
| Strong-move threshold | 15% absolute | Forecast outcome boundary |
| Past earnings moves exceeding implied magnitude | 3 of 8 | Options do not fully bound tail risk |

The options evidence supports magnitude but not direction, so neither an upside-only nor a downside-only verdict is justified. {{claim:analysis-2:claim:counter-direction}}

Three of ASAN's past eight earnings moves exceeded their options-implied magnitudes as reported on **August 27, 2026**. {{claim:analysis-2:claim:options-history}}

## Selection and calibration

A **134-candidate** source-identified event method ranked absolute-move probabilities, required the **95th percentile** and at least **1.50 times** a **0.2666666667 base rate**, and admitted ASAN at **percentile 98.6** through the scheduled-earnings driver class. {{claim:analysis-2:claim:selection}}

Table 3 states the selection rule and ASAN's qualifying values.

**Table 3. Publishable selection systematics as of 2026-08-29T14:59:00Z.**

| Field | Value |
|---|---|
| Population | 134 provider-resolved stock, bond-review and crypto event candidates |
| Metric | Calibrated probability of an absolute move of at least 15% |
| Ranking rule | Rank source-identified event candidates by absolute-move probability |
| Admission percentile | at least 95 |
| ASAN percentile | 98.6 |
| Minimum lift | at least 1.50 times the calibrated base rate |
| Base rate | 0.2666666667 |
| ASAN probability | 0.65 |
| Driver class | Scheduled earnings |

Across **30 resolved cases** from **2026-01-16T14:30:00Z to 2026-08-25T00:00:00Z**, the method's **Brier score was 0.1791666667** versus the corpus-climatology benchmark of **0.1955555556**, with a **0.2666666667 base rate**. {{claim:analysis-2:claim:calibration}}

Table 4 carries the complete corpus used to reproduce that score and benchmark.

**Table 4. Thirty source-bound resolved observations for the two-sided 15% absolute-move outcome, resolved through 2026-08-24T13:30:00Z.**

| Obs. | Start | End / resolved at | Pre USD | Post USD | Forecast p | Absolute move | Outcome |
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

The outcome is 1 when the absolute percentage change from the bounded pre-value to post-value is at least 15%, otherwise 0; the benchmark is the outcome mean of the same Table 4 cases.

Observation 01 began at 28.780001 USD at 2026-01-16T14:30:00.000Z and resolved at 25.870001 USD at 2026-01-26T14:30:00.000Z. {{claim:analysis-2:claim:obs-01}} Observation 02 began at 25.870001 USD at 2026-01-26T14:30:00.000Z and resolved at 22.850000 USD at 2026-02-02T14:30:00.000Z. {{claim:analysis-2:claim:obs-02}} Observation 03 began at 22.850000 USD at 2026-02-02T14:30:00.000Z and resolved at 24.020000 USD at 2026-02-09T14:30:00.000Z. {{claim:analysis-2:claim:obs-03}} Observation 04 began at 24.020000 USD at 2026-02-09T14:30:00.000Z and resolved at 22.209999 USD at 2026-02-17T14:30:00.000Z. {{claim:analysis-2:claim:obs-04}} Observation 05 began at 22.209999 USD at 2026-02-17T14:30:00.000Z and resolved at 24.709999 USD at 2026-02-24T14:30:00.000Z. {{claim:analysis-2:claim:obs-05}} Observation 06 began at 24.709999 USD at 2026-02-24T14:30:00.000Z and resolved at 25.299999 USD at 2026-03-03T14:30:00.000Z. {{claim:analysis-2:claim:obs-06}} Observation 07 began at 25.299999 USD at 2026-03-03T14:30:00.000Z and resolved at 25.400000 USD at 2026-03-10T13:30:00.000Z. {{claim:analysis-2:claim:obs-07}} Observation 08 began at 25.400000 USD at 2026-03-10T13:30:00.000Z and resolved at 27.080000 USD at 2026-03-17T13:30:00.000Z. {{claim:analysis-2:claim:obs-08}} Observation 09 began at 27.080000 USD at 2026-03-17T13:30:00.000Z and resolved at 31.830000 USD at 2026-03-24T13:30:00.000Z. {{claim:analysis-2:claim:obs-09}} Observation 10 began at 31.830000 USD at 2026-03-24T13:30:00.000Z and resolved at 27.950001 USD at 2026-03-31T13:30:00.000Z. {{claim:analysis-2:claim:obs-10}} Observation 11 began at 27.950001 USD at 2026-03-31T13:30:00.000Z and resolved at 36.549999 USD at 2026-04-08T13:30:00.000Z. {{claim:analysis-2:claim:obs-11}} Observation 12 began at 36.549999 USD at 2026-04-08T13:30:00.000Z and resolved at 34.410000 USD at 2026-04-15T13:30:00.000Z. {{claim:analysis-2:claim:obs-12}} Observation 13 began at 34.410000 USD at 2026-04-15T13:30:00.000Z and resolved at 39.470001 USD at 2026-04-22T13:30:00.000Z. {{claim:analysis-2:claim:obs-13}} Observation 14 began at 39.470001 USD at 2026-04-22T13:30:00.000Z and resolved at 34.080002 USD at 2026-04-29T13:30:00.000Z. {{claim:analysis-2:claim:obs-14}} Observation 15 began at 34.080002 USD at 2026-04-29T13:30:00.000Z and resolved at 39.689999 USD at 2026-05-06T13:30:00.000Z. {{claim:analysis-2:claim:obs-15}} Observation 16 began at 39.689999 USD at 2026-05-06T13:30:00.000Z and resolved at 40.740002 USD at 2026-05-13T13:30:00.000Z. {{claim:analysis-2:claim:obs-16}} Observation 17 began at 40.740002 USD at 2026-05-13T13:30:00.000Z and resolved at 42.660000 USD at 2026-05-20T13:30:00.000Z. {{claim:analysis-2:claim:obs-17}} Observation 18 began at 42.660000 USD at 2026-05-20T13:30:00.000Z and resolved at 51.400002 USD at 2026-05-28T13:30:00.000Z. {{claim:analysis-2:claim:obs-18}} Observation 19 began at 51.400002 USD at 2026-05-28T13:30:00.000Z and resolved at 43.529999 USD at 2026-06-04T13:30:00.000Z. {{claim:analysis-2:claim:obs-19}} Observation 20 began at 43.529999 USD at 2026-06-04T13:30:00.000Z and resolved at 34.169998 USD at 2026-06-11T13:30:00.000Z. {{claim:analysis-2:claim:obs-20}} Observation 21 began at 34.169998 USD at 2026-06-11T13:30:00.000Z and resolved at 28.230000 USD at 2026-06-18T13:30:00.000Z. {{claim:analysis-2:claim:obs-21}} Observation 22 began at 28.230000 USD at 2026-06-18T13:30:00.000Z and resolved at 27.070000 USD at 2026-06-26T13:30:00.000Z. {{claim:analysis-2:claim:obs-22}} Observation 23 began at 27.070000 USD at 2026-06-26T13:30:00.000Z and resolved at 30.860001 USD at 2026-07-06T13:30:00.000Z. {{claim:analysis-2:claim:obs-23}} Observation 24 began at 30.860001 USD at 2026-07-06T13:30:00.000Z and resolved at 25.959999 USD at 2026-07-13T13:30:00.000Z. {{claim:analysis-2:claim:obs-24}} Observation 25 began at 25.959999 USD at 2026-07-13T13:30:00.000Z and resolved at 22.150000 USD at 2026-07-20T13:30:00.000Z. {{claim:analysis-2:claim:obs-25}} Observation 26 began at 22.150000 USD at 2026-07-20T13:30:00.000Z and resolved at 21.000000 USD at 2026-07-27T13:30:00.000Z. {{claim:analysis-2:claim:obs-26}} Observation 27 began at 21.000000 USD at 2026-07-27T13:30:00.000Z and resolved at 21.530001 USD at 2026-08-03T13:30:00.000Z. {{claim:analysis-2:claim:obs-27}} Observation 28 began at 21.530001 USD at 2026-08-03T13:30:00.000Z and resolved at 23.100000 USD at 2026-08-10T13:30:00.000Z. {{claim:analysis-2:claim:obs-28}} Observation 29 began at 23.100000 USD at 2026-08-10T13:30:00.000Z and resolved at 24.379999 USD at 2026-08-17T13:30:00.000Z. {{claim:analysis-2:claim:obs-29}} Observation 30 began at 24.379999 USD at 2026-08-17T13:30:00.000Z and resolved at 21.570000 USD at 2026-08-24T13:30:00.000Z. {{claim:analysis-2:claim:obs-30}}

## Two-sided case and falsifier

Table 5 gives both directions their due and makes the trigger conditions explicit.

**Table 5. Two-sided earnings repricing map for 2026-09-02T20:00:00Z to 2026-09-04T20:00:00Z.**

| Path | Condition | Price mechanism | Supported magnitude |
|---|---|---|---|
| Higher | Revenue, forward revenue or margin evidence materially exceeds the stated reference path | Expectations reset upward through growth and operating leverage | Absolute move of at least 15% is plausible within the approximately 17% options envelope |
| Lower | Revenue, forward revenue or margin evidence materially misses the stated reference path | Expectations reset downward through weaker growth or profitability | Absolute move of at least 15% is plausible within the approximately 17% options envelope |
| Inside threshold | Disclosures broadly confirm the reference path and the call adds no material revision | Event premium decays without a large fundamental reset | Move remains below 15% absolute |

The strong-move case is falsified if the first adjusted close at or after **2026-09-04T20:00:00Z** is less than **15%** away from the last adjusted close before **2026-09-02T20:00:00Z**. {{claim:analysis-2:claim:falsifier}}

## What it means

The case is carried by three findings: the scheduled September 3 event, the corrected forward **17%** magnitude, and the calibrated **0.65** probability; symmetric direction and imperfect historical options coverage limit confidence. {{claim:analysis-2:claim:conclusion}}

The verdict would change if the event were postponed, the forward event magnitude fell below the 15% boundary before the window, or the released revenue-and-margin path removed the expected reset. The single observable to watch next is the first adjusted close at or after **2026-09-04T20:00:00Z**, measured against the last adjusted close before **2026-09-02T20:00:00Z**. This is a repricing-risk analysis, not a recommendation to buy or sell and not a price target.

## References

1. Asana, Inc. (2026, August 3). *Asana to announce second quarter fiscal year 2027 financial results on Thursday, September 3, 2026*.
2. Investing.com. (2026, August 27). *Asana stock may move 17% on Sept. 3 earnings report* (Bloomberg-compiled options data).
3. Asana, Inc. (2026, May 28). *Asana announces first quarter fiscal 2027 results*.
4. Yahoo Finance. (2026, August 29). *Asana, Inc. (ASAN) daily price data*.
5. Market Intelligence Pulse. (2026, August 29). *Security-risk screening — 2026-08-29*.
6. Yahoo Finance. (2026, August 29). *Planet Labs PBC historical adjusted-close dataset*.
