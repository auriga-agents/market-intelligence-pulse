The verdict for MDT-USD is two-sided at a strong-move threshold of 3% (3 percent) of the prior close: the probability that the completed UTC daily bucket beginning 2026-09-07T00:00:00Z and ending 2026-09-08T00:00:00Z closes at or more than 3% away from its 0.00965 US-dollar prior close is 0.55, inside a 0.34 to 0.74 interval at the 0.9 level, against a base rate of 0.30000000. [1-3] The mechanism that carries the case is a liquidity one. Volatility begets volatility in a thin book: the dislocation of 2026-08-24 and 2026-08-25 pulled in flow two orders of magnitude above this market's pre-dislocation median of 5743805.5 MDT per day and left the book too thin to absorb what followed, so eight of the ten completed daily buckets to 2026-09-07T00:00:00Z closed at or beyond 3 percent from their prior close while the median daily move of the full retrieved window was 1.5094 percent. [1, 3] A rise or a fall is not licensed here, because no out-of-sample, overlap-corrected directional calibration exists: only the size of the move is forecast, not its sign. Nothing in this report is a recommendation to buy or sell, and no price target is stated or implied.

The instrument is the spot product MDT-USD on Coinbase Exchange, canonical identifier crypto:id:mdt, asset class crypto, ticker MDT at venue COINBASE, with every figure below quoted in US dollars; the venue records it on 2026-09-07 as online, not trading-disabled, not in auction mode, with a quote increment of 0.00001 US dollars, and there is no ISIN because the asset is a crypto asset rather than a security carrying a national numbering-agency identifier. [1]

MDT-USD closed at 0.00965 US dollars in the completed UTC bucket beginning 2026-09-06T00:00:00Z and ending 2026-09-07T00:00:00Z, against a prior close of 0.01028 US dollars from the bucket beginning 2026-09-05T00:00:00Z. [3]

That is a close-to-close move of -6.1284 percent, already beyond the 3 percent threshold this analysis is written against. [3]

The analysis is written as of 2026-09-07T00:00:00Z, the instant that bucket completed and the forecast window opened, so the window under forecast has no close and none is implied here.

Table 1 sets out the ten completed buckets that define the current regime, in which MDT-USD closed at or beyond 3 percent from its prior close 8 times, with 6 up-closes and 4 down-closes, a mean absolute move of 10.2207 percent and a largest single move of 27.7443 percent. [3]

A mix of six up-closes and four down-closes is why the call is two-sided rather than directional.

Table 1: MDT-USD close-to-close moves over the ten completed half-open UTC daily buckets from 2026-08-28T00:00:00Z to 2026-09-07T00:00:00Z, each bucket measured against the prior bucket close, as of 2026-09-07T00:00:00Z.

``` text
| Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Close (USD) | Close-to-close move (%) | At or beyond 3% |
|---|---|---|---|---|---|
| 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.00829 | 0.01059 | 27.7443 | yes |
| 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.01059 | 0.01106 | 4.4381 | yes |
| 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.01106 | 0.0093 | -15.9132 | yes |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.0093 | 0.01076 | 15.6989 | yes |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.01076 | 0.01093 | 1.5799 | no |
| 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 0.01093 | 0.00998 | -8.6917 | yes |
| 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 0.00998 | 0.01012 | 1.4028 | no |
| 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 0.01012 | 0.00921 | -8.9921 | yes |
| 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 0.00921 | 0.01028 | 11.6178 | yes |
| 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 0.01028 | 0.00965 | -6.1284 | yes |
```

The dated catalyst is visible in the venue's own record and nowhere else. MDT-USD closed the completed UTC bucket beginning 2026-08-24T00:00:00Z at 0.00537 US dollars, 76.0656 percent above its 0.00305 US-dollar prior close on base volume of 391612993 MDT, then closed the bucket beginning 2026-08-25T00:00:00Z at 0.01504 US dollars, a further 180.0745 percent, on base volume of 925777087 MDT against a 5743805.5 MDT median for the 52 completed buckets from 2026-07-01T00:00:00Z to 2026-08-23T00:00:00Z, and gave back -36.3697 percent in the bucket beginning 2026-08-26T00:00:00Z. [3]

The estimator behind this probability is a persistence statistic on an overlapping window, and a decaying shock and a durable regime look alike to it: the absolute moves of the last three completed buckets, 8.9921 percent, 11.6178 percent and 6.1284 percent, are already an order of magnitude below the 180.0745 percent bucket that opened the regime. [1-3]

The forecast is falsifiable on three separate observables, and each is stated so that it can be checked without any of the machinery behind this report. If the completed UTC daily bucket beginning 2026-09-07T00:00:00Z and ending 2026-09-08T00:00:00Z closes less than 3 percent away from its 0.00965 US-dollar prior close, this forecast was wrong for that window. [1-3]

If the ten completed UTC daily buckets ending 2026-09-12T00:00:00Z contain three or fewer absolute close-to-close moves at or above 3 percent, the elevated-volatility regime the case rests on has ended and the probability is no longer licensed by its driver. If daily base volume in MDT-USD returns to and holds below 5743805.5 MDT while daily notional turnover falls below 100000 US dollars, the flow condition the mechanism requires is absent and the case fails on its premise rather than on its outcome.

The ranking metric is an equal-weight blend of the Jeffreys-smoothed trailing-ten-bucket and full-history frequencies with which a candidate has moved at or beyond a threshold set at twice its own median absolute daily move, rounded to the nearest half percentage point with a three-percent floor, and admission required both a place at or above the 95th percentile of that ranked population and an issued probability at or above 0.37500000, which is the 0.30000000 base rate lifted by the declared minimum factor of 1.25. [1-2]

Across the calibration window from 2026-08-06T00:00:00Z to 2026-09-06T00:00:00Z the method issued 30 resolved observations, 9 of which resolved as hits, a calibration base rate of 0.30000000; the issued probabilities scored a Brier score of 0.19925000 against a climatology benchmark score of 0.21000000 on the identical cases, a margin of 0.01075000. [1-3]

## References

[1] Coinbase, Inc. Coinbase Exchange public market-data API, products endpoint: the venue's listed spot product register. https://api.exchange.coinbase.com/products/MDT-USD

[2] U.S. Department of the Treasury, Office of Debt Management. Daily Treasury Par Yield Curve Rates, calendar year 2026. https://home.treasury.gov/resource-center/data-chart-center/interest-rates/daily-treasury-rates.csv/2026/all?type=daily_treasury_yield_curve&field_tdr_date_value=2026&_format=csv

[3] Coinbase, Inc. Coinbase Exchange public market-data API, historic rates endpoint: daily (86400-second) candles for USD-quoted spot products. https://api.exchange.coinbase.com/products/{product_id}/candles?granularity=86400

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/06/test-ocupgrade1--security-crypto-id-mdt/
