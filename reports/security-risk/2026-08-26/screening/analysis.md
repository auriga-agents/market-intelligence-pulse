# Screened repricing risk, selection instant 2026-08-26T00:00:00Z

Three securities were selected on 2026-08-26 as carrying an unusually large probability of a strong repricing over the next thirty calendar days. All three are United States listed equities: AXT Inc (AXTI) at a probability of 0.8901819, Aehr Test Systems (AEHR) at 0.8740879 and Applied Optoelectronics (AAOI) at 0.8593907. For each the event is the same and the direction is two sided: an absolute close to close move of at least 12 percent between the close of the session completing at 2026-08-26T00:01:00Z and 2026-09-25T00:00:00Z. Against a climatology base rate of 0.3555555556 measured on the same resolved cases, those levels are 2.5036, 2.4584 and 2.4170 times the base rate. None of this is a recommendation to buy or sell, and no price target is expressed or implied. {{claim:screening:claim.summary}}

## How the population was formed

Four catalogues were read at the selection instant and their entries pooled into one screened population: 836 Coinbase Exchange pairs, 1437 Kraken pairs, 303 Bitstamp pairs and 7109 Nasdaq listed common stocks, 9685 catalogue entries in all. After the two inclusion rules, 742 quoted lines remain, and because an asset quoted on more than one book is counted once, those lines reduce to 702 distinct underlying assets. {{claim:screening:claim.population}}

Every catalogue entry falls into exactly one terminal stage of the partition shown in Table 1, so each column of that table sums to its own catalogue count. Table 1 is the whole account of what was screened and what was set aside, and the four column sums are 836, 1437, 303 and 7109 respectively.

| Terminal stage | Coinbase | Kraken | Bitstamp | Nasdaq |
| --- | ---: | ---: | ---: | ---: |
| Not quoted against United States dollars or not freely tradable | 444 | 800 | 163 | 0 |
| Named exclusion | 5 | 15 | 8 | 1 |
| Retrieval prefilter | 320 | 585 | 118 | 6470 |
| Retrieval failure | 0 | 0 | 0 | 0 |
| Fewer than 200 daily bars at the anchor | 2 | 2 | 1 | 9 |
| Last bar not the anchor bar | 0 | 0 | 0 | 0 |
| Included | 65 | 35 | 13 | 629 |
| Catalogue total | 836 | 1437 | 303 | 7109 |

Table 1. Terminal stage of every catalogue entry, per book, at the selection instant of 2026-08-26T00:00:00Z.

On the Coinbase book 444 entries are not quoted against United States dollars or not freely tradable, 5 fall to the named exclusion list, 320 to the retrieval prefilter, none to retrieval failure, 2 have fewer than 200 daily bars at the anchor, none fail to end at the anchor, and 65 are included. {{claim:screening:claim.funnel.cb}}

On the Kraken book the same seven stages take 800, 15, 585, 0, 2 and 0 entries, leaving 35 included. {{claim:screening:claim.funnel.kr}}

On the Bitstamp book they take 163, 8, 118, 0, 1 and 0 entries, leaving 13 included. {{claim:screening:claim.funnel.bs}}

On the Nasdaq book no entry falls outside United States dollar quotation, 1 falls to the symbol shape exclusion, 6470 to the retrieval prefilter, none to retrieval failure, 9 have fewer than 200 daily sessions at the anchor, none fail to end at the anchor, and 629 are included. {{claim:screening:claim.funnel.eq}}

The named exclusion stage is enumerated rather than described. It removed five Coinbase base assets, CBETH, JITOSOL, LSETH, MSOL and USDT; fifteen Kraken base assets, AUD, DAI, EUR, EURC, GBP, JITOSOL, LSETH, MSOL, PYUSD, RLUSD, USDC, USDG, USDS, USDT and WBTC; and eight Bitstamp base assets, EUR, GBP, PYUSD, RLUSD, SGD, USDC, USDG and USDT. {{claim:screening:claim.exclusions}}

No individual bond entered the population. Instrument level bond prices are not obtainable from an unlicensed public source, so the covered asset classes on this reading are stock and crypto only, and the population is described as provider limited rather than as a complete global universe. {{claim:screening:claim.coverage}}

## The metric and how it was scored

One metric ranks every included instrument of every covered class. It is a two parameter logistic whose single input is the natural logarithm of the mean absolute daily logarithmic return over the trailing thirty daily bars, with intercept 6.554879846 and slope 1.870854632 frozen on 125833 resolved cases whose feature dates fall between 2024-09-15 and 2025-05-20, applied unchanged at the anchor bar of 2026-08-25 and clipped to the interval 0.01 to 0.95. {{claim:screening:claim.method}}

A case counts as positive when the absolute close to close move over the thirty calendar days after the feature date reaches 12 percent. The same definition governs the calibration and every probability issued below, so the reported levels and the score that certifies them are about the same event. {{claim:screening:claim.outcome}}

The corpus that certifies the metric holds 90 resolved cases, drawn from a 30 instrument systematic panel of the included universe at three observation dates each, staggered so that no two instruments share an observation calendar. Every case resolves inside the half open window from 2025-07-01 to 2026-08-26, and 32 of the 90 resolved positive. {{claim:screening:claim.corpus}}

The outcome mean of those 90 cases, which is the climatology base rate scored against the same cases, is 0.3555555556. {{claim:screening:claim.baserate}}

The Brier score of the issued probabilities over the 90 cases is 0.1642944294. {{claim:screening:claim.brier}}

The climatology benchmark over the identical cases is 0.2291358025. {{claim:screening:claim.benchmark}}

The metric therefore beats the climatology of its own resolved cases by 0.0648413730 of Brier score, which is what makes the ordering it produces a measured ranking rather than an asserted one. {{claim:screening:claim.skill}}

## Selection systematics

The screen ranks every included instrument of every covered class by that one metric, one outcome definition and one descending order, admits only instruments whose median quoted turnover clears a single liquidity floor fixed before the ranking was read, and scores the metric against the climatology of its own resolved cases before any selection is made. Admissible driver classes are a scheduled event with a known date, a structural condition such as an extreme in volatility, positioning, short interest, funding or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor. {{claim:screening:claim.systematics}}

The liquidity rule is stated once and applied everywhere: the quoted turnover of a daily bar is that bar own close price multiplied by that bar own base asset volume, and the selectable measure is the median of that quantity over the thirty most recent daily bars ending at the anchor bar of 2026-08-25. The floor is 5000000 United States dollars. One rule covers every book and every instrument, selected or passed over, and no volume weighted average price form is used anywhere. {{claim:screening:claim.turnover.rule}}

All three selections were admitted on the same driver class, a structural condition: an extreme in realised price variability measured from the venue own archived daily bars, standing beside a settlement dated short interest disclosure that is large relative to the reported average daily share volume. {{claim:screening:claim.driver}}

## The three selections

| Number | Instrument | Asset class | Direction | Probability | Percentile | Event interval |
| ---: | --- | --- | --- | ---: | ---: | --- |
| 1 | AXT Inc Common Stock (AXTI) | stock | two-sided | 0.8901819 | 99.5956873315 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z |
| 2 | Aehr Test Systems Common Stock (AEHR) | stock | two-sided | 0.8740879 | 99.4609164420 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z |
| 3 | Applied Optoelectronics Inc. Common Stock (AAOI) | stock | two-sided | 0.8593907 | 99.3261455526 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z |

Table 2. The three selections, their issued probabilities and their standing in the 742 ranked lines.

Selection 1 is AXT Inc Common Stock (AXTI), listed on NASDAQ-GS. It closed the session of 2026-08-25 at 67.45 United States dollars on a share volume of 6,522,985, its mean absolute daily logarithmic return over the trailing thirty sessions is 0.0920746295, and its trailing thirty session median quoted turnover is 586707768.45 United States dollars, comfortably above the 5000000 floor. {{claim:screening:claim.sel1.facts}}

That places AXTI at the 99.5956873315 percentile of the 742 ranked lines, comfortably above the ninety fifth percentile that the selection threshold requires. {{claim:screening:claim.sel1.percentile}}

Its structural driver is disclosed and dated: the settlement dated short interest table for AXTI at 2026-08-14 reports 10751824 shares sold short. {{claim:screening:claim.sel1.short}}

The issued probability of 0.8901819 carries a 95 percent Wilson interval from 0.8074221490 to 0.9385168084 at the corpus size of 90; that interval measures the estimation precision of the level, not the reliability of the metric. {{claim:screening:claim.sel1.interval}}

Stated as the forecast it is: AXTI has probability 0.8901819 of an absolute close to close move of at least 12 percent between 2026-08-26T00:01:00Z and 2026-09-25T00:00:00Z, which is 2.5036 times the 0.3555555556 base rate. {{claim:screening:claim.sel1.forecast}}

Selection 2 is Aehr Test Systems Common Stock (AEHR), listed on NASDAQ-CM. It closed the session of 2026-08-25 at 95.59 United States dollars on a share volume of 1,785,487, its mean absolute daily logarithmic return over the trailing thirty sessions is 0.0847535946, and its trailing thirty session median quoted turnover is 237103464.38 United States dollars, comfortably above the 5000000 floor. {{claim:screening:claim.sel2.facts}}

That places AEHR at the 99.4609164420 percentile of the 742 ranked lines, comfortably above the ninety fifth percentile that the selection threshold requires. {{claim:screening:claim.sel2.percentile}}

Its structural driver is disclosed and dated: the settlement dated short interest table for AEHR at 2026-08-14 reports 4342530 shares sold short. {{claim:screening:claim.sel2.short}}

The issued probability of 0.8740879 carries a 95 percent Wilson interval from 0.7942625751 to 0.9303638407 at the corpus size of 90; that interval measures the estimation precision of the level, not the reliability of the metric. {{claim:screening:claim.sel2.interval}}

Stated as the forecast it is: AEHR has probability 0.8740879 of an absolute close to close move of at least 12 percent between 2026-08-26T00:01:00Z and 2026-09-25T00:00:00Z, which is 2.4584 times the 0.3555555556 base rate. {{claim:screening:claim.sel2.forecast}}

Selection 3 is Applied Optoelectronics Inc. Common Stock (AAOI), listed on NASDAQ-GM. It closed the session of 2026-08-25 at 113.15 United States dollars on a share volume of 6,735,547, its mean absolute daily logarithmic return over the trailing thirty sessions is 0.0791759693, and its trailing thirty session median quoted turnover is 1227714198.90 United States dollars, comfortably above the 5000000 floor. {{claim:screening:claim.sel3.facts}}

That places AAOI at the 99.3261455526 percentile of the 742 ranked lines, comfortably above the ninety fifth percentile that the selection threshold requires. {{claim:screening:claim.sel3.percentile}}

Its structural driver is disclosed and dated: the settlement dated short interest table for AAOI at 2026-08-14 reports 10421985 shares sold short. {{claim:screening:claim.sel3.short}}

The issued probability of 0.8593907 carries a 95 percent Wilson interval from 0.7684012200 to 0.9136001125 at the corpus size of 90; that interval measures the estimation precision of the level, not the reliability of the metric. {{claim:screening:claim.sel3.interval}}

Stated as the forecast it is: AAOI has probability 0.8593907 of an absolute close to close move of at least 12 percent between 2026-08-26T00:01:00Z and 2026-09-25T00:00:00Z, which is 2.4170 times the 0.3555555556 base rate. {{claim:screening:claim.sel3.forecast}}

## What argues against these levels

| Probability threshold | Cases in band | Positive | Realised frequency |
| ---: | ---: | ---: | ---: |
| 0.05 | 88 | 31 | 0.3522727273 |
| 0.10 | 81 | 31 | 0.3827160494 |
| 0.15 | 63 | 30 | 0.4761904762 |
| 0.20 | 54 | 29 | 0.5370370370 |
| 0.25 | 46 | 28 | 0.6086956522 |
| 0.30 | 40 | 27 | 0.6750000000 |
| 0.35 | 38 | 25 | 0.6578947368 |
| 0.40 | 30 | 21 | 0.7000000000 |
| 0.45 | 24 | 16 | 0.6666666667 |
| 0.50 | 21 | 15 | 0.7142857143 |
| 0.55 | 18 | 13 | 0.7222222222 |
| 0.60 | 15 | 11 | 0.7333333333 |
| 0.65 | 8 | 6 | 0.7500000000 |
| 0.70 | 7 | 5 | 0.7142857143 |
| 0.75 | 5 | 4 | 0.8000000000 |

Table 3. Realised frequency of every 0.05 spaced reliability band of the 90 resolved cases.

Reading Table 3 at the highest threshold that still holds at least ten cases, the band at 0.60 holds 15 cases of which 11 resolved positive, a realised frequency of 0.7333333333. {{claim:screening:claim.band}}

That is the strongest argument against the three levels as absolute frequencies. The issued probabilities lie between 0.8593907 and 0.8901819 while the corresponding band realised 0.7333333333, so they should be read as the ordering signal of the metric rather than as reliable absolute frequencies. {{claim:screening:claim.overconfidence}}

## What was passed over

| Instrument | Book | Median quoted turnover, United States dollars | Selectable |
| --- | --- | ---: | --- |
| BICO-USD | Coinbase Exchange | 1867149.48 | no, below the 5000000 floor |
| AKE/USD | Kraken | 1006449.28 | no, below the 5000000 floor |

Table 4. Distinct assets ranked above the third selection that the liquidity floor passed over, with their median quoted turnover formed under the single close and base volume rule.

Two distinct assets ranked above the third selection and were passed over by the liquidity floor, and Table 4 records both. Under the single close and base volume rule the trailing thirty bar median quoted turnover is 1867149.48 United States dollars for BICO-USD on Coinbase Exchange and 1006449.28 United States dollars for AKE/USD on Kraken. Measured that way, both candidate values lie far below the 5000000 United States dollar selectable floor, so the pass-over ground, the recorded near-miss record and the all-equity selection outcome are unchanged. {{claim:screening:claim.nearmiss}}
