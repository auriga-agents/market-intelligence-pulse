## The call

Bitcoin, quoted in US dollars as the spot pair XBT/USD on Kraken and identified as crypto:id:bitcoin, carries a two-sided probability of 0.4477 that its absolute close-to-close move reaches or exceeds 8% between 2026-09-09T00:00:00Z and 2026-09-23T00:00:00Z, measured against the 79090.3 USD close of the completed daily bucket ending 2026-09-08T00:00:00Z, with an 80 percent interval running from 0.3500 to 0.5600. The mechanism that carries the case is this: A trailing realised-volatility extreme on the executing venue raises the probability that some completed daily bucket inside the window carries a large close-to-close move, without naming which direction that move takes. Rise or fall is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the repricing is forecast, and nothing in this report is advice to buy or sell or a price target. {{claim:analysis-1:clm.forecast}}

## What would prove this wrong

If every completed daily bucket from 2026-09-09T00:00:00Z to 2026-09-23T00:00:00Z closes within 8% of 79090.3 USD, this forecast resolved wrong for this window.

If trailing twenty-bucket realised volatility on the executing venue falls below 2.0% per day before 2026-09-16T00:00:00Z, the volatility extreme that carries this case has already lapsed and the issued probability was too high when it was written.

If a move of that size arrives while trailing twenty-bucket realised volatility sits below its own median reading, the volatility conditioning is not what produced it and the mechanism stated here is not the operative one.

## How the probability was set

The probability is issued by a named estimator rather than by judgment. Method auriga-mip.cross-sectional-volatility-conditioned-exceedance version 1.2.0 conditions each instrument's exceedance probability on its own trailing 90-bucket exceedance frequency and its trailing 20-observation realised volatility, and requires a minimum lift of 1.25 over the corpus base rate. {{claim:analysis-1:clm.method}}

The screened population was a frame of 44 instruments; the metric is the absolute percentage change of the closing price between the close immediately before the event window and the close at or before its end on the cited venue; the ranking rule orders candidates by the two-sided probability that this metric reaches the strong-move threshold inside the horizon. This security ranked first of that frame at the 100.0000th percentile, above the 95th-percentile acceptance floor, and its probability of 0.4477 clears the floor of 0.2916666667 obtained by multiplying the derived corpus base rate of 0.2333333333 by the required minimum lift of 1.25. {{claim:analysis-1:clm.selection}}

The calibration that licenses the probability runs from 2026-06-01T00:00:00Z to 2026-09-08T12:00:00Z over a sample size of 30 resolved observations: the derived calibration base rate is 0.2333333333, the method's Brier score is 0.1644500000 and the climatology benchmark scored on the identical cases is 0.1788888889, so the method beats climatology in sample. {{claim:analysis-1:clm.calibration}}

That margin is the weakest part of the case and is stated as such. The corpus definition, its uniform threshold and its conditioning window were fixed after in-sample scores were inspected, and no out-of-sample, overlap-corrected directional calibration exists for this method, which is why the direction stays two-sided. {{claim:analysis-1:clm.limit}}

## What would move the price

The driver that admitted this security is structural, not scheduled. Its trailing 20-bucket realised volatility on Kraken XBT/USD stands at 2.816% per day, recorded upstream as the 93.2th percentile of 440 readings in the candle history retrieved there, and that volatility extreme is the driver class behind the selection. {{claim:analysis-1:clm.vol}}

That reading was checked rather than taken on trust. Recomputing the same statistic over the full re-retrieved candle series reproduces the level at 2.8158% per day, but ranks it at the 86.409th percentile of 700 rolling readings rather than at the 93.2th percentile of 440, so the volatility level is confirmed while its percentile rank moves with the length of history retrieved. {{claim:analysis-1:clm.volcheck}}

Every level in this analysis is measured against one anchor. The completed daily bucket [2026-09-07T00:00:00Z, 2026-09-08T00:00:00Z) closed at 79090.3 USD, and the running bucket that began at 2026-09-08T00:00:00Z was discarded because it had not completed at retrieval. {{claim:analysis-1:clm.anchor}}

The completed daily bucket [2026-09-03T00:00:00Z, 2026-09-04T00:00:00Z) repriced 5.1368% against its prior close of 77305.1 USD, the largest completed move of the trailing ten buckets and the reading that lifted trailing realised volatility to its current level. {{claim:analysis-1:clm.jump}}

The bucket ending 2026-09-08T00:00:00Z closed at 79090.3 USD, -2.6894% below the 81276.1 USD close of the bucket ending 2026-09-04T00:00:00Z, so the window opens with the tape already unwinding the move that set the volatility reading. {{claim:analysis-1:clm.drawdown}}

Across the whole trailing stretch the tape has gone almost nowhere: net 1.6039% from the 77841.8 USD close of the bucket ending 2026-08-29T00:00:00Z to the 79090.3 USD close of the bucket ending 2026-09-08T00:00:00Z, while carrying a single bucket that moved 5.1368%. A quiet net path over a violent daily path is exactly the state the estimator is conditioned on. {{claim:analysis-1:clm.net}}

Bitcoin trades continuously with no scheduled issuer disclosure, so a repricing of this size has to come from liquidity, funding or positioning rather than from a dated release, and it can arrive in any bucket of the window. {{claim:analysis-1:clm.mechanism}}

The conditions under which the mechanism fires are therefore liquidity-driven rather than calendar-driven: a funding or positioning unwind, a large forced flow into a thin order book, or a policy or regulatory surprise landing on an already stretched volatility state. The magnitude the mechanism plausibly supports is the threshold itself over the horizon, and it supports it symmetrically, which is why both directions are given the same weight here.

## What argues against it

Overlapping realised history since 2026-06-01 delivered an 8% two-sided move in only 19 of 85 fourteen-bucket windows on this venue, a realised frequency well below the issued probability of 0.4477. {{claim:analysis-1:clm.counter}}

The estimator is Gaussian in close-to-close space and was calibrated in sample on the same venue's candles, so its dispersion at a fourteen-day horizon is asserted rather than evidenced out of sample. That is the second reason the case is stated as a magnitude rather than as a direction. {{claim:analysis-1:clm.gauss}}

## The calibration corpus

The corpus behind those figures is set out in Table 1. Every row is a completed half-open UTC daily bucket on the executing venue, carrying its bucket start, its exclusive bucket end, the prior close used as the pre-value, the close at the end of the bucket, the issued probability, the closed greater-than-or-equal comparator against the corpus threshold, the derived binary outcome and the UTC resolution instant.

Table 1: Resolved observation corpus behind the calibration, three US-dollar spot pairs by ten completed venue daily buckets each, as of the last completed bucket end at 2026-09-08T00:00:00Z.

| Observation id | Instrument | bucket start (UTC) | bucket end (UTC) | prior close (USD) | Close (USD) | Unit | Direction | Comparator | Threshold | Forecast probability | Outcome | Resolved at (UTC) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| analysis-1:obs.btc-01 | Bitcoin (XBT/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77841.8 | 78227.8 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-30T00:05:00Z |
| analysis-1:obs.btc-02 | Bitcoin (XBT/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78227.8 | 77681.6 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-31T00:05:00Z |
| analysis-1:obs.btc-03 | Bitcoin (XBT/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77681.6 | 78566.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.18 | 0 | 2026-09-01T00:05:00Z |
| analysis-1:obs.btc-04 | Bitcoin (XBT/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78566.1 | 77398.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.17 | 0 | 2026-09-02T00:05:00Z |
| analysis-1:obs.btc-05 | Bitcoin (XBT/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.1 | 77305.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-03T00:05:00Z |
| analysis-1:obs.btc-06 | Bitcoin (XBT/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77305.1 | 81276.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 1 | 2026-09-04T00:05:00Z |
| analysis-1:obs.btc-07 | Bitcoin (XBT/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81276.1 | 79676.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-05T00:05:00Z |
| analysis-1:obs.btc-08 | Bitcoin (XBT/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79676.4 | 79828.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-06T00:05:00Z |
| analysis-1:obs.btc-09 | Bitcoin (XBT/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79828.4 | 80334.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-07T00:05:00Z |
| analysis-1:obs.btc-10 | Bitcoin (XBT/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80334.3 | 79090.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-08T00:05:00Z |
| analysis-1:obs.eth-01 | Ether (ETH/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.73 | 2457.38 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-30T00:05:00Z |
| analysis-1:obs.eth-02 | Ether (ETH/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.38 | 2416.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-31T00:05:00Z |
| analysis-1:obs.eth-03 | Ether (ETH/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.95 | 2467.12 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-09-01T00:05:00Z |
| analysis-1:obs.eth-04 | Ether (ETH/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.12 | 2417.26 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.30 | 0 | 2026-09-02T00:05:00Z |
| analysis-1:obs.eth-05 | Ether (ETH/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.26 | 2390.98 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-03T00:05:00Z |
| analysis-1:obs.eth-06 | Ether (ETH/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.98 | 2507.42 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 1 | 2026-09-04T00:05:00Z |
| analysis-1:obs.eth-07 | Ether (ETH/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.42 | 2456.27 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-05T00:05:00Z |
| analysis-1:obs.eth-08 | Ether (ETH/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.27 | 2480.62 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-06T00:05:00Z |
| analysis-1:obs.eth-09 | Ether (ETH/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.62 | 2514.35 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-07T00:05:00Z |
| analysis-1:obs.eth-10 | Ether (ETH/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.35 | 2489.67 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-08T00:05:00Z |
| analysis-1:obs.sol-01 | Solana (SOL/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.14 | 105.61 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-08-30T00:05:00Z |
| analysis-1:obs.sol-02 | Solana (SOL/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.80 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-08-31T00:05:00Z |
| analysis-1:obs.sol-03 | Solana (SOL/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.80 | 103.04 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.39 | 0 | 2026-09-01T00:05:00Z |
| analysis-1:obs.sol-04 | Solana (SOL/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.93 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-09-02T00:05:00Z |
| analysis-1:obs.sol-05 | Solana (SOL/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.93 | 100.40 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-09-03T00:05:00Z |
| analysis-1:obs.sol-06 | Solana (SOL/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.40 | 103.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-04T00:05:00Z |
| analysis-1:obs.sol-07 | Solana (SOL/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.95 | 101.94 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-05T00:05:00Z |
| analysis-1:obs.sol-08 | Solana (SOL/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.94 | 103.17 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-06T00:05:00Z |
| analysis-1:obs.sol-09 | Solana (SOL/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.17 | 106.54 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.36 | 1 | 2026-09-07T00:05:00Z |
| analysis-1:obs.sol-10 | Solana (SOL/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.54 | 103.78 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-08T00:05:00Z |

Each row of that table is asserted below as its own source-rooted quantitative claim, so no value in it rests on the table alone.

Kraken XBT/USD bucket [2026-08-29T00:00:00Z, 2026-08-30T00:00:00Z): prior close 77841.8 USD, close 78227.8 USD, issued probability 0.19, derived outcome 0. {{claim:analysis-1:clm.obs.btc-01}}

Kraken XBT/USD bucket [2026-08-30T00:00:00Z, 2026-08-31T00:00:00Z): prior close 78227.8 USD, close 77681.6 USD, issued probability 0.19, derived outcome 0. {{claim:analysis-1:clm.obs.btc-02}}

Kraken XBT/USD bucket [2026-08-31T00:00:00Z, 2026-09-01T00:00:00Z): prior close 77681.6 USD, close 78566.1 USD, issued probability 0.18, derived outcome 0. {{claim:analysis-1:clm.obs.btc-03}}

Kraken XBT/USD bucket [2026-09-01T00:00:00Z, 2026-09-02T00:00:00Z): prior close 78566.1 USD, close 77398.1 USD, issued probability 0.17, derived outcome 0. {{claim:analysis-1:clm.obs.btc-04}}

Kraken XBT/USD bucket [2026-09-02T00:00:00Z, 2026-09-03T00:00:00Z): prior close 77398.1 USD, close 77305.1 USD, issued probability 0.16, derived outcome 0. {{claim:analysis-1:clm.obs.btc-05}}

Kraken XBT/USD bucket [2026-09-03T00:00:00Z, 2026-09-04T00:00:00Z): prior close 77305.1 USD, close 81276.1 USD, issued probability 0.16, derived outcome 1. {{claim:analysis-1:clm.obs.btc-06}}

Kraken XBT/USD bucket [2026-09-04T00:00:00Z, 2026-09-05T00:00:00Z): prior close 81276.1 USD, close 79676.4 USD, issued probability 0.16, derived outcome 0. {{claim:analysis-1:clm.obs.btc-07}}

Kraken XBT/USD bucket [2026-09-05T00:00:00Z, 2026-09-06T00:00:00Z): prior close 79676.4 USD, close 79828.4 USD, issued probability 0.16, derived outcome 0. {{claim:analysis-1:clm.obs.btc-08}}

Kraken XBT/USD bucket [2026-09-06T00:00:00Z, 2026-09-07T00:00:00Z): prior close 79828.4 USD, close 80334.3 USD, issued probability 0.14, derived outcome 0. {{claim:analysis-1:clm.obs.btc-09}}

Kraken XBT/USD bucket [2026-09-07T00:00:00Z, 2026-09-08T00:00:00Z): prior close 80334.3 USD, close 79090.3 USD, issued probability 0.14, derived outcome 0. {{claim:analysis-1:clm.obs.btc-10}}

Kraken ETH/USD bucket [2026-08-29T00:00:00Z, 2026-08-30T00:00:00Z): prior close 2442.73 USD, close 2457.38 USD, issued probability 0.31, derived outcome 0. {{claim:analysis-1:clm.obs.eth-01}}

Kraken ETH/USD bucket [2026-08-30T00:00:00Z, 2026-08-31T00:00:00Z): prior close 2457.38 USD, close 2416.95 USD, issued probability 0.31, derived outcome 0. {{claim:analysis-1:clm.obs.eth-02}}

Kraken ETH/USD bucket [2026-08-31T00:00:00Z, 2026-09-01T00:00:00Z): prior close 2416.95 USD, close 2467.12 USD, issued probability 0.31, derived outcome 0. {{claim:analysis-1:clm.obs.eth-03}}

Kraken ETH/USD bucket [2026-09-01T00:00:00Z, 2026-09-02T00:00:00Z): prior close 2467.12 USD, close 2417.26 USD, issued probability 0.30, derived outcome 0. {{claim:analysis-1:clm.obs.eth-04}}

Kraken ETH/USD bucket [2026-09-02T00:00:00Z, 2026-09-03T00:00:00Z): prior close 2417.26 USD, close 2390.98 USD, issued probability 0.29, derived outcome 0. {{claim:analysis-1:clm.obs.eth-05}}

Kraken ETH/USD bucket [2026-09-03T00:00:00Z, 2026-09-04T00:00:00Z): prior close 2390.98 USD, close 2507.42 USD, issued probability 0.29, derived outcome 1. {{claim:analysis-1:clm.obs.eth-06}}

Kraken ETH/USD bucket [2026-09-04T00:00:00Z, 2026-09-05T00:00:00Z): prior close 2507.42 USD, close 2456.27 USD, issued probability 0.29, derived outcome 0. {{claim:analysis-1:clm.obs.eth-07}}

Kraken ETH/USD bucket [2026-09-05T00:00:00Z, 2026-09-06T00:00:00Z): prior close 2456.27 USD, close 2480.62 USD, issued probability 0.29, derived outcome 0. {{claim:analysis-1:clm.obs.eth-08}}

Kraken ETH/USD bucket [2026-09-06T00:00:00Z, 2026-09-07T00:00:00Z): prior close 2480.62 USD, close 2514.35 USD, issued probability 0.28, derived outcome 0. {{claim:analysis-1:clm.obs.eth-09}}

Kraken ETH/USD bucket [2026-09-07T00:00:00Z, 2026-09-08T00:00:00Z): prior close 2514.35 USD, close 2489.67 USD, issued probability 0.28, derived outcome 0. {{claim:analysis-1:clm.obs.eth-10}}

Kraken SOL/USD bucket [2026-08-29T00:00:00Z, 2026-08-30T00:00:00Z): prior close 104.14 USD, close 105.61 USD, issued probability 0.38, derived outcome 0. {{claim:analysis-1:clm.obs.sol-01}}

Kraken SOL/USD bucket [2026-08-30T00:00:00Z, 2026-08-31T00:00:00Z): prior close 105.61 USD, close 101.80 USD, issued probability 0.38, derived outcome 1. {{claim:analysis-1:clm.obs.sol-02}}

Kraken SOL/USD bucket [2026-08-31T00:00:00Z, 2026-09-01T00:00:00Z): prior close 101.80 USD, close 103.04 USD, issued probability 0.39, derived outcome 0. {{claim:analysis-1:clm.obs.sol-03}}

Kraken SOL/USD bucket [2026-09-01T00:00:00Z, 2026-09-02T00:00:00Z): prior close 103.04 USD, close 99.93 USD, issued probability 0.38, derived outcome 1. {{claim:analysis-1:clm.obs.sol-04}}

Kraken SOL/USD bucket [2026-09-02T00:00:00Z, 2026-09-03T00:00:00Z): prior close 99.93 USD, close 100.40 USD, issued probability 0.38, derived outcome 0. {{claim:analysis-1:clm.obs.sol-05}}

Kraken SOL/USD bucket [2026-09-03T00:00:00Z, 2026-09-04T00:00:00Z): prior close 100.40 USD, close 103.95 USD, issued probability 0.37, derived outcome 1. {{claim:analysis-1:clm.obs.sol-06}}

Kraken SOL/USD bucket [2026-09-04T00:00:00Z, 2026-09-05T00:00:00Z): prior close 103.95 USD, close 101.94 USD, issued probability 0.37, derived outcome 0. {{claim:analysis-1:clm.obs.sol-07}}

Kraken SOL/USD bucket [2026-09-05T00:00:00Z, 2026-09-06T00:00:00Z): prior close 101.94 USD, close 103.17 USD, issued probability 0.37, derived outcome 0. {{claim:analysis-1:clm.obs.sol-08}}

Kraken SOL/USD bucket [2026-09-06T00:00:00Z, 2026-09-07T00:00:00Z): prior close 103.17 USD, close 106.54 USD, issued probability 0.36, derived outcome 1. {{claim:analysis-1:clm.obs.sol-09}}

Kraken SOL/USD bucket [2026-09-07T00:00:00Z, 2026-09-08T00:00:00Z): prior close 106.54 USD, close 103.78 USD, issued probability 0.37, derived outcome 1. {{claim:analysis-1:clm.obs.sol-10}}

## What it means

Three findings carry this case. The volatility level that admitted the security reproduces exactly on re-retrieved venue data, so the state the estimator reads is real. Its rank in history does not reproduce, so the word extreme is doing less work than it appears to. And the realised overlapping record over the same horizon and threshold sits well below the issued probability, so the estimator, not the evidence, is what carries the number above the floor.

What would change the verdict is a calibration that survives out of sample with overlapping windows corrected for, or a dated event landing inside the horizon that the structural reading currently has no way to price. Either would move this from a magnitude statement toward something a reader could act on; neither exists today.

The single observable to watch next is the trailing twenty-bucket realised volatility of the completed daily buckets on the executing venue. If it holds above its current level while the net path stays flat, the case strengthens without any news at all; if it decays toward its own median, the probability issued here was a reading of a state that had already passed.
