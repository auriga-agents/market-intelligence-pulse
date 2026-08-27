# Aehr Test Systems: a two-sided repricing case to 2026-09-24

Aehr Test Systems is expected to reprice sharply in one direction or the other rather than drift, and the direction is two-sided: the probability that its closing price changes by at least 12 percent in absolute terms between the 2026-08-25 close of 95.59 United States dollars and its last daily close on or before 2026-09-24 is 0.8307111. {{claim:analysis-2:claim.forecast}}

The mechanism that carries the case is the persistence of a repricing regime already under way rather than a scheduled event: the stock advanced 122.6452599388 percent from its 2026-07-29 close of 65.40 dollars to its 2026-08-17 close of 145.61 dollars, retraced -34.3520362612 percent to 95.59 dollars by 2026-08-25, changed by at least 5 percent on 18 of the 30 sessions in between, and carries a disclosed short position of 4,342,530 shares at 1.702902 published days to cover, so an unwind in either direction clears the 12 percent threshold; the case fires while the realised daily amplitude stays near its current level and is falsified by a window in which no close-to-close change reaches 5 percent. {{claim:analysis-2:claim.mechanism}}

The security is Aehr Test Systems Common Stock, ticker AEHR on the listing venue NASDAQ-CM, a common stock quoted in United States dollars, and no International Securities Identification Number is published by the sources retrieved here. {{claim:analysis-2:claim.identity}}

Nothing here is a recommendation to buy or sell, and no price target is stated or implied: the quantity forecast is the absolute size of a move, not its direction.

## Where the price stands

The reference level from which the whole case is measured is the AEHR close of 95.59 United States dollars on the 2026-08-25 session. {{claim:analysis-2:claim.anchor}}

That level sits inside an exceptionally wide month. Over the 31 consecutive sessions 2026-07-14 to 2026-08-25, 18 of the 30 close-to-close changes were at least 5 percent in absolute terms, the highest close was 145.61 dollars on 2026-08-17 and the lowest 65.40 dollars on 2026-07-29, and the largest single-session change was 27.8567735264 percent on 2026-07-21, from 77.36 to 98.91 dollars. Table 1 sets out the closing path of the last twelve of those sessions. {{claim:analysis-2:claim.path}}

Table 1. AEHR daily closing price in United States dollars and share volume, sessions 2026-08-10 to 2026-08-25, as of the 2026-08-25 close.

| Session | Close (USD) | Share volume |
| --- | --- | --- |
| 2026-08-10 | 106.20 | 3,091,333 |
| 2026-08-11 | 117.18 | 2,528,399 |
| 2026-08-12 | 129.23 | 3,149,382 |
| 2026-08-13 | 123.30 | 3,043,379 |
| 2026-08-14 | 134.06 | 3,314,996 |
| 2026-08-17 | 145.61 | 2,508,367 |
| 2026-08-18 | 123.25 | 3,238,191 |
| 2026-08-19 | 107.96 | 2,974,794 |
| 2026-08-20 | 105.97 | 1,851,107 |
| 2026-08-21 | 101.73 | 1,934,757 |
| 2026-08-24 | 96.43 | 1,810,801 |
| 2026-08-25 | 95.59 | 1,785,487 |

Read from the low to the high of that window, the stock changed by 122.6452599388 percent, more than doubling from 65.40 to 145.61 dollars in fourteen sessions. {{claim:analysis-2:claim.runup}}

Read from that high to the anchor close, it changed by -34.3520362612 percent, a fall of 34.35 percent from 145.61 to 95.59 dollars in six sessions. {{claim:analysis-2:claim.drawdown}}

Averaged over the 30 daily returns ending 2026-08-25, the absolute daily logarithmic close-to-close return is 0.0847535946, that is 8.4753594583 percent per session. {{claim:analysis-2:claim.vol}}

Positioning corroborates the amplitude rather than the direction: AEHR carried 4,342,530 shares sold short at the 2026-08-14 settlement date against a reported average daily share volume of 2,550,077 shares, a ratio of 1.7029, with published days to cover of 1.702902 for that settlement date. {{claim:analysis-2:claim.si}}

## How the candidate was selected

The candidate was reached by a systematic screen and not by hand: a catalogue of United States dollar quoted crypto pairs on three venues together with the 7109 Nasdaq-listed common-stock lines of the screener download was ranked in descending order on one metric, the natural logarithm of the mean absolute daily logarithmic close-to-close return over the 30 returns ending 2026-08-25; a candidate had to carry 200 daily buckets ending at that bucket, a trailing 30-bucket median quote turnover of at least 5000000 United States dollars, a standing at or above the 95th percentile of the ranked lines and an issued probability of at least twice the calibration base rate, and had to be admitted on a citable driver, AEHR being admitted on a structural condition and its issued probability of 0.8307111 standing at 2.9906 times the 0.2777777778 calibration base rate. {{claim:analysis-2:claim.selection}}

## The method the probability comes from

The probability is issued by a two-parameter logistic in that same volatility metric, fitted once on an independently drawn panel of listed common stocks and then frozen. The panel is drawn from the screener download, of whose 7109 listed common-stock lines 6712 carry a symbol field that is a plain one-to-five-letter ticker and 2242 of those a published market capitalisation of at least 2000000000 United States dollars. {{claim:analysis-2:claim.population}}

From those 2242 lines, sorted ascending by symbol, every 74th line is taken beginning at the first, which yields 31 lines; three of them fail a 400-bar floor over the retrieval window 2023-06-01 to 2026-08-26 and are dropped, BXDC with 72 daily bars, MCHB with 248 and PS with 83, and one further line is excluded on security type, YMM, Full Truck Alliance Co. Ltd. American Depositary Shares (each representing 20 Class A Ordinary Shares), which carries 812 daily bars and clears the floor but is the only drawn line whose published security description states a depositary ratio over an underlying ordinary share, while the two American Depositary Shares lines whose descriptions state no such ratio, SONY and TAL, are retained, leaving the executed panel of 27 instruments set out in Table 2. {{claim:analysis-2:claim.panel}}

Table 2. The panel draw, from the screener download to the executed 27-instrument panel, as of the 2026-08-26 retrieval.

| Step | Lines |
| --- | --- |
| Screener listed common-stock rows | 7109 |
| Plain one-to-five-letter symbol | 6712 |
| Market capitalisation at least 2000000000 USD | 2242 |
| Every 74th line from the first | 31 |
| Dropped on the 400-bar floor: BXDC 72 bars, MCHB 248, PS 83 | 3 |
| Excluded on security type: YMM, 812 bars | 1 |
| Executed panel | 27 |

Each panel series is truncated at the 2026-08-25 anchor bucket before any figure is formed, and the 27 series together yield 20331 resolved cases with feature sessions running from 2023-07-17 to 2026-07-24. {{claim:analysis-2:claim.cases}}

Restricted to feature sessions in the half-open fit window 2023-09-01 to 2025-05-01, the panel yields 11104 resolved cases of which 2832 realised the outcome, and the logistic fitted once on exactly those cases has intercept 5.7511558362 and slope 1.6857651056, held fixed thereafter. {{claim:analysis-2:claim.fit}}

The realised-outcome share of those 11104 fit cases is 0.2550432277. {{claim:analysis-2:claim.outcomeshare}}

## What the calibration shows

The frozen model was then scored out of sample on 108 resolved cases, four per panel instrument on an instrument-staggered grid, every one of them resolving inside the half-open window 2025-05-01 to 2026-08-26; 30 of the 108 realised the outcome, the mean squared error of the issued probabilities is 0.1485578566 and the climatology score of the corpus outcome mean over the same cases is 0.2006172840, so the model beats its own climatology by 0.0520594274. Table 3 collects these figures. {{claim:analysis-2:claim.calibration}}

The calibration base rate, being the outcome mean of those 108 cases, is 0.2777777778. {{claim:analysis-2:claim.baserate}}

Table 3. Fit and calibration figures, as of the 2026-08-26 as-of instant. The outcome is one when the absolute close-to-close change from the feature close to the last daily close within 30 calendar days reaches 12 percent.

| Figure | Value |
| --- | --- |
| Fit cases | 11104 |
| Fit cases realising the outcome | 2832 |
| Fit outcome share | 0.2550432277 |
| Logistic intercept | 5.7511558362 |
| Logistic slope | 1.6857651056 |
| Scored calibration cases | 108 |
| Calibration cases realising the outcome | 30 |
| Calibration base rate | 0.2777777778 |
| Brier score | 0.1485578566 |
| Climatology benchmark | 0.2006172840 |
| Issued probability for AEHR | 0.8307111 |
| Multiple of the base rate | 2.9906 |

## Where the probability is thin

The reading the probability is issued at is outside anything the instrument itself has resolved: AEHR's own retrieved history over 2023-06-01 to 2026-08-25 yields 759 resolved cases whose highest feature reading is -2.5351374795, below the anchor reading of -2.4680071197. {{claim:analysis-2:claim.extreme}}

The nearest thing to a precedent is a neighbourhood of comparable readings, being those resolved cases whose mean absolute daily logarithmic return is at least exp(-0.25), some 77.88 percent, of the anchor reading: 65 of the 759 cases qualify and 51 of them realised an absolute close-to-close change of at least 12 percent within 30 calendar days, as Table 4 records. {{claim:analysis-2:claim.neighbourhood}}

That gives a realised comparable-volatility frequency of 0.7846153846. {{claim:analysis-2:claim.freq}}

The 95 percent Wilson interval around that frequency has a lower bound of 0.6703343966. {{claim:analysis-2:claim.wlo}}

Its upper bound is 0.8671324236. {{claim:analysis-2:claim.whi}}

Table 4. The comparable-volatility neighbourhood of AEHR's own resolved history, feature sessions 2025-08-29 to 2026-07-24, as of the 2026-08-25 anchor session.

| Figure | Value |
| --- | --- |
| Resolved cases in own history | 759 |
| Highest own feature reading | -2.5351374795 |
| Anchor feature reading | -2.4680071197 |
| Cases in the comparable neighbourhood | 65 |
| Of those, realising a 12 percent move | 51 |
| Realised frequency | 0.7846153846 |
| Wilson lower bound at 95 percent | 0.6703343966 |
| Wilson upper bound at 95 percent | 0.8671324236 |

The issued probability of 0.8307111 exceeds the realised comparable-volatility frequency of 0.7846153846 but lies below the 0.8671324236 upper bound of the 95 percent Wilson interval around that frequency and above its 0.6703343966 lower bound, so it is contained in that interval; it nonetheless remains an extrapolation, because no resolved case in the instrument's own history stands at or above the anchor feature reading of -2.4680071197. {{claim:analysis-2:claim.extrapolation}}

Four things stand against the case: the published days to cover of 1.702902 is not a large disclosed position relative to the reported average daily share volume of 2,550,077 shares, the metric reads realised volatility and carries no view on direction, the issued probability of 0.8307111 stands well above both the 0.2777777778 calibration base rate and the realised comparable-volatility frequency of 0.7846153846, and there is no resolved precedent at the anchor reading. {{claim:analysis-2:claim.counter}}

## What it means

Three findings carry the case. The realised daily amplitude of 8.4753594583 percent per session over the 30 returns ending 2026-08-25 is the whole of the signal, and it is a two-sided one. The comparable-volatility neighbourhood of the instrument's own history realised a 12 percent move in 51 of 65 cases, which supports the size of the expectation without supporting its direction. And the frozen model beats its own climatology on 108 out-of-sample cases, 0.1485578566 against 0.2006172840, which is what licenses issuing a probability at all rather than a description.

What would change the verdict is a collapse in realised amplitude: if the daily absolute logarithmic return over the trailing 30 sessions falls back towards the -2.5351374795 reading that bounds the instrument's own resolved history, the feature moves back inside the range where the model interpolates and the issued probability falls with it. A single quiet week is not enough; a full window without a 5 percent session would refute the mechanism outright.

The single observable to watch next is the trailing 30-session mean absolute daily logarithmic close-to-close return, read at each close against its 0.0847535946 value at 2026-08-25.
