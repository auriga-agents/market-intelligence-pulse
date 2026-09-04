# Coinbase Global (COIN) on 2026-09-04: a ten percent session, an unsettled Bitcoin regime, and a transaction-revenue base a fifth smaller than a year ago

The verdict for Coinbase Global, Inc. Class A — ticker COIN on the Nasdaq Stock Market, asset class stock, every figure quoted in US dollars — is two-sided: the probability that COIN prints an absolute close-to-close move of at least 8% over some ten-session window starting at 2026-09-04T00:00:00Z and ending before 2026-10-04T00:00:00Z is 0.56, inside an 80 percent interval running from 0.47 to 0.65 {{claim:analysis-1:c-forecast}}. The mechanism that carries the case is the exchange's direct revenue gearing to the crypto price regime, which is why an unsettled Bitcoin tape shows up in this equity within weeks. Rise and fall are unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the move is forecast at the 8% threshold, never its sign, and nothing in this analysis is a recommendation to buy or sell or a price target.

## Where the price stands

COIN closed at 192.70 US dollars for the completed UTC day that began at 2026-09-03T00:00:00Z and ended before 2026-09-04T00:00:00Z {{claim:analysis-1:c-coin-close}}. The prior close used as the pre-value for that bucket was 174.96 US dollars, from the completed UTC day beginning 2026-09-02T00:00:00Z {{claim:analysis-1:c-coin-prior}}. Measured against that prior close the session move was 10.14 percent {{claim:analysis-1:c-coin-move}}. The instrument identity is fixed by the filing itself: the Class A common stock is registered under Section 12(b) and trades as COIN on The Nasdaq Stock Market, with all figures in US dollars {{claim:analysis-1:c-listing}}.

Table 1 sets the completed daily buckets that the case rests on side by side, for the equity and for the Bitcoin US-dollar price that drives it.

Table 1: Completed UTC daily buckets for COIN and for the BTC-USD price, retrieved on 2026-09-04.

| Series | Bucket start (UTC) | Bucket end (UTC) | Prior close | Bucket close | Change |
| --- | --- | --- | --- | --- | --- |
| COIN | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 174.96 | 192.70 | 10.14% |
| BTC-USD | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77307.36 | 81263.99 | 5.12% |
| BTC-USD | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 64681.33 | 78325.54 | 21.09% |

The Bitcoin leg of Table 1 is read from the venue's own completed daily candles. The candle beginning 2026-09-03T00:00:00Z closed at 81,263.99 US dollars {{claim:analysis-1:c-btc-close}}, against a prior close of 77,307.36 US dollars from the candle beginning 2026-09-02T00:00:00Z {{claim:analysis-1:c-btc-prior}}, a one-day change of 5.12 percent {{claim:analysis-1:c-btc-move}}. The regime break behind it is older: the candle beginning 2026-08-18T00:00:00Z closed at 64,681.33 US dollars {{claim:analysis-1:c-btc-0818}} and the candle beginning 2026-08-21T00:00:00Z closed at 78,325.54 US dollars {{claim:analysis-1:c-btc-0821}}, a move of 21.09 percent in three days {{claim:analysis-1:c-btc-regime}}. The dated catalyst this case rests on is stated plainly: On 3 September 2026 the Bitcoin US-dollar price closed the completed UTC day at 81,263.99 dollars against a prior close of 77,307.36 dollars, and COIN closed the same session at 192.70 dollars against a prior close of 174.96 dollars.

## Why the price should move

Coinbase's transaction revenue is geared directly to crypto trading prices and volumes, so a shift in the Bitcoin price regime is transmitted into revenue expectations for the exchange within weeks rather than quarters, and the equity reprices on that expectation long before any quarterly figure confirms it. {{claim:analysis-1:c-mechanism}}

Transaction revenue for the three months ended 30 June 2026 was 599,156,000 US dollars. {{claim:analysis-1:c-rev-2026}}

Total revenue for the same quarter was 1,220,068,000 US dollars. {{claim:analysis-1:c-tot-2026}}

Close to half the top line therefore moves with the tape rather than with a subscription schedule. The condition under which the mechanism fires is an unsettled Bitcoin price regime — precisely the condition on display since 18 August 2026 — and the magnitude it supports is the one the trailing record already shows: absolute ten-session moves of at least 8 percent, which COIN produced in 28 of the last 50 non-overlapping ten-session windows {{claim:analysis-1:c-frequency}}. The horizon is the dated interval starting at 2026-09-04T00:00:00Z and ending before 2026-10-04T00:00:00Z, and the uncertainty around the estimate is an 80 percent interval from a lower bound of 0.47 to an upper bound of 0.65 {{claim:analysis-1:c-uncertainty}}.

## The other direction, and what would prove this wrong

The case cuts both ways, and the quiet outcome is the more likely single path at 0.56 against 1: a crypto tape that settles takes the exchange's realised volatility with it, and the same gearing that amplifies a break also amplifies a lull. The revenue base itself argues for a smaller absolute reaction than a year ago. Transaction revenue fell from 764,270,000 dollars in the second quarter of 2025 to 599,156,000 dollars in the second quarter of 2026, a decline of 21.60 percent, so the revenue base the mechanism acts on is smaller than it was a year ago.

Transaction revenue declined 21.60 percent year over year for the June quarter. {{claim:analysis-1:c-rev-move}}

The comparative that anchors that decline is 764,270,000 US dollars for the June 2025 quarter. {{claim:analysis-1:c-rev-2025}}

The method's own limit points the same way. The estimator is backward looking: fifty non-overlapping ten-session windows carry a wide binomial interval and cannot separate a persistent volatility regime from a passing one. {{claim:analysis-1:c-estimator-limit}}

Two observables would settle it against this case. Ten consecutive completed UTC days in which the Bitcoin US-dollar close moves less than 2 percent against its prior close, while COIN's own ten-session absolute close-to-close change stays under 8 percent, would falsify the case. A ten-session window inside the horizon in which the Bitcoin US-dollar price moves more than 15 percent while COIN's absolute close-to-close change stays under 8 percent would falsify the transmission mechanism itself.

## How this candidate was selected

The screened population was 71 candidate instruments with complete daily close histories through the 2026-09-02 session; the ranking metric is the overlap-free realised frequency of absolute ten-session close-to-close moves of at least 8 percent over the trailing 500 sessions, candidates are ranked on that frequency in descending order, and admission requires both the 95th percentile of the population and a frequency of at least 1.25 times the corpus base rate of 0.3666666667, together with a repricing driver citable from a retrievable source {{claim:analysis-1:c-method}}. COIN cleared that bar at the 98.59 percentile on the structural-condition driver class, and at a minimum lift of 1.25 the probability floor is 0.4583333333, which the issued probability of 0.56 clears {{claim:analysis-1:c-selection}}. The calibration that licenses the probability is a sample of 30 resolved ten-session windows scoring a Brier score of 0.2270066667 against a climatology benchmark of 0.2322222222 at a calibration base rate of 0.3666666667 — better than climatology on its own corpus, and the strong threshold that defines a qualifying move is 8 percent.

## The calibration corpus

Table 2 carries the 30 resolved observations behind that calibration: the two most recent non-overlapping ten-session windows for each of the fifteen highest-ranked exchange-listed equities in the screened population. Every window is a completed half-open UTC interval, the pre-value is the last close before the window start, and each outcome is derived by comparing the absolute close-to-close change multiplied by one hundred against the prior close multiplied by the eight-percent threshold, with equality counting as a hit.

Table 2: Resolved observation corpus of 30 completed ten-session windows, resolved on or before 2026-09-03T00:00:00Z.

| Observation | Instrument | Window start (UTC) | Window end (UTC) | Prior close | Window-end value | Probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| obs-01 | COIN | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 160.20 | 174.96 | 0.55 | 1 |
| obs-02 | COIN | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 149.89 | 160.20 | 0.56 | 0 |
| obs-03 | MU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 937.11 | 956.08 | 0.57 | 0 |
| obs-04 | MU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 893.19 | 937.11 | 0.58 | 0 |
| obs-05 | MSTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 104.25 | 123.19 | 0.49 | 1 |
| obs-06 | MSTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 98.37 | 104.25 | 0.50 | 0 |
| obs-07 | SMCI | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 36.58 | 37.00 | 0.57 | 0 |
| obs-08 | SMCI | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 30.32 | 36.58 | 0.56 | 1 |
| obs-09 | ARM | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 249.34 | 234.86 | 0.49 | 0 |
| obs-10 | ARM | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 274.58 | 249.34 | 0.48 | 1 |
| obs-11 | MARA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 9.65 | 10.47 | 0.59 | 1 |
| obs-12 | MARA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 11.24 | 9.65 | 0.58 | 1 |
| obs-13 | PLTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 175.19 | 169.46 | 0.57 | 0 |
| obs-14 | PLTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 158.43 | 175.19 | 0.58 | 1 |
| obs-15 | INTC | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 92.80 | 90.05 | 0.41 | 0 |
| obs-16 | INTC | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 101.06 | 92.80 | 0.42 | 1 |
| obs-17 | TSLA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 351.12 | 357.01 | 0.45 | 0 |
| obs-18 | TSLA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 321.55 | 351.12 | 0.46 | 1 |
| obs-19 | LULU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 119.45 | 120.07 | 0.31 | 0 |
| obs-20 | LULU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 123.51 | 119.45 | 0.31 | 0 |
| obs-21 | ORCL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 143.81 | 145.75 | 0.51 | 0 |
| obs-22 | ORCL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 144.39 | 143.81 | 0.52 | 0 |
| obs-23 | DOCU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 62.11 | 65.39 | 0.39 | 0 |
| obs-24 | DOCU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 57.49 | 62.11 | 0.40 | 1 |
| obs-25 | SNOW | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 325.01 | 305.84 | 0.35 | 0 |
| obs-26 | SNOW | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 316.84 | 325.01 | 0.35 | 0 |
| obs-27 | AMD | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 466.42 | 457.06 | 0.35 | 0 |
| obs-28 | AMD | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 482.05 | 466.42 | 0.35 | 0 |
| obs-29 | DELL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 437.55 | 492.20 | 0.41 | 1 |
| obs-30 | DELL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 462.70 | 437.55 | 0.42 | 0 |

## Observation notes

COIN 174.96 from 160.20 {{claim:analysis-1:q1}}. COIN 160.20 from 149.89 {{claim:analysis-1:q2}}. MU 956.08 from 937.11 {{claim:analysis-1:q3}}. MU 937.11 from 893.19 {{claim:analysis-1:q4}}. MSTR 123.19 from 104.25 {{claim:analysis-1:q5}}. MSTR 104.25 from 98.37 {{claim:analysis-1:q6}}. SMCI 37.00 from 36.58 {{claim:analysis-1:q7}}. SMCI 36.58 from 30.32 {{claim:analysis-1:q8}}. ARM 234.86 from 249.34 {{claim:analysis-1:q9}}. ARM 249.34 from 274.58 {{claim:analysis-1:q10}}. MARA 10.47 from 9.65 {{claim:analysis-1:q11}}. MARA 9.65 from 11.24 {{claim:analysis-1:q12}}. PLTR 169.46 from 175.19 {{claim:analysis-1:q13}}. PLTR 175.19 from 158.43 {{claim:analysis-1:q14}}. INTC 90.05 from 92.80 {{claim:analysis-1:q15}}. INTC 92.80 from 101.06 {{claim:analysis-1:q16}}. TSLA 357.01 from 351.12 {{claim:analysis-1:q17}}. TSLA 351.12 from 321.55 {{claim:analysis-1:q18}}. LULU 120.07 from 119.45 {{claim:analysis-1:q19}}. LULU 119.45 from 123.51 {{claim:analysis-1:q20}}. ORCL 145.75 from 143.81 {{claim:analysis-1:q21}}. ORCL 143.81 from 144.39 {{claim:analysis-1:q22}}. DOCU 65.39 from 62.11 {{claim:analysis-1:q23}}. DOCU 62.11 from 57.49 {{claim:analysis-1:q24}}. SNOW 305.84 from 325.01 {{claim:analysis-1:q25}}. SNOW 325.01 from 316.84 {{claim:analysis-1:q26}}. AMD 457.06 from 466.42 {{claim:analysis-1:q27}}. AMD 466.42 from 482.05 {{claim:analysis-1:q28}}. DELL 492.20 from 437.55 {{claim:analysis-1:q29}}. DELL 437.55 from 462.70 {{claim:analysis-1:q30}}.

## Sources and limits

The equity closes are read from a commercial market-data feed whose redistribution terms were not retrieved, so that source carries no established redistribution relation and the limitation is recorded rather than glossed; the Bitcoin closes are the venue's own completed daily candles under the same caveat. The quarterly figures come from the issuer's filing on the Commission's public disclosure system, which states that information presented on its website is public information that may be copied or further distributed by users of the site {{claim:analysis-1:c-sec-terms}}. Implied-volatility, short-interest and positioning data were not retrievable from a primary venue source, so the structural-condition argument rests on realised price behaviour alone.

## What it means

Three findings carry the case. The exchange's revenue is geared to a crypto price regime that broke 21.09 percent higher in three days in August and moved another 5.12 percent on 3 September; COIN itself moved 10.14 percent in that one session from 174.96 to 192.70 US dollars; and its own trailing record puts absolute ten-session moves of at least 8 percent at 0.56, against a corpus base rate of 0.3666666667 and a probability floor of 0.4583333333. What would change the verdict is a settling tape: a Bitcoin price that stops moving more than 2 percent a day drains the mechanism, and the shrinking transaction-revenue base makes the equity's reaction smaller than the same regime would have produced a year ago. The single observable to watch next is the daily BTC-USD close against its prior close: as long as that series keeps printing daily changes of the size seen on 3 September, the 8 percent ten-session threshold stays within easy reach for the exchange equity; when it stops, so does the case.
