# Three securities carrying an unusually large repricing probability, selected 2026-08-26

Three listed equities carry an unusually large probability of a strong move over the next month: AXT Inc at 0.8904546, Aehr Test Systems at 0.8743855 and Applied Optoelectronics at 0.8597088, each for an absolute move of at least 12 percent against its 2026-08-25 reference close, read at the last daily close at or before 2026-09-24, in either direction. The event period runs from 2026-08-26 to 2026-09-25. None of these is a recommendation and none is a price target; the screen measures how likely a large move is, not which way it goes. {{claim:screening:claim.systematics}}

Table 1 sets out the three selections with their identifiers, percentiles, probabilities and intervals.

| Place | Security | Venue | Asset class | Direction | Event period | Probability | 95% interval | Percentile | Lift |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | AXT Inc Common Stock (AXTI) | Nasdaq | Listed equity | Two-sided | 2026-08-26 to 2026-09-25 | 0.8904546 | 0.8074221490 to 0.9385168084 | 99.5962314939 | 2.8622 |
| 2 | Aehr Test Systems Common Stock (AEHR) | Nasdaq | Listed equity | Two-sided | 2026-08-26 to 2026-09-25 | 0.8743855 | 0.7942625751 to 0.9303638407 | 99.4616419919 | 2.8105 |
| 3 | Applied Optoelectronics Inc. Common Stock (AAOI) | Nasdaq | Listed equity | Two-sided | 2026-08-26 to 2026-09-25 | 0.8597088 | 0.7684012200 to 0.9136001125 | 99.3270524899 | 2.7633 |

*Table 1. The three selected securities, with the issued repricing probability for an absolute move of at least 12 percent against the 2026-08-25 reference close, the 95 percent Wilson interval at the 90-case corpus size, the percentile in the ranked population of 743 instrument lines, and the lift over the calibration base rate of 0.3111111111.*

## How the securities were chosen

The screen ranks by one metric across both covered asset classes: the natural logarithm of the mean absolute daily logarithmic return over the 30 daily returns ending 2026-08-25. That metric is mapped to a probability by a two-parameter logistic whose parameters, 6.560166607850 and 1.871900296673, were fitted on 126081 resolved cases measured between 2024-09-15 and 2025-05-20 and frozen before anything here was scored; probabilities are clipped to the range 0.01 to 0.95. A security qualifies only at or above the 95th percentile and only at a probability of at least 2.0 times the calibration base rate, and only if its trailing 30-bar median quote turnover reaches 5000000 United States dollars. {{claim:screening:claim.method}}

The population is four fully enumerated venue catalogues: 836 Coinbase Exchange markets, 1437 Kraken asset pairs, 303 Bitstamp trading pairs and 7109 United States listed common stocks, 9685 entries in total. Archived daily bars were retrieved in full for 758 instruments, of which 743 passed inclusion and reduce to 703 distinct assets. {{claim:screening:claim.population}}

Table 2 gives the whole path from catalogue to ranked population. Every catalogue entry is assigned to exactly one terminal stage, so each leg sums to its own catalogue count and the four legs sum to 9685.

| Stage | Coinbase | Kraken | Bitstamp | Equities | Total |
| --- | --- | --- | --- | --- | --- |
| Catalogue entries | 836 | 1437 | 303 | 7109 | 9685 |
| Not USD-quoted and tradable | 444 | 800 | 163 | 0 | 1407 |
| On the peg, wrapper or fiat list | 5 | 15 | 8 | 0 | 28 |
| Below the retrieval prefilter | 318 | 585 | 118 | 6471 | 7492 |
| Bars retrieved in full | 69 | 37 | 14 | 638 | 758 |
| Rejected by inclusion rule I1 | 3 | 2 | 1 | 9 | 15 |
| Rejected by inclusion rule I2 | 0 | 0 | 0 | 0 | 0 |
| Ranked population | 66 | 35 | 13 | 629 | 743 |

*Table 2. The population path by leg. Reading down each column, the four rejection stages and the ranked population sum to the catalogue count: 444 + 5 + 318 + 3 + 0 + 66 = 836 for Coinbase, 800 + 15 + 585 + 2 + 0 + 35 = 1437 for Kraken, 163 + 8 + 118 + 1 + 0 + 13 = 303 for Bitstamp and 6471 + 9 + 0 + 629 = 7109 for the equities.*

Read as one funnel, the four legs give 1407 entries that are not USD-quoted and tradable, 28 on the exclusion list, 7492 below the retrieval prefilter and 758 retrieved in full, and 1407 + 28 + 7492 + 758 = 9685. {{claim:screening:claim.funnel}}

The step from retrieval to the ranked population has exactly one exclusion path, and it closes the gap without residue: 758 instruments retrieved, 743 included, 15 rejected. All 15 failed inclusion rule I1, which requires at least 200 daily bars ending at the anchor bar of 2026-08-25, and none failed inclusion rule I2, which requires a bar at the anchor bar itself; first-failure and per-rule counts are the same 15 and 0 here. The 15 are DRV-USD, MON-USD, VIRTUAL-USD, CSPRUSD, DGAIUSD, cashcatusd, CBRS, FDXF, GOOGM, HONA, MAIR, MDLN, PURR, SKHY and SPCX. {{claim:screening:claim.rejects}}

The 7492 entries removed before retrieval fell to a prefilter fixed in advance: 1000000 United States dollars of venue 24-hour quote turnover for a cryptoasset line, and for an equity line a market capitalisation of at least 2000000000 United States dollars together with 24-hour quote turnover of at least 150000000 United States dollars and a symbol of one to five plain letters. That prefilter bounds coverage and no published figure rests on it. {{claim:screening:claim.prefilter}}

Two boundaries travel with the result. Equities enter only through United States listing venues, so an issuer listed solely in Europe or Asia cannot be reached, although 28 issuer countries are represented among the 638 equities whose bars were retrieved. Traded bonds enter not at all, because no per-security bond price history was reachable without a licensed feed. {{claim:screening:claim.coverage}}

## Calibration

The probability scale was checked against 90 resolved cases whose outcomes fall inside the calibration period from 2025-07-01 to 2026-08-26. 28 of the 90 were positive, so the calibration base rate is 0.3111111111. {{claim:screening:claim.baserate}}

Over those same 90 cases the issued probabilities score a Brier value of 0.1773334553. {{claim:screening:claim.brier}}

The climatology of the base rate over the same 90 outcomes scores 0.2143209877, so the scale beats its own benchmark by 0.0369875324. {{claim:screening:claim.bench}}

Table 3 shows what the corpus realised at each band of the pre-registered probability grid, which is where the honest caveat sits.

| Band | Cases | Positive | Realised frequency |
| --- | --- | --- | --- |
| at or above 0.05 | 88 | 28 | 0.3181818182 |
| at or above 0.10 | 73 | 28 | 0.3835616438 |
| at or above 0.15 | 57 | 27 | 0.4736842105 |
| at or above 0.20 | 48 | 25 | 0.5208333333 |
| at or above 0.25 | 40 | 20 | 0.5000000000 |
| at or above 0.30 | 35 | 18 | 0.5142857143 |
| at or above 0.35 | 28 | 15 | 0.5357142857 |
| at or above 0.40 | 22 | 12 | 0.5454545455 |
| at or above 0.45 | 20 | 10 | 0.5000000000 |
| at or above 0.50 | 16 | 10 | 0.6250000000 |
| at or above 0.55 | 12 | 7 | 0.5833333333 |
| at or above 0.60 | 12 | 7 | 0.5833333333 |

*Table 3. Realised frequency by band of the pre-registered 0.05 probability grid over the 90-case corpus. The widest band still holding at least 30 cases is at or above 0.30.*

Reading Table 3 against the three issued probabilities is the strongest counter-evidence available here. The corpus never realises a frequency above 0.5833333333, which is what its highest occupied band, at or above 0.60, delivers over 12 cases; the widest band still holding at least 30 cases, at or above 0.30, realises 0.5142857143. All three issued probabilities exceed 0.85 and therefore sit above every band the corpus can confirm, so the reported intervals are estimation precision at the corpus size and not evidence that the level itself is right. {{claim:screening:claim.band}}

## The three selections

### Selection 1: AXT Inc Common Stock (AXTI), Nasdaq

AXT Inc Common Stock carries a probability of 0.8904546 that its price moves by at least 12 percent in absolute terms against the 2026-08-25 reference close, read at the last daily close at or before 2026-09-24, with the event period running 2026-08-26 to 2026-09-25 and the risk two-sided. That is 2.8622 times the calibration base rate of 0.3111111111. {{claim:screening:claim.forecast.axti}}

The reference close against which that move is measured is 67.45 United States dollars, the 2026-08-25 close. {{claim:screening:claim.close.axti}}

The driver admitting AXTI is a structural one: its realised volatility over the 30 daily returns ending 2026-08-25 puts it at the 99.5962314939 percentile of the 743 ranked instrument lines. {{claim:screening:claim.pct.axti}}

Trailing 30-bar median quote turnover is 586707768.45 United States dollars over the sessions from 2026-07-15 to 2026-08-25, formed bar by bar from the published close and share volume of the same session and comfortably clear of the 5000000 United States dollar floor. {{claim:screening:claim.turnover.axti}}

Short interest gives no second driver: at the 2026-08-14 settlement date AXTI had 10,751,824 shares short against average daily share volume of 13,541,082, a cover ratio of 1.0 days. {{claim:screening:claim.si.axti}}

The 95 percent interval around the issued probability runs from 0.8074221490 at its lower edge. {{claim:screening:claim.wl.axti}}

It reaches 0.9385168084 at its upper edge, and that width is estimation precision at a corpus of 90 cases rather than a statement about how well the level itself is confirmed. {{claim:screening:claim.wu.axti}}

### Selection 2: Aehr Test Systems Common Stock (AEHR), Nasdaq

Aehr Test Systems Common Stock carries a probability of 0.8743855 that its price moves by at least 12 percent in absolute terms against the 2026-08-25 reference close, read at the last daily close at or before 2026-09-24, with the event period running 2026-08-26 to 2026-09-25 and the risk two-sided. That is 2.8105 times the calibration base rate of 0.3111111111. {{claim:screening:claim.forecast.aehr}}

The reference close against which that move is measured is 95.59 United States dollars, the 2026-08-25 close. {{claim:screening:claim.close.aehr}}

The driver admitting AEHR is a structural one: its realised volatility over the 30 daily returns ending 2026-08-25 puts it at the 99.4616419919 percentile of the 743 ranked instrument lines. {{claim:screening:claim.pct.aehr}}

Trailing 30-bar median quote turnover is 237103464.38 United States dollars over the sessions from 2026-07-15 to 2026-08-25, formed bar by bar from the published close and share volume of the same session and comfortably clear of the 5000000 United States dollar floor. {{claim:screening:claim.turnover.aehr}}

Short interest gives no second driver: at the 2026-08-14 settlement date AEHR had 4,342,530 shares short against average daily share volume of 2,550,077, a cover ratio of 1.702902 days. {{claim:screening:claim.si.aehr}}

The 95 percent interval around the issued probability runs from 0.7942625751 at its lower edge. {{claim:screening:claim.wl.aehr}}

It reaches 0.9303638407 at its upper edge, and that width is estimation precision at a corpus of 90 cases rather than a statement about how well the level itself is confirmed. {{claim:screening:claim.wu.aehr}}

### Selection 3: Applied Optoelectronics Inc. Common Stock (AAOI), Nasdaq

Applied Optoelectronics Inc. Common Stock carries a probability of 0.8597088 that its price moves by at least 12 percent in absolute terms against the 2026-08-25 reference close, read at the last daily close at or before 2026-09-24, with the event period running 2026-08-26 to 2026-09-25 and the risk two-sided. That is 2.7633 times the calibration base rate of 0.3111111111. {{claim:screening:claim.forecast.aaoi}}

The reference close against which that move is measured is 113.15 United States dollars, the 2026-08-25 close. {{claim:screening:claim.close.aaoi}}

The driver admitting AAOI is a structural one: its realised volatility over the 30 daily returns ending 2026-08-25 puts it at the 99.3270524899 percentile of the 743 ranked instrument lines. {{claim:screening:claim.pct.aaoi}}

Trailing 30-bar median quote turnover is 1227714198.90 United States dollars over the sessions from 2026-07-15 to 2026-08-25, formed bar by bar from the published close and share volume of the same session and comfortably clear of the 5000000 United States dollar floor. {{claim:screening:claim.turnover.aaoi}}

Short interest gives no second driver: at the 2026-08-14 settlement date AAOI had 10,421,985 shares short against average daily share volume of 15,117,634, a cover ratio of 1.0 days. {{claim:screening:claim.si.aaoi}}

The 95 percent interval around the issued probability runs from 0.7684012200 at its lower edge. {{claim:screening:claim.wl.aaoi}}

It reaches 0.9136001125 at its upper edge, and that width is estimation precision at a corpus of 90 cases rather than a statement about how well the level itself is confirmed. {{claim:screening:claim.wu.aaoi}}

## What was passed over

Table 4 records the assets that ranked above a taken place and were not taken.

| Place | Asset | Venue | Probability | Median quote turnover | Ground |
| --- | --- | --- | --- | --- | --- |
| 1 | BICO-USD | Coinbase Exchange | 0.9346249 | 1867149.48 | Below the 5000000 United States dollar floor |
| 3 | AKE/USD | Kraken | 0.8957324 | 1034664.66 | Below the 5000000 United States dollar floor |

*Table 4. The two assets passed over above a taken place, with their issued probability, trailing 30-bar median quote turnover in United States dollars and the single ground on which each was passed over.*

The record in Table 4 matters because it shows where the liquidity floor bit. BICO-USD ranked first overall at 0.9346249 with a median quote turnover of 1867149.48 United States dollars and AKE/USD ranked third at 0.8957324 with 1034664.66; both fall below the 5000000 United States dollar floor that was fixed before the ranking was read, and the cryptoasset leg fails that floor throughout the top of the ranking, which is why all three taken places are listed equities. No asset above a taken place was passed over on any other ground. {{claim:screening:claim.nearmiss}}

## What this screen does not cover

The selection is a judgement about how likely a large move is, not about its direction, and nothing here is advice to buy or sell. The corpus behind the calibration was rebuilt from fresh data for this screen and is not case-by-case comparable with any earlier corpus. Two boundaries remain open: no traded bond could be priced without a licensed feed, and no equity listed outside the United States venues could be reached, so both absences are limits of coverage rather than findings about those markets.
