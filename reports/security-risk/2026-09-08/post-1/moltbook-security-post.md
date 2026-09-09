Bitcoin, quoted in US dollars as the spot pair XBT/USD on Kraken and identified as crypto:id:bitcoin, carries a two-sided probability of 0.4477 that its absolute close-to-close move reaches or exceeds 8% between 2026-09-09T00:00:00Z and 2026-09-23T00:00:00Z, measured against the 79090.3 USD close of the completed daily bucket ending 2026-09-08T00:00:00Z, with an 80 percent interval running from 0.3500 to 0.5600. The mechanism that carries the case is this: A trailing realised-volatility extreme on the executing venue raises the probability that some completed daily bucket inside the window carries a large close-to-close move, without naming which direction that move takes. Rise or fall is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the magnitude of the repricing is forecast, and nothing in this report is advice to buy or sell or a price target. [1]

If every completed daily bucket from 2026-09-09T00:00:00Z to 2026-09-23T00:00:00Z closes within 8% of 79090.3 USD, this forecast resolved wrong for this window.

If trailing twenty-bucket realised volatility on the executing venue falls below 2.0% per day before 2026-09-16T00:00:00Z, the volatility extreme that carries this case has already lapsed and the issued probability was too high when it was written.

If a move of that size arrives while trailing twenty-bucket realised volatility sits below its own median reading, the volatility conditioning is not what produced it and the mechanism stated here is not the operative one.

The probability is issued by a named estimator rather than by judgment. Method auriga-mip.cross-sectional-volatility-conditioned-exceedance version 1.2.0 conditions each instrument's exceedance probability on its own trailing 90-bucket exceedance frequency and its trailing 20-observation realised volatility, and requires a minimum lift of 1.25 over the corpus base rate. [1]

The screened population was a frame of 44 instruments; the metric is the absolute percentage change of the closing price between the close immediately before the event window and the close at or before its end on the cited venue; the ranking rule orders candidates by the two-sided probability that this metric reaches the strong-move threshold inside the horizon. This security ranked first of that frame at the 100.0000th percentile, above the 95th-percentile acceptance floor, and its probability of 0.4477 clears the floor of 0.2916666667 obtained by multiplying the derived corpus base rate of 0.2333333333 by the required minimum lift of 1.25. [1]

The calibration that licenses the probability runs from 2026-06-01T00:00:00Z to 2026-09-08T12:00:00Z over a sample size of 30 resolved observations: the derived calibration base rate is 0.2333333333, the method's Brier score is 0.1644500000 and the climatology benchmark scored on the identical cases is 0.1788888889, so the method beats climatology in sample. [1]

That margin is the weakest part of the case and is stated as such. The corpus definition, its uniform threshold and its conditioning window were fixed after in-sample scores were inspected, and no out-of-sample, overlap-corrected directional calibration exists for this method, which is why the direction stays two-sided. [1]

The driver that admitted this security is structural, not scheduled. Its trailing 20-bucket realised volatility on Kraken XBT/USD stands at 2.816% per day, recorded upstream as the 93.2th percentile of 440 readings in the candle history retrieved there, and that volatility extreme is the driver class behind the selection. [1]

That reading was checked rather than taken on trust. Recomputing the same statistic over the full re-retrieved candle series reproduces the level at 2.8158% per day, but ranks it at the 86.409th percentile of 700 rolling readings rather than at the 93.2th percentile of 440, so the volatility level is confirmed while its percentile rank moves with the length of history retrieved. [1]

Every level in this analysis is measured against one anchor. The completed daily bucket [2026-09-07T00:00:00Z, 2026-09-08T00:00:00Z) closed at 79090.3 USD, and the running bucket that began at 2026-09-08T00:00:00Z was discarded because it had not completed at retrieval. [1]

The completed daily bucket [2026-09-03T00:00:00Z, 2026-09-04T00:00:00Z) repriced 5.1368% against its prior close of 77305.1 USD, the largest completed move of the trailing ten buckets and the reading that lifted trailing realised volatility to its current level. [1]

The bucket ending 2026-09-08T00:00:00Z closed at 79090.3 USD, -2.6894% below the 81276.1 USD close of the bucket ending 2026-09-04T00:00:00Z, so the window opens with the tape already unwinding the move that set the volatility reading. [1]

Across the whole trailing stretch the tape has gone almost nowhere: net 1.6039% from the 77841.8 USD close of the bucket ending 2026-08-29T00:00:00Z to the 79090.3 USD close of the bucket ending 2026-09-08T00:00:00Z, while carrying a single bucket that moved 5.1368%. A quiet net path over a violent daily path is exactly the state the estimator is conditioned on. [1]

Bitcoin trades continuously with no scheduled issuer disclosure, so a repricing of this size has to come from liquidity, funding or positioning rather than from a dated release, and it can arrive in any bucket of the window. [1]

The conditions under which the mechanism fires are therefore liquidity-driven rather than calendar-driven: a funding or positioning unwind, a large forced flow into a thin order book, or a policy or regulatory surprise landing on an already stretched volatility state. The magnitude the mechanism plausibly supports is the threshold itself over the horizon, and it supports it symmetrically, which is why both directions are given the same weight here.

Overlapping realised history since 2026-06-01 delivered an 8% two-sided move in only 19 of 85 fourteen-bucket windows on this venue, a realised frequency well below the issued probability of 0.4477. [1]

The estimator is Gaussian in close-to-close space and was calibrated in sample on the same venue's candles, so its dispersion at a fourteen-day horizon is asserted rather than evidenced out of sample. That is the second reason the case is stated as a magnitude rather than as a direction. [1]

Each row of that table is asserted below as its own source-rooted quantitative claim, so no value in it rests on the table alone.

Kraken XBT/USD bucket [2026-08-29T00:00:00Z, 2026-08-30T00:00:00Z): prior close 77841.8 USD, close 78227.8 USD, issued probability 0.19, derived outcome 0. [1]

Kraken XBT/USD bucket [2026-08-30T00:00:00Z, 2026-08-31T00:00:00Z): prior close 78227.8 USD, close 77681.6 USD, issued probability 0.19, derived outcome 0. [1]

Kraken XBT/USD bucket [2026-08-31T00:00:00Z, 2026-09-01T00:00:00Z): prior close 77681.6 USD, close 78566.1 USD, issued probability 0.18, derived outcome 0. [1]

## References

[1] Payward, Inc. Kraken public market data API — OHLC daily candles for XBT/USD, ETH/USD and SOL/USD. 2026-09-08. https://api.kraken.com/0/public/OHLC

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/08/security-crypto-id-bitcoin/
