The call on MicroStrategy Incorporated, the common stock trading as MSTR on the Nasdaq Global Select Market under venue code XNAS and quoted in US dollars, is two-sided: the probability that it prints an absolute close-to-close move of at least 8% — a strong threshold of 8 percent, written 8 % of the starting close — over some ten-session window in the horizon that opens at 2026-09-04T00:00:00Z and closes at 2026-10-04T00:00:00Z, that is between 2026-09-04 and 2026-10-04, is 0.57, inside an 0.8-level interval running from 0.43 to 0.71 [1-4]. MSTR is a levered, continuously equity-financed claim on a bitcoin treasury: at-the-market common issuance funds the position while the preferred stack carries a fixed cash cost, so a move in the Bitcoin US-dollar reference rate is transmitted into the common with amplification, and a change in the issuance window or in the preferred dividend policy reprices the common on its own. Rise and fall are unlicensed for this call because no out-of-sample, overlap-corrected directional calibration exists for the method behind it; only the magnitude of the move is forecast, never its sign.

The last settled close is 123.19 USD, for the completed UTC bucket that begins at 2026-09-02T00:00:00Z and ends at 2026-09-03T00:00:00Z [1]. The bucket before it closed at 124.88 USD [1]. The settled one-bucket move was therefore -1.3533 percent, measured against that prior close of 124.88 USD [1]. The Nasdaq session of 3 September 2026 is still open as this is written, so it has no close and no value from it is used here. For scale, the published fifty-two-week range runs from a low of 81.81 USD to a high of 365.21 USD [1]. Table 1 collects these levels with their exact instants.

Table 1: MSTR reference levels in US dollars, settled closes and published extremes, as of 2026-09-03T17:00:00Z.

``` text
| Level | Value (USD) | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Status |
| --- | --- | --- | --- | --- | --- |
| Last settled close | 123.19 | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 124.88 | completed bucket |
| Preceding close | 124.88 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 132.94 | completed bucket |
| Ten-session anchor close | 104.25 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 92.52 | completed bucket |
| Fifty-two-week low | 81.81 | n/a | n/a | n/a | published extreme |
| Fifty-two-week high | 365.21 | n/a | n/a | n/a | published extreme |
```

The recent history already contains the move this case is about: measured from the prior close of 104.25 USD, the ten sessions in the completed bucket from 2026-08-20T00:00:00Z to 2026-09-03T00:00:00Z produced a gain of 18.1679 percent [1]. That is more than double the 8 percent threshold, and it happened without a scheduled issuer event.

The preferred stack is a financing-cost channel in its own right: an annual rate held at 12.00 percent until the preferred trades near its 100 US-dollar reference is a standing claim on cash that competes with common-equity issuance, so a change in that policy reprices the common without any move in bitcoin. Both channels are live right now [1-4].

The condition under which the second channel fires is a change in financing policy. On 31 August 2026 the issuer announced that the regular annual dividend rate on its Variable Rate Series A Perpetual Stretch Preferred Stock will be maintained at 12.00 percent for semi-monthly periods commencing on or after 16 September 2026, and that management will keep recommending that rate until the preferred has demonstrated sustained trading near 100 US dollars per share. That is a standing cash obligation with an explicit price condition attached to it [3]. In the week ending 30 August 2026 the issuer sold 4,531,421 common shares through its at-the-market programme for 602.8 million US dollars of net proceeds, leaving 19,090.8 million US dollars of issuance capacity available. The issuance programme is therefore running at real size against that obligation [4].

If no completed ten-session close-to-close window inside 2026-09-04 to 2026-10-04 reaches an absolute move of 8 percent, the forecast is wrong.

If the Bitcoin US-dollar reference rate stays within 5 percent of 77330.23 US dollars on every completed day of the horizon and MSTR still prints an absolute ten-session move of at least 8 percent, the crypto-transmission mechanism is not what carried the move.

If MSTR prints an absolute ten-session move of at least 8 percent while the at-the-market programme is dormant and the preferred dividend policy is unchanged, the financing channel is not what carried the move.

The screened population was 71 instruments with complete daily close histories through the 2 September 2026 session, 69 US-listed equities plus the Bitcoin and Ether US-dollar reference rates, and it is a provider-limited watchlist rather than a full global census [1]. The metric is the overlap-free realised frequency of absolute ten-session close-to-close moves of at least 8 percent over the trailing 500 sessions, candidates are ranked on that frequency in descending order, and admission requires both the 95th percentile of the population and a minimum lift of 1.25 over the corpus base rate of 0.3666666667, which puts the probability floor at 0.4583333333 [1]. On 30 resolved windows the estimator scored a Brier score of 0.2270066667 against a climatology benchmark of 0.2322222222 at a base rate of 0.3666666667, so it beats climatology on its own corpus; the sample size is 30. This candidate cleared the bar at the 95.77 percentile with a trailing frequency of 0.57, admitted on the structural-condition driver class [1-2].

## References

[1] Yahoo. Yahoo Finance daily historical close prices for MSTR (chart API v8), retrieved 2026-09-03. 2026-09-03. https://query1.finance.yahoo.com/v8/finance/chart/MSTR?range=2y&interval=1d

[2] Federal Reserve Bank of St. Louis (FRED). Coinbase Bitcoin USD reference rate (CBBTCUSD), daily series. 2026-09-03. https://fred.stlouisfed.org/graph/fredgraph.csv?id=CBBTCUSD

[3] U.S. Securities and Exchange Commission (EDGAR). Strategy Inc, Current Report on Form 8-K, Item 8.01: dividend rate on Variable Rate Series A Perpetual Stretch Preferred Stock and cash dividend declaration. 2026-09-01. https://www.sec.gov/Archives/edgar/data/1050446/000119312526377583/mstr-20260831.htm

[4] U.S. Securities and Exchange Commission (EDGAR). Strategy Inc, Current Report on Form 8-K, Item 8.01: at-the-market issuance update for the period 24 to 30 August 2026. 2026-08-31. https://www.sec.gov/Archives/edgar/data/1050446/000119312526375463/mstr-20260831.htm

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/03/test-t20260903t1548z--security-stock-ticker-xnas-mstr/
