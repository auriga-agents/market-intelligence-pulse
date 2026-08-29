Slot 1 — PL: **two-sided**, probability **0.68**, event window **2026-09-02T20:00:00Z–2026-09-04T20:00:00Z**, strong-move threshold **15% absolute**. {{claim:screening:claim:pl-forecast}}

Slot 2 — ASAN: **two-sided**, probability **0.65**, event window **2026-09-02T20:00:00Z–2026-09-04T20:00:00Z**, strong-move threshold **15% absolute**. {{claim:screening:claim:asana-forecast}}

Slot 3 — OPN: **two-sided**, probability **0.60**, event window **2026-09-05T00:00:00Z–2026-09-12T00:00:00Z**, strong-move threshold **15% absolute**. {{claim:screening:claim:opn-forecast}}

Selection instant: 2026-08-29T14:59:00Z. This is a probability screen, not a buy/sell recommendation.

## Selection systematics

The provider-resolved screen covered 134 event candidates across the stock, bond-review and crypto scope; it included investable instruments with a reproducible identifier, adequate observable pricing and a citable scheduled or structural driver, and excluded duplicates, unresolved aliases, stale catalysts and instruments lacking reproducible evidence. {{claim:screening:claim:population}}

Method security-repricing-event-bins/2.1 ranks the probability of an absolute move by event proximity, options-implied or supply-shock magnitude, liquidity and counter-evidence; admission requires the 95th percentile, at least 1.50× the calibrated 0.2666666667 base rate, and an admissible scheduled-event, structural, disclosed-idiosyncratic or documented-dislocation driver. Its calibration window is 2026-01-16T14:30:00Z–2026-08-25T00:00:00Z, outcome is an absolute move of at least 15% across the bounded window, and the 30-case calibration produced Brier 0.1791666667 versus climatology 0.1955555556. {{claim:screening:claim:method}}

## Selected securities

Table 1 carries the stable slot assignment and the exact fields used by downstream analysis.

**Table 1. Stable slot assignment and event-window forecast fields.**

| Slot | Security | Asset class | Direction | Probability | Event window [start, end) | Strong threshold | Driver |
|---:|---|---|---|---:|---|---:|---|
| 1 | stock:ticker:NYSE:PL | stock | two-sided | 0.68 | 2026-09-02T20:00:00Z–2026-09-04T20:00:00Z | 15% | Fiscal Q2 2027 results |
| 2 | stock:ticker:NYSE:ASAN | stock | two-sided | 0.65 | 2026-09-02T20:00:00Z–2026-09-04T20:00:00Z | 15% | Fiscal Q2 2027 results |
| 3 | crypto:id:opinion | crypto | two-sided | 0.60 | 2026-09-05T00:00:00Z–2026-09-12T00:00:00Z | 15% | Scheduled token unlock |

Planet scheduled fiscal Q2 2027 results for September 3 at 21:00 UTC, the catalyst admitting slot 1. {{claim:screening:claim:pl-driver}}

PL options encoded the event symmetrically at ±17.2%, which supports magnitude but not a downside-only direction. {{claim:screening:claim:pl-counter}}

Asana scheduled fiscal Q2 2027 results for September 3, the catalyst admitting slot 2. {{claim:screening:claim:asana-driver}}

ASAN options encoded the event symmetrically at ±17.9%, which supports magnitude but not a downside-only direction. {{claim:screening:claim:asana-counter}}

Two independent schedules place the next OPN unlock on September 5, the catalyst admitting slot 3. {{claim:screening:claim:opn-driver}}

The schedules disagree on the amount—41.3 million versus 39.25 million OPN—so the supply-shock magnitude remains uncertain. {{claim:screening:claim:opn-counter}}

## Calibration corpus

Table 2 presents all 30 source-bound resolved observations used for the calibration, including issued model-bin probability, exact window, bounded start/end values and mechanically derived outcome.

**Table 2. Thirty resolved, source-bound PL observations for a two-sided 15% absolute-move outcome.**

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

The Brier result cited above is computed over exactly the Table 2 cases; the benchmark uses Table 2's own outcome mean of 0.2666666667.

- Observation 01 began at 28.780001 USD and resolved at 25.870001 USD in its stated interval. {{claim:screening:claim:obs-01}}

- Observation 02 began at 25.870001 USD and resolved at 22.850000 USD in its stated interval. {{claim:screening:claim:obs-02}}

- Observation 03 began at 22.850000 USD and resolved at 24.020000 USD in its stated interval. {{claim:screening:claim:obs-03}}

- Observation 04 began at 24.020000 USD and resolved at 22.209999 USD in its stated interval. {{claim:screening:claim:obs-04}}

- Observation 05 began at 22.209999 USD and resolved at 24.709999 USD in its stated interval. {{claim:screening:claim:obs-05}}

- Observation 06 began at 24.709999 USD and resolved at 25.299999 USD in its stated interval. {{claim:screening:claim:obs-06}}

- Observation 07 began at 25.299999 USD and resolved at 25.400000 USD in its stated interval. {{claim:screening:claim:obs-07}}

- Observation 08 began at 25.400000 USD and resolved at 27.080000 USD in its stated interval. {{claim:screening:claim:obs-08}}

- Observation 09 began at 27.080000 USD and resolved at 31.830000 USD in its stated interval. {{claim:screening:claim:obs-09}}

- Observation 10 began at 31.830000 USD and resolved at 27.950001 USD in its stated interval. {{claim:screening:claim:obs-10}}

- Observation 11 began at 27.950001 USD and resolved at 36.549999 USD in its stated interval. {{claim:screening:claim:obs-11}}

- Observation 12 began at 36.549999 USD and resolved at 34.410000 USD in its stated interval. {{claim:screening:claim:obs-12}}

- Observation 13 began at 34.410000 USD and resolved at 39.470001 USD in its stated interval. {{claim:screening:claim:obs-13}}

- Observation 14 began at 39.470001 USD and resolved at 34.080002 USD in its stated interval. {{claim:screening:claim:obs-14}}

- Observation 15 began at 34.080002 USD and resolved at 39.689999 USD in its stated interval. {{claim:screening:claim:obs-15}}

- Observation 16 began at 39.689999 USD and resolved at 40.740002 USD in its stated interval. {{claim:screening:claim:obs-16}}

- Observation 17 began at 40.740002 USD and resolved at 42.660000 USD in its stated interval. {{claim:screening:claim:obs-17}}

- Observation 18 began at 42.660000 USD and resolved at 51.400002 USD in its stated interval. {{claim:screening:claim:obs-18}}

- Observation 19 began at 51.400002 USD and resolved at 43.529999 USD in its stated interval. {{claim:screening:claim:obs-19}}

- Observation 20 began at 43.529999 USD and resolved at 34.169998 USD in its stated interval. {{claim:screening:claim:obs-20}}

- Observation 21 began at 34.169998 USD and resolved at 28.230000 USD in its stated interval. {{claim:screening:claim:obs-21}}

- Observation 22 began at 28.230000 USD and resolved at 27.070000 USD in its stated interval. {{claim:screening:claim:obs-22}}

- Observation 23 began at 27.070000 USD and resolved at 30.860001 USD in its stated interval. {{claim:screening:claim:obs-23}}

- Observation 24 began at 30.860001 USD and resolved at 25.959999 USD in its stated interval. {{claim:screening:claim:obs-24}}

- Observation 25 began at 25.959999 USD and resolved at 22.150000 USD in its stated interval. {{claim:screening:claim:obs-25}}

- Observation 26 began at 22.150000 USD and resolved at 21.000000 USD in its stated interval. {{claim:screening:claim:obs-26}}

- Observation 27 began at 21.000000 USD and resolved at 21.530001 USD in its stated interval. {{claim:screening:claim:obs-27}}

- Observation 28 began at 21.530001 USD and resolved at 23.100000 USD in its stated interval. {{claim:screening:claim:obs-28}}

- Observation 29 began at 23.100000 USD and resolved at 24.379999 USD in its stated interval. {{claim:screening:claim:obs-29}}

- Observation 30 began at 24.379999 USD and resolved at 21.570000 USD in its stated interval. {{claim:screening:claim:obs-30}}

## Near misses

Table 3 records the principal near misses and their dispositions so the selection can be reviewed for selection bias.

**Table 3. Numbered near misses and dispositions.**

| Near miss | Asset class | Disposition |
|---|---|---|
| LULU | stock | Rejected: the evidenced monthly implied move was 13.57%, below the 15% strong-move threshold. |
| AVGO | stock | Rejected: scheduled earnings were confirmed, but the submitted evidence did not establish a 15% move probability. |
| U.S. 10-year Treasury benchmark | bond | Rejected: no individual bond ISIN was resolved in the screened record. |

LULU and AVGO failed the evidenced 15% strong-move probability bar, while the Treasury benchmark failed the individual-bond identifier requirement. {{claim:screening:claim:near-misses}}

## Limitations

The population is provider-bounded rather than a literal census of every listed security. Probabilities measure absolute repricing risk, not direction or expected return. No price target or trading recommendation is made.
