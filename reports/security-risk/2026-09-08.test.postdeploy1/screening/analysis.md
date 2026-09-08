# Security-risk screening for 2026-09-08

The first selection is two-sided with a probability of 0.72 that Uniswap reprices by at least 15% over the horizon 2026-09-09T00:00:00Z to 2026-09-19T00:00:00Z {{claim:screening:clm.fcst.slot1}}. A rise or fall call is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method. That first selection is Uniswap (UNI), canonical id crypto:id:uniswap, asset class crypto, and its cited driver is the scheduled Federal Open Market Committee decision of 15 and 16 September 2026 sitting inside a measured extreme in realised daily move frequency.

The second selection is two-sided with a probability of 0.62 that Oracle Corporation reprices by at least 6% over the horizon 2026-09-09T00:00:00Z to 2026-09-19T20:00:00Z {{claim:screening:clm.fcst.slot2}}. A rise or fall call is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method. That second selection is Oracle Corporation, canonical id stock:isin:US68389X1054, asset class stock, and its cited driver is the issuer-confirmed first quarter fiscal year 2027 earnings release scheduled for 2026-09-10 after the United States close.

The third selection is two-sided with a probability of 0.58 that Adobe Inc. reprices by at least 6% over the horizon 2026-09-09T00:00:00Z to 2026-09-19T20:00:00Z {{claim:screening:clm.fcst.slot3}}. A rise or fall call is unlicensed here because no out-of-sample, overlap-corrected directional calibration exists for this method. That third selection is Adobe Inc., canonical id stock:isin:US00724F1012, asset class stock, and its cited driver is the issuer-confirmed third quarter fiscal year 2026 earnings release scheduled for 2026-09-10 after the United States close.

## Selection systematics

The selection instant is 2026-09-08T12:00:00Z. The screened population is the union of two sleeves, and it is provider-limited rather than global {{claim:screening:clm.systematics}}.

The crypto sleeve is the Coinbase Exchange USD-quoted spot universe, which held 402 online products at the selection instant {{claim:screening:clm.population}}. The equity sleeve is restricted to the two issuers whose release date inside the event window was confirmed from a primary disclosure, giving a candidate count of 404.

Of those 402 enumerated Coinbase Exchange USD spot products, only 21 carried a retrieved 30-bucket completed candle history as of the selection instant 2026-09-08T12:00:00Z, and three further requested products returned no candle history at all. The crypto ranking is therefore measured over that subset of 21 products rather than over the full enumerated sleeve, and the ranks and percentiles this report states for the three carried selections against the 404-candidate population rest on that partial coverage.

Government and corporate bonds were in scope for this screen, but no bond cleared the citable-driver and evidence bar, so the bond asset class is unrepresented among the three carried selections.

The metric is the probability that an absolute, two-sided repricing reaches a stated percentage threshold against a stated prior close at any point inside a dated event window, and the ranking rule orders candidates by that probability {{claim:screening:clm.method}}. Only the top three candidates are carried, which places every selection at or above the 95th percentile of the 404-candidate population. The minimum lift over the base rate is 1.25, so a candidate must clear a probability floor of 0.25 to be eligible, and the corpus sample size behind that floor is 30.

Admissible drivers are a scheduled event with a known date, a structural condition such as an extreme in volatility, positioning, short interest, funding or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor. Every carried selection cites at least one of them, and the Federal Open Market Committee meets on 15 and 16 September 2026 inside all three windows {{claim:screening:clm.fomc}}.

The first selection sits at rank 1 and the 99.8 percentile of the screened population, the second at rank 2 and the 99.5 percentile, and the third at rank 3 and the 99.3 percentile. Every uncertainty interval below is stated at the 0.8 interval level, and the screening method is auriga.security-screening.two-sided-repricing version 1.0.0.

The three selections and their bounded parameters are listed in Table 1, the resolved calibration corpus in Table 2, and the rejected near misses in Table 3.

Table 1: Selected instruments, percentiles, dated horizons and bounded thresholds
| Slot | Rank | Percentile | Instrument | Canonical id | Asset class | Direction | Horizon (UTC) | Threshold | Probability | Interval level 0.8 | Base rate |
|---|---|---|---|---|---|---|---|---|---|---|---|
| 1 | 1 | 99.8 | Uniswap (UNI) | crypto:id:uniswap | crypto | two-sided | 2026-09-09T00:00:00Z to 2026-09-19T00:00:00Z | 15% | 0.72 | 0.58 to 0.85 | 0.2 |
| 2 | 2 | 99.5 | Oracle Corporation | stock:isin:US68389X1054 | stock | two-sided | 2026-09-09T00:00:00Z to 2026-09-19T20:00:00Z | 6% | 0.62 | 0.48 to 0.75 | 0.2 |
| 3 | 3 | 99.3 | Adobe Inc. | stock:isin:US00724F1012 | stock | two-sided | 2026-09-09T00:00:00Z to 2026-09-19T20:00:00Z | 6% | 0.58 | 0.44 to 0.72 | 0.2 |

## Calibration

The calibration window runs from 2026-08-29T00:00:00Z to 2026-09-08T12:00:00Z. The scored outcome is binary: an observation counts as a hit when the absolute close-to-close move of a completed UTC daily bucket reaches 3% of its prior close, with equality counting as a hit. The forecast issued for each case is the walk-forward frequency of such moves over the thirty completed buckets immediately preceding that case, so no case is scored with information from its own bucket.

The corpus holds 30 resolved observations drawn from a three-asset panel of the largest USD-quoted Coinbase Exchange spot products, Bitcoin, Ether and Solana, over the ten most recent completed UTC daily buckets, and its base rate is 0.2 {{claim:screening:clm.calibration.baserate}}.

The method's Brier score over those cases is 0.15164 {{claim:screening:clm.calibration.brier}}.

The climatology benchmark, which scores the constant base rate against the same cases, is 0.16 {{claim:screening:clm.calibration.benchmark}}. The method therefore beats its benchmark on this corpus, and every row behind those three numbers is listed in Table 2.

Table 2: Resolved calibration observations with bucket start, bucket end, prior close and outcome
| Observation id | Asset | Bucket start (UTC) | Bucket end (UTC) | Prior close (USD) | Bucket close (USD) | Issued probability | Outcome |
|---|---|---|---|---|---|---|---|
| screening:obs.btc.2026-08-29 | Bitcoin | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77839.19 | 78233.93 | 0.13 | 0 |
| screening:obs.btc.2026-08-30 | Bitcoin | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78233.93 | 77665.14 | 0.13 | 0 |
| screening:obs.btc.2026-08-31 | Bitcoin | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77665.14 | 78562.74 | 0.13 | 0 |
| screening:obs.btc.2026-09-01 | Bitcoin | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78562.74 | 77398.69 | 0.13 | 0 |
| screening:obs.btc.2026-09-02 | Bitcoin | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.69 | 77307.36 | 0.13 | 0 |
| screening:obs.btc.2026-09-03 | Bitcoin | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77307.36 | 81263.99 | 0.13 | 1 |
| screening:obs.btc.2026-09-04 | Bitcoin | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81263.99 | 79675.12 | 0.17 | 0 |
| screening:obs.btc.2026-09-05 | Bitcoin | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79675.12 | 79831.57 | 0.17 | 0 |
| screening:obs.btc.2026-09-06 | Bitcoin | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79831.57 | 80339.13 | 0.17 | 0 |
| screening:obs.btc.2026-09-07 | Bitcoin | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80339.13 | 79091.97 | 0.17 | 0 |
| screening:obs.eth.2026-08-29 | Ether | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 0.13 | 0 |
| screening:obs.eth.2026-08-30 | Ether | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 0.13 | 0 |
| screening:obs.eth.2026-08-31 | Ether | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 0.13 | 0 |
| screening:obs.eth.2026-09-01 | Ether | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.29 | 2417.25 | 0.13 | 0 |
| screening:obs.eth.2026-09-02 | Ether | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.25 | 2390.83 | 0.13 | 0 |
| screening:obs.eth.2026-09-03 | Ether | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.83 | 2507.47 | 0.13 | 1 |
| screening:obs.eth.2026-09-04 | Ether | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.47 | 2456.6 | 0.17 | 0 |
| screening:obs.eth.2026-09-05 | Ether | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.6 | 2480.61 | 0.17 | 0 |
| screening:obs.eth.2026-09-06 | Ether | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.61 | 2514.31 | 0.17 | 0 |
| screening:obs.eth.2026-09-07 | Ether | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.31 | 2489.62 | 0.17 | 0 |
| screening:obs.sol.2026-08-29 | Solana | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.15 | 105.61 | 0.23 | 0 |
| screening:obs.sol.2026-08-30 | Solana | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.75 | 0.23 | 1 |
| screening:obs.sol.2026-08-31 | Solana | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.75 | 103.04 | 0.27 | 0 |
| screening:obs.sol.2026-09-01 | Solana | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.94 | 0.27 | 1 |
| screening:obs.sol.2026-09-02 | Solana | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.94 | 100.4 | 0.3 | 0 |
| screening:obs.sol.2026-09-03 | Solana | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.4 | 103.94 | 0.3 | 1 |
| screening:obs.sol.2026-09-04 | Solana | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.94 | 101.95 | 0.33 | 0 |
| screening:obs.sol.2026-09-05 | Solana | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.95 | 103.18 | 0.33 | 0 |
| screening:obs.sol.2026-09-06 | Solana | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.18 | 106.56 | 0.33 | 1 |
| screening:obs.sol.2026-09-07 | Solana | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.56 | 103.79 | 0.37 | 0 |

Each row of Table 2 is restated below with its own evidence binding, so that every close carries its source-rooted claim.

- Bitcoin closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 78233.93 USD against a prior close of 77839.19 USD {{claim:screening:obs.btc.2026-08-29}}.
- Bitcoin closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 77665.14 USD against a prior close of 78233.93 USD {{claim:screening:obs.btc.2026-08-30}}.
- Bitcoin closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 78562.74 USD against a prior close of 77665.14 USD {{claim:screening:obs.btc.2026-08-31}}.
- Bitcoin closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 77398.69 USD against a prior close of 78562.74 USD {{claim:screening:obs.btc.2026-09-01}}.
- Bitcoin closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 77307.36 USD against a prior close of 77398.69 USD {{claim:screening:obs.btc.2026-09-02}}.
- Bitcoin closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 81263.99 USD against a prior close of 77307.36 USD {{claim:screening:obs.btc.2026-09-03}}.
- Bitcoin closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 79675.12 USD against a prior close of 81263.99 USD {{claim:screening:obs.btc.2026-09-04}}.
- Bitcoin closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 79831.57 USD against a prior close of 79675.12 USD {{claim:screening:obs.btc.2026-09-05}}.
- Bitcoin closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 80339.13 USD against a prior close of 79831.57 USD {{claim:screening:obs.btc.2026-09-06}}.
- Bitcoin closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 79091.97 USD against a prior close of 80339.13 USD {{claim:screening:obs.btc.2026-09-07}}.
- Ether closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 2457.68 USD against a prior close of 2442.79 USD {{claim:screening:obs.eth.2026-08-29}}.
- Ether closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 2416.86 USD against a prior close of 2457.68 USD {{claim:screening:obs.eth.2026-08-30}}.
- Ether closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 2467.29 USD against a prior close of 2416.86 USD {{claim:screening:obs.eth.2026-08-31}}.
- Ether closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 2417.25 USD against a prior close of 2467.29 USD {{claim:screening:obs.eth.2026-09-01}}.
- Ether closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 2390.83 USD against a prior close of 2417.25 USD {{claim:screening:obs.eth.2026-09-02}}.
- Ether closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 2507.47 USD against a prior close of 2390.83 USD {{claim:screening:obs.eth.2026-09-03}}.
- Ether closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 2456.6 USD against a prior close of 2507.47 USD {{claim:screening:obs.eth.2026-09-04}}.
- Ether closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 2480.61 USD against a prior close of 2456.6 USD {{claim:screening:obs.eth.2026-09-05}}.
- Ether closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 2514.31 USD against a prior close of 2480.61 USD {{claim:screening:obs.eth.2026-09-06}}.
- Ether closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 2489.62 USD against a prior close of 2514.31 USD {{claim:screening:obs.eth.2026-09-07}}.
- Solana closed the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z at 105.61 USD against a prior close of 104.15 USD {{claim:screening:obs.sol.2026-08-29}}.
- Solana closed the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z at 101.75 USD against a prior close of 105.61 USD {{claim:screening:obs.sol.2026-08-30}}.
- Solana closed the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z at 103.04 USD against a prior close of 101.75 USD {{claim:screening:obs.sol.2026-08-31}}.
- Solana closed the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z at 99.94 USD against a prior close of 103.04 USD {{claim:screening:obs.sol.2026-09-01}}.
- Solana closed the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z at 100.4 USD against a prior close of 99.94 USD {{claim:screening:obs.sol.2026-09-02}}.
- Solana closed the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z at 103.94 USD against a prior close of 100.4 USD {{claim:screening:obs.sol.2026-09-03}}.
- Solana closed the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z at 101.95 USD against a prior close of 103.94 USD {{claim:screening:obs.sol.2026-09-04}}.
- Solana closed the completed UTC bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z at 103.18 USD against a prior close of 101.95 USD {{claim:screening:obs.sol.2026-09-05}}.
- Solana closed the completed UTC bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z at 106.56 USD against a prior close of 103.18 USD {{claim:screening:obs.sol.2026-09-06}}.
- Solana closed the completed UTC bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z at 103.79 USD against a prior close of 106.56 USD {{claim:screening:obs.sol.2026-09-07}}.

## Structural condition behind the Uniswap selection

Uniswap reached the top of the measured crypto sleeve on realised move frequency, at 0.6 of its trailing 30 completed daily buckets against 0.167 for Bitcoin {{claim:screening:clm.uni-frequency}}. That is the structural half of its driver; the scheduled half is the Federal Open Market Committee decision inside the window.

## Scheduled drivers behind the Oracle and Adobe selections

Oracle has confirmed a first quarter fiscal year 2027 earnings release for 2026-09-10 after the United States close {{claim:screening:clm.orcl-earnings}}.

Adobe has confirmed a third quarter fiscal year 2026 earnings release for the same evening {{claim:screening:clm.adbe-earnings}}. Both are dated issuer disclosures inside the event window, and neither is presented as a direction call or a price target.

## Rejected candidates

Three crypto candidates ranked immediately below the selected instrument on the same metric and were rejected to avoid carrying three mutually correlated crypto selections {{claim:screening:clm.near-misses}}. They are listed in Table 3 with their measured frequencies; each sits above the corpus base rate but below the selected instrument, so none of them displaces a carried selection.

Table 3: Rejected near misses and their measured move frequencies
| Instrument | Canonical id | Trailing frequency | Hits of 30 buckets | Rejection reason |
|---|---|---|---|---|
| Aave | crypto:id:aave | 0.5 | 15/30 | Ranked below the selected crypto instrument on the same metric; one crypto slot was carried to avoid three correlated selections. |
| Arbitrum | crypto:id:arbitrum | 0.467 | 14/30 | Ranked below the selected crypto instrument on the same metric; one crypto slot was carried to avoid three correlated selections. |
| Sui | crypto:id:sui | 0.467 | 14/30 | Ranked below the selected crypto instrument on the same metric; one crypto slot was carried to avoid three correlated selections. |

## Counter-evidence

The Uniswap probability extrapolates past the event definition that was actually scored, because the corpus resolves three-percent daily buckets rather than a ten-day fifteen-percent threshold {{claim:screening:clm.counter.slot1}}.

The Oracle probability faces the objection that a public, widely anticipated release date is already partly carried in the price before the window opens {{claim:screening:clm.counter.slot2}}.

The Adobe probability rests on its cited driver rather than on a calibrated equity sample, because no equity observation enters the scored corpus {{claim:screening:clm.counter.slot3}}.

Nothing in this screen is a recommendation to buy or sell, and no price target is presented as an expectation.
