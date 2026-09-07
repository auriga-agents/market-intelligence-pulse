# MDT-USD, 2026-09-07: is the volatility burst that repriced a 0.00965 US-dollar token still alive, or is the book already refilling?

The verdict for MDT-USD is two-sided at a strong-move threshold of 3% (3 percent) of the prior close: the probability that the completed UTC daily bucket beginning 2026-09-07T00:00:00Z and ending 2026-09-08T00:00:00Z closes at or more than 3% away from its 0.00965 US-dollar prior close is 0.55, inside a 0.34 to 0.74 interval at the 0.9 level, against a base rate of 0.30000000. {{claim:analysis-3:c:forecast}} The mechanism that carries the case is a liquidity one. Volatility begets volatility in a thin book: the dislocation of 2026-08-24 and 2026-08-25 pulled in flow two orders of magnitude above this market's pre-dislocation median of 5743805.5 MDT per day and left the book too thin to absorb what followed, so eight of the ten completed daily buckets to 2026-09-07T00:00:00Z closed at or beyond 3 percent from their prior close while the median daily move of the full retrieved window was 1.5094 percent. {{claim:analysis-3:c:mechanism}} A rise or a fall is not licensed here, because no out-of-sample, overlap-corrected directional calibration exists: only the size of the move is forecast, not its sign. Nothing in this report is a recommendation to buy or sell, and no price target is stated or implied.

## The security

The instrument is the spot product MDT-USD on Coinbase Exchange, canonical identifier crypto:id:mdt, asset class crypto, ticker MDT at venue COINBASE, with every figure below quoted in US dollars; the venue records it on 2026-09-07 as online, not trading-disabled, not in auction mode, with a quote increment of 0.00001 US dollars, and there is no ISIN because the asset is a crypto asset rather than a security carrying a national numbering-agency identifier. {{claim:analysis-3:c:instrument}}

## Where the price stands

MDT-USD closed at 0.00965 US dollars in the completed UTC bucket beginning 2026-09-06T00:00:00Z and ending 2026-09-07T00:00:00Z, against a prior close of 0.01028 US dollars from the bucket beginning 2026-09-05T00:00:00Z. {{claim:analysis-3:c:last-close}}

That is a close-to-close move of -6.1284 percent, already beyond the 3 percent threshold this analysis is written against. {{claim:analysis-3:c:last-move}}

The analysis is written as of 2026-09-07T00:00:00Z, the instant that bucket completed and the forecast window opened, so the window under forecast has no close and none is implied here.

Table 1 sets out the ten completed buckets that define the current regime, in which MDT-USD closed at or beyond 3 percent from its prior close 8 times, with 6 up-closes and 4 down-closes, a mean absolute move of 10.2207 percent and a largest single move of 27.7443 percent. {{claim:analysis-3:c:trailing10}}

A mix of six up-closes and four down-closes is why the call is two-sided rather than directional.

Table 1: MDT-USD close-to-close moves over the ten completed half-open UTC daily buckets from 2026-08-28T00:00:00Z to 2026-09-07T00:00:00Z, each bucket measured against the prior bucket close, as of 2026-09-07T00:00:00Z.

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

## The dislocation that started the regime

The dated catalyst is visible in the venue's own record and nowhere else. MDT-USD closed the completed UTC bucket beginning 2026-08-24T00:00:00Z at 0.00537 US dollars, 76.0656 percent above its 0.00305 US-dollar prior close on base volume of 391612993 MDT, then closed the bucket beginning 2026-08-25T00:00:00Z at 0.01504 US dollars, a further 180.0745 percent, on base volume of 925777087 MDT against a 5743805.5 MDT median for the 52 completed buckets from 2026-07-01T00:00:00Z to 2026-08-23T00:00:00Z, and gave back -36.3697 percent in the bucket beginning 2026-08-26T00:00:00Z. {{claim:analysis-3:c:burst}}

Table 2 shows those three buckets. What caused the dislocation is not established by any primary source available here, and this analysis asserts no cause for it; the event is treated as observed, not explained.

Table 2: The three completed UTC daily buckets of the MDT-USD dislocation, 2026-08-24T00:00:00Z to 2026-08-27T00:00:00Z, with volumes and intraday ranges, as of 2026-09-07T00:00:00Z.

| Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Close (USD) | Close-to-close move (%) | Base volume (MDT) | Bucket low-high (USD) |
|---|---|---|---|---|---|---|
| 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 0.00305 | 0.00537 | 76.0656 | 391612993 | 0.00298-0.00797 |
| 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 0.00537 | 0.01504 | 180.0745 | 925777087 | 0.00508-0.019 |
| 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 0.01504 | 0.00957 | -36.3697 | 461212516 | 0.0078-0.01755 |

## The repricing case, in both directions

The case for a large move is the mechanism stated at the top: a book emptied by the dislocation, still carrying volume far above its pre-dislocation median, in which ordinary flow now travels several ticks of a 0.00001 US-dollar increment. It fires while daily base volume stays materially above the 5743805.5 MDT pre-dislocation median and no new resting depth is added; the magnitude it supports for a single completed bucket is the range the last ten buckets actually produced, a mean absolute move of 10.2207 percent and a maximum of 27.7443 percent, against the 3 percent threshold that defines a strong move here; and the horizon is exactly one completed daily bucket, 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z.

The case against is equally concrete. The opposing mechanism is the decay of attention: daily base volume has already fallen from 925777087 MDT in the bucket beginning 2026-08-25T00:00:00Z to 23813846 MDT in the bucket beginning 2026-09-06T00:00:00Z, and once flow returns to its pre-dislocation level the daily move distribution collapses back toward that 1.5094 percent median and a 3 percent day stops being ordinary.

The estimator behind this probability is a persistence statistic on an overlapping window, and a decaying shock and a durable regime look alike to it: the absolute moves of the last three completed buckets, 8.9921 percent, 11.6178 percent and 6.1284 percent, are already an order of magnitude below the 180.0745 percent bucket that opened the regime. {{claim:analysis-3:c:counter-decay}}

Median daily notional turnover of 540532 US dollars is thin enough that single prints can set the close, so a move at or beyond the threshold need not be a repricing any larger participant could have transacted at. {{claim:analysis-3:c:counter-liquidity}}

The forecast is falsifiable on three separate observables, and each is stated so that it can be checked without any of the machinery behind this report. If the completed UTC daily bucket beginning 2026-09-07T00:00:00Z and ending 2026-09-08T00:00:00Z closes less than 3 percent away from its 0.00965 US-dollar prior close, this forecast was wrong for that window. {{claim:analysis-3:c:falsifier}}

If the ten completed UTC daily buckets ending 2026-09-12T00:00:00Z contain three or fewer absolute close-to-close moves at or above 3 percent, the elevated-volatility regime the case rests on has ended and the probability is no longer licensed by its driver. If daily base volume in MDT-USD returns to and holds below 5743805.5 MDT while daily notional turnover falls below 100000 US dollars, the flow condition the mechanism requires is absent and the case fails on its premise rather than on its outcome.

## How this security was picked

MDT-USD was picked out of a ranked population of 132 candidates fixed at 2026-09-06T00:00:00Z: 118 USD-quoted spot crypto products admitted from the Coinbase Exchange register after liquidity and instrument-type exclusions, and 14 nominal constant-maturity tenors of the official United States Treasury par yield curve, with no equity in the population because no primary equity price source was reachable. {{claim:analysis-3:c:population}}

The ranking metric is an equal-weight blend of the Jeffreys-smoothed trailing-ten-bucket and full-history frequencies with which a candidate has moved at or beyond a threshold set at twice its own median absolute daily move, rounded to the nearest half percentage point with a three-percent floor, and admission required both a place at or above the 95th percentile of that ranked population and an issued probability at or above 0.37500000, which is the 0.30000000 base rate lifted by the declared minimum factor of 1.25. {{claim:analysis-3:c:method}}

On that rule MDT-USD ranked 3rd of the 132 candidates at the 97.73th percentile with an issued probability of 0.55, clearing the 0.37500000 floor at a lift of 1.8333 over the 0.30000000 base rate, comfortably above the minimum lift of 1.25. {{claim:analysis-3:c:selection}}

The driver class that admitted it was a documented realized-volatility extreme: 8 of its last 10 completed UTC buckets before 2026-09-06T00:00:00Z moved at or above 3 percent close-to-close against 22 of 66 over its full retrieved history, its trailing-ten mean absolute move was 10.9454 percent against a full-window median of 1.5094 percent, and its median daily notional turnover was 540532 US dollars. {{claim:analysis-3:c:driver}}

Those figures were re-derived from the venue endpoint on 2026-09-07 and reproduced exactly, and the newly completed bucket ending 2026-09-07T00:00:00Z leaves the trailing-ten exceedance count unchanged at eight of ten, which is why the probability issued for this window stands rather than being re-cut.

## What the method's record supports

Across the calibration window from 2026-08-06T00:00:00Z to 2026-09-06T00:00:00Z the method issued 30 resolved observations, 9 of which resolved as hits, a calibration base rate of 0.30000000; the issued probabilities scored a Brier score of 0.19925000 against a climatology benchmark score of 0.21000000 on the identical cases, a margin of 0.01075000. {{claim:analysis-3:c:calibration}}

The calibration is thin and in-sample: a Brier score of 0.19925000 beats the 0.21000000 climatology benchmark by only 0.01075000 across 30 observations, and those observations are spread across the screened population rather than being a track record on this instrument. Table 3 lists every one of those 30 observations, and each is restated below it as a source-bound close so that the corpus can be recomputed from the venue's own candles without trusting any summary here.

Table 3: The 30 resolved observations of the calibration corpus, 2026-08-06T00:00:00Z to 2026-09-06T00:00:00Z. Each row is one completed half-open UTC daily bucket; the prior-bucket close is the pre-value, the bucket close the post-value, the comparison is two-sided at the stated threshold, and the outcome is 1 when the absolute close-to-close move reaches that threshold, as of 2026-09-07T00:00:00Z.

| Observation | Product | Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Close (USD) | Threshold (%) | Issued probability | Outcome |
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

AAVE-USD closed at 130.38 US dollars against a prior close of 132.81 US dollars in the bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z, a miss at its 4.5 percent threshold. {{claim:analysis-3:co01}}

ALGO-USD closed at 0.09341 US dollars against a prior close of 0.09315 US dollars in the bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co02}}

ARB-USD closed at 0.12405 US dollars against a prior close of 0.11038 US dollars in the bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z, a hit at its 4.0 percent threshold. {{claim:analysis-3:co03}}

AVNT-USD closed at 0.10279 US dollars against a prior close of 0.09938 US dollars in the bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, a miss at its 5.5 percent threshold. {{claim:analysis-3:co04}}

BNB-USD closed at 691.26 US dollars against a prior close of 684.32 US dollars in the bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co05}}

CAP-USD closed at 0.0682 US dollars against a prior close of 0.06923 US dollars in the bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, a miss at its 13.0 percent threshold. {{claim:analysis-3:co06}}

COTI-USD closed at 0.013883 US dollars against a prior close of 0.012678 US dollars in the bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, a hit at its 5.5 percent threshold. {{claim:analysis-3:co07}}

DASH-USD closed at 38.51 US dollars against a prior close of 39.64 US dollars in the bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, a miss at its 4.0 percent threshold. {{claim:analysis-3:co08}}

EIGEN-USD closed at 0.20408 US dollars against a prior close of 0.20424 US dollars in the bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, a miss at its 6.5 percent threshold. {{claim:analysis-3:co09}}

ETH-USD closed at 2506.93 US dollars against a prior close of 2442.55 US dollars in the bucket 2026-08-26T00:00:00Z to 2026-08-27T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co10}}

FET-USD closed at 0.1627 US dollars against a prior close of 0.17375 US dollars in the bucket 2026-08-25T00:00:00Z to 2026-08-26T00:00:00Z, a hit at its 4.0 percent threshold. {{claim:analysis-3:co11}}

GRT-USD closed at 0.017737 US dollars against a prior close of 0.017668 US dollars in the bucket 2026-08-24T00:00:00Z to 2026-08-25T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co12}}

HYPE-USD closed at 82.29 US dollars against a prior close of 79.32 US dollars in the bucket 2026-08-23T00:00:00Z to 2026-08-24T00:00:00Z, a miss at its 4.5 percent threshold. {{claim:analysis-3:co13}}

JASMY-USD closed at 0.00427 US dollars against a prior close of 0.00461 US dollars in the bucket 2026-08-22T00:00:00Z to 2026-08-23T00:00:00Z, a hit at its 4.5 percent threshold. {{claim:analysis-3:co14}}

KTA-USD closed at 0.0875 US dollars against a prior close of 0.0744 US dollars in the bucket 2026-08-21T00:00:00Z to 2026-08-22T00:00:00Z, a hit at its 5.5 percent threshold. {{claim:analysis-3:co15}}

MANTLE-USD closed at 0.5167 US dollars against a prior close of 0.4673 US dollars in the bucket 2026-08-20T00:00:00Z to 2026-08-21T00:00:00Z, a hit at its 3 percent threshold. {{claim:analysis-3:co16}}

MOODENG-USD closed at 0.038227 US dollars against a prior close of 0.035321 US dollars in the bucket 2026-08-19T00:00:00Z to 2026-08-20T00:00:00Z, a hit at its 4.5 percent threshold. {{claim:analysis-3:co17}}

ONDO-USD closed at 0.32621 US dollars against a prior close of 0.33616 US dollars in the bucket 2026-08-18T00:00:00Z to 2026-08-19T00:00:00Z, a miss at its 4.5 percent threshold. {{claim:analysis-3:co18}}

PENDLE-USD closed at 1.325 US dollars against a prior close of 1.253 US dollars in the bucket 2026-08-17T00:00:00Z to 2026-08-18T00:00:00Z, a hit at its 4.0 percent threshold. {{claim:analysis-3:co19}}

PUMP-USD closed at 0.002665 US dollars against a prior close of 0.002752 US dollars in the bucket 2026-08-16T00:00:00Z to 2026-08-17T00:00:00Z, a miss at its 9.5 percent threshold. {{claim:analysis-3:co20}}

RE-USD closed at 0.4608 US dollars against a prior close of 0.4469 US dollars in the bucket 2026-08-15T00:00:00Z to 2026-08-16T00:00:00Z, a miss at its 7.5 percent threshold. {{claim:analysis-3:co21}}

SHIB-USD closed at 0.00000462 US dollars against a prior close of 0.00000445 US dollars in the bucket 2026-08-14T00:00:00Z to 2026-08-15T00:00:00Z, a hit at its 3 percent threshold. {{claim:analysis-3:co22}}

SPK-USD closed at 0.01404 US dollars against a prior close of 0.01397 US dollars in the bucket 2026-08-13T00:00:00Z to 2026-08-14T00:00:00Z, a miss at its 3.5 percent threshold. {{claim:analysis-3:co23}}

SUI-USD closed at 0.6808 US dollars against a prior close of 0.6926 US dollars in the bucket 2026-08-12T00:00:00Z to 2026-08-13T00:00:00Z, a miss at its 3.5 percent threshold. {{claim:analysis-3:co24}}

TON-USD closed at 1.3367 US dollars against a prior close of 1.3247 US dollars in the bucket 2026-08-11T00:00:00Z to 2026-08-12T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co25}}

TRUMP-USD closed at 1.48 US dollars against a prior close of 1.48 US dollars in the bucket 2026-08-10T00:00:00Z to 2026-08-11T00:00:00Z, a miss at its 4.0 percent threshold. {{claim:analysis-3:co26}}

VIRTUAL-USD closed at 0.5575 US dollars against a prior close of 0.5683 US dollars in the bucket 2026-08-09T00:00:00Z to 2026-08-10T00:00:00Z, a miss at its 5.5 percent threshold. {{claim:analysis-3:co27}}

WLFI-USD closed at 0.05129 US dollars against a prior close of 0.05197 US dollars in the bucket 2026-08-08T00:00:00Z to 2026-08-09T00:00:00Z, a miss at its 3 percent threshold. {{claim:analysis-3:co28}}

XPL-USD closed at 0.07578 US dollars against a prior close of 0.07505 US dollars in the bucket 2026-08-07T00:00:00Z to 2026-08-08T00:00:00Z, a miss at its 5.5 percent threshold. {{claim:analysis-3:co29}}

ZORA-USD closed at 0.00525 US dollars against a prior close of 0.00538 US dollars in the bucket 2026-08-06T00:00:00Z to 2026-08-07T00:00:00Z, a miss at its 4.0 percent threshold. {{claim:analysis-3:co30}}

## Coverage and limits

The price used here is the venue's own USD spot series; no consolidated cross-venue tape for this asset was retrieved, so every level, move and turnover figure describes trading on Coinbase Exchange rather than the worldwide market for the asset. The corpus behind the calibration is cross-sectional, one completed bucket for each of 30 different products, so it measures the method and not this security's own track record, and no instrument-level out-of-sample calibration for MDT-USD exists. The equity leg of the screen that produced this candidate did not execute, so the 97.73th percentile is a percentile of a crypto-and-bond population rather than of a cross-asset universe. And what caused the dislocation of 2026-08-24 and 2026-08-25 is not established by any primary source in hand.

## What it means

Three findings carry the case. The regime is real and it is recent: eight of the last ten completed buckets moved at or beyond 3 percent, against a 1.5094 percent median for the full retrieved window. The regime is also two-sided, six up-closes against four down-closes, which is why no direction is published. And the flow that created it is fading fast, from 925777087 MDT in the bucket beginning 2026-08-25T00:00:00Z to 23813846 MDT in the bucket beginning 2026-09-06T00:00:00Z, which is the single strongest argument against the 0.55 probability.

What would change the verdict is a run of quiet buckets: three or fewer absolute moves at or above 3 percent in the ten buckets ending 2026-09-12T00:00:00Z would retire the driver, and a return of daily volume to the 5743805.5 MDT pre-dislocation median would retire the mechanism before that.

The single observable to watch next is daily base volume in MDT-USD. Price amplitude here is downstream of flow, and flow is where the regime will end first.
