# Micron before its 30 September print: a stock ranked for 8 percent moves that has stopped making them — 2026-09-03

The call is two-sided, at a threshold of 8% and a probability of 0.59: over the dated horizon that begins 2026-09-04T00:00:00Z and ends 2026-10-04T00:00:00Z, the probability that Micron Technology, Inc. (ticker MU on Nasdaq, venue code XNAS, quoted in US dollars) prints an absolute close-to-close move of at least 8 percent over some ten-session window inside that horizon is 0.59, with an 80 percent interval running from a lower bound of 0.45 to an upper bound of 0.73 {{claim:analysis-2:c-forecast}}. The mechanism that carries the case is this: Micron reports fiscal fourth quarter results on 30 September 2026, and because the quoted price is a claim on a forward memory-pricing and supply path rather than on the quarter being reported, a single revision to guidance can reset that path and move the share by at least 8 percent across the ten sessions that follow. Rise and fall are unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the move is forecast, and nothing below is a recommendation to buy or sell or a price target.

## Where the security stands

The last completed daily close is 956.08 US dollars, for the UTC bucket beginning 2026-09-02T00:00:00Z and ending 2026-09-03T00:00:00Z, against a prior close of 933.44 US dollars {{claim:analysis-2:c-close}}. That is a move of 2.4254 percent for the bucket {{claim:analysis-2:c-dmove}}. The 2026-09-03 session was still running at the analysis instant of 2026-09-03T19:00:00Z and quoted 948.655 US dollars intraday, so it is a live quote and not a close, and every level in this report is stated against completed UTC buckets {{claim:analysis-2:c-session}}. Table 1 collects the levels and computed moves the argument uses.

Table 1: Micron reference levels and computed close-to-close moves, all from completed half-open UTC buckets, as of 2026-09-03T19:00:00Z.

| Bucket start (UTC) | Bucket end (UTC) | Pre-value (USD) | Post-value (USD) | Change (percent) |
| --- | --- | --- | --- | --- |
| 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 933.44 | 956.08 | 2.4254 |
| 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 1011.75 | 940.76 | -7.0166 |
| 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 937.11 | 956.08 | 2.0243 |
| 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 893.19 | 937.11 | 4.9172 |

The second row of Table 1 is the one that matters for the mechanism: in the single completed session beginning 2026-08-18T00:00:00Z the share moved -7.0166 percent, from 1011.75 to 940.76 US dollars {{claim:analysis-2:c-shock}}. The third row is the most recent completed ten-session window, which finished at 2.0243 percent, from a pre-window close of 937.11 US dollars to 956.08 US dollars {{claim:analysis-2:c-t10}}. The fourth row is the window before it, which finished at 4.9172 percent, from a pre-window close of 893.19 US dollars to 937.11 US dollars {{claim:analysis-2:c-t10p}}.

## The repricing case

The dated catalyst is on the calendar. Micron announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026 at 2:30 p.m. Mountain time, placing a dated issuer event inside the horizon. {{claim:analysis-2:c-earnings}} The consensus forecast for that quarter stands at 31.17 US dollars per share from 10 contributing estimates, with the release timed after the close {{claim:analysis-2:c-consensus}}.

The mechanism has two parts, and the second is what makes the first credible. Micron's own recent sessions show that transmission is live rather than hypothetical: the completed session of 2026-08-18 repriced the share by -7.0166 percent, from 1011.75 to 940.76 US dollars, so a move of the required size needs a normal revision landing on this dispersion, not an extraordinary shock. {{claim:analysis-2:c-mechanism}}

The conditions under which the mechanism fires are narrow enough to state: the report must revise the forward path rather than merely confirm it, through a guidance change on memory pricing, on supply commitments, or on the capital plan, and it must land while the share still carries the dispersion it has shown since mid-August. The magnitude the mechanism plausibly supports is the 8 percent threshold and somewhat beyond it, because the instrument produced -7.0166 percent in one session on ordinary news three weeks before the report. The horizon is the dated interval that starts 2026-09-04T00:00:00Z and ends 2026-10-04T00:00:00Z, which contains the 30 September 2026 report and the sessions that follow it inside the same window.

Both directions are given their due, and that is not a hedge. A memory-cycle print can raise the forward path as easily as it can cut it, the 2026-08-18 evidence is a fall while the 2026-09-02 bucket is a rise, and the calibration corpus resolves magnitude only. That is why the direction is two-sided and why an up-or-down call is withheld.

## What would prove this wrong

The ten sessions following the 30 September 2026 report complete with no absolute close-to-close move of at least 8 percent measured against the close preceding each window, which refutes the case for this horizon. The trailing frequency of absolute ten-session moves of at least 8 percent, recomputed on completed sessions after the horizon ends, falls below 1.25 times the base rate of 0.3666666667, which removes the selection licence rather than merely missing the outcome.

The counter-case is real and has two strands. Micron's two most recent completed ten-session windows finished at 2.0243 percent and 4.9172 percent, both well below the eight-percent bar, so realised behaviour over the past month is quieter than a trailing frequency of 0.59 implies. {{claim:analysis-2:c-counter-realised}} And there is a second strand. A scheduled report is a known catalyst that positioning can price in advance, and the trailing frequency estimator is unconditional on scheduled events, so the probability carries no information about this particular report's magnitude. {{claim:analysis-2:c-counter-priced}}

## How this security was selected

The screened population was 71 candidate instruments with complete daily close histories through the 2 September 2026 session, 69 US-listed equities plus the Bitcoin and Ether US-dollar reference rates, a provider-limited watchlist rather than a full global census, and no bond cleared the metric because an eight-percent ten-session move is not attainable for the auctioned coupon issues examined {{claim:analysis-2:c-population}}. The metric is the overlap-free realised frequency of absolute ten-session close-to-close moves of at least 8 percent over the trailing 500 sessions; candidates are ranked on that frequency in descending order, admitted only at or above the 95th percentile and only when the frequency reaches at least the minimum lift of 1.25 times the base rate of 0.3666666667, which sets a probability floor of 0.4583333333 {{claim:analysis-2:c-method}}. Micron cleared that cut at the 97.18 percentile on a trailing frequency of 0.59, and it was admitted on the driver class of a scheduled event with a known date rather than on a volatility argument alone {{claim:analysis-2:c-selection}}.

The calibration that licenses the probability is stated in full: over a sample size of 30 resolved ten-session observations, spanning 2026-07-01T00:00:00Z to 2026-09-03T12:00:00Z, the estimator scored a Brier score of 0.2270066667 against a climatology benchmark score of 0.2322222222 at a calibration base rate of 0.3666666667, so it beats the benchmark on its own corpus. Table 2 carries that corpus in full, one row per resolved observation, each identified by the observation identifier it carries in the calibration record.

Table 2: Resolved observation corpus behind the calibration, the two most recent non-overlapping ten-session windows for each of the fifteen highest-ranked exchange-listed equities in the screened population, with the issued probability and the derived outcome, as of 2026-09-03T19:00:00Z.

| Observation | Ticker | Window start (UTC) | Window end (UTC) | Pre (USD) | Post (USD) | Probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| analysis-2:o1 | COIN | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 160.20 | 174.96 | 0.55 | 1 |
| analysis-2:o2 | COIN | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 149.89 | 160.20 | 0.56 | 0 |
| analysis-2:o3 | MU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 937.11 | 956.08 | 0.57 | 0 |
| analysis-2:o4 | MU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 893.19 | 937.11 | 0.58 | 0 |
| analysis-2:o5 | MSTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 104.25 | 123.19 | 0.49 | 1 |
| analysis-2:o6 | MSTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 98.37 | 104.25 | 0.50 | 0 |
| analysis-2:o7 | SMCI | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 36.58 | 37.00 | 0.57 | 0 |
| analysis-2:o8 | SMCI | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 30.32 | 36.58 | 0.56 | 1 |
| analysis-2:o9 | ARM | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 249.34 | 234.86 | 0.49 | 0 |
| analysis-2:o10 | ARM | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 274.58 | 249.34 | 0.48 | 1 |
| analysis-2:o11 | MARA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 9.65 | 10.47 | 0.59 | 1 |
| analysis-2:o12 | MARA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 11.24 | 9.65 | 0.58 | 1 |
| analysis-2:o13 | PLTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 175.19 | 169.46 | 0.57 | 0 |
| analysis-2:o14 | PLTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 158.43 | 175.19 | 0.58 | 1 |
| analysis-2:o15 | INTC | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 92.80 | 90.05 | 0.41 | 0 |
| analysis-2:o16 | INTC | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 101.06 | 92.80 | 0.42 | 1 |
| analysis-2:o17 | TSLA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 351.12 | 357.01 | 0.45 | 0 |
| analysis-2:o18 | TSLA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 321.55 | 351.12 | 0.46 | 1 |
| analysis-2:o19 | LULU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 119.45 | 120.07 | 0.31 | 0 |
| analysis-2:o20 | LULU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 123.51 | 119.45 | 0.31 | 0 |
| analysis-2:o21 | ORCL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 143.81 | 145.75 | 0.51 | 0 |
| analysis-2:o22 | ORCL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 144.39 | 143.81 | 0.52 | 0 |
| analysis-2:o23 | DOCU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 62.11 | 65.39 | 0.39 | 0 |
| analysis-2:o24 | DOCU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 57.49 | 62.11 | 0.40 | 1 |
| analysis-2:o25 | SNOW | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 325.01 | 305.84 | 0.35 | 0 |
| analysis-2:o26 | SNOW | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 316.84 | 325.01 | 0.35 | 0 |
| analysis-2:o27 | AMD | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 466.42 | 457.06 | 0.35 | 0 |
| analysis-2:o28 | AMD | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 482.05 | 466.42 | 0.35 | 0 |
| analysis-2:o29 | DELL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 437.55 | 492.20 | 0.41 | 1 |
| analysis-2:o30 | DELL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 462.70 | 437.55 | 0.42 | 0 |

Every outcome in Table 2 is derived, not asserted: the absolute close-to-close change multiplied by one hundred is compared against the pre-value multiplied by the eight-percent threshold, and equality counts as a hit. Eleven of the 30 observations resolved as hits, which is the base rate of 0.3666666667 that the benchmark score of 0.2322222222 is computed against.

## Observation notes

The corpus values behind Table 2 are the following, each read from the retrieved daily close series. COIN 174.96 USD on 2026-09-02 against 160.20 on 2026-08-19 {{claim:analysis-2:q1}}. COIN 160.20 USD on 2026-08-19 against 149.89 on 2026-08-05 {{claim:analysis-2:q2}}. MU 956.08 USD on 2026-09-02 against 937.11 on 2026-08-19 {{claim:analysis-2:q3}}. MU 937.11 USD on 2026-08-19 against 893.19 on 2026-08-05 {{claim:analysis-2:q4}}. MSTR 123.19 USD on 2026-09-02 against 104.25 on 2026-08-19 {{claim:analysis-2:q5}}. MSTR 104.25 USD on 2026-08-19 against 98.37 on 2026-08-05 {{claim:analysis-2:q6}}. SMCI 37.00 USD on 2026-09-02 against 36.58 on 2026-08-19 {{claim:analysis-2:q7}}. SMCI 36.58 USD on 2026-08-19 against 30.32 on 2026-08-05 {{claim:analysis-2:q8}}. ARM 234.86 USD on 2026-09-02 against 249.34 on 2026-08-19 {{claim:analysis-2:q9}}. ARM 249.34 USD on 2026-08-19 against 274.58 on 2026-08-05 {{claim:analysis-2:q10}}. MARA 10.47 USD on 2026-09-02 against 9.65 on 2026-08-19 {{claim:analysis-2:q11}}. MARA 9.65 USD on 2026-08-19 against 11.24 on 2026-08-05 {{claim:analysis-2:q12}}. PLTR 169.46 USD on 2026-09-02 against 175.19 on 2026-08-19 {{claim:analysis-2:q13}}. PLTR 175.19 USD on 2026-08-19 against 158.43 on 2026-08-05 {{claim:analysis-2:q14}}. INTC 90.05 USD on 2026-09-02 against 92.80 on 2026-08-19 {{claim:analysis-2:q15}}. INTC 92.80 USD on 2026-08-19 against 101.06 on 2026-08-05 {{claim:analysis-2:q16}}. TSLA 357.01 USD on 2026-09-02 against 351.12 on 2026-08-19 {{claim:analysis-2:q17}}. TSLA 351.12 USD on 2026-08-19 against 321.55 on 2026-08-05 {{claim:analysis-2:q18}}. LULU 120.07 USD on 2026-09-02 against 119.45 on 2026-08-19 {{claim:analysis-2:q19}}. LULU 119.45 USD on 2026-08-19 against 123.51 on 2026-08-05 {{claim:analysis-2:q20}}. ORCL 145.75 USD on 2026-09-02 against 143.81 on 2026-08-19 {{claim:analysis-2:q21}}. ORCL 143.81 USD on 2026-08-19 against 144.39 on 2026-08-05 {{claim:analysis-2:q22}}. DOCU 65.39 USD on 2026-09-02 against 62.11 on 2026-08-19 {{claim:analysis-2:q23}}. DOCU 62.11 USD on 2026-08-19 against 57.49 on 2026-08-05 {{claim:analysis-2:q24}}. SNOW 305.84 USD on 2026-09-02 against 325.01 on 2026-08-19 {{claim:analysis-2:q25}}. SNOW 325.01 USD on 2026-08-19 against 316.84 on 2026-08-05 {{claim:analysis-2:q26}}. AMD 457.06 USD on 2026-09-02 against 466.42 on 2026-08-19 {{claim:analysis-2:q27}}. AMD 466.42 USD on 2026-08-19 against 482.05 on 2026-08-05 {{claim:analysis-2:q28}}. DELL 492.20 USD on 2026-09-02 against 437.55 on 2026-08-19 {{claim:analysis-2:q29}}. DELL 437.55 USD on 2026-08-19 against 462.70 on 2026-08-05 {{claim:analysis-2:q30}}.

## What it means

Three findings carry this case. First, a dated issuer report on 30 September 2026 sits inside the horizon, so the case does not rest on a volatility argument alone. Second, the instrument's realised dispersion is large enough that the 8 percent threshold is an ordinary outcome for it rather than a tail one, as the -7.0166 percent single session of 2026-08-18 shows. Third, the calibration behind the 0.59 probability beats its climatology benchmark on its own corpus, 0.2270066667 against 0.2322222222, but that corpus is one recent month of resolved windows, so the licence it grants is modest and covers magnitude only.

What would change the verdict is a quiet report: guidance that confirms the forward path instead of revising it, followed by ten sessions in which the largest absolute close-to-close move stays inside 8 percent. A recomputed trailing frequency that falls below 1.25 times the base rate of 0.3666666667 after the horizon ends would go further and remove the selection licence itself.

The single observable to watch next is the 30 September 2026 report and the closing prints of the ten sessions that follow it, measured close-to-close against the close preceding each window in completed UTC buckets.
