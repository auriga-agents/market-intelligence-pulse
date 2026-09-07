# Security-risk screening for 2026-09-06: three securities with an unusually large repricing probability

Two-sided, probability 0.57, over the completed UTC daily bucket that begins 2026-09-07T00:00:00Z and ends 2026-09-08T00:00:00Z, at an absolute close-to-close threshold of 4.5% of the prior close. {{claim:screening:cfc1}} A rise or fall direction is not licensed for this product, because no out-of-sample, overlap-corrected directional calibration exists; only the magnitude of the move is forecast, and nothing here is a recommendation to buy or sell. The first selection is HNT-USD, asset class crypto, quoted in USD on Coinbase Exchange, admitted on a structural driver: a documented realized-volatility extreme in which 9 of the last 10 completed UTC daily buckets moved at or above 4.5 percent and 18 of the 66 completed buckets of its full retrieved history did the same, with a trailing-ten mean absolute daily move of 26.5922 percent against a full-window median of 2.3069 percent. {{claim:screening:cdrv1}}

Two-sided, probability 0.55, over the completed UTC daily bucket that begins 2026-09-07T00:00:00Z and ends 2026-09-08T00:00:00Z, at an absolute close-to-close threshold of 5% of the prior close. {{claim:screening:cfc2}} A rise or fall direction is not licensed for this product, because no out-of-sample, overlap-corrected directional calibration exists; only the magnitude of the move is forecast, and nothing here is a recommendation to buy or sell. The second selection is SKR-USD, asset class crypto, quoted in USD on Coinbase Exchange, admitted on a structural driver: a documented realized-volatility extreme in which 8 of the last 10 completed UTC daily buckets moved at or above 5.0 percent and 22 of the 66 completed buckets of its full retrieved history did the same, with a trailing-ten mean absolute daily move of 23.8654 percent against a full-window median of 2.6039 percent. {{claim:screening:cdrv2}}

Two-sided, probability 0.55, over the completed UTC daily bucket that begins 2026-09-07T00:00:00Z and ends 2026-09-08T00:00:00Z, at an absolute close-to-close threshold of 3% of the prior close. {{claim:screening:cfc3}} A rise or fall direction is not licensed for this product, because no out-of-sample, overlap-corrected directional calibration exists; only the magnitude of the move is forecast, and nothing here is a recommendation to buy or sell. The third selection is MDT-USD, asset class crypto, quoted in USD on Coinbase Exchange, admitted on a structural driver: a documented realized-volatility extreme in which 8 of the last 10 completed UTC daily buckets moved at or above 3 percent and 22 of the 66 completed buckets of its full retrieved history did the same, with a trailing-ten mean absolute daily move of 10.9454 percent against a full-window median of 1.5094 percent. {{claim:screening:cdrv3}}

## Selection systematics

The screen fixed its selection instant at 2026-09-06T00:00:00Z and ranked 132 candidates: 118 USD-quoted spot crypto products admitted from the Coinbase Exchange register after liquidity and instrument-type exclusions, and 14 nominal constant-maturity tenors of the official United States Treasury par yield curve. {{claim:screening:claim:population}}

The ranking metric is an equal-weight blend of two Jeffreys-smoothed frequencies of an absolute close-to-close move at or above a candidate-specific strong-move threshold: one measured over the ten most recently completed UTC daily buckets, one over the candidate's entire retrieved history. That threshold is twice the candidate's own median absolute daily move over the retrieved history, rounded to the nearest half percentage point with a three-percent floor, and ties resolve on the larger trailing-ten mean absolute daily move and then on ascending identifier. {{claim:screening:claim:method}}

Admission required both the 95th percentile of the ranked population and a probability at or above 0.37500000, which is the 0.30000000 base rate of the resolved observation corpus lifted by the declared minimum factor of 1.25. The three admitted candidates sit at percentiles 99.24, 98.48 and 97.73 with lifts of 1.9000, 1.8333 and 1.8333 over that base rate. Table 1 states the three selections in order.

Calibration ran over 30 resolved observations between 2026-08-06T00:00:00Z and 2026-09-06T00:00:00Z, of which 9 resolved as hits. The issued probabilities scored a Brier score of 0.19925000; the constant base-rate benchmark scored 0.21000000 on the identical cases, so the estimator beat its climatology, but by only 0.01075000 across thirty observations. {{claim:screening:claim:calibration}} That thin margin is the main weakness of this screen and is why the three forecast claims carry medium rather than high author confidence. The full corpus is stated in Table 2 and each observation is restated with its own claim below it.

Read as a method: a cross-asset screen scored every admitted candidate on how often it has moved by more than twice its own normal daily amount, weighting its last ten days equally against its whole recorded history, kept only candidates in the top five percent of that ranking whose probability also exceeded the corpus base rate by at least a quarter, and reported the resulting magnitude probabilities two-sided over one completed trading day, with the calibration result stated alongside them. {{claim:screening:claim:systematics}}

## Table 1: the three selections

Table 1: Selected securities in order, with the percentile, threshold, issued two-sided probability, corpus base rate, lift and the venue-derived driver statistics.

| Selection | Instrument | Asset class | Percentile | Threshold (%) | Probability | Base rate | Lift | Trailing-10 mean abs. move (%) | Median daily notional (USD) |
|---|---|---|---|---|---|---|---|---|---|
| 1 | HNT-USD | crypto | 99.24 | 4.5 | 0.57 | 0.30000000 | 1.9000 | 26.5922 | 648775 |
| 2 | SKR-USD | crypto | 98.48 | 5.0 | 0.55 | 0.30000000 | 1.8333 | 23.8654 | 460747 |
| 3 | MDT-USD | crypto | 97.73 | 3 | 0.55 | 0.30000000 | 1.8333 | 10.9454 | 540532 |

The counter-evidence carried with each selection is that the estimator is a persistence statistic on an overlapping window, that turnover in these markets is thin enough for single prints to set the close, and that the calibration margin over climatology is thin.

For HNT-USD the issued probability of 0.57 must be read against that thin turnover of 648775 USD per day and against a calibration margin of only 0.01075000 over its benchmark. {{claim:screening:cce1}}

For SKR-USD the issued probability of 0.55 must be read against that thin turnover of 460747 USD per day and against a calibration margin of only 0.01075000 over its benchmark. {{claim:screening:cce2}}

For MDT-USD the issued probability of 0.55 must be read against that thin turnover of 540532 USD per day and against a calibration margin of only 0.01075000 over its benchmark. {{claim:screening:cce3}}

## Table 2: the resolved observation corpus

Table 2: All 30 resolved observations of the calibration corpus. Every row is a completed half-open UTC daily bucket, the prior-bucket close is the pre-value, the bucket close is the post-value, the comparison is two-sided at the stated threshold, and the outcome is one when the absolute move reaches the threshold. The corpus is a systematic sample: every fourth candidate of the alphabetically ordered admitted crypto population, each observed on one distinct completed bucket, the dates stepping back one day per candidate from the bucket ending 2026-09-05, so that the corpus spans calm and violent stretches rather than a single week.

| Observation id | Product | Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Bucket close (USD) | Threshold (%) | Issued probability | Outcome |
|---|---|---|---|---|---|---|---|---|
| o01-AAVE-USD-2026-09-04 | AAVE-USD | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 132.81 | 130.38 | 4.5 | 0.18 | 0 |
| o02-ALGO-USD-2026-09-03 | ALGO-USD | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 0.09315 | 0.09341 | 3 | 0.29 | 0 |
| o03-ARB-USD-2026-09-02 | ARB-USD | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 0.11038 | 0.12405 | 4.0 | 0.30 | 1 |
| o04-AVNT-USD-2026-09-01 | AVNT-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.09938 | 0.10279 | 5.5 | 0.14 | 0 |
| o05-BNB-USD-2026-08-31 | BNB-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 684.32 | 691.26 | 3 | 0.11 | 0 |
| o06-CAP-USD-2026-08-30 | CAP-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.06923 | 0.0682 | 13.0 | 0.13 | 0 |
| o07-COTI-USD-2026-08-29 | COTI-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.012678 | 0.013883 | 5.5 | 0.36 | 1 |
| o08-DASH-USD-2026-08-28 | DASH-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 39.64 | 38.51 | 4.0 | 0.29 | 0 |
| o09-EIGEN-USD-2026-08-27 | EIGEN-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.20424 | 0.20408 | 6.5 | 0.33 | 0 |
| o10-ETH-USD-2026-08-26 | ETH-USD | 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 2442.55 | 2506.93 | 3 | 0.29 | 0 |
| o11-FET-USD-2026-08-25 | FET-USD | 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 0.17375 | 0.1627 | 4.0 | 0.46 | 1 |
| o12-GRT-USD-2026-08-24 | GRT-USD | 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 0.017668 | 0.017737 | 3 | 0.38 | 0 |
| o13-HYPE-USD-2026-08-23 | HYPE-USD | 2026-08-23T00:00:00Z | 2026-08-24T00:00:00Z | 79.32 | 82.29 | 4.5 | 0.25 | 0 |
| o14-JASMY-USD-2026-08-22 | JASMY-USD | 2026-08-22T00:00:00Z | 2026-08-23T00:00:00Z | 0.00461 | 0.00427 | 4.5 | 0.38 | 1 |
| o15-KTA-USD-2026-08-21 | KTA-USD | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 0.0744 | 0.0875 | 5.5 | 0.15 | 1 |
| o16-MANTLE-USD-2026-08-20 | MANTLE-USD | 2026-08-20T00:00:00Z | 2026-08-21T00:00:00Z | 0.4673 | 0.5167 | 3 | 0.31 | 1 |
| o17-MOODENG-USD-2026-08-19 | MOODENG-USD | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 0.035321 | 0.038227 | 4.5 | 0.13 | 1 |
| o18-ONDO-USD-2026-08-18 | ONDO-USD | 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 0.33616 | 0.32621 | 4.5 | 0.08 | 0 |
| o19-PENDLE-USD-2026-08-17 | PENDLE-USD | 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | 1.253 | 1.325 | 4.0 | 0.09 | 1 |
| o20-PUMP-USD-2026-08-16 | PUMP-USD | 2026-08-16T00:00:00Z | 2026-08-17T00:00:00Z | 0.002752 | 0.002665 | 9.5 | 0.14 | 0 |
| o21-RE-USD-2026-08-15 | RE-USD | 2026-08-15T00:00:00Z | 2026-08-16T00:00:00Z | 0.4469 | 0.4608 | 7.5 | 0.14 | 0 |
| o22-SHIB-USD-2026-08-14 | SHIB-USD | 2026-08-14T00:00:00Z | 2026-08-15T00:00:00Z | 0.00000445 | 0.00000462 | 3 | 0.14 | 1 |
| o23-SPK-USD-2026-08-13 | SPK-USD | 2026-08-13T00:00:00Z | 2026-08-14T00:00:00Z | 0.01397 | 0.01404 | 3.5 | 0.06 | 0 |
| o24-SUI-USD-2026-08-12 | SUI-USD | 2026-08-12T00:00:00Z | 2026-08-13T00:00:00Z | 0.6926 | 0.6808 | 3.5 | 0.08 | 0 |
| o25-TON-USD-2026-08-11 | TON-USD | 2026-08-11T00:00:00Z | 2026-08-12T00:00:00Z | 1.3247 | 1.3367 | 3 | 0.18 | 0 |
| o26-TRUMP-USD-2026-08-10 | TRUMP-USD | 2026-08-10T00:00:00Z | 2026-08-11T00:00:00Z | 1.48 | 1.48 | 4.0 | 0.05 | 0 |
| o27-VIRTUAL-USD-2026-08-09 | VIRTUAL-USD | 2026-08-09T00:00:00Z | 2026-08-10T00:00:00Z | 0.5683 | 0.5575 | 5.5 | 0.05 | 0 |
| o28-WLFI-USD-2026-08-08 | WLFI-USD | 2026-08-08T00:00:00Z | 2026-08-09T00:00:00Z | 0.05197 | 0.05129 | 3 | 0.05 | 0 |
| o29-XPL-USD-2026-08-07 | XPL-USD | 2026-08-07T00:00:00Z | 2026-08-08T00:00:00Z | 0.07505 | 0.07578 | 5.5 | 0.30 | 0 |
| o30-ZORA-USD-2026-08-06 | ZORA-USD | 2026-08-06T00:00:00Z | 2026-08-07T00:00:00Z | 0.00538 | 0.00525 | 4.0 | 0.21 | 0 |

Each corpus close is restated here as its own source-bound claim.

- AAVE-USD closed at 130.38 USD against a prior close of 132.81 USD in the UTC bucket ending 2026-09-05T00:00:00Z. {{claim:screening:co01}}
- ALGO-USD closed at 0.09341 USD against a prior close of 0.09315 USD in the UTC bucket ending 2026-09-04T00:00:00Z. {{claim:screening:co02}}
- ARB-USD closed at 0.12405 USD against a prior close of 0.11038 USD in the UTC bucket ending 2026-09-03T00:00:00Z. {{claim:screening:co03}}
- AVNT-USD closed at 0.10279 USD against a prior close of 0.09938 USD in the UTC bucket ending 2026-09-02T00:00:00Z. {{claim:screening:co04}}
- BNB-USD closed at 691.26 USD against a prior close of 684.32 USD in the UTC bucket ending 2026-09-01T00:00:00Z. {{claim:screening:co05}}
- CAP-USD closed at 0.0682 USD against a prior close of 0.06923 USD in the UTC bucket ending 2026-08-31T00:00:00Z. {{claim:screening:co06}}
- COTI-USD closed at 0.013883 USD against a prior close of 0.012678 USD in the UTC bucket ending 2026-08-30T00:00:00Z. {{claim:screening:co07}}
- DASH-USD closed at 38.51 USD against a prior close of 39.64 USD in the UTC bucket ending 2026-08-29T00:00:00Z. {{claim:screening:co08}}
- EIGEN-USD closed at 0.20408 USD against a prior close of 0.20424 USD in the UTC bucket ending 2026-08-28T00:00:00Z. {{claim:screening:co09}}
- ETH-USD closed at 2506.93 USD against a prior close of 2442.55 USD in the UTC bucket ending 2026-08-27T00:00:00Z. {{claim:screening:co10}}
- FET-USD closed at 0.1627 USD against a prior close of 0.17375 USD in the UTC bucket ending 2026-08-26T00:00:00Z. {{claim:screening:co11}}
- GRT-USD closed at 0.017737 USD against a prior close of 0.017668 USD in the UTC bucket ending 2026-08-25T00:00:00Z. {{claim:screening:co12}}
- HYPE-USD closed at 82.29 USD against a prior close of 79.32 USD in the UTC bucket ending 2026-08-24T00:00:00Z. {{claim:screening:co13}}
- JASMY-USD closed at 0.00427 USD against a prior close of 0.00461 USD in the UTC bucket ending 2026-08-23T00:00:00Z. {{claim:screening:co14}}
- KTA-USD closed at 0.0875 USD against a prior close of 0.0744 USD in the UTC bucket ending 2026-08-22T00:00:00Z. {{claim:screening:co15}}
- MANTLE-USD closed at 0.5167 USD against a prior close of 0.4673 USD in the UTC bucket ending 2026-08-21T00:00:00Z. {{claim:screening:co16}}
- MOODENG-USD closed at 0.038227 USD against a prior close of 0.035321 USD in the UTC bucket ending 2026-08-20T00:00:00Z. {{claim:screening:co17}}
- ONDO-USD closed at 0.32621 USD against a prior close of 0.33616 USD in the UTC bucket ending 2026-08-19T00:00:00Z. {{claim:screening:co18}}
- PENDLE-USD closed at 1.325 USD against a prior close of 1.253 USD in the UTC bucket ending 2026-08-18T00:00:00Z. {{claim:screening:co19}}
- PUMP-USD closed at 0.002665 USD against a prior close of 0.002752 USD in the UTC bucket ending 2026-08-17T00:00:00Z. {{claim:screening:co20}}
- RE-USD closed at 0.4608 USD against a prior close of 0.4469 USD in the UTC bucket ending 2026-08-16T00:00:00Z. {{claim:screening:co21}}
- SHIB-USD closed at 0.00000462 USD against a prior close of 0.00000445 USD in the UTC bucket ending 2026-08-15T00:00:00Z. {{claim:screening:co22}}
- SPK-USD closed at 0.01404 USD against a prior close of 0.01397 USD in the UTC bucket ending 2026-08-14T00:00:00Z. {{claim:screening:co23}}
- SUI-USD closed at 0.6808 USD against a prior close of 0.6926 USD in the UTC bucket ending 2026-08-13T00:00:00Z. {{claim:screening:co24}}
- TON-USD closed at 1.3367 USD against a prior close of 1.3247 USD in the UTC bucket ending 2026-08-12T00:00:00Z. {{claim:screening:co25}}
- TRUMP-USD closed at 1.48 USD against a prior close of 1.48 USD in the UTC bucket ending 2026-08-11T00:00:00Z. {{claim:screening:co26}}
- VIRTUAL-USD closed at 0.5575 USD against a prior close of 0.5683 USD in the UTC bucket ending 2026-08-10T00:00:00Z. {{claim:screening:co27}}
- WLFI-USD closed at 0.05129 USD against a prior close of 0.05197 USD in the UTC bucket ending 2026-08-09T00:00:00Z. {{claim:screening:co28}}
- XPL-USD closed at 0.07578 USD against a prior close of 0.07505 USD in the UTC bucket ending 2026-08-08T00:00:00Z. {{claim:screening:co29}}
- ZORA-USD closed at 0.00525 USD against a prior close of 0.00538 USD in the UTC bucket ending 2026-08-07T00:00:00Z. {{claim:screening:co30}}

## Table 3: near misses

Table 3: The five candidates ranked immediately below the third selection, with the reason each was rejected.

| Rank | Candidate | Percentile | Threshold (%) | Issued probability | Trailing-10 mean abs. move (%) | Median daily notional (USD) | Reason for rejection |
|---|---|---|---|---|---|---|---|
| 4 | UNI-USD | 96.97 | 5.0 | 0.47 | 6.5476 | 10622642 | Only three selections are admitted |
| 5 | JUPITER-USD | 96.21 | 4.5 | 0.46 | 5.2771 | 456765 | Only three selections are admitted |
| 6 | ENA-USD | 95.45 | 4.5 | 0.45 | 6.4532 | 6725745 | Only three selections are admitted |
| 7 | STX-USD | 94.70 | 3.5 | 0.44 | 3.8748 | 1723490 | Below the 95th-percentile cut |
| 8 | FLR-USD | 93.94 | 3 | 0.43 | 3.4336 | 757835 | Below the 95th-percentile cut |

Table 3 records the five candidates ranked immediately below the third selection. The nearest rejected candidate was UNI-USD at an issued probability of 0.47 and percentile 96.97; UNI-USD, JUPITER-USD and ENA-USD clear both admission gates and are held out only by the capacity of three admitted selections, while STX-USD at percentile 94.70 and FLR-USD at percentile 93.94 fall below the 95th-percentile cut, and the 0.37500000 floor binds none of the five. {{claim:screening:claim:near-miss}}

## Table 4: the bond leg

Table 4: The bond leg under the identical statistic, computed on the official Treasury par yield curve over the twenty most recent published business days, 2026-08-10 through 2026-09-04, which give 19 daily changes per tenor. The 2 Yr tenor is the single strongest candidate; the 1 Mo and 1 Yr rows are two of the thirteen tenors that sit at the estimator's 0.05 clamp floor.

| Tenor | Issued probability | Threshold (%) | Median abs. daily change (%) | Last published value (%) | Last published date |
|---|---|---|---|---|---|
| 2 Yr | 0.11 | 3 | 0.4796 | 4.37 | 2026-09-04 |
| 1 Mo | 0.05 | 3 | 0.2632 | 3.79 | 2026-09-04 |
| 1 Yr | 0.05 | 3 | 0.4808 | 4.13 | 2026-09-04 |

Table 4 states the bond leg on that single window. The 2 Yr tenor is the strongest candidate at an issued probability of 0.11 on a median absolute daily change of 0.4796 percent, and the thirteen other tenors, the 1 Mo row at a median of 0.2632 percent and the 1 Yr row at 0.4808 percent among them, record no daily change reaching their 3 percent threshold and therefore sit at the 0.05 clamp floor. No tenor of the Treasury curve reached the third selected rank, so the bond leg contributed candidates and rejections but no selection. {{claim:screening:claim:bond-leg}}

## Coverage and limitations

The equity leg of this screen did not execute. No primary or official equity price source was reachable inside the assignment window, and the one aggregator attempted returned an HTML error page rather than data, so no equity candidate was ranked and the population makes no claim of global equity coverage. The crypto leg is the register of a single venue rather than the worldwide crypto universe, and the bond leg is the official nominal constant-maturity curve rather than the corporate or non-US sovereign universe. Both bounds are stated in the population record rather than implied away.
