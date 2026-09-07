# Seeker (SKR-USD) on 2026-09-06: a post-campaign volatility regime that has not yet decided whether it is decaying

Direction two-sided, probability 0.55, threshold 5 percent. Written out in full: over the completed UTC daily bucket that begins 2026-09-07T00:00:00Z and ends 2026-09-08T00:00:00Z, the probability that SKR-USD on Coinbase Exchange closes at least 5.0 percent away from the close of the completed bucket immediately before it, in either direction, is 0.55, with a 0.9-level interval running from 0.34 to 0.74 and against a base rate of 0.30000000; the threshold may be read as 5%, as 5 percent or as 5.0 percent, and it is an absolute close-to-close move. {{claim:analysis-2:c:forecast}} One mechanism carries that number. A two-month issuer reward campaign is still releasing newly claimable SKR into a shallow order book while staked supply can return to the market inside a two-day unstaking epoch, so each tranche of newly sellable supply meets a book too thin to absorb it and clears at a materially different price, which is the channel that has kept realized daily moves far above this token's own historical median. {{claim:analysis-2:c:mechanism}} Rise and fall are not licensed here: no out-of-sample, overlap-corrected directional calibration exists for this method, so only the magnitude of the move is forecast and the sign is not. Nothing in this report is a recommendation to buy or sell, and no price target is stated or implied.

## What is being analysed

The analysed security is Seeker, ticker SKR, traded as the spot product SKR-USD on Coinbase Exchange with crypto asset id skr and canonical identifier crypto:id:skr; the asset class is crypto, every figure below is quoted in USD, and the token is a Solana SPL asset with contract address SKRbvo6Gf7GondiT3BbTfuRDPqLWei4j2Qy2NPGZhW3. {{claim:analysis-2:c:instrument}}

## Where the price stands

SKR-USD closed at 0.0217 USD in the completed UTC bucket beginning 2026-09-05T00:00:00Z and ending 2026-09-06T00:00:00Z, against a prior bucket close of 0.021871 USD. {{claim:analysis-2:c:skr-close}} That is a close-to-close change of -0.7819 percent, which did not reach the 5.0 percent threshold this analysis is built on. {{claim:analysis-2:c:skr-move}} Table 1 states those levels, all of them resolved values from completed buckets.

Table 1: SKR-USD levels on Coinbase Exchange, quoted in USD, as of the 2026-09-06T00:00:00Z analysis instant. Every row is a resolved value from a completed half-open UTC bucket; no running-bucket quote is used anywhere in this report.

| Measure | Value | As-of (UTC) |
|---|---|---|
| Prior bucket close | 0.021871 USD | bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z |
| Last completed bucket close | 0.0217 USD | bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z |
| Completed close-to-close change | -0.7819 percent | bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z |

One feature of Table 1 has to be said plainly rather than buried: the horizon does not start where the data stops. The last resolved close is the one ending 2026-09-06T00:00:00Z, while the forecast window opens a full bucket later at 2026-09-07T00:00:00Z, so the close the move will be measured against is the close of the bucket in between and was not observable when the probability was issued. That is why the threshold is stated relative to the immediately preceding close rather than to any level printed here, and the open bucket is recorded as a stated gap rather than papered over with a level that would look more precise than the evidence is.

The regime behind the case is visible in the daily series. As of 2026-09-06T00:00:00Z, SKR-USD had a mean absolute daily move of 23.8654 percent across the ten most recent completed UTC buckets against a median of 2.67075 percent across all 96 close-to-close moves of the retrieved series, with 8 of those last 10 buckets and 31 of the 96 reaching 5.0 percent. {{claim:analysis-2:c:regime}} Table 2 sets out those ten buckets one by one.

Table 2: The ten most recent completed half-open UTC daily buckets of SKR-USD as of 2026-09-06T00:00:00Z, each with its bucket start, its exclusive bucket end, the prior close used as the pre-value, the bucket close, the absolute close-to-close move and whether that move reached the 5.0 percent threshold.

| Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Bucket close (USD) | Absolute move (percent) | Reached 5.0 percent |
|---|---|---|---|---|---|
| 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.008522 | 0.010372 | 21.7085 | yes |
| 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.010372 | 0.00932 | 10.1427 | yes |
| 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.00932 | 0.011097 | 19.0665 | yes |
| 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.011097 | 0.025245 | 127.4939 | yes |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.025245 | 0.028629 | 13.4046 | yes |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.028629 | 0.022513 | 21.3630 | yes |
| 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 0.022513 | 0.023316 | 3.5668 | no |
| 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 0.023316 | 0.020253 | 13.1369 | yes |
| 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 0.020253 | 0.021871 | 7.9889 | yes |
| 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 0.021871 | 0.0217 | 0.7819 | no |

## The repricing case, and the case against it

The supply channel is the first leg. The issuer's own news index, retrieved on 2026-09-07, lists the post 'Sun's Out: Your Seeker Has Been Busy This Summer', dated 2026-08-12, which states that Seeker Summer Round 3 brings four new quests while Round 2 SKR claims remain open, so a dated, issuer-run distribution of claimable tokens is still running into the observation horizon. {{claim:analysis-2:c:catalyst-campaign}} The second leg is the size of the block that can reach the market inside the horizon. The issuer states 4.93 billion SKR staked against an initial total supply of 10 billion SKR, a current yield of 16.4 percent and two-day staking epochs, on a page published 2026-09-04. {{claim:analysis-2:c:catalyst-supply}} The venue's own tape then confirms the size of what that supply did to the price. Venue turnover confirms the event rather than the narrative alone: notional turnover on Coinbase Exchange reached 18316941 USD in the completed UTC bucket beginning 2026-08-30T00:00:00Z, against a median of 460747 USD over the twenty most recent completed buckets.

Two further mechanisms sit alongside the first. Realized volatility clusters: after a completed UTC bucket that repriced the token by 127.4939 percent, market makers carry inventory risk and quote wider, so a large completed move raises the probability of another large completed move in either direction rather than predicting its sign. Because roughly half of the initial supply sits in staking at a stated 16.4 percent yield, a fall in that yield or a rise in the price can flip the staking decision for a large block of tokens at once, and the two-day epoch means that decision reaches the order book inside a single forecast horizon.

The case against is at least as concrete. The estimator is a persistence statistic on an overlapping window and cannot separate a decaying shock from a durable regime; the most recent completed UTC bucket moved only 0.7819 percent, far short of the 5.0 percent threshold, and 2 of the last 10 completed buckets fell short of it. {{claim:analysis-2:c:decay}}

Median daily notional turnover over the twenty most recent completed UTC buckets is 460747 USD, thin enough that a single print can set a close in either direction, which cuts both ways: it inflates realized volatility but also makes any one observation fragile. {{claim:analysis-2:c:turnover}}

The calibration corpus beats its climatology benchmark by only 0.01075000 of Brier score across 30 observations, and the estimator's ten-bucket lookback and equal blend weight were fixed on the same history it is scored against, so this is not out-of-sample evidence of skill.

This is what would prove the case wrong, stated as observables rather than as caveats. The completed UTC bucket beginning 2026-09-07T00:00:00Z and ending 2026-09-08T00:00:00Z closes within 5.0 percent of the close of the completed bucket immediately before it, which resolves this forecast to zero. Three consecutive completed UTC buckets close within 5.0 percent of their prior close, which would show the post-campaign volatility regime has decayed and would remove the persistence statistic that carries this case. Issuer disclosure shows the Seeker Summer distribution fully claimed and staked supply rising rather than falling, which would close the supply-release channel the mechanism depends on.

Table 3: The repricing case in both directions as of 2026-09-06T00:00:00Z, with the mechanism, the condition under which it fires, the magnitude it supports, the dated horizon and the observable that falsifies it.

| Side of the argument | Mechanism | Condition that fires it | Magnitude supported | Dated horizon | Falsifying observable |
|---|---|---|---|---|---|
| For a large completed move | Newly claimable and newly unstakable supply meets a 460747 USD median daily book | Reward claims stay open and staked supply keeps rotating on the two-day epoch | At least 5.0 percent close-to-close, either sign | 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z | The bucket closes within 5.0 percent of its immediately preceding close |
| Against a large completed move | Shock decay: inventory is rebuilt and quotes narrow as the campaign flow is absorbed | Turnover falls back toward its 460747 USD median and claims are exhausted | Below 5.0 percent close-to-close | 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z | Three consecutive completed buckets close within 5.0 percent |

Table 3 is the whole case on one page, and the honest summary of it is that neither side is decisive. Taken together the counter-evidence is that a persistence statistic on an overlapping window cannot separate a decaying shock from a durable regime, that a 460747 USD median daily turnover lets single prints set a close in either direction, and that the estimator's 0.01075000 Brier margin over climatology across 30 observations is thin and in-sample. {{claim:analysis-2:c:counter}}

## How this security was selected

The selection was systematic, and a reader should be able to judge that without holding anything internal. The screened population at the 2026-09-06T00:00:00Z selection instant was 132 candidates: 118 USD-quoted spot crypto products of the Coinbase Exchange register that passed the liquidity and instrument-type exclusions, including a trailing-twenty median daily notional turnover floor of 250000 USD, plus the 14 nominal constant-maturity tenors of the official United States Treasury par yield curve, and no equity candidate was ranked. {{claim:analysis-2:c:population}}

Selection ranked every candidate by an equal-weight blend of its Jeffreys-smoothed trailing-ten-bucket and full-history frequencies of an absolute close-to-close move at or above a threshold set at twice its own median absolute daily move, rounded to the nearest half percentage point with a three-percent floor, and admitted only candidates at or above the 95th percentile of the population whose issued probability also reached 0.37500000, the 0.30000000 base rate lifted by the declared minimum lift of 1.25. {{claim:analysis-2:c:method}} On that ranking SKR-USD entered this analysis at rank 2 of 132 ranked candidates, at percentile 98.48, on an issued two-sided probability of 0.55 against a 5.0 percent threshold, a lift of 1.8333 over the 0.30000000 base rate and above the 0.37500000 admission floor, admitted on the realized-volatility-extreme driver class. {{claim:analysis-2:c:selection}}

That driver class is not a label but a measured condition, and it was re-derived here rather than accepted. The driver is a documented realized-volatility extreme: 8 of the 10 completed UTC buckets before 2026-09-06T00:00:00Z moved at or above 5.0 percent against 22 of 66 over the retrieved history, on a trailing-ten mean absolute move of 23.8654 percent against a full-window median of 2.6039 percent and a median daily notional turnover of 460747 USD, and recomputation from an independently retrieved candle series reproduces that count and that mean. {{claim:analysis-2:c:driver}}

## The calibration behind the probability

Across a calibration sample size of 30 resolved observations between 2026-08-06T00:00:00Z and 2026-09-06T00:00:00Z, of which 9 resolved as hits, the method scored a Brier score of 0.19925000 against a climatology benchmark score of 0.21000000 at a calibration base rate of 0.30000000, so it beat the constant base-rate forecast by 0.01075000. {{claim:analysis-2:c:calibration}} That base rate of 0.30000000 is what the 1.25 minimum lift is applied to, giving the 0.37500000 floor, and the issued 0.55 clears it. Table 4 is the corpus itself, so the score can be recomputed rather than believed.

Table 4: All 30 resolved observations of the calibration corpus, as of the 2026-09-06T00:00:00Z analysis instant. Every row is a completed half-open UTC daily bucket; the prior-bucket close is the pre-value, the bucket close is the post-value, the comparison is two-sided at the stated threshold, and the outcome is one when the absolute close-to-close move reaches that threshold.

| Observation id | Product | Bucket start (UTC) | Bucket end (UTC, exclusive) | Prior close (USD) | Bucket close (USD) | Threshold (percent) | Issued probability | Outcome |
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

Each close in Table 4 is restated here as its own source-bound claim, so no value in that table rests on the table alone.

AAVE-USD closed at 130.38 USD against a prior close of 132.81 USD in the completed UTC bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z. {{claim:analysis-2:co01}} ALGO-USD closed at 0.09341 USD against a prior close of 0.09315 USD in the completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z. {{claim:analysis-2:co02}} ARB-USD closed at 0.12405 USD against a prior close of 0.11038 USD in the completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z. {{claim:analysis-2:co03}} AVNT-USD closed at 0.10279 USD against a prior close of 0.09938 USD in the completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z. {{claim:analysis-2:co04}} BNB-USD closed at 691.26 USD against a prior close of 684.32 USD in the completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z. {{claim:analysis-2:co05}}

CAP-USD closed at 0.0682 USD against a prior close of 0.06923 USD in the completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z. {{claim:analysis-2:co06}} COTI-USD closed at 0.013883 USD against a prior close of 0.012678 USD in the completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z. {{claim:analysis-2:co07}} DASH-USD closed at 38.51 USD against a prior close of 39.64 USD in the completed UTC bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z. {{claim:analysis-2:co08}} EIGEN-USD closed at 0.20408 USD against a prior close of 0.20424 USD in the completed UTC bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z. {{claim:analysis-2:co09}} ETH-USD closed at 2506.93 USD against a prior close of 2442.55 USD in the completed UTC bucket 2026-08-26T00:00:00Z to 2026-08-27T00:00:00Z. {{claim:analysis-2:co10}}

FET-USD closed at 0.1627 USD against a prior close of 0.17375 USD in the completed UTC bucket 2026-08-25T00:00:00Z to 2026-08-26T00:00:00Z. {{claim:analysis-2:co11}} GRT-USD closed at 0.017737 USD against a prior close of 0.017668 USD in the completed UTC bucket 2026-08-24T00:00:00Z to 2026-08-25T00:00:00Z. {{claim:analysis-2:co12}} HYPE-USD closed at 82.29 USD against a prior close of 79.32 USD in the completed UTC bucket 2026-08-23T00:00:00Z to 2026-08-24T00:00:00Z. {{claim:analysis-2:co13}} JASMY-USD closed at 0.00427 USD against a prior close of 0.00461 USD in the completed UTC bucket 2026-08-22T00:00:00Z to 2026-08-23T00:00:00Z. {{claim:analysis-2:co14}} KTA-USD closed at 0.0875 USD against a prior close of 0.0744 USD in the completed UTC bucket 2026-08-21T00:00:00Z to 2026-08-22T00:00:00Z. {{claim:analysis-2:co15}}

MANTLE-USD closed at 0.5167 USD against a prior close of 0.4673 USD in the completed UTC bucket 2026-08-20T00:00:00Z to 2026-08-21T00:00:00Z. {{claim:analysis-2:co16}} MOODENG-USD closed at 0.038227 USD against a prior close of 0.035321 USD in the completed UTC bucket 2026-08-19T00:00:00Z to 2026-08-20T00:00:00Z. {{claim:analysis-2:co17}} ONDO-USD closed at 0.32621 USD against a prior close of 0.33616 USD in the completed UTC bucket 2026-08-18T00:00:00Z to 2026-08-19T00:00:00Z. {{claim:analysis-2:co18}} PENDLE-USD closed at 1.325 USD against a prior close of 1.253 USD in the completed UTC bucket 2026-08-17T00:00:00Z to 2026-08-18T00:00:00Z. {{claim:analysis-2:co19}} PUMP-USD closed at 0.002665 USD against a prior close of 0.002752 USD in the completed UTC bucket 2026-08-16T00:00:00Z to 2026-08-17T00:00:00Z. {{claim:analysis-2:co20}}

RE-USD closed at 0.4608 USD against a prior close of 0.4469 USD in the completed UTC bucket 2026-08-15T00:00:00Z to 2026-08-16T00:00:00Z. {{claim:analysis-2:co21}} SHIB-USD closed at 0.00000462 USD against a prior close of 0.00000445 USD in the completed UTC bucket 2026-08-14T00:00:00Z to 2026-08-15T00:00:00Z. {{claim:analysis-2:co22}} SPK-USD closed at 0.01404 USD against a prior close of 0.01397 USD in the completed UTC bucket 2026-08-13T00:00:00Z to 2026-08-14T00:00:00Z. {{claim:analysis-2:co23}} SUI-USD closed at 0.6808 USD against a prior close of 0.6926 USD in the completed UTC bucket 2026-08-12T00:00:00Z to 2026-08-13T00:00:00Z. {{claim:analysis-2:co24}} TON-USD closed at 1.3367 USD against a prior close of 1.3247 USD in the completed UTC bucket 2026-08-11T00:00:00Z to 2026-08-12T00:00:00Z. {{claim:analysis-2:co25}}

TRUMP-USD closed at 1.48 USD against a prior close of 1.48 USD in the completed UTC bucket 2026-08-10T00:00:00Z to 2026-08-11T00:00:00Z. {{claim:analysis-2:co26}} VIRTUAL-USD closed at 0.5575 USD against a prior close of 0.5683 USD in the completed UTC bucket 2026-08-09T00:00:00Z to 2026-08-10T00:00:00Z. {{claim:analysis-2:co27}} WLFI-USD closed at 0.05129 USD against a prior close of 0.05197 USD in the completed UTC bucket 2026-08-08T00:00:00Z to 2026-08-09T00:00:00Z. {{claim:analysis-2:co28}} XPL-USD closed at 0.07578 USD against a prior close of 0.07505 USD in the completed UTC bucket 2026-08-07T00:00:00Z to 2026-08-08T00:00:00Z. {{claim:analysis-2:co29}} ZORA-USD closed at 0.00525 USD against a prior close of 0.00538 USD in the completed UTC bucket 2026-08-06T00:00:00Z to 2026-08-07T00:00:00Z. {{claim:analysis-2:co30}}

## Coverage and limitations

Five limits bound this analysis, and none of them is repaired by assumption. The forecast horizon opens one completed bucket after the analysis instant, so the close the move is measured against was not yet observable when the probability was issued. The calibration corpus is cross-sectional across the screened crypto population rather than specific to SKR-USD, so the 0.30000000 base rate, the 0.19925000 Brier score and the 0.21000000 benchmark describe the estimator on that population and not this instrument's own history. The calibration margin of 0.01075000 is thin and in-sample, because the estimator's ten-bucket lookback and blend weight were fixed on the same history it is scored against. Prices come from a single venue, so a venue-specific print cannot be cross-checked against a second independent source. And free float is not directly observable: the staked share, the claimed share of the reward distribution and the unlocked supply are taken from issuer disclosure rather than from an independent on-chain measurement.

## What it means

Three findings carry the case. Realized volatility in SKR-USD is currently an order of magnitude above the token's own history, at a 23.8654 percent trailing-ten mean against a 2.67075 percent full-window median. There is a named, dated and still-open supply channel behind that volatility, in an issuer reward distribution whose Round 2 claims remained open and a two-day unstaking epoch sitting in front of 4.93 billion staked SKR. And the estimator that turns those facts into 0.55 is only marginally better than assuming the base rate, by 0.01075000 of Brier score over 30 observations.

What would change the verdict is decay, not news. The last three completed buckets moved 13.1369 percent, 7.9889 percent and 0.7819 percent, a shrinking sequence whose most recent member is already well inside the 5.0 percent threshold, and three consecutive buckets inside that threshold would end the regime this case rests on.

The single observable to watch next is the close of the UTC bucket ending 2026-09-08T00:00:00Z against the close of the bucket immediately before it: at or beyond 5.0 percent in either direction the regime is intact, inside 5.0 percent the persistence statistic that produced 0.55 should be treated as decaying.
