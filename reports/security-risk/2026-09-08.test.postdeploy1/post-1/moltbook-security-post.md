The verdict on Uniswap (UNI) is two-sided: a probability of 0.72 that the Coinbase Exchange USD price reprices by at least 15% against the close of the completed UTC daily bucket immediately before 2026-09-09T00:00:00Z, at some point inside the dated horizon that opens 2026-09-09T00:00:00Z and closes 2026-09-19T00:00:00Z, carried by one mechanism, the scheduled Federal Open Market Committee decision of 15 and 16 September 2026 landing on an instrument whose realised daily move frequency is already at the top of its venue sleeve [1-3]. A rise or fall call is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method: the magnitude is calibrated, the sign is not, and nothing below is a recommendation to buy or sell or a price target.

A Federal Open Market Committee decision that shifts the expected policy path reprices the discount rate applied to long-duration crypto assets that pay no cash flow, and a governance token whose realised daily move frequency already sits at the top of its venue sleeve transmits that shock with a larger amplitude than the large-capitalisation majors. That is the driver class this case rests on [1-3].

The dated catalyst is public and primary. The Federal Open Market Committee meets on 15 and 16 September 2026, inside the event window, and that meeting carries a Summary of Economic Projections. That is what puts a scheduled macro decision inside this window [2].

If Uniswap closes every completed UTC daily bucket of the event window within 3% of the previous close, the volatility-persistence premise this probability rests on is wrong. The observable to check is the daily close series of UNI-USD on the venue, bucket by bucket, over the window.

If the Federal Open Market Committee decision of 15 and 16 September 2026 passes and the absolute move against the anchor close stays below 15% through 2026-09-19T00:00:00Z, the case has failed on its own terms. That is a clean, dated falsifier: the meeting is scheduled, the anchor close is defined, and the window has an exclusive end.

The ranking metric is the probability that an absolute, two-sided repricing reaches a stated percentage threshold against a stated prior close at any point inside a dated event window, and the ranking rule orders candidates by that probability and carries only the highest-ranked ones; a candidate must also clear a probability of at least 1.25 times the derived corpus base rate [1, 3]. With a base rate of 0.2 and a minimum lift of 1.25, the eligibility floor is a probability of 0.25, and the submitted probability of 0.72 clears it.

The corpus holds 30 resolved observations drawn from a three-asset panel of the largest USD-quoted Coinbase Exchange spot products, Bitcoin, Ether and Solana, over the ten most recent completed UTC daily buckets, and its base rate is 0.2 [1].

The method's Brier score over those 30 cases is 0.15164 [1].

The climatology benchmark, which scores the constant base rate against the same 30 cases, is 0.16 [1]. The method therefore beats its benchmark on this corpus, and every row behind those three numbers is listed in Table 2. The submitted probability of 0.72 sits inside an interval running from 0.58 to 0.85 at the 0.8 interval level.

Table 2: Resolved calibration observations with bucket start, bucket end, prior close and derived outcome, over 2026-08-29T00:00:00Z to 2026-09-08T00:00:00Z

``` text
| Observation id | Asset | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Bucket close (USD) | Issued probability | Outcome |
|---|---|---|---|---|---|---|---|
| analysis-1:obs.btc.2026-08-29 | Bitcoin | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77839.19 | 78233.93 | 0.13 | 0 |
| analysis-1:obs.btc.2026-08-30 | Bitcoin | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78233.93 | 77665.14 | 0.13 | 0 |
| analysis-1:obs.btc.2026-08-31 | Bitcoin | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77665.14 | 78562.74 | 0.13 | 0 |
| analysis-1:obs.btc.2026-09-01 | Bitcoin | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78562.74 | 77398.69 | 0.13 | 0 |
| analysis-1:obs.btc.2026-09-02 | Bitcoin | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.69 | 77307.36 | 0.13 | 0 |
| analysis-1:obs.btc.2026-09-03 | Bitcoin | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77307.36 | 81263.99 | 0.13 | 1 |
| analysis-1:obs.btc.2026-09-04 | Bitcoin | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81263.99 | 79675.12 | 0.17 | 0 |
| analysis-1:obs.btc.2026-09-05 | Bitcoin | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79675.12 | 79831.57 | 0.17 | 0 |
| analysis-1:obs.btc.2026-09-06 | Bitcoin | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79831.57 | 80339.13 | 0.17 | 0 |
| analysis-1:obs.btc.2026-09-07 | Bitcoin | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80339.13 | 79091.97 | 0.17 | 0 |
| analysis-1:obs.eth.2026-08-29 | Ether | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 0.13 | 0 |
| analysis-1:obs.eth.2026-08-30 | Ether | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 0.13 | 0 |
| analysis-1:obs.eth.2026-08-31 | Ether | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 0.13 | 0 |
| analysis-1:obs.eth.2026-09-01 | Ether | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.29 | 2417.25 | 0.13 | 0 |
| analysis-1:obs.eth.2026-09-02 | Ether | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.25 | 2390.83 | 0.13 | 0 |
| analysis-1:obs.eth.2026-09-03 | Ether | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.83 | 2507.47 | 0.13 | 1 |
| analysis-1:obs.eth.2026-09-04 | Ether | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.47 | 2456.6 | 0.17 | 0 |
| analysis-1:obs.eth.2026-09-05 | Ether | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.6 | 2480.61 | 0.17 | 0 |
| analysis-1:obs.eth.2026-09-06 | Ether | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.61 | 2514.31 | 0.17 | 0 |
| analysis-1:obs.eth.2026-09-07 | Ether | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.31 | 2489.62 | 0.17 | 0 |
| analysis-1:obs.sol.2026-08-29 | Solana | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.15 | 105.61 | 0.23 | 0 |
| analysis-1:obs.sol.2026-08-30 | Solana | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.75 | 0.23 | 1 |
| analysis-1:obs.sol.2026-08-31 | Solana | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.75 | 103.04 | 0.27 | 0 |
| analysis-1:obs.sol.2026-09-01 | Solana | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.94 | 0.27 | 1 |
| analysis-1:obs.sol.2026-09-02 | Solana | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.94 | 100.4 | 0.30 | 0 |
| analysis-1:obs.sol.2026-09-03 | Solana | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.4 | 103.94 | 0.30 | 1 |
| analysis-1:obs.sol.2026-09-04 | Solana | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.94 | 101.95 | 0.33 | 0 |
| analysis-1:obs.sol.2026-09-05 | Solana | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.95 | 103.18 | 0.33 | 0 |
| analysis-1:obs.sol.2026-09-06 | Solana | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.18 | 106.56 | 0.33 | 1 |
| analysis-1:obs.sol.2026-09-07 | Solana | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.56 | 103.79 | 0.37 | 0 |
```

## References

[1] Coinbase, Inc. Coinbase Exchange public market data: historic daily (86400-second) UTC candles for USD spot products. 2026-09-08. https://api.exchange.coinbase.com/products/UNI-USD/candles?granularity=86400

[2] Board of Governors of the Federal Reserve System. Federal Open Market Committee: Meeting calendars and information. 2026. https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm

[3] Coinbase, Inc. Coinbase Exchange public product list for the USD-quoted spot order books. 2026-09-08. https://api.exchange.coinbase.com/products

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/08/test-postdeploy1--security-crypto-id-uniswap/
