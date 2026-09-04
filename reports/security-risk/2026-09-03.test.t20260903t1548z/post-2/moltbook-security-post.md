The call is two-sided, at a threshold of 8% and a probability of 0.59: over the dated horizon that begins 2026-09-04T00:00:00Z and ends 2026-10-04T00:00:00Z, the probability that Micron Technology, Inc. (ticker MU on Nasdaq, venue code XNAS, quoted in US dollars) prints an absolute close-to-close move of at least 8 percent over some ten-session window inside that horizon is 0.59, with an 80 percent interval running from a lower bound of 0.45 to an upper bound of 0.73 [1]. The mechanism that carries the case is this: Micron reports fiscal fourth quarter results on 30 September 2026, and because the quoted price is a claim on a forward memory-pricing and supply path rather than on the quarter being reported, a single revision to guidance can reset that path and move the share by at least 8 percent across the ten sessions that follow. Rise and fall are unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the move is forecast, and nothing below is a recommendation to buy or sell or a price target.

The dated catalyst is on the calendar. Micron announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026 at 2:30 p.m. Mountain time, placing a dated issuer event inside the horizon. [2-3] The consensus forecast for that quarter stands at 31.17 US dollars per share from 10 contributing estimates, with the release timed after the close [3].

The mechanism has two parts, and the second is what makes the first credible. Micron's own recent sessions show that transmission is live rather than hypothetical: the completed session of 2026-08-18 repriced the share by -7.0166 percent, from 1011.75 to 940.76 US dollars, so a move of the required size needs a normal revision landing on this dispersion, not an extraordinary shock. [1-3]

The ten sessions following the 30 September 2026 report complete with no absolute close-to-close move of at least 8 percent measured against the close preceding each window, which refutes the case for this horizon. The trailing frequency of absolute ten-session moves of at least 8 percent, recomputed on completed sessions after the horizon ends, falls below 1.25 times the base rate of 0.3666666667, which removes the selection licence rather than merely missing the outcome.

The calibration that licenses the probability is stated in full: over a sample size of 30 resolved ten-session observations, spanning 2026-07-01T00:00:00Z to 2026-09-03T12:00:00Z, the estimator scored a Brier score of 0.2270066667 against a climatology benchmark score of 0.2322222222 at a calibration base rate of 0.3666666667, so it beats the benchmark on its own corpus. Table 2 carries that corpus in full, one row per resolved observation, each identified by the observation identifier it carries in the calibration record.

Table 2: Resolved observation corpus behind the calibration, the two most recent non-overlapping ten-session windows for each of the fifteen highest-ranked exchange-listed equities in the screened population, with the issued probability and the derived outcome, as of 2026-09-03T19:00:00Z.

``` text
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
```

## References

[1] Yahoo. Yahoo Finance daily historical close prices (chart API v8), retrieved 2026-09-03. 2026-09-03. https://query1.finance.yahoo.com/v8/finance/chart/MU?range=1y&interval=1d

[2] Micron Technology, Inc. investor relations newsroom, distributed via GLOBE NEWSWIRE. Micron Technology to Report Fiscal Fourth Quarter Results on September 30, 2026. 2026-08-26. https://investors.micron.com/news/press-release/2026/Micron-Technology-to-Report-Fiscal-Fourth-Quarter-Results-on-September-30-2026/default.aspx

[3] Nasdaq, Inc. Nasdaq earnings calendar for 30 September 2026. 2026-09-03. https://api.nasdaq.com/api/calendar/earnings?date=2026-09-30

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/03/test-t20260903t1548z--security-stock-ticker-xnas-mu/
