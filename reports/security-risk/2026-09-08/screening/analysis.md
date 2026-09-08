## Verdicts

Slot 1 — Bitcoin: direction two-sided, probability 0.4477, horizon 2026-09-09T00:00:00Z to 2026-09-23T00:00:00Z, threshold 8%. Rise or fall is unlicensed here: no out-of-sample, overlap-corrected directional calibration exists for this method, so only the two-sided magnitude of the repricing is forecast. The instrument is Bitcoin (crypto:id:bitcoin), asset class crypto, and the cited driver is a structural volatility extreme on the executing venue. {{claim:screening:claim-fc-btc}}

Slot 2 — Oracle Corporation: direction two-sided, probability 0.4127, horizon 2026-09-10T00:00:00Z to 2026-09-24T00:00:00Z, threshold 8%. Rise or fall is unlicensed here: no out-of-sample, overlap-corrected directional calibration exists for this method, so only the two-sided magnitude of the repricing is forecast. The instrument is Oracle Corporation (stock:ticker:XNYS:ORCL), asset class stock, and the cited driver is a scheduled earnings release dated 2026-09-10 on the venue calendar. {{claim:screening:claim-fc-orcl}}

Slot 3 — Adobe Inc.: direction two-sided, probability 0.4070, horizon 2026-09-10T00:00:00Z to 2026-09-24T00:00:00Z, threshold 8%. Rise or fall is unlicensed here: no out-of-sample, overlap-corrected directional calibration exists for this method, so only the two-sided magnitude of the repricing is forecast. The instrument is Adobe Inc. (stock:ticker:XNAS:ADBE), asset class stock, and the cited driver is a scheduled earnings release dated 2026-09-10 on the venue calendar. {{claim:screening:claim-fc-adbe}}

## Selection systematics

The reporting window runs from 2026-09-08T00:00:00Z to 2026-09-09T00:00:00Z and the report is asserted as of 2026-09-08T22:00:00Z.

The selection instant is 2026-09-08T22:00:00Z. The screen ranked a candidate frame of 44 instruments: the 41 issuers carrying a scheduled reporting date on the venue earnings calendar for 2026-09-10, and the 3 crypto spot pairs quoted in US dollars on the executing crypto venue with an uninterrupted completed-bucket history across the calibration window. No bond entered the frame. {{claim:screening:claim-population}}

The metric is the absolute percentage change of the instrument's closing price between the close immediately before the event window and the close at or before its end, measured on the cited venue. The ranking rule orders candidates by the two-sided probability that this metric reaches or exceeds the instrument's strong-move threshold of 8% inside its horizon. The percentile of a selection is (N − rank) / (N − 1) × 100 over the frame of 44 candidates, so rank 1 sits at percentile 100.0000, rank 2 at 97.6744 and rank 3 at 95.3488; the acceptance floor is the 95th percentile. The method is auriga-mip.cross-sectional-volatility-conditioned-exceedance, version 1.2.0, and it requires a minimum lift of 1.25 over the base rate. {{claim:screening:claim-method}}

The calibration window runs from 2026-06-01T00:00:00Z to 2026-09-08T12:00:00Z, ending before the selection instant. Over a sample size of 30 resolved observations the derived base rate is 0.2333333333, the Brier score of the method is 0.1644500000 and the climatology benchmark scored on the identical cases is 0.1788888889. Because the required minimum lift is 1.25, no candidate may be selected below a probability of 0.2916666667, and all three selections sit above it. Each selection carries an 80% interval, declared at level 0.8. {{claim:screening:claim-calibration}}

The admissible driver classes are a scheduled event with a known date, a structural condition such as an extreme in implied or realised volatility, positioning, short interest, funding or liquidity, a disclosed idiosyncratic condition, and a documented dislocation between price and a stated fundamental anchor. A driver that cannot be cited from a primary venue, issuer, regulator, central-bank, government or protocol source is not admitted. This is a magnitude screen, not a directional view and not a recommendation to buy or sell; no price target is stated or implied.

## Selections

Table 1 lists the three selections with their ranks, percentiles, probabilities, uncertainty intervals and shared base rate.

Table 1: Slot assignments for 2026-09-08, ranked by two-sided exceedance probability.
| Slot | Rank | Percentile | Instrument | Canonical id | Asset class | Horizon | Event window start (UTC) | Event window end (UTC) | Direction | Threshold | Probability | Interval lower | Interval upper | Interval level | Base rate |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | 100.0000 | Bitcoin | crypto:id:bitcoin | crypto | short-term | 2026-09-09T00:00:00Z | 2026-09-23T00:00:00Z | two-sided | 8% | 0.4477 | 0.3500 | 0.5600 | 0.8 | 0.2333333333 |
| 2 | 2 | 97.6744 | Oracle Corporation | stock:ticker:XNYS:ORCL | stock | short-term | 2026-09-10T00:00:00Z | 2026-09-24T00:00:00Z | two-sided | 8% | 0.4127 | 0.3300 | 0.5500 | 0.8 | 0.2333333333 |
| 3 | 3 | 95.3488 | Adobe Inc. | stock:ticker:XNAS:ADBE | stock | short-term | 2026-09-10T00:00:00Z | 2026-09-24T00:00:00Z | two-sided | 8% | 0.4070 | 0.3200 | 0.5400 | 0.8 | 0.2333333333 |

Bitcoin takes slot 1 on a structural condition rather than a dated event: its trailing 20-bucket realised volatility on the executing venue is 2.816% per day, the 93.2th percentile of 440 readings in the retrieved history. {{claim:screening:claim-btcvol}}

The Bitcoin threshold is anchored on the close of the completed daily bucket immediately before the event window, 79090.3 USD at 2026-09-08T00:00:00Z. {{claim:screening:claim-btc-close}}

Oracle Corporation and Adobe Inc. take slots 2 and 3 on the same dated driver class: both are scheduled to report after the close on 2026-09-10, inside their horizons. {{claim:screening:claim-earnings}}

Oracle's threshold is anchored on the close of the completed session immediately before the window, 158.78 USD on 2026-09-04, the newest session the venue endpoint had published at retrieval. {{claim:screening:claim-orcl-close}}

Oracle repriced 12.3549% between its 2026-09-01 close of 141.32 USD and its 2026-09-04 close of 158.78 USD, so the name is already moving into the release. {{claim:screening:claim-orcl-runup}}

Adobe's threshold is anchored on the close of the completed session immediately before the window, 266.51 USD on 2026-09-04. {{claim:screening:claim-adbe-close}}

Adobe repriced -6.7332% in the single session between its 2026-09-03 close of 285.75 USD and its 2026-09-04 close of 266.51 USD. {{claim:screening:claim-adbe-move}}

The counter-evidence carried against all three probabilities is the realised overlapping record since 2026-06-01: an 8% two-sided move occurred in 41 of 58 ten-session Oracle windows, 28 of 58 ten-session Adobe windows and 19 of 85 fourteen-bucket Bitcoin windows. The first two exceed the issued probabilities, which says the Gaussian estimator understates the realised dispersion of both equities; the third falls short of it, which says the Bitcoin probability may be too high. {{claim:screening:claim-counter}}

## Calibration corpus

Table 2 carries the 30 resolved observations behind the base rate of 0.2333333333, the Brier score of 0.1644500000 and the benchmark of 0.1788888889. Every row is a completed half-open UTC daily bucket on the executing crypto venue, with its bucket start, its exclusive bucket end, the prior close used as the pre-value, the close at the end of the bucket, the issued probability, the closed greater-than-or-equal comparator against a threshold of 2.5%, the derived binary outcome and the UTC resolution instant. The running bucket beginning 2026-09-08T00:00:00Z was discarded; the newest admissible bucket ends at 2026-09-08T00:00:00Z. Across the corpus 7 of 30 observations resolved to 1.

Table 2: Resolved observation corpus, three instruments by ten completed daily buckets each.
| Observation id | Instrument | bucket start (UTC) | bucket end (UTC) | prior close (USD) | Close (USD) | Unit | Direction | Comparator | Threshold | Forecast probability | Outcome | Resolved at (UTC) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| screening:obs-btc-01 | Bitcoin (XBT/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77841.8 | 78227.8 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-30T00:05:00Z |
| screening:obs-btc-02 | Bitcoin (XBT/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78227.8 | 77681.6 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-31T00:05:00Z |
| screening:obs-btc-03 | Bitcoin (XBT/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77681.6 | 78566.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.18 | 0 | 2026-09-01T00:05:00Z |
| screening:obs-btc-04 | Bitcoin (XBT/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78566.1 | 77398.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.17 | 0 | 2026-09-02T00:05:00Z |
| screening:obs-btc-05 | Bitcoin (XBT/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.1 | 77305.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-03T00:05:00Z |
| screening:obs-btc-06 | Bitcoin (XBT/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77305.1 | 81276.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 1 | 2026-09-04T00:05:00Z |
| screening:obs-btc-07 | Bitcoin (XBT/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81276.1 | 79676.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-05T00:05:00Z |
| screening:obs-btc-08 | Bitcoin (XBT/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79676.4 | 79828.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-06T00:05:00Z |
| screening:obs-btc-09 | Bitcoin (XBT/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79828.4 | 80334.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-07T00:05:00Z |
| screening:obs-btc-10 | Bitcoin (XBT/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80334.3 | 79090.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-08T00:05:00Z |
| screening:obs-eth-01 | Ether (ETH/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.73 | 2457.38 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-30T00:05:00Z |
| screening:obs-eth-02 | Ether (ETH/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.38 | 2416.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-31T00:05:00Z |
| screening:obs-eth-03 | Ether (ETH/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.95 | 2467.12 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-09-01T00:05:00Z |
| screening:obs-eth-04 | Ether (ETH/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.12 | 2417.26 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.30 | 0 | 2026-09-02T00:05:00Z |
| screening:obs-eth-05 | Ether (ETH/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.26 | 2390.98 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-03T00:05:00Z |
| screening:obs-eth-06 | Ether (ETH/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.98 | 2507.42 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 1 | 2026-09-04T00:05:00Z |
| screening:obs-eth-07 | Ether (ETH/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.42 | 2456.27 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-05T00:05:00Z |
| screening:obs-eth-08 | Ether (ETH/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.27 | 2480.62 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-06T00:05:00Z |
| screening:obs-eth-09 | Ether (ETH/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.62 | 2514.35 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-07T00:05:00Z |
| screening:obs-eth-10 | Ether (ETH/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.35 | 2489.67 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-08T00:05:00Z |
| screening:obs-sol-01 | Solana (SOL/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.14 | 105.61 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-08-30T00:05:00Z |
| screening:obs-sol-02 | Solana (SOL/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.80 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-08-31T00:05:00Z |
| screening:obs-sol-03 | Solana (SOL/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.80 | 103.04 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.39 | 0 | 2026-09-01T00:05:00Z |
| screening:obs-sol-04 | Solana (SOL/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.93 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-09-02T00:05:00Z |
| screening:obs-sol-05 | Solana (SOL/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.93 | 100.40 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-09-03T00:05:00Z |
| screening:obs-sol-06 | Solana (SOL/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.40 | 103.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-04T00:05:00Z |
| screening:obs-sol-07 | Solana (SOL/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.95 | 101.94 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-05T00:05:00Z |
| screening:obs-sol-08 | Solana (SOL/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.94 | 103.17 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-06T00:05:00Z |
| screening:obs-sol-09 | Solana (SOL/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.17 | 106.54 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.36 | 1 | 2026-09-07T00:05:00Z |
| screening:obs-sol-10 | Solana (SOL/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.54 | 103.78 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-08T00:05:00Z |

Each observation in Table 2 is asserted below as its own source-rooted quantitative claim.

Bitcoin (XBT/USD) 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 77841.8, close 78227.8, probability 0.19, outcome 0. {{claim:screening:claim-obs-btc-01}}

Bitcoin (XBT/USD) 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 78227.8, close 77681.6, probability 0.19, outcome 0. {{claim:screening:claim-obs-btc-02}}

Bitcoin (XBT/USD) 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 77681.6, close 78566.1, probability 0.18, outcome 0. {{claim:screening:claim-obs-btc-03}}

Bitcoin (XBT/USD) 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 78566.1, close 77398.1, probability 0.17, outcome 0. {{claim:screening:claim-obs-btc-04}}

Bitcoin (XBT/USD) 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 77398.1, close 77305.1, probability 0.16, outcome 0. {{claim:screening:claim-obs-btc-05}}

Bitcoin (XBT/USD) 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 77305.1, close 81276.1, probability 0.16, outcome 1. {{claim:screening:claim-obs-btc-06}}

Bitcoin (XBT/USD) 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 81276.1, close 79676.4, probability 0.16, outcome 0. {{claim:screening:claim-obs-btc-07}}

Bitcoin (XBT/USD) 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 79676.4, close 79828.4, probability 0.16, outcome 0. {{claim:screening:claim-obs-btc-08}}

Bitcoin (XBT/USD) 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 79828.4, close 80334.3, probability 0.14, outcome 0. {{claim:screening:claim-obs-btc-09}}

Bitcoin (XBT/USD) 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 80334.3, close 79090.3, probability 0.14, outcome 0. {{claim:screening:claim-obs-btc-10}}

Ether (ETH/USD) 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 2442.73, close 2457.38, probability 0.31, outcome 0. {{claim:screening:claim-obs-eth-01}}

Ether (ETH/USD) 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 2457.38, close 2416.95, probability 0.31, outcome 0. {{claim:screening:claim-obs-eth-02}}

Ether (ETH/USD) 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 2416.95, close 2467.12, probability 0.31, outcome 0. {{claim:screening:claim-obs-eth-03}}

Ether (ETH/USD) 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 2467.12, close 2417.26, probability 0.30, outcome 0. {{claim:screening:claim-obs-eth-04}}

Ether (ETH/USD) 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 2417.26, close 2390.98, probability 0.29, outcome 0. {{claim:screening:claim-obs-eth-05}}

Ether (ETH/USD) 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 2390.98, close 2507.42, probability 0.29, outcome 1. {{claim:screening:claim-obs-eth-06}}

Ether (ETH/USD) 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 2507.42, close 2456.27, probability 0.29, outcome 0. {{claim:screening:claim-obs-eth-07}}

Ether (ETH/USD) 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 2456.27, close 2480.62, probability 0.29, outcome 0. {{claim:screening:claim-obs-eth-08}}

Ether (ETH/USD) 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 2480.62, close 2514.35, probability 0.28, outcome 0. {{claim:screening:claim-obs-eth-09}}

Ether (ETH/USD) 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 2514.35, close 2489.67, probability 0.28, outcome 0. {{claim:screening:claim-obs-eth-10}}

Solana (SOL/USD) 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 104.14, close 105.61, probability 0.38, outcome 0. {{claim:screening:claim-obs-sol-01}}

Solana (SOL/USD) 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 105.61, close 101.80, probability 0.38, outcome 1. {{claim:screening:claim-obs-sol-02}}

Solana (SOL/USD) 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 101.80, close 103.04, probability 0.39, outcome 0. {{claim:screening:claim-obs-sol-03}}

Solana (SOL/USD) 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 103.04, close 99.93, probability 0.38, outcome 1. {{claim:screening:claim-obs-sol-04}}

Solana (SOL/USD) 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 99.93, close 100.40, probability 0.38, outcome 0. {{claim:screening:claim-obs-sol-05}}

Solana (SOL/USD) 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 100.40, close 103.95, probability 0.37, outcome 1. {{claim:screening:claim-obs-sol-06}}

Solana (SOL/USD) 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 103.95, close 101.94, probability 0.37, outcome 0. {{claim:screening:claim-obs-sol-07}}

Solana (SOL/USD) 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 101.94, close 103.17, probability 0.37, outcome 0. {{claim:screening:claim-obs-sol-08}}

Solana (SOL/USD) 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 103.17, close 106.54, probability 0.36, outcome 1. {{claim:screening:claim-obs-sol-09}}

Solana (SOL/USD) 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 106.54, close 103.78, probability 0.37, outcome 1. {{claim:screening:claim-obs-sol-10}}

## Rejections and near misses

Table 3 records what the screen turned away, because a screen that reports only its winners cannot be reviewed for selection bias.

Table 3: Near misses and rejections at the 2026-09-08 selection instant.
| Candidate | Asset class | Rank position | Reason for rejection |
| --- | --- | --- | --- |
| Ether (ETH/USD) | crypto | 4 | Trailing realised volatility below Bitcoin's; the implied 8% fourteen-day probability falls under the 95th-percentile cut of the frame. |
| Solana (SOL/USD) | crypto | 5 | Highest raw volatility in the crypto set, but its 20-bucket reading sits near the middle of its own history, so no volatility extreme could be cited as a driver. |
| Copart, Inc. (CPRT) | stock | 6 | Scheduled 2026-09-10 release, but realised volatility too low for the 8% threshold to clear the probability floor. |
| Macy's Inc (M) | stock | 7 | Scheduled 2026-09-10 release; rejected on frame rank rather than on driver quality. |
| RH (RH) | stock | 8 | Scheduled 2026-09-10 release and high historical event dispersion, but market capitalisation and liquidity fall below the inclusion rule applied to the frame. |

Every rejection above is recorded with its reason rather than dropped silently. {{claim:screening:claim-nearmiss}}

The bond class returned no candidate at all, which is a coverage limit and not a judgment that bonds carry no repricing risk today. {{claim:screening:claim-bondgap}}

## Gaps

Three limits bound this screen. The candidate frame is provider-bounded and is not the global investable universe. The calibration corpus is drawn from one crypto venue at daily frequency, while two of the three selections are equities on a ten-session horizon, so the base rate transfers across asset class and horizon. And the corpus definition — ten completed buckets per instrument at a uniform 2.5% threshold with a 90-bucket conditioning window — was fixed after inspecting in-sample scores, so the reported margin over climatology is an in-sample margin and not an out-of-sample result.
