# Security-risk screening: selection for 2026-09-01

Slot 1 is a two-sided call: probability 0.53 that Useless Coin (USELESS) closes at least 5% from its prior close on any completed UTC day of the horizon that begins 2026-09-03T00:00:00Z and ends 2026-09-13T00:00:00Z {{claim:screening:cf1}}. Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Useless Coin (USELESS), canonical id crypto:id:useless, asset class crypto, quoted in USD, admitted on a structural driver: it sits at the 100th percentile of realised close-to-close move frequency in the screened population, against a corpus base rate of 0.166667. Against it stands the record of quiet days in the same window {{claim:screening:cx1}}.

Slot 2 is a two-sided call: probability 0.44 that Pump.fun (PUMP) closes at least 5% from its prior close on any completed UTC day of the horizon that begins 2026-09-03T00:00:00Z and ends 2026-09-13T00:00:00Z {{claim:screening:cf2}}. Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Pump.fun (PUMP), canonical id crypto:id:pump, asset class crypto, quoted in USD, admitted on a structural driver: it sits at the 97.7273th percentile of realised close-to-close move frequency in the screened population, against a corpus base rate of 0.166667. Against it stands the record of quiet days in the same window {{claim:screening:cx2}}.

Slot 3 is a two-sided call: probability 0.41 that Allora (ALLO) closes at least 5% from its prior close on any completed UTC day of the horizon that begins 2026-09-03T00:00:00Z and ends 2026-09-13T00:00:00Z {{claim:screening:cf3}}. Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Allora (ALLO), canonical id crypto:id:allo, asset class crypto, quoted in USD, admitted on a structural driver: it sits at the 95.4545th percentile of realised close-to-close move frequency in the screened population, against a corpus base rate of 0.166667. Against it stands the record of quiet days in the same window {{claim:screening:cx3}}.

## Selection systematics

The screen ranked 44 US-dollar crypto spot markets on one published metric: the share of completed UTC days whose close differed from the previous completed day's close by at least 5%, measured over the calibration window from 2026-06-01T00:00:00Z to 2026-09-02T00:00:00Z {{claim:screening:cp}}. Ranking is strictly descending in that share, the cut is the 95th percentile of the ranked population, and every selected candidate must carry a probability of at least 1.25 times the corpus base rate of 0.166667 {{claim:screening:cm}}. Over 30 resolved daily observations the method scored a Brier score of 0.126550 against a climatology benchmark of 0.138889, so it improved on simply predicting the base rate. Admissible drivers are a dated scheduled event, a structural condition such as an extreme in realised or implied volatility, positioning, funding or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor; all three selections rest on the structural class. Table 1 lists the selections, Table 2 the resolved observation corpus and Table 3 the near misses below the cut.

Table 1: Selected securities, horizon and forecast envelope.

| Slot | Rank | Asset | Canonical id | Percentile | Qualifying days of 91 | Probability | Base rate | Threshold | Horizon start | Horizon end |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | Useless Coin (USELESS) | crypto:id:useless | 100 | 48 | 0.53 | 0.166667 | 5% | 2026-09-03T00:00:00Z | 2026-09-13T00:00:00Z |
| 2 | 2 | Pump.fun (PUMP) | crypto:id:pump | 97.7273 | 40 | 0.44 | 0.166667 | 5% | 2026-09-03T00:00:00Z | 2026-09-13T00:00:00Z |
| 3 | 3 | Allora (ALLO) | crypto:id:allo | 95.4545 | 37 | 0.41 | 0.166667 | 5% | 2026-09-03T00:00:00Z | 2026-09-13T00:00:00Z |

Table 1 states each slot with its percentile and probability. The uncertainty on each probability is a 95% Wilson interval on the same day counts: slot 1 [0.4259, 0.6268], slot 2 [0.3421, 0.5419], slot 3 [0.3114, 0.5093].

## Resolved observation corpus

The calibration corpus holds 30 resolved daily observations from 6 population members spaced evenly across ranks 4 to 44, each contributing its 5 most recent completed UTC buckets. None of the three selected instruments appears in the corpus, so the calibration result is measured outside the selected set. Every observation is a completed half-open UTC day: bucket start, exclusive bucket end and the prior close used as the pre-value all appear in Table 2, and the outcome is derived from those values rather than asserted. The mean outcome over the corpus is the base rate of 0.166667.

Table 2: Resolved daily observations behind the calibration result.

| Observation | Market | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Threshold | Direction | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| o1 | LIGHTER-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 3.453 | 3.711 | 5% | two-sided | 0.38 | 1 |
| o2 | LIGHTER-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 3.711 | 3.494 | 5% | two-sided | 0.38 | 1 |
| o3 | LIGHTER-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 3.494 | 3.554 | 5% | two-sided | 0.38 | 0 |
| o4 | LIGHTER-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 3.554 | 3.531 | 5% | two-sided | 0.38 | 0 |
| o5 | LIGHTER-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 3.531 | 3.565 | 5% | two-sided | 0.38 | 0 |
| o6 | HYPE-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 82.26 | 84.7 | 5% | two-sided | 0.27 | 0 |
| o7 | HYPE-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 84.7 | 80.92 | 5% | two-sided | 0.27 | 0 |
| o8 | HYPE-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 80.92 | 83.41 | 5% | two-sided | 0.27 | 0 |
| o9 | HYPE-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 83.41 | 80.07 | 5% | two-sided | 0.27 | 0 |
| o10 | HYPE-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 80.07 | 84.2 | 5% | two-sided | 0.27 | 1 |
| o11 | MON-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.028582 | 0.028608 | 5% | two-sided | 0.20 | 0 |
| o12 | MON-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.028608 | 0.027326 | 5% | two-sided | 0.20 | 0 |
| o13 | MON-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.027326 | 0.026706 | 5% | two-sided | 0.20 | 0 |
| o14 | MON-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.026706 | 0.02655 | 5% | two-sided | 0.20 | 0 |
| o15 | MON-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.02655 | 0.026459 | 5% | two-sided | 0.20 | 0 |
| o16 | TAO-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 234.75 | 254.15 | 5% | two-sided | 0.14 | 1 |
| o17 | TAO-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 254.15 | 236.67 | 5% | two-sided | 0.14 | 1 |
| o18 | TAO-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 236.67 | 235.59 | 5% | two-sided | 0.14 | 0 |
| o19 | TAO-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 235.59 | 227.62 | 5% | two-sided | 0.14 | 0 |
| o20 | TAO-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 227.62 | 230.27 | 5% | two-sided | 0.14 | 0 |
| o21 | ETH-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 5% | two-sided | 0.08 | 0 |
| o22 | ETH-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 5% | two-sided | 0.08 | 0 |
| o23 | ETH-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 5% | two-sided | 0.08 | 0 |
| o24 | ETH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 5% | two-sided | 0.08 | 0 |
| o25 | ETH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 5% | two-sided | 0.08 | 0 |
| o26 | USDT-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 1.00003 | 1.00014 | 5% | two-sided | 0.00 | 0 |
| o27 | USDT-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 1.00014 | 0.99999 | 5% | two-sided | 0.00 | 0 |
| o28 | USDT-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.99999 | 1.00004 | 5% | two-sided | 0.00 | 0 |
| o29 | USDT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.00004 | 0.99997 | 5% | two-sided | 0.00 | 0 |
| o30 | USDT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.99997 | 0.99963 | 5% | two-sided | 0.00 | 0 |

Table 2 is reconciled row by row below, so each derived outcome also stands in running text bound to its own source-rooted quantitative claim.

- Row o1 outcome 1 {{claim:screening:c1}}.
- Row o2 outcome 1 {{claim:screening:c2}}.
- Row o3 outcome 0 {{claim:screening:c3}}.
- Row o4 outcome 0 {{claim:screening:c4}}.
- Row o5 outcome 0 {{claim:screening:c5}}.
- Row o6 outcome 0 {{claim:screening:c6}}.
- Row o7 outcome 0 {{claim:screening:c7}}.
- Row o8 outcome 0 {{claim:screening:c8}}.
- Row o9 outcome 0 {{claim:screening:c9}}.
- Row o10 outcome 1 {{claim:screening:c10}}.
- Row o11 outcome 0 {{claim:screening:c11}}.
- Row o12 outcome 0 {{claim:screening:c12}}.
- Row o13 outcome 0 {{claim:screening:c13}}.
- Row o14 outcome 0 {{claim:screening:c14}}.
- Row o15 outcome 0 {{claim:screening:c15}}.
- Row o16 outcome 1 {{claim:screening:c16}}.
- Row o17 outcome 1 {{claim:screening:c17}}.
- Row o18 outcome 0 {{claim:screening:c18}}.
- Row o19 outcome 0 {{claim:screening:c19}}.
- Row o20 outcome 0 {{claim:screening:c20}}.
- Row o21 outcome 0 {{claim:screening:c21}}.
- Row o22 outcome 0 {{claim:screening:c22}}.
- Row o23 outcome 0 {{claim:screening:c23}}.
- Row o24 outcome 0 {{claim:screening:c24}}.
- Row o25 outcome 0 {{claim:screening:c25}}.
- Row o26 outcome 0 {{claim:screening:c26}}.
- Row o27 outcome 0 {{claim:screening:c27}}.
- Row o28 outcome 0 {{claim:screening:c28}}.
- Row o29 outcome 0 {{claim:screening:c29}}.
- Row o30 outcome 0 {{claim:screening:c30}}.

## Near misses and rejections

Ranks 4 to 8 cleared the liquidity floor and carried real repricing frequency but fell below the 95th-percentile cut, so none was admitted. Table 3 records them on the same metric, which is what makes the selection reviewable for bias rather than a list of winners. Everything below rank 8 was rejected on the same rule. Markets below the median-turnover floor of 1,000,000 US dollars per completed bucket were excluded before ranking whatever their volatility, and markets without a complete 92-bucket history over the calibration window were excluded as well {{claim:screening:cn}}.

Table 3: Near misses immediately below the selection cut.

| Rank | Asset | Market | Qualifying days of 91 | Frequency | Percentile | Reason rejected |
| --- | --- | --- | --- | --- | --- | --- |
| 4 | Lighter | LIGHTER-USD | 35 | 0.3846 | 93.1818 | Below the 95th-percentile cut |
| 5 | Billions Network | BILL-USD | 34 | 0.3736 | 90.9091 | Below the 95th-percentile cut |
| 6 | Worldcoin | WLD-USD | 33 | 0.3626 | 88.6364 | Below the 95th-percentile cut |
| 7 | Fartcoin | FARTCOIN-USD | 32 | 0.3516 | 86.3636 | Below the 95th-percentile cut |
| 8 | Zcash | ZEC-USD | 29 | 0.3187 | 84.0909 | Below the 95th-percentile cut |

Table 3 shows how close the cut is: the metric declines smoothly across the ranking, so the boundary between rank 3 and rank 4 is a threshold decision and not a gap in the data.

## Scope and limits

This is a screen, not a recommendation. It carries no price target and no view on direction. The population is provider-limited: it covers US-dollar crypto spot markets on one venue and does not cover equities or bonds, so it must not be read as a global multi-asset screen. The declared gaps state that limitation and the unsettled redistribution status of the market-data sources.
