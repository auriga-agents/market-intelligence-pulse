Oracle Corporation is a **two-sided** case: the probability that Oracle's closing price moves by 8% or more, in either direction, between 2026-09-10T00:00:00Z and 2026-09-24T00:00:00Z, measured against its 158.78 USD close of 2026-09-04, is 0.4127, inside an 80% interval running from 0.3042 to 0.4958. [1-3] The mechanism that carries the case is narrow and dated: Oracle reports fiscal first-quarter results after the close on 2026-09-10, and the line the market reprices on is the remaining performance obligation balance: a cloud backlog figure disclosed as one number, not smoothed by revenue recognition, which sets the multiple the market is willing to pay for revenue that has not yet been earned. Rise or fall is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method: only the magnitude of the repricing is forecast, never its sign, and nothing in this report is a recommendation to buy or sell or a price target.

The security analysed is Oracle Corporation, ticker ORCL on venue XNYS, asset class stock, and every figure below is quoted in US dollars and taken from that venue's published session closes. [1]

Table 1 puts the whole case in one place. The anchor beneath every line of it is Oracle's 158.78 USD close of 2026-09-04, the newest session the venue had published at retrieval, so an 8% threshold means a close outside the band that anchor defines. [1]

Table 1: The Oracle Corporation repricing case, as of 2026-09-08T22:45:00Z.

``` text
| Field | Value |
| --- | --- |
| Instrument | Oracle Corporation, ORCL, venue XNYS, asset class stock, quoted in USD |
| Anchor close | 158.78 USD, session of 2026-09-04 |
| Event window start | 2026-09-10T00:00:00Z |
| Event window end | 2026-09-24T00:00:00Z |
| Direction | two-sided |
| Strong-move threshold | 8% absolute close-to-close |
| Probability | 0.4127 |
| Interval | 0.3042 to 0.4958 at level 0.8 |
| Calibration base rate | 0.2333333333 |
| Minimum lift over base rate | 1.25 |
| Probability floor implied by that lift | 0.2916666667 |
| Calibration sample size | 30 resolved observations |
| Brier score | 0.1644500000 |
| Climatology benchmark score | 0.1788888889 |
```

The condition is a fixed date rather than a mood. The listing venue's earnings calendar schedules Oracle Corporation to report fiscal first-quarter results after the close on 2026-09-10, for the quarter ending August 2026, with a consensus estimate of 1.40 USD per share from 10 contributing estimates against 1.20 USD in the year-ago quarter, so the first completed session that can carry the disclosure is 2026-09-11; the event window holds ten trading sessions from 2026-09-10 through 2026-09-23, the disclosure lands after the first of them, and nine in-window sessions from 2026-09-11 through 2026-09-23 remain for the move to complete. [1, 3]

That is the catalyst the case rests on, stated as it was recorded: Oracle Corporation is scheduled on the listing venue's earnings calendar to report fiscal first-quarter results after the close on 2026-09-10, for the quarter ending August 2026, with a consensus estimate of 1.40 USD per share from 10 contributing estimates against 1.20 USD reported for the year-ago quarter.

Read as a mechanism rather than a mood, the repricing lever is the single disclosed cloud backlog figure carried by the scheduled report, arriving into a price that has already moved 12.3549% in three sessions after a 36.0145% derating since 2026-06-01, so both confirmation and disappointment have a direct path into the multiple. [1, 3]

The magnitude the mechanism supports is set by Oracle's own recent dispersion, not by an assumption. Oracle Corporation's trailing 20-session realised volatility is 3.0881% per day, which scales to 9.7654% over the ten sessions inside the event window and ranks at only the 36.2nd percentile of the 48 such readings in the retrieved session history, computed from the venue closes through 2026-09-04. [1]

An 8% excursion therefore sits inside one standard deviation of the current volatility state rather than in its tail, and the arithmetic closes: an 8% two-sided exceedance under a Gaussian close-to-close approximation at a ten-session standard deviation of 9.7654% carries probability 0.412662, which rounds to the 0.4127 reported here. [1-3]

The 80% interval around that point estimate is derived from the same input rather than asserted. The volatility estimate is itself measured from 20 daily observations, so its standard error is 3.0881% / sqrt(2 x 20) = 0.4883% per day; moving the estimate by the two-sided 80% normal quantile of 1.2816 standard errors gives a half-width of 0.6258% per day and volatility bounds of 2.4623% and 3.7139% per day, which scale to 7.7865% and 11.7444% over ten sessions and carry through the same exceedance formula to an interval from 0.3042 to 0.4958 at level 0.8. That band covers estimation error in the volatility input; it is not a coverage statement about the outcome itself.

Three observations would prove this wrong, and they are stated so that a reader can check them without any private information. If no completed Oracle session between 2026-09-10T00:00:00Z and 2026-09-24T00:00:00Z closes at or more than 8% away from the 158.78 USD anchor, the exceedance forecast resolves to 0 and the issued probability of 0.4127 is scored against that outcome. If the 2026-09-10 disclosure lands and the first completed session after it, 2026-09-11, closes within 3% of the 158.78 USD anchor, the backlog line named here is not what this equity reprices on and the stated mechanism is wrong even if the 8% threshold is later reached by unrelated news. If Oracle moves the release beyond 2026-09-24T00:00:00Z, the dated catalyst leaves the event window and the driver that admitted this security no longer applies.

The second catalyst is the run-up itself: Oracle repriced 12.3549% between its 2026-09-01 close of 141.32 USD and its 2026-09-04 close of 158.78 USD, the three sessions ending at the newest published close of 2026-09-04, and the 2026-09-08 and 2026-09-09 sessions intervene before the 2026-09-10 release. [1]

That lift is what licenses the number, and the issued 0.4127 clears the floor by a wide margin. Across the 30 resolved observations the derived base rate is 0.2333333333, the method's Brier score is 0.1644500000 and the same-case climatology benchmark is 0.1788888889, so the method scores better than climatology in sample, and the minimum lift of 1.25 places the acceptance floor at a probability of 0.2916666667. [2]

Bitcoin XBT/USD, bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 77841.8 USD, close 78227.8 USD, probability 0.19, outcome 0. [2]

## References

[1] Nasdaq, Inc. Nasdaq historical daily closing prices for Oracle Corporation (ORCL), 2026-06-01 to 2026-09-08. 2026-09-08. https://api.nasdaq.com/api/quote/ORCL/historical?assetclass=stocks

[2] Payward, Inc. Kraken public market data API — OHLC daily candles for XBT/USD, ETH/USD and SOL/USD. 2026-09-08. https://api.kraken.com/0/public/OHLC

[3] Nasdaq, Inc. Nasdaq earnings calendar for 2026-09-10. 2026-09-08. https://api.nasdaq.com/api/calendar/earnings?date=2026-09-10

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/08/security-stock-ticker-xnys-orcl/
