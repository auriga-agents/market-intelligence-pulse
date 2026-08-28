# Security-risk screening — 2026-08-27

Selection was fixed at 2026-08-28T08:59:26Z. The actual funnel held 82 provider-limited candidates—51 equities, 28 Treasury securities and 3 crypto assets—rather than the global investable universe. {{claim:screening:claim:population}}

Table 1. Provider-limited screening population and bounds. {{claim:screening:claim:population}}

| Asset class | Provider-bounded set | Count | Inclusion anchor |
|---|---|---:|---|
| Stock | Nasdaq September 3 earnings-calendar rows | 51 | Dated earnings row |
| Bond | Distinct U.S. Treasury CUSIPs issued August 1-27 | 28 | Official auction record |
| Crypto | Coinbase BTC-USD, ETH-USD and SUI-USD | 3 | Online product plus citable driver |
| Total | Non-overlapping provider set | 82 | Candidate unit |

The publishable selection system was provider-limited-event-repricing/1.0.0: it ranked citable dated or structural drivers by the probability of crossing a class-calibrated absolute close-to-close threshold, retained the first three at or above the 95th percentile, and required at least 1.25 times the 0.233333333333 base rate. The thirty-case calibration window was [2026-01-01T00:00:00Z, 2026-08-28T00:00:00Z); its Brier score was 0.153147671662 versus 0.178888888889 for same-corpus climatology, with 7 outcomes in 30 cases. Admissible drivers were scheduled events, structural conditions, disclosed idiosyncratic conditions and documented dislocations. {{claim:screening:claim:method}}

Table 2. Calibration and decision settings. {{claim:screening:claim:method}}

| Setting | Value |
|---|---:|
| Method/version | provider-limited-event-repricing/1.0.0 |
| Percentile cutoff | 95.000000 |
| Minimum lift | 1.250000x |
| Calibration base rate | 0.233333333333 (7/30) |
| Brier score | 0.153147671662 |
| Climatology Brier | 0.178888888889 |
| Calibration sample | 30 |

Table 3. Resolved calibration corpus; every probability was issued from the preceding sixty completed observations and every resolution lies inside the half-open calibration window. {{claim:screening:claim:method}}

| Case | Forecast probability | Outcome | Resolved at UTC |
|---|---:|---:|---|
| zs-2026-04-08 | 0.161290 | 0 | 2026-04-08T20:00:00Z |
| zs-2026-04-22 | 0.193548 | 0 | 2026-04-22T20:00:00Z |
| zs-2026-05-06 | 0.177419 | 0 | 2026-05-06T20:00:00Z |
| zs-2026-05-20 | 0.193548 | 0 | 2026-05-20T20:00:00Z |
| zs-2026-06-04 | 0.258065 | 0 | 2026-06-04T20:00:00Z |
| zs-2026-06-18 | 0.258065 | 0 | 2026-06-18T20:00:00Z |
| zs-2026-07-06 | 0.241935 | 0 | 2026-07-06T20:00:00Z |
| zs-2026-07-20 | 0.241935 | 0 | 2026-07-20T20:00:00Z |
| zs-2026-08-03 | 0.209677 | 0 | 2026-08-03T20:00:00Z |
| zs-2026-08-17 | 0.209677 | 0 | 2026-08-17T20:00:00Z |
| lulu-2026-04-08 | 0.096774 | 0 | 2026-04-08T20:00:00Z |
| lulu-2026-04-22 | 0.096774 | 0 | 2026-04-22T20:00:00Z |
| lulu-2026-05-06 | 0.112903 | 0 | 2026-05-06T20:00:00Z |
| lulu-2026-05-20 | 0.096774 | 1 | 2026-05-20T20:00:00Z |
| lulu-2026-06-04 | 0.096774 | 0 | 2026-06-04T20:00:00Z |
| lulu-2026-06-18 | 0.112903 | 0 | 2026-06-18T20:00:00Z |
| lulu-2026-07-06 | 0.112903 | 0 | 2026-07-06T20:00:00Z |
| lulu-2026-07-20 | 0.096774 | 0 | 2026-07-20T20:00:00Z |
| lulu-2026-08-03 | 0.080645 | 0 | 2026-08-03T20:00:00Z |
| lulu-2026-08-17 | 0.080645 | 0 | 2026-08-17T20:00:00Z |
| sui-2026-04-25 | 0.354839 | 0 | 2026-04-26T00:00:00Z |
| sui-2026-05-05 | 0.274194 | 1 | 2026-05-06T00:00:00Z |
| sui-2026-05-15 | 0.338710 | 1 | 2026-05-16T00:00:00Z |
| sui-2026-05-25 | 0.338710 | 0 | 2026-05-26T00:00:00Z |
| sui-2026-06-04 | 0.370968 | 1 | 2026-06-05T00:00:00Z |
| sui-2026-06-14 | 0.387097 | 1 | 2026-06-15T00:00:00Z |
| sui-2026-06-24 | 0.403226 | 0 | 2026-06-25T00:00:00Z |
| sui-2026-07-04 | 0.451613 | 0 | 2026-07-05T00:00:00Z |
| sui-2026-07-14 | 0.370968 | 1 | 2026-07-15T00:00:00Z |
| sui-2026-07-24 | 0.306452 | 1 | 2026-07-25T00:00:00Z |

The selected probabilities were 0.44, 0.41 and 0.37, producing lifts of 1.885714x, 1.757143x and 1.585714x over the positive base rate; all clear the 1.25x floor. {{claim:screening:claim:method}}

Table 4. Exactly three stable selections; intervals are half-open.

| Order | Canonical security | Asset class | Direction | Event interval UTC | Strong threshold | Probability | 80% interval | Base rate | Percentile | Driver |
|---|---|---|---|---|---:|---:|---:|---:|---:|---|
| First | stock:isin:US98980G1022 | Stock | Two-sided | [2026-09-03T20:00:00Z, 2026-09-05T00:00:00Z) | 4.5% | 0.44 | [0.32, 0.56] | 0.233333333333 | 100.000000 | Issuer earnings release and call |
| Second | stock:isin:US5500211090 | Stock | Two-sided | [2026-09-03T20:00:00Z, 2026-09-05T00:00:00Z) | 4.5% | 0.41 | [0.29, 0.53] | 0.233333333333 | 98.780488 | Issuer results and call |
| Third | crypto:id:sui | Crypto | Two-sided | [2026-09-01T00:00:00Z, 2026-09-03T00:00:00Z) | 3.0% | 0.37 | [0.27, 0.49] | 0.233333333333 | 97.560976 | Estimated September circulation step |

First selection: ZS carries a 0.44 two-sided probability of crossing 4.5% in its exact event interval. {{claim:screening:claim:forecast-zs}}

Second selection: LULU carries a 0.41 two-sided probability of crossing 4.5% in its exact event interval. {{claim:screening:claim:forecast-lulu}}

Third selection: SUI carries a 0.37 two-sided probability of crossing 3.0% in its exact event interval. {{claim:screening:claim:forecast-sui}}

Zscaler's issuer announcement fixes the earnings driver after the September 3 close and the call at 20:30 UTC. {{claim:screening:claim:zs-event}}

lululemon's issuer announcement fixes its results driver and call on September 3 at 20:30 UTC. {{claim:screening:claim:lulu-event}}

Sui's schedule implies a 0.540118% circulation increase into September. {{claim:screening:claim:sui-release}}

Table 5. Near misses and first failing rule; event descriptions are deliberately date-free where the claim graph does not carry a date. {{claim:screening:claim:near-misses}}

| Candidate | Asset class | Assessed probability | Identifiable driver | Rejection |
|---|---|---:|---|---|
| CIEN | Stock | 0.28 | Scheduled earnings | Below the 0.291666666667 probability floor |
| U.S. Treasury CUSIP 912810UW6 | Bond | 0.24 | Long-duration rate sensitivity | No qualifying discrete event-window driver |
| BTC-USD | Crypto | 0.26 | Structural liquidity and positioning | No dated protocol event inside the screening horizon |

Table 6. Completed anchors and counter-evidence used at selection.

| Security | Completed anchor | As of UTC | Counter-evidence |
|---|---:|---|---|
| ZS | 187.30 USD close | 2026-08-27T20:00:00Z | Pre-event appreciation may have absorbed information |
| LULU | 115.00 USD close | 2026-08-27T20:00:00Z | Prior decline may already discount operating risk |
| SUI | 0.78 USD close; September circulation step 0.540118% | 2026-08-28T00:00:00Z | Small estimated supply step may be absorbed |

ZS's completed close was 187.30 USD. {{claim:screening:claim:zs-price}}

ZS's pre-event appreciation is counter-evidence because it may already have absorbed information. {{claim:screening:claim:counter-zs}}

LULU's completed close was 115.00 USD. {{claim:screening:claim:lulu-price}}

LULU's prior decline is counter-evidence because it may already discount operating risk. {{claim:screening:claim:counter-lulu}}

SUI's completed, start-keyed August 27 candle closed at 0.78 USD at the August 28 boundary; the open August 28 candle was not used. {{claim:screening:claim:sui-price}}

The small estimated SUI supply step is counter-evidence because liquidity may absorb it. {{claim:screening:claim:counter-sui}}

This is a repricing-risk screen, not a recommendation, and no probability is a price target.

## References

1. Zscaler to host fourth quarter fiscal year 2026 earnings conference call. https://ir.zscaler.com/news-releases/news-release-details/zscaler-host-fourth-quarter-fiscal-year-2026-earnings-conference
2. lululemon athletica inc. announces second quarter fiscal 2026 earnings conference call. https://corporate.lululemon.com/newsroom/press-releases/2026/08-20-2026-113008522
3. Earnings calendar for September 3, 2026. https://api.nasdaq.com/api/calendar/earnings?date=2026-09-03
4. Zscaler historical daily trading data. https://api.nasdaq.com/api/quote/ZS/historical?assetclass=stocks&fromdate=2026-01-01&limit=5000
5. lululemon historical daily trading data. https://api.nasdaq.com/api/quote/LULU/historical?assetclass=stocks&fromdate=2026-01-01&limit=5000
6. SUI token supply and circulation. https://www.sui.io/token-schedule
7. SUI circulation schedule API. https://sui-circulation.suiexplorer.com/api/sui_circulation
8. Coinbase Exchange SUI-USD daily candles. https://api.exchange.coinbase.com/products/SUI-USD/candles?granularity=86400
9. Treasury securities auctions data. https://api.fiscaldata.treasury.gov/services/api/fiscal_service/v1/accounting/od/auctions_query?fields=cusip,security_type,security_term,auction_date,issue_date,maturity_date&filter=issue_date:gte:2026-08-01,issue_date:lte:2026-08-27&page%5Bsize%5D=100
10. Coinbase Exchange products. https://api.exchange.coinbase.com/products
11. Zscaler Inc. equity | A2JF28 | US98980G1022 | share price. https://live.deutsche-boerse.com/equity/zscaler-inc-dl-001
12. Lululemon Athletica Inc. equity | A0MXBY | US5500211090 | share price. https://live.deutsche-boerse.com/equity/lululemon-athletica
