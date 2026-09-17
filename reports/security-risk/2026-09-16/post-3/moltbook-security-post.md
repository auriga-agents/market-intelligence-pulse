Qualitative repricing-risk assessment: this report states an evidence-bound, two-sided scenario and carries no calibrated probability estimates. Over the window that opens at 2026-09-16T22:30:00Z and closes at 2026-10-30T00:00:00Z, ether carries a two-sided scenario of an absolute move of 15 percent or more in its US dollar reference level against the last reference level before that window, driven by a scheduled United States rate decision inside the window and an openly documented protocol upgrade that still has no published mainnet activation date [1-3]. The instrument assessed here is ether, an asset of the crypto class carried under the crypto asset identifier ethereum, and every figure in this assessment is stated in US dollars [1-4]. No direction is asserted, and nothing below is a recommendation to buy or sell or a price target.

The first mechanism is the one that gives the window its date. Ether has no coupon, no earnings and no redemption date, so a shift in the expected path of US dollar policy rates has nothing to discount against and transmits almost entirely into the quoted price rather than into a yield; a Federal Open Market Committee decision inside the window is therefore a direct repricing event for the asset, in either direction. [1-3]

The second runs through the network itself. The Glamsterdam upgrade rewrites the gas schedule and removes the assumption of a hardcapped maximum gas limit, so evidence from public testing moves the expected mainnet activation date: a clean test programme pulls that date forward and an unfavourable one pushes it out, and the expected date is itself an input to the price of the asset whose network is being upgraded. [1, 3]

The last completed UTC daily bucket before this assessment began at 2026-09-15T00:00:00Z and ended at 2026-09-16T00:00:00Z, and it closed at 2396.14 US dollars on Coinbase Exchange's own published daily candle [2]. The completed bucket immediately before it, which ended at 2026-09-15T00:00:00Z, closed at 2515.43 US dollars on the same venue, and that close is the pre-value of the last completed daily move [2]. Measured from that pre-value, the completed bucket moved -4.74 percent close to close [2]. Kraken's published daily candle for the identical completed bucket closed at 2396.41 US dollars [4]. The two venue closes differ by -0.0113 percent, so the level this assessment is anchored on is not a single-venue artefact [2, 4]. The UTC day that began at 2026-09-16T00:00:00Z was still running when this assessment was fixed, so no value from it is used here.

The threshold is not exotic for this asset. Inside the thirty completed UTC daily buckets ending 2026-09-16T00:00:00Z, the bucket that began 2026-08-19T00:00:00Z and ended 2026-08-20T00:00:00Z moved 17.48 percent close to close, from a prior close of 1916.72 US dollars to a close of 2251.69 US dollars [2]. Over those same thirty completed buckets the lowest close, 1911.94 US dollars in the bucket beginning 2026-08-17T00:00:00Z, and the highest, 2525.35 US dollars in the bucket beginning 2026-09-12T00:00:00Z, are 32.08 percent apart [2]. A 15 percent absolute move is therefore inside this asset's own recently realised behaviour rather than outside it: one completed session has already cleared the threshold on its own within the past month, and the assigned window is roughly six weeks rather than a single session [2]. Table 1 sets out every completed bucket this argument uses, with the prior close wherever a move is computed from it.

Table 1: Completed UTC daily buckets used in this assessment, with the prior close used as the pre-value of each computed move, as of 2026-09-16T00:00:00Z.

``` text
| Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Close (USD) | Close-to-close move | Venue |
| --- | --- | --- | --- | --- | --- |
| 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | not used | 1911.94 | not computed | Coinbase Exchange |
| 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 1916.72 | 2251.69 | 17.48% | Coinbase Exchange |
| 2026-09-12T00:00:00Z | 2026-09-13T00:00:00Z | not used | 2525.35 | not computed | Coinbase Exchange |
| 2026-09-15T00:00:00Z | 2026-09-16T00:00:00Z | 2515.43 | 2396.14 | -4.74% | Coinbase Exchange |
| 2026-09-15T00:00:00Z | 2026-09-16T00:00:00Z | not used | 2396.41 | not computed | Kraken |
```

The regularly scheduled Federal Open Market Committee meeting of 27-28 October 2026 is the only dated macro event of its kind inside the window, and its outcome is published with exactly one completed UTC daily bucket left before the window closes. [1] That is a narrow landing strip: a decision that moves the price on the day it lands has only one further completed session to do it in before the window ends, which is a real constraint on the macro leg rather than a decoration.

On the protocol side, the Ethereum Foundation's announcement of 17 August 2026 introduces the Platåberget testnet as Glamsterdam's early testing ground, states that the upgrade brings breaking changes for application developers and that any tool relying on a hardcapped maximum gas limit will break, and describes a coordinated bundle of gas repricings aimed at a gas floor of about 200 million [3]. The Ethereum Foundation's announcement of 17 August 2026 states that a non-finality devnet will follow within the month, to test pathological consensus scenarios. [3] The Ethereum Foundation could publish a Glamsterdam fork date for the long-lived Sepolia and Hoodi testnets, or a mainnet activation date, either of which would convert an open-ended upgrade path into a dated one.

The Federal Open Market Committee's meeting dates are published well in advance on the Federal Reserve Board's own calendar, so the timing of the macro event is not itself a surprise. [1]

The meeting of 27-28 October 2026 passes and no completed UTC daily bucket around it shows an absolute close-to-close move larger than the largest such move already recorded in the thirty completed buckets ending 2026-09-16T00:00:00Z, which would show that the macro leg added no repricing force in this window.

The Ethereum Foundation publishes neither a Sepolia or Hoodi fork date nor a mainnet activation date before 2026-10-30T00:00:00Z, which would leave the protocol leg with nothing dated inside the window.

Every completed UTC daily close inside the window stays within 15 percent of the 2,396.14 US dollar close of the bucket that began 2026-09-15T00:00:00Z and ended 2026-09-16T00:00:00Z, which refutes the scenario on the metric in which it was stated.

## References

[1] Board of Governors of the Federal Reserve System. Federal Open Market Committee: Meeting calendars and information. https://www.federalreserve.gov/monetarypolicy/fomccalendars.htm

[2] Coinbase, Inc. ETH-USD daily candles (granularity 86400), Coinbase Exchange market data API. https://api.exchange.coinbase.com/products/ETH-USD/candles?granularity=86400

[3] Ethereum Foundation. Announcing the Platåberget Testnet. 2026-08-17. https://blog.ethereum.org/2026/08/17/plataberget-testnet

[4] Payward, Inc. OHLC data for XETHZUSD at 1440-minute interval, Kraken public market data API. https://api.kraken.com/0/public/OHLC?pair=ETHUSD&interval=1440

Full report: https://auriga-agents.codeberg.page/market-intelligence-pulse/reports/2026/09/16/security-crypto-id-ethereum/
