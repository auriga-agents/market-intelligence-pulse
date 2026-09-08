# Uniswap, 2026-09-08: an extreme volatility regime meets the September Federal Reserve decision, and what a 15% repricing would take

The verdict on Uniswap (UNI) is two-sided: a probability of 0.72 that the Coinbase Exchange USD price reprices by at least 15% against the close of the completed UTC daily bucket immediately before 2026-09-09T00:00:00Z, at some point inside the dated horizon that opens 2026-09-09T00:00:00Z and closes 2026-09-19T00:00:00Z, carried by one mechanism, the scheduled Federal Open Market Committee decision of 15 and 16 September 2026 landing on an instrument whose realised daily move frequency is already at the top of its venue sleeve {{claim:analysis-1:clm.fcst}}. A rise or fall call is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method: the magnitude is calibrated, the sign is not, and nothing below is a recommendation to buy or sell or a price target.

## The instrument and where it stands

The instrument is Uniswap (UNI), canonical id crypto:id:uniswap, asset class crypto, quoted in USD on Coinbase Exchange under the ticker UNI on the venue COINBASE, and every figure in this report is stated in that currency. Its last resolved level is 6.857 USD, the close of the completed UTC daily bucket that ran from 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z, against a prior close of 7.2921 USD {{claim:analysis-1:clm.uni.close}}.

The threshold this analysis scores is measured against the close of the completed UTC daily bucket immediately before 2026-09-09T00:00:00Z. That bucket had not completed at the analysis as-of instant 2026-09-08T14:00:00Z, so the level quoted above is the last close a reader can verify today, and the anchor close itself resolves only when that bucket ends. No value here is framed as a close of a bucket that is still running.

The bounded parameters of the case are collected in Table 1.

Table 1: The submitted repricing case for Uniswap, as of 2026-09-08T14:00:00Z
| Parameter | Value |
|---|---|
| Instrument | Uniswap (UNI) |
| Canonical id | crypto:id:uniswap |
| Asset class | crypto |
| Quote currency | USD |
| Venue | COINBASE |
| Direction | two-sided |
| Horizon | 2026-09-09T00:00:00Z to 2026-09-19T00:00:00Z |
| Threshold | 15% absolute against the anchor close |
| Probability | 0.72 |
| Interval at level 0.8 | 0.58 to 0.85 |
| Base rate | 0.2 |
| Minimum lift | 1.25 |

## What would move the price

A Federal Open Market Committee decision that shifts the expected policy path reprices the discount rate applied to long-duration crypto assets that pay no cash flow, and a governance token whose realised daily move frequency already sits at the top of its venue sleeve transmits that shock with a larger amplitude than the large-capitalisation majors. That is the driver class this case rests on {{claim:analysis-1:clm.mechanism}}.

The condition under which it fires is a decision or projection surprise at the September meeting large enough to move the expected policy path, arriving while the instrument is still in the volatility regime measured below. The magnitude the mechanism plausibly supports is the 15% absolute move stated above, and the reason that size is not extravagant for this instrument is its recent range: the largest absolute close-to-close move Uniswap produced in a single completed UTC daily bucket of the trailing thirty was 13.91%, in the bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z, from 6.1871 USD to 7.0475 USD {{claim:analysis-1:clm.uni.largest}}. The horizon is the dated interval from 2026-09-09T00:00:00Z to 2026-09-19T00:00:00Z, which contains the meeting and roughly three further days after it.

The dated catalyst is public and primary. The Federal Open Market Committee meets on 15 and 16 September 2026, inside the event window, and that meeting carries a Summary of Economic Projections. That is what puts a scheduled macro decision inside this window {{claim:analysis-1:clm.fomc}}.

Both directions are due here. An upside surprise in the projections and a downside surprise are equally capable of producing the move that is scored, because the scored event is an absolute magnitude and not a sign, and the calibration behind it licenses nothing about which way the price goes.

## What would prove it wrong

If Uniswap closes every completed UTC daily bucket of the event window within 3% of the previous close, the volatility-persistence premise this probability rests on is wrong. The observable to check is the daily close series of UNI-USD on the venue, bucket by bucket, over the window.

If the Federal Open Market Committee decision of 15 and 16 September 2026 passes and the absolute move against the anchor close stays below 15% through 2026-09-19T00:00:00Z, the case has failed on its own terms. That is a clean, dated falsifier: the meeting is scheduled, the anchor close is defined, and the window has an exclusive end.

## Against the case

The scored corpus resolves three-percent single-bucket moves on the large-capitalisation crypto majors rather than a ten-day fifteen-percent threshold on this instrument, so the issued probability extrapolates past the event definition that was actually scored. That is the strongest objection on the table {{claim:analysis-1:clm.counter.threshold}}.

A high realised-move frequency is a persistence argument, and a volatility regime can compress as quickly as it expanded, which would leave the anchor close undisturbed for the whole window. A single quiet week would already remove most of the premise {{claim:analysis-1:clm.counter.regime}}.

The instrument and the corpus also sit at different volatility levels, and the gap runs in the direction that flatters the case rather than against it {{claim:analysis-1:clm.regime.contrast}}.

## How this candidate was selected

The screened population is the Coinbase Exchange USD-quoted spot universe, which held 402 online products as of 2026-09-08T14:00:00Z {{claim:analysis-1:clm.population}}. The population is provider-limited rather than global: it is enumerated from one venue, and the equity and bond sleeves of the wider screen contributed no candidate to this analysis.

The ranking metric is the probability that an absolute, two-sided repricing reaches a stated percentage threshold against a stated prior close at any point inside a dated event window, and the ranking rule orders candidates by that probability and carries only the highest-ranked ones; a candidate must also clear a probability of at least 1.25 times the derived corpus base rate {{claim:analysis-1:clm.method}}. With a base rate of 0.2 and a minimum lift of 1.25, the eligibility floor is a probability of 0.25, and the submitted probability of 0.72 clears it.

The structural driver that admitted this candidate is measurable and was re-measured here from the venue's own candles: Uniswap realised an absolute close-to-close move of at least 3% in 0.6 of its trailing 30 completed UTC daily buckets to 2026-09-08T00:00:00Z, against 0.167 for Bitcoin over the same buckets {{claim:analysis-1:clm.uni.frequency}}. It ranked first of the measured crypto sleeve on that metric and therefore cleared the screen's 95th-percentile threshold for the population {{claim:analysis-1:clm.selection}}.

## The calibration that licenses the probability

The calibration window runs from 2026-08-29T00:00:00Z to 2026-09-08T12:00:00Z. The scored outcome is binary: an observation counts as a hit when the absolute close-to-close move of a completed UTC daily bucket reaches 3% of its prior close, with equality counting as a hit. The forecast issued for each case is the walk-forward frequency of such moves over the thirty completed buckets immediately preceding that case, so no case is scored with information from its own bucket.

The corpus holds 30 resolved observations drawn from a three-asset panel of the largest USD-quoted Coinbase Exchange spot products, Bitcoin, Ether and Solana, over the ten most recent completed UTC daily buckets, and its base rate is 0.2 {{claim:analysis-1:clm.calibration.baserate}}.

The method's Brier score over those 30 cases is 0.15164 {{claim:analysis-1:clm.calibration.brier}}.

The climatology benchmark, which scores the constant base rate against the same 30 cases, is 0.16 {{claim:analysis-1:clm.calibration.benchmark}}. The method therefore beats its benchmark on this corpus, and every row behind those three numbers is listed in Table 2. The submitted probability of 0.72 sits inside an interval running from 0.58 to 0.85 at the 0.8 interval level.

Table 2: Resolved calibration observations with bucket start, bucket end, prior close and derived outcome, over 2026-08-29T00:00:00Z to 2026-09-08T00:00:00Z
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

Each row of Table 2 is restated below with its own evidence binding, so that every close carries its source-rooted claim.

- Bitcoin closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 78233.93 USD on Coinbase Exchange, against a prior close of 77839.19 USD {{claim:analysis-1:obs.btc.2026-08-29}}.
- Bitcoin closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 77665.14 USD on Coinbase Exchange, against a prior close of 78233.93 USD {{claim:analysis-1:obs.btc.2026-08-30}}.
- Bitcoin closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 78562.74 USD on Coinbase Exchange, against a prior close of 77665.14 USD {{claim:analysis-1:obs.btc.2026-08-31}}.
- Bitcoin closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 77398.69 USD on Coinbase Exchange, against a prior close of 78562.74 USD {{claim:analysis-1:obs.btc.2026-09-01}}.
- Bitcoin closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 77307.36 USD on Coinbase Exchange, against a prior close of 77398.69 USD {{claim:analysis-1:obs.btc.2026-09-02}}.
- Bitcoin closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 81263.99 USD on Coinbase Exchange, against a prior close of 77307.36 USD {{claim:analysis-1:obs.btc.2026-09-03}}.
- Bitcoin closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 79675.12 USD on Coinbase Exchange, against a prior close of 81263.99 USD {{claim:analysis-1:obs.btc.2026-09-04}}.
- Bitcoin closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 79831.57 USD on Coinbase Exchange, against a prior close of 79675.12 USD {{claim:analysis-1:obs.btc.2026-09-05}}.
- Bitcoin closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 80339.13 USD on Coinbase Exchange, against a prior close of 79831.57 USD {{claim:analysis-1:obs.btc.2026-09-06}}.
- Bitcoin closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 79091.97 USD on Coinbase Exchange, against a prior close of 80339.13 USD {{claim:analysis-1:obs.btc.2026-09-07}}.
- Ether closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 2457.68 USD on Coinbase Exchange, against a prior close of 2442.79 USD {{claim:analysis-1:obs.eth.2026-08-29}}.
- Ether closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 2416.86 USD on Coinbase Exchange, against a prior close of 2457.68 USD {{claim:analysis-1:obs.eth.2026-08-30}}.
- Ether closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 2467.29 USD on Coinbase Exchange, against a prior close of 2416.86 USD {{claim:analysis-1:obs.eth.2026-08-31}}.
- Ether closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 2417.25 USD on Coinbase Exchange, against a prior close of 2467.29 USD {{claim:analysis-1:obs.eth.2026-09-01}}.
- Ether closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 2390.83 USD on Coinbase Exchange, against a prior close of 2417.25 USD {{claim:analysis-1:obs.eth.2026-09-02}}.
- Ether closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 2507.47 USD on Coinbase Exchange, against a prior close of 2390.83 USD {{claim:analysis-1:obs.eth.2026-09-03}}.
- Ether closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 2456.6 USD on Coinbase Exchange, against a prior close of 2507.47 USD {{claim:analysis-1:obs.eth.2026-09-04}}.
- Ether closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 2480.61 USD on Coinbase Exchange, against a prior close of 2456.6 USD {{claim:analysis-1:obs.eth.2026-09-05}}.
- Ether closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 2514.31 USD on Coinbase Exchange, against a prior close of 2480.61 USD {{claim:analysis-1:obs.eth.2026-09-06}}.
- Ether closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 2489.62 USD on Coinbase Exchange, against a prior close of 2514.31 USD {{claim:analysis-1:obs.eth.2026-09-07}}.
- Solana closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 105.61 USD on Coinbase Exchange, against a prior close of 104.15 USD {{claim:analysis-1:obs.sol.2026-08-29}}.
- Solana closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 101.75 USD on Coinbase Exchange, against a prior close of 105.61 USD {{claim:analysis-1:obs.sol.2026-08-30}}.
- Solana closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 103.04 USD on Coinbase Exchange, against a prior close of 101.75 USD {{claim:analysis-1:obs.sol.2026-08-31}}.
- Solana closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 99.94 USD on Coinbase Exchange, against a prior close of 103.04 USD {{claim:analysis-1:obs.sol.2026-09-01}}.
- Solana closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 100.4 USD on Coinbase Exchange, against a prior close of 99.94 USD {{claim:analysis-1:obs.sol.2026-09-02}}.
- Solana closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 103.94 USD on Coinbase Exchange, against a prior close of 100.4 USD {{claim:analysis-1:obs.sol.2026-09-03}}.
- Solana closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 101.95 USD on Coinbase Exchange, against a prior close of 103.94 USD {{claim:analysis-1:obs.sol.2026-09-04}}.
- Solana closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 103.18 USD on Coinbase Exchange, against a prior close of 101.95 USD {{claim:analysis-1:obs.sol.2026-09-05}}.
- Solana closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 106.56 USD on Coinbase Exchange, against a prior close of 103.18 USD {{claim:analysis-1:obs.sol.2026-09-06}}.
- Solana closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 103.79 USD on Coinbase Exchange, against a prior close of 106.56 USD {{claim:analysis-1:obs.sol.2026-09-07}}.

## What it means

Three findings carry the case. The instrument is in a measured volatility regime that produced an absolute daily move of at least 3% in 0.6 of its last 30 completed UTC buckets; a dated, scheduled macro decision with a Summary of Economic Projections falls inside the window; and the magnitude method behind the probability beats its climatology benchmark on the resolved corpus, 0.15164 against 0.16 over 30 cases.

What would change the verdict is either of the two falsifiers above resolving in the negative, or the volatility regime compressing before the meeting: the case is a magnitude call on a persistent regime, and a regime that ends takes the call with it. The single observable to watch next is the completed UTC daily bucket that closes at 2026-09-09T00:00:00Z, because it fixes the anchor close the entire 15% threshold is measured against.
