# Strategy's bitcoin-funded equity has to absorb a 12 percent preferred coupon: the MSTR repricing test to 4 October 2026 — 2026-09-03

The call on MicroStrategy Incorporated, the common stock trading as MSTR on the Nasdaq Global Select Market under venue code XNAS and quoted in US dollars, is two-sided: the probability that it prints an absolute close-to-close move of at least 8% — a strong threshold of 8 percent, written 8 % of the starting close — over some ten-session window in the horizon that opens at 2026-09-04T00:00:00Z and closes at 2026-10-04T00:00:00Z, that is between 2026-09-04 and 2026-10-04, is 0.57, inside an 0.8-level interval running from 0.43 to 0.71 {{claim:analysis-3:c18}}. MSTR is a levered, continuously equity-financed claim on a bitcoin treasury: at-the-market common issuance funds the position while the preferred stack carries a fixed cash cost, so a move in the Bitcoin US-dollar reference rate is transmitted into the common with amplification, and a change in the issuance window or in the preferred dividend policy reprices the common on its own. Rise and fall are unlicensed for this call because no out-of-sample, overlap-corrected directional calibration exists for the method behind it; only the magnitude of the move is forecast, never its sign.

## Where the price stands

The last settled close is 123.19 USD, for the completed UTC bucket that begins at 2026-09-02T00:00:00Z and ends at 2026-09-03T00:00:00Z {{claim:analysis-3:c1}}. The bucket before it closed at 124.88 USD {{claim:analysis-3:c2}}. The settled one-bucket move was therefore -1.3533 percent, measured against that prior close of 124.88 USD {{claim:analysis-3:c3}}. The Nasdaq session of 3 September 2026 is still open as this is written, so it has no close and no value from it is used here. For scale, the published fifty-two-week range runs from a low of 81.81 USD to a high of 365.21 USD {{claim:analysis-3:c6}}. Table 1 collects these levels with their exact instants.

Table 1: MSTR reference levels in US dollars, settled closes and published extremes, as of 2026-09-03T17:00:00Z.

| Level | Value (USD) | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Status |
| --- | --- | --- | --- | --- | --- |
| Last settled close | 123.19 | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 124.88 | completed bucket |
| Preceding close | 124.88 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 132.94 | completed bucket |
| Ten-session anchor close | 104.25 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 92.52 | completed bucket |
| Fifty-two-week low | 81.81 | n/a | n/a | n/a | published extreme |
| Fifty-two-week high | 365.21 | n/a | n/a | n/a | published extreme |

The recent history already contains the move this case is about: measured from the prior close of 104.25 USD, the ten sessions in the completed bucket from 2026-08-20T00:00:00Z to 2026-09-03T00:00:00Z produced a gain of 18.1679 percent {{claim:analysis-3:c9}}. That is more than double the 8 percent threshold, and it happened without a scheduled issuer event.

## The mechanism, and what fires it

The preferred stack is a financing-cost channel in its own right: an annual rate held at 12.00 percent until the preferred trades near its 100 US-dollar reference is a standing claim on cash that competes with common-equity issuance, so a change in that policy reprices the common without any move in bitcoin. Both channels are live right now {{claim:analysis-3:c17}}.

The condition under which the first channel fires is an unsettled bitcoin reference rate. Between the completed UTC day of 2026-08-18, at 64625.40 USD, and the completed UTC day of 2026-08-21, at 78126.63 USD, the Coinbase Bitcoin US-dollar reference rate rose 20.8915 percent {{claim:analysis-3:c8}}. Its last published observation, for the completed UTC day beginning 2026-09-02T00:00:00Z and ending 2026-09-03T00:00:00Z, is 77330.23 USD {{claim:analysis-3:c7}}. A regime that moved a fifth in three days and has since held its new level is not a settled regime, and the treasury it prices is financed with leverage.

The condition under which the second channel fires is a change in financing policy. On 31 August 2026 the issuer announced that the regular annual dividend rate on its Variable Rate Series A Perpetual Stretch Preferred Stock will be maintained at 12.00 percent for semi-monthly periods commencing on or after 16 September 2026, and that management will keep recommending that rate until the preferred has demonstrated sustained trading near 100 US dollars per share. That is a standing cash obligation with an explicit price condition attached to it {{claim:analysis-3:c10}}. In the week ending 30 August 2026 the issuer sold 4,531,421 common shares through its at-the-market programme for 602.8 million US dollars of net proceeds, leaving 19,090.8 million US dollars of issuance capacity available. The issuance programme is therefore running at real size against that obligation {{claim:analysis-3:c11}}.

The identity of the security is fixed for the record: MicroStrategy Incorporated, filing as Strategy Inc under Central Index Key 0001050446, common stock MSTR on Nasdaq with venue code XNAS, quoted in US dollars {{claim:analysis-3:c13}}. No public ISIN was established from the retrieved sources, so none is asserted.

The magnitude the mechanism plausibly supports is the 8 percent ten-session threshold itself and more: the realised ten-session move to the 2 September 2026 close was 18.1679 percent, and the fifty-two-week range spans 81.81 USD to 365.21 USD. The horizon is the dated interval from 2026-09-04 to 2026-10-04. Both directions are in play for the same reason: leverage on a two-way reference rate amplifies a fall exactly as it amplifies a rise, and a financing-policy change can cut either way, which is why the call is two-sided at 0.57 and not directional.

## What would prove this wrong

If no completed ten-session close-to-close window inside 2026-09-04 to 2026-10-04 reaches an absolute move of 8 percent, the forecast is wrong.

If the Bitcoin US-dollar reference rate stays within 5 percent of 77330.23 US dollars on every completed day of the horizon and MSTR still prints an absolute ten-session move of at least 8 percent, the crypto-transmission mechanism is not what carried the move.

If MSTR prints an absolute ten-session move of at least 8 percent while the at-the-market programme is dormant and the preferred dividend policy is unchanged, the financing channel is not what carried the move.

## How this security was chosen

The screened population was 71 instruments with complete daily close histories through the 2 September 2026 session, 69 US-listed equities plus the Bitcoin and Ether US-dollar reference rates, and it is a provider-limited watchlist rather than a full global census {{claim:analysis-3:c15}}. The metric is the overlap-free realised frequency of absolute ten-session close-to-close moves of at least 8 percent over the trailing 500 sessions, candidates are ranked on that frequency in descending order, and admission requires both the 95th percentile of the population and a minimum lift of 1.25 over the corpus base rate of 0.3666666667, which puts the probability floor at 0.4583333333 {{claim:analysis-3:c14}}. On 30 resolved windows the estimator scored a Brier score of 0.2270066667 against a climatology benchmark of 0.2322222222 at a base rate of 0.3666666667, so it beats climatology on its own corpus; the sample size is 30. This candidate cleared the bar at the 95.77 percentile with a trailing frequency of 0.57, admitted on the structural-condition driver class {{claim:analysis-3:c16}}.

That Brier score is reproducible line by line from Table 2, and the arithmetic is stated here so a reader can check it without recomputing from scratch: the nineteen windows that did not reach the threshold contribute squared errors summing to 4.0266, the eleven that did contribute 2.7836, the total sum of squared errors is 6.8102, and dividing by the sample size of 30 gives 0.2270066667. The eleven hits out of thirty windows are also what fix the base rate at 0.3666666667, and scoring that constant base rate against the same thirty outcomes gives the climatology benchmark of 0.2322222222.

Table 2 carries the 30 resolved observations behind that calibration: the two most recent non-overlapping ten-session buckets for each of the fifteen highest-ranked exchange-listed equities in the screened population. Each row states the observation label, the instrument, the half-open UTC bucket, the prior close used as the pre-value, the bucket-end close, the issued probability and the resolved outcome. Every outcome is derived by comparing the absolute close-to-close change multiplied by one hundred against the pre-value multiplied by the 8 percent threshold, with equality counting as a hit.

Table 2: Resolved observation corpus, 30 completed ten-session UTC buckets, resolved through 2026-09-03T00:00:00Z.

| Observation | Instrument | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Bucket-end close (USD) | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| analysis-3:o01 | COIN | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 160.20 | 174.96 | 0.55 | 1 |
| analysis-3:o02 | COIN | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 149.89 | 160.20 | 0.56 | 0 |
| analysis-3:o03 | MU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 937.11 | 956.08 | 0.57 | 0 |
| analysis-3:o04 | MU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 893.19 | 937.11 | 0.58 | 0 |
| analysis-3:o05 | MSTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 104.25 | 123.19 | 0.49 | 1 |
| analysis-3:o06 | MSTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 98.37 | 104.25 | 0.50 | 0 |
| analysis-3:o07 | SMCI | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 36.58 | 37.00 | 0.57 | 0 |
| analysis-3:o08 | SMCI | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 30.32 | 36.58 | 0.56 | 1 |
| analysis-3:o09 | ARM | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 249.34 | 234.86 | 0.49 | 0 |
| analysis-3:o10 | ARM | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 274.58 | 249.34 | 0.48 | 1 |
| analysis-3:o11 | MARA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 9.65 | 10.47 | 0.59 | 1 |
| analysis-3:o12 | MARA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 11.24 | 9.65 | 0.58 | 1 |
| analysis-3:o13 | PLTR | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 175.19 | 169.46 | 0.57 | 0 |
| analysis-3:o14 | PLTR | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 158.43 | 175.19 | 0.58 | 1 |
| analysis-3:o15 | INTC | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 92.80 | 90.05 | 0.41 | 0 |
| analysis-3:o16 | INTC | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 101.06 | 92.80 | 0.42 | 1 |
| analysis-3:o17 | TSLA | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 351.12 | 357.01 | 0.45 | 0 |
| analysis-3:o18 | TSLA | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 321.55 | 351.12 | 0.46 | 1 |
| analysis-3:o19 | LULU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 119.45 | 120.07 | 0.31 | 0 |
| analysis-3:o20 | LULU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 123.51 | 119.45 | 0.31 | 0 |
| analysis-3:o21 | ORCL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 143.81 | 145.75 | 0.51 | 0 |
| analysis-3:o22 | ORCL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 144.39 | 143.81 | 0.52 | 0 |
| analysis-3:o23 | DOCU | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 62.11 | 65.39 | 0.39 | 0 |
| analysis-3:o24 | DOCU | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 57.49 | 62.11 | 0.40 | 1 |
| analysis-3:o25 | SNOW | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 325.01 | 305.84 | 0.35 | 0 |
| analysis-3:o26 | SNOW | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 316.84 | 325.01 | 0.35 | 0 |
| analysis-3:o27 | AMD | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 466.42 | 457.06 | 0.35 | 0 |
| analysis-3:o28 | AMD | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 482.05 | 466.42 | 0.35 | 0 |
| analysis-3:o29 | DELL | 2026-08-20T00:00:00Z | 2026-09-03T00:00:00Z | 437.55 | 492.20 | 0.41 | 1 |
| analysis-3:o30 | DELL | 2026-08-06T00:00:00Z | 2026-08-20T00:00:00Z | 462.70 | 437.55 | 0.42 | 0 |

### Observation notes

COIN 174.96 from 160.20 {{claim:analysis-3:q1}}. COIN 160.20 from 149.89 {{claim:analysis-3:q2}}. MU 956.08 from 937.11 {{claim:analysis-3:q3}}. MU 937.11 from 893.19 {{claim:analysis-3:q4}}. MSTR 123.19 from 104.25 {{claim:analysis-3:q5}}. MSTR 104.25 from 98.37 {{claim:analysis-3:q6}}. SMCI 37.00 from 36.58 {{claim:analysis-3:q7}}. SMCI 36.58 from 30.32 {{claim:analysis-3:q8}}. ARM 234.86 from 249.34 {{claim:analysis-3:q9}}. ARM 249.34 from 274.58 {{claim:analysis-3:q10}}. MARA 10.47 from 9.65 {{claim:analysis-3:q11}}. MARA 9.65 from 11.24 {{claim:analysis-3:q12}}. PLTR 169.46 from 175.19 {{claim:analysis-3:q13}}. PLTR 175.19 from 158.43 {{claim:analysis-3:q14}}. INTC 90.05 from 92.80 {{claim:analysis-3:q15}}. INTC 92.80 from 101.06 {{claim:analysis-3:q16}}. TSLA 357.01 from 351.12 {{claim:analysis-3:q17}}. TSLA 351.12 from 321.55 {{claim:analysis-3:q18}}. LULU 120.07 from 119.45 {{claim:analysis-3:q19}}. LULU 119.45 from 123.51 {{claim:analysis-3:q20}}. ORCL 145.75 from 143.81 {{claim:analysis-3:q21}}. ORCL 143.81 from 144.39 {{claim:analysis-3:q22}}. DOCU 65.39 from 62.11 {{claim:analysis-3:q23}}. DOCU 62.11 from 57.49 {{claim:analysis-3:q24}}. SNOW 305.84 from 325.01 {{claim:analysis-3:q25}}. SNOW 325.01 from 316.84 {{claim:analysis-3:q26}}. AMD 457.06 from 466.42 {{claim:analysis-3:q27}}. AMD 466.42 from 482.05 {{claim:analysis-3:q28}}. DELL 492.20 from 437.55 {{claim:analysis-3:q29}}. DELL 437.55 from 462.70 {{claim:analysis-3:q30}}.

## Counter-evidence

No scheduled issuer earnings date falls inside the horizon: the most recent periodic report was the quarterly filing made on 3 August 2026 for the period ended 30 June 2026, so the case rests on a structural condition that can fade without any dated catalyst. The venue calendar for 30 September 2026 confirms that absence by not listing this issuer at all {{claim:analysis-3:c12}}.

The driver is shared with the highest-ranked crypto-linked candidate in the same screen, so this case is not independent of the wider crypto regime and one reversal in the reference rate moves both.

The trailing estimator is backward looking and its published calibration rests on a single recent month of resolved windows, so the interval of 0.43 to 0.71 is wide for a reason and the point estimate of 0.57 should not be read as precise.

## What is missing

Implied volatility, short interest and options positioning were not retrievable from a primary venue source, so the structural-condition argument rests on realised price behaviour and filed disclosures alone. The redistribution relation for the price series and for the venue earnings calendar was not established, so neither is treated as public-primary here; no current level, derived figure or calibration value depends on an internal-only source. No public ISIN for the common stock was established from the retrieved sources.

## What it means

Three findings carry the case. The stock already produced an 18.1679 percent ten-session move into the 2 September 2026 close without a scheduled event, on a bitcoin reference rate that rose 20.8915 percent in three days and then held near 77330.23 USD. The financing structure keeps a second, independent repricing channel open, because a 12.00 percent annual preferred rate tied to a 100 US-dollar trading condition sits against an at-the-market common programme that placed 4,531,421 shares for 602.8 million US dollars in a single week. And the calibration that licenses the number is thin but honest: 30 resolved windows, a Brier score of 0.2270066667 against a benchmark of 0.2322222222, a base rate of 0.3666666667, a minimum lift of 1.25, and therefore a probability of 0.57 inside an 0.8-level interval of 0.43 to 0.71.

What would change the verdict is a settling of the reference rate combined with a dormant issuance programme: both channels quiet at once would pull the probability back toward the 0.3666666667 base rate. The single observable to watch next is the weekly at-the-market issuance disclosure, because it is the one dated, issuer-controlled signal inside the horizon that moves the financing channel without waiting for bitcoin. This is not a recommendation to buy or sell and no price target is stated.
