# AXT Inc (AXTI): a two-sided repricing case to 2026-09-24

## The call

AXT Inc common stock is very likely to reprice sharply over the coming month, and the case is two-sided: the move is expected to be large in either direction, not specifically higher or specifically lower. The probability that its last daily close on or before 2026-09-24 differs from its 2026-08-25 close of 67.45 United States dollars by at least 12 percent in absolute terms is 0.8898746, over the interval that opens at 2026-08-26T00:01:00Z and closes before 2026-09-25T00:00:00Z. {{claim:analysis-1:claim.forecast}}

The one mechanism that carries the case is realised-volatility persistence in a regime whose ordinary daily amplitude already approaches the threshold, so a 12 percent move is reached by accumulation across the window rather than needing a single named event, while a disclosed short base of 10,751,824 shares against 13,541,082 shares of average daily volume can amplify a move in either direction. {{claim:analysis-1:claim.mechanism}}

The security itself is AXT Inc Common Stock, ticker AXTI on NASDAQ-GS, a common stock in which every figure stated here is quoted in United States dollars. {{claim:analysis-1:claim.identity}}

## Where the case is decided

The reference close from which the move is measured is 67.45 United States dollars, the AXTI close on the 2026-08-25 session, which is the last session complete at the 2026-08-26T00:00:00Z decision instant of this analysis. {{claim:analysis-1:claim.anchor}}

On the upside the case is realised at a terminal close of 75.544 United States dollars, which stands 12.0000000000 percent above that reference close. {{claim:analysis-1:claim.levelhi}}

On the downside it is realised at a terminal close of 59.356 United States dollars, which stands 12.0000000000 percent below the same reference close. {{claim:analysis-1:claim.levello}}

These two levels are decision thresholds, not statements about where the price will settle. Table 1 sets them beside the reference state. For scale against them, the most recent completed session moved the price by a rise of 3.1345565749 percent, from the 2026-08-24 close of 65.40 United States dollars to the 2026-08-25 close of 67.45 United States dollars. {{claim:analysis-1:claim.dailychg}}

Table 1. Reference state and the two levels at which the 12 percent threshold is realised, as of the 2026-08-26T00:00:00Z decision instant.

| Item | Value | Session |
| --- | --- | --- |
| Reference close | 67.45 United States dollars | 2026-08-25 |
| Upside terminal level, 12.0000000000 percent above | 75.544 United States dollars | on or before 2026-09-24 |
| Downside terminal level, 12.0000000000 percent below | 59.356 United States dollars | on or before 2026-09-24 |
| Most recent completed daily change | rise of 3.1345565749 percent | 2026-08-24 to 2026-08-25 |

## The regime that carries the case

Over the 30 sessions from 2026-07-15 to 2026-08-25 the mean absolute daily logarithmic close-to-close return of AXTI is 0.0920746295, which means an average session in this regime moves the price by roughly 9.2 percent, so a little more than one ordinary session in the same direction already clears the 12 percent threshold. {{claim:analysis-1:claim.metric}}

This is not one outlier dragging an otherwise quiet average: in 21 of those 30 sessions the absolute daily logarithmic return reached 0.05 or more, and the largest of them, 0.2526154800, fell on the 2026-07-31 session. {{claim:analysis-1:claim.bigdays}}

The peak-to-trough amplitude of the same window is extreme. Its highest close, 95.97 United States dollars on 2026-08-17, stands 159.5888558291 percent above its lowest close of 36.97 United States dollars on 2026-07-29. {{claim:analysis-1:claim.amplitude}}

Table 2 collects the regime readings. A single session in this window has already delivered more than twice the threshold on its own: the close-to-close move from 46.94 United States dollars on 2026-07-30 to 60.43 United States dollars on 2026-07-31 was a rise of 28.7388155092 percent. {{claim:analysis-1:claim.spike}}

Table 2. The realised volatility regime of AXTI over the 30 sessions from 2026-07-15 to 2026-08-25, measured on the venue's own daily closes.

| Reading | Value |
| --- | --- |
| Mean absolute daily logarithmic return | 0.0920746295 |
| Sessions with an absolute daily logarithmic return of 0.05 or more | 21 of 30 |
| Largest absolute daily logarithmic return (2026-07-31) | 0.2526154800 |
| Lowest close (2026-07-29) | 36.97 United States dollars |
| Highest close (2026-08-17) | 95.97 United States dollars |
| Highest close above lowest close | 159.5888558291 percent |
| Largest single-session rise (2026-07-30 to 2026-07-31) | 28.7388155092 percent |

Positioning is the second leg of the mechanism, and it cuts both ways. AXTI carried 10,751,824 shares sold short at the 2026-08-14 settlement date against a reported average daily share volume of 13,541,082 shares, a ratio of 0.7940, with published days to cover of 1.000000, up from 10,058,207 shares sold short and days to cover of 1.044985 at the preceding 2026-07-31 settlement date. {{claim:analysis-1:claim.si}}

Liquidity is not a constraint on either direction: the two central sessions by quote turnover in the same window are 2026-08-13 at 577156935.30 dollars and 2026-08-24 at 596258601.60 dollars, giving a median quote turnover of 586707768.45 dollars against the 5000000 United States dollar floor the selection rule requires. {{claim:analysis-1:claim.turnover}}

## How the candidate was found

The candidate was found systematically rather than picked. A 9685-line catalogue was ranked on one metric, the natural logarithm of the mean absolute daily logarithmic close-to-close return over the 30 daily buckets ending 2026-08-25; selectability required 200 daily buckets ending at that bucket and a trailing 30-bucket median quote turnover of at least 5000000 United States dollars; the 744 lines that qualified were sorted in descending order of the issued probability and the three highest-ranked distinct assets taken, each of which had to stand at or above the 95th percentile of those 744 lines, reach at least twice the calibration base rate, and rest on a citable driver. {{claim:analysis-1:claim.systematics}}

Table 3 gives the catalogue the screen started from: 9685 instrument lines, being 836 Coinbase Exchange products, 1437 Kraken pairs, 303 Bitstamp pairs and 7109 Nasdaq-listed common stocks. {{claim:analysis-1:claim.population}}

Table 3. The catalogue from which the candidate was drawn, by leg, as served at retrieval.

| Leg | Lines served |
| --- | --- |
| Coinbase Exchange products | 836 |
| Kraken pairs | 1437 |
| Bitstamp pairs | 303 |
| Nasdaq-listed common stocks | 7109 |
| Total | 9685 |

The one exclusion applied to the equity leg before any price history was retrieved removed 397 of the 7109 Nasdaq rows whose symbol field is not a plain one-to-five-letter ticker, being 383 class-share caret forms, 12 solidus forms and 2 whitespace-padded fields. {{claim:analysis-1:claim.exclusions}}

On the ranking metric AXTI stands at the 99.5967741935 percentile of the 744 ranked lines, comfortably clear of the 95th percentile the rule demands. {{claim:analysis-1:claim.pct}}

The lift requirement is met on the rule's own base rate and, more conservatively, on the instrument's own: the issued probability of 0.8898746 is 2.9662486667 times the 0.3000000000 calibration base rate, and 1.7048999346 times AXTI's own unconditional frequency of 0.5219512195. {{claim:analysis-1:claim.lift}}

## Method and calibration

The probability is issued by a two-parameter logistic in that single volatility metric, fitted once on historical resolved cases and then held fixed, and it is certified against a corpus of 90 resolved cases, every one of them resolving inside 2025-07-01 to 2026-08-26, of which 27 realised the outcome; over exactly those cases, whose resulting scores Table 4 states, the sum of squared errors of the issued probabilities is 15.42515432074119 and the sum of squared errors of the climatology is 18.90. {{claim:analysis-1:claim.calibration}}

Table 4. Calibration of the issued probabilities over the 90 resolved cases of the window 2025-07-01 to 2026-08-26.

| Quantity | Value |
| --- | --- |
| Resolved cases | 90 |
| Cases that realised the outcome | 27 |
| Calibration base rate | 0.3000000000 |
| Brier score | 0.1713906036 |
| Climatology Brier score | 0.2100000000 |
| Margin in favour of the method | 0.0386093964 |
| Issued probability for AXTI | 0.8898746 |
| 95 percent Wilson interval | 0.8074221490 to 0.9385168084 |

The calibration base rate, being the outcome mean of those 90 resolved cases, is 0.3000000000. {{claim:analysis-1:claim.baserate}}

The Brier score of the issued probabilities over those cases is 0.1713906036. {{claim:analysis-1:claim.brier}}

The climatology score of that same 0.3000000000 base rate over the same cases is 0.2100000000. {{claim:analysis-1:claim.benchmark}}

The method therefore beats its own climatology by 0.0386093964 of a Brier point, 0.1713906036 against 0.2100000000, which is what licenses issuing a probability this far from the base rate at all. {{claim:analysis-1:claim.margin}}

Taken at that corpus size of 90 cases, the 95 percent Wilson interval around the issued probability of 0.8898746 runs from 0.8074221490 to 0.9385168084. {{claim:analysis-1:claim.band}}

The corpus is honest about where it is thin. Read as reliability bands, and as Table 5 shows, 11 of the 16 cases issued at 0.60 or above realised the outcome, 12 of 20 at 0.55 or above and 14 of 26 at 0.50 or above, so the grid is not monotone across its thin upper cells. {{claim:analysis-1:claim.reliability}}

Table 5. Realised outcome frequency of the calibration corpus by issued-probability threshold, over the same 90 resolved cases.

| Threshold | Cases | Realised positives | Realised frequency |
| --- | --- | --- | --- |
| 0.50 and above | 26 | 14 | 0.5384615385 |
| 0.55 and above | 20 | 12 | 0.6000000000 |
| 0.60 and above | 16 | 11 | 0.6875000000 |

The sharpest single caution on the level follows directly from that table: the realised frequency among the 16 corpus cases issued at 0.60 or above is 0.6875000000, materially below the 0.8898746 issued here. {{claim:analysis-1:claim.rel60}}

## What AXT's own record says

The corpus above is a cross-instrument corpus, so it is worth asking the same question of AXTI alone. Table 6 reads its own record two ways. Under the identical outcome definition and the identical 12 percent absolute threshold, its own daily record from 2016-08-26 to 2026-08-25 yields 2460 resolved cases with feature sessions from 2016-10-10 to 2026-07-24, the last of them resolving on 2026-08-21, of which 1284 realised the outcome. {{claim:analysis-1:claim.ownhist}}

Table 6. AXT Inc's own resolved record under the same outcome definition, all cases and the analogue band around the live volatility reading, feature sessions to 2026-07-24.

| Set | Cases | Realised the move | Frequency |
| --- | --- | --- | --- |
| All resolved cases | 2460 | 1284 | 0.5219512195 |
| Analogue band 0.0736597036 to 0.1150932869 | 112 | 104 | 0.9285714286 |

Unconditionally, across all 2460 of its own resolved cases, AXTI realised a 12 percent absolute move over 30 calendar days with a frequency of 0.5219512195, far above the 0.3000000000 base rate of the cross-instrument corpus. This security is simply more volatile than the corpus average, and that is the correct denominator against which to judge how much the volatility reading adds. {{claim:analysis-1:claim.ownuncond}}

Conditioning on comparable regimes sharpens it considerably. Among the 112 of its own cases whose volatility reading falls inside the analogue band 0.0736597036 to 0.1150932869 around the live 0.0920746295, AXTI realised the 12 percent move 104 times, a frequency of 0.9285714286. {{claim:analysis-1:claim.ownband}}

The 95 percent Wilson interval around that own-history frequency runs from 0.8653547466 to 0.9633640983 and contains the issued probability of 0.8898746. {{claim:analysis-1:claim.ownbandint}}

The two readings therefore agree in substance but not in emphasis: AXTI's own analogue record reads the risk as higher rather than lower, 0.9285714286 against 0.8898746, and because the two intervals overlap this is a direction of bias rather than a contradiction; the honest reading is that the issued number is more likely to understate than to overstate the chance of a strong move. {{claim:analysis-1:claim.disagreement}}

## What stands against it

The strongest arguments against the level are three. The published days to cover of 1.000000 means the disclosed short base can be covered inside a single average session and therefore cannot by itself force a move. The reliability grid of the calibration corpus is not monotone across its thin upper cells. And measured against AXTI's own unconditional frequency of 0.5219512195 rather than the corpus base rate, the issued probability is a multiple of only 1.7048999346, which is a far more modest claim than the headline multiple suggests. {{claim:analysis-1:claim.counter}}

A fourth caution is structural rather than numerical: the metric is a realised-volatility reading and carries no view on direction whatever, which is precisely why the case is stated two-sided. A quiet month refutes it outright, and nothing in the evidence assembled here says which way the move would go.

## What it means

Three findings carry the case. The volatility regime is extreme rather than merely elevated, and its ordinary daily amplitude is already most of the threshold. The instrument's own comparable history agrees with the issued probability and, if anything, reads higher. And the method beats its own climatology on the corpus that certifies it, which is what makes a probability this far above the base rate defensible at all.

What would change the verdict is stated exactly: the case is falsified if the last daily close of AXTI on or before 2026-09-24 lies strictly inside 59.356 to 75.544 United States dollars, and the regime it rests on is broken earlier if the trailing 30-session mean absolute daily logarithmic return falls below 0.03. {{claim:analysis-1:claim.falsifier}}

The single observable to watch next is that trailing 30-session mean absolute daily logarithmic return. It is the one input the whole case is a function of, it is recomputable from nothing more than the venue's published daily closes, and it will register a regime break well before the terminal date does.
