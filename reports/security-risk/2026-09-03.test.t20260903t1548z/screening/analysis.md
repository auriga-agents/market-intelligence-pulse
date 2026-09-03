# Security screening — three selections for 2026-09-03

The first selection is COIN, direction two-sided, probability 0.61, over the dated horizon 2026-09-04 to 2026-10-04, at a threshold of 8%. Rise and fall are unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method, so only the magnitude of the move is forecast. The instrument is Coinbase Global, Inc. Class A (stock:ticker:XNAS:COIN, USD), asset class stock, admitted on a structural condition: an unsettled crypto price regime feeding directly into exchange transaction revenue. Its percentile in the screened population is 98.59 and the corpus base rate is 0.3666666667 {{claim:screening:c-forecast-coin}}.

The second selection is MU, direction two-sided, probability 0.59, over the dated horizon 2026-09-04 to 2026-10-04, at a threshold of 8%. Rise and fall are unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method, so only the magnitude of the move is forecast. The instrument is Micron Technology, Inc. (stock:ticker:XNAS:MU, USD), asset class stock, admitted on a scheduled event with a known date: quarterly results on 30 September 2026. Its percentile in the screened population is 97.18 and the corpus base rate is 0.3666666667 {{claim:screening:c-forecast-mu}}.

The third selection is MSTR, direction two-sided, probability 0.57, over the dated horizon 2026-09-04 to 2026-10-04, at a threshold of 8%. Rise and fall are unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method, so only the magnitude of the move is forecast. The instrument is MicroStrategy Incorporated (stock:ticker:XNAS:MSTR, USD), asset class stock, admitted on a structural condition: an unsettled crypto price regime transmitted through a balance sheet whose equity price tracks the Bitcoin reference rate. Its percentile in the screened population is 95.77 and the corpus base rate is 0.3666666667 {{claim:screening:c-forecast-mstr}}.

## Selection systematics

The screened population is a provider-limited watchlist of 71 instruments with complete daily close histories through the 2 September 2026 session: 69 US-listed equities plus the Bitcoin and Ether US-dollar reference rates. It is not a full global census, and no bond cleared the metric because the eight-percent ten-session bar is not attainable for a coupon bond {{claim:screening:c-population}}. The metric is the overlap-free realised frequency of absolute ten-session close-to-close moves of at least 8% over the trailing 500 sessions; candidates are ranked on that frequency in descending order, admitted only at or above the 95th percentile, only when the frequency reaches at least 1.25 times the corpus base rate of 0.3666666667, and only when a repricing driver can be cited from a retrievable source. The admissible driver classes are a scheduled event with a known date, a structural condition such as a volatility, positioning or liquidity extreme, a disclosed idiosyncratic condition, and a documented dislocation from a stated fundamental anchor. On a 30-window calibration corpus spanning 2026-07-01 to 2026-09-03 the estimator scored 0.2270066667 against a climatology benchmark of 0.2322222222, so it beats climatology on its own corpus {{claim:screening:c-method}}. The minimum lift is 1.25 and the resulting probability floor is 0.4583333333. Every current direction is two-sided; rise and fall stay unlicensed until an out-of-sample, overlap-corrected directional calibration is installed.

## Drivers

Micron Technology is scheduled to report quarterly results on 30 September 2026, inside the horizon, which is a dated catalyst rather than a volatility argument {{claim:screening:c-mu-earnings}}. The Bitcoin US-dollar reference rate moved from 64,625.40 dollars on 18 August 2026 to 78,126.63 dollars on 21 August 2026, a rise of roughly a fifth, and stood at 77,330.23 dollars on 2 September 2026; that unsettled level is the structural condition behind the Coinbase selection {{claim:screening:c-crypto-regime}}. MicroStrategy is admitted on the same crypto regime read through its balance sheet, and that dependence on a shared driver is stated in its counter-evidence.

## Near misses

Table 1 records the five candidates ranked immediately below the three selections. They were rejected because they fall below the 95th-percentile cut, not because their drivers were examined and dismissed; recording them is what makes the selection bias of this screen reviewable.

Table 1: Near-miss candidates ranked immediately below the admitted three.

| Candidate | Trailing frequency | Probability floor | Rejection reason |
| --- | --- | --- | --- |
| SMCI | 0.57 | 0.4583333333 | below the 95th percentile of the screened population |
| ARM | 0.51 | 0.4583333333 | below the 95th percentile of the screened population |
| MARA | 0.49 | 0.4583333333 | below the 95th percentile of the screened population |
| PLTR | 0.49 | 0.4583333333 | below the 95th percentile of the screened population |
| INTC | 0.43 | 0.4583333333 | below the 95th percentile of the screened population |

## Calibration corpus

Table 2 carries the 30 resolved observations behind the calibration: the two most recent non-overlapping ten-session windows for each of the fifteen highest-ranked exchange-listed equities in the screened population. Each row states the observation identifier, the instrument, the half-open observation window, the prior close used as the pre-value, the window-end value, the issued probability and the resolved outcome. Every outcome is derived by comparing the absolute close-to-close change, multiplied by one hundred, against the pre-value multiplied by the eight-percent threshold; equality counts as a hit.

Table 2: Resolved observation corpus, the two most recent non-overlapping ten-session windows for each of the fifteen highest-ranked exchange-listed equities.

| Observation | Instrument | Window start (UTC) | Window end (UTC) | Prior close | Window-end value | Probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| screening:o1 | COIN | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 160.20 | 174.96 | 0.55 | 1 |
| screening:o2 | COIN | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 149.89 | 160.20 | 0.56 | 0 |
| screening:o3 | MU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 937.11 | 956.08 | 0.57 | 0 |
| screening:o4 | MU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 893.19 | 937.11 | 0.58 | 0 |
| screening:o5 | MSTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 104.25 | 123.19 | 0.49 | 1 |
| screening:o6 | MSTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 98.37 | 104.25 | 0.50 | 0 |
| screening:o7 | SMCI | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 36.58 | 37.00 | 0.57 | 0 |
| screening:o8 | SMCI | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 30.32 | 36.58 | 0.56 | 1 |
| screening:o9 | ARM | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 249.34 | 234.86 | 0.49 | 0 |
| screening:o10 | ARM | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 274.58 | 249.34 | 0.48 | 1 |
| screening:o11 | MARA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 9.65 | 10.47 | 0.59 | 1 |
| screening:o12 | MARA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 11.24 | 9.65 | 0.58 | 1 |
| screening:o13 | PLTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 175.19 | 169.46 | 0.57 | 0 |
| screening:o14 | PLTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 158.43 | 175.19 | 0.58 | 1 |
| screening:o15 | INTC | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 92.80 | 90.05 | 0.41 | 0 |
| screening:o16 | INTC | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 101.06 | 92.80 | 0.42 | 1 |
| screening:o17 | TSLA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 351.12 | 357.01 | 0.45 | 0 |
| screening:o18 | TSLA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 321.55 | 351.12 | 0.46 | 1 |
| screening:o19 | LULU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 119.45 | 120.07 | 0.31 | 0 |
| screening:o20 | LULU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 123.51 | 119.45 | 0.31 | 0 |
| screening:o21 | ORCL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 143.81 | 145.75 | 0.51 | 0 |
| screening:o22 | ORCL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 144.39 | 143.81 | 0.52 | 0 |
| screening:o23 | DOCU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 62.11 | 65.39 | 0.39 | 0 |
| screening:o24 | DOCU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 57.49 | 62.11 | 0.40 | 1 |
| screening:o25 | SNOW | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 325.01 | 305.84 | 0.35 | 0 |
| screening:o26 | SNOW | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 316.84 | 325.01 | 0.35 | 0 |
| screening:o27 | AMD | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 466.42 | 457.06 | 0.35 | 0 |
| screening:o28 | AMD | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 482.05 | 466.42 | 0.35 | 0 |
| screening:o29 | DELL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 437.55 | 492.20 | 0.41 | 1 |
| screening:o30 | DELL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 462.70 | 437.55 | 0.42 | 0 |

## Observation notes

COIN 174.96 {{claim:screening:q1}}. COIN 160.20 {{claim:screening:q2}}. MU 956.08 {{claim:screening:q3}}. MU 937.11 {{claim:screening:q4}}. MSTR 123.19 {{claim:screening:q5}}. MSTR 104.25 {{claim:screening:q6}}. SMCI 37.00 {{claim:screening:q7}}. SMCI 36.58 {{claim:screening:q8}}. ARM 234.86 {{claim:screening:q9}}. ARM 249.34 {{claim:screening:q10}}. MARA 10.47 {{claim:screening:q11}}. MARA 9.65 {{claim:screening:q12}}. PLTR 169.46 {{claim:screening:q13}}. PLTR 175.19 {{claim:screening:q14}}. INTC 90.05 {{claim:screening:q15}}. INTC 92.80 {{claim:screening:q16}}. TSLA 357.01 {{claim:screening:q17}}. TSLA 351.12 {{claim:screening:q18}}. LULU 120.07 {{claim:screening:q19}}. LULU 119.45 {{claim:screening:q20}}. ORCL 145.75 {{claim:screening:q21}}. ORCL 143.81 {{claim:screening:q22}}. DOCU 65.39 {{claim:screening:q23}}. DOCU 62.11 {{claim:screening:q24}}. SNOW 305.84 {{claim:screening:q25}}. SNOW 325.01 {{claim:screening:q26}}. AMD 457.06 {{claim:screening:q27}}. AMD 466.42 {{claim:screening:q28}}. DELL 492.20 {{claim:screening:q29}}. DELL 437.55 {{claim:screening:q30}}.

## Limits

The estimator is backward looking and the corpus is a single recent month, so the reported calibration is indicative rather than a durable out-of-sample result. No recommendation to buy or sell is made and no price target is stated.
