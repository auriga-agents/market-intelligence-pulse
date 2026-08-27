# Aehr Test Systems: a two-sided 12 percent repricing case to 2026-09-24

Aehr Test Systems is more likely than not to reprice hard in either direction, not to drift. The probability that its share price moves by at least 12 percent in absolute terms between the 2026-08-25 close of 95.59 United States dollars and its last daily close on or before 2026-09-24 is 0.8307111, and the direction is two-sided: the case is about the size of the move, not its sign. The mechanism is liquidity depth against disclosed positioning, a small-capitalisation semiconductor test-equipment issuer whose realised daily price variation has run at a level its own three-year record has never reached, with 4,342,530 shares disclosed short as of the 2026-08-14 settlement date. {{claim:analysis-2:claim.forecast}}

This is not advice to buy or sell the security, and neither the threshold levels nor any figure below is a price target.

## The move that counts

The threshold is measured from the 2026-08-25 close of 95.59 United States dollars on NASDAQ-CM. {{claim:analysis-2:claim.anchor}}

On the upside the threshold is reached at a close of 107.0608 United States dollars, which is exactly 12.0000000000 percent above the reference close. {{claim:analysis-2:claim.up}}

On the downside it is reached at a close of 84.1192 United States dollars, which is exactly -12.0000000000 percent from the same reference. {{claim:analysis-2:claim.down}}

Table 1 restates the two levels and the reference close, all as of the 2026-08-25 session close.

Table 1. The reference close and the two threshold levels defining the 12 percent absolute move, as of the 2026-08-25 session close.

| Reading | Level in United States dollars | Change from the reference close |
| --- | --- | --- |
| Reference close, 2026-08-25 | 95.59 | 0 |
| Upper threshold | 107.0608 | +12.0000000000 % |
| Lower threshold | 84.1192 | -12.0000000000 % |

The security itself is Aehr Test Systems Common Stock, ticker AEHR on the listing venue NASDAQ-CM, a common stock quoted in United States dollars; every figure in this report is stated in that currency and against that venue's own daily closes. {{claim:analysis-2:claim.identity}}

## What makes the move likely

The reading that carries the case is the mean absolute daily logarithmic close-to-close return over the 30 returns ending at the 2026-08-25 session, which is 0.0847535946, or about 8.5 percent of price moved on an average day. {{claim:analysis-2:claim.vol}}

That is not merely high, it is unprecedented for this security within the retrieved record: the live reading exceeds every one of the 862 comparable readings in its own history, whose maximum is 0.0792508232 at the 2026-04-09 session. {{claim:analysis-2:claim.regime}}

Positioning corroborates it. AEHR carried 4,342,530 shares sold short at the 2026-08-14 settlement date against a reported average daily share volume of 2,550,077 shares, a ratio of 1.7029, with published days to cover of 1.702902; the two preceding disclosures show 4,292,682 shares at 2026-07-31 and 4,811,203 shares at 2026-07-15, so the short base has been rebuilt rather than covered. {{claim:analysis-2:claim.si}}

Liquidity is the third leg. The two central sessions by quote turnover in the 30 sessions from 2026-07-15 to 2026-08-25 are 2026-08-03 at 218063727.63 dollars and 2026-07-22 at 256143201.12 dollars, giving a median quote turnover of 237103464.38 dollars for the window. {{claim:analysis-2:claim.turnover}}

Put together, the mechanism is liquidity depth against disclosed positioning: a small-capitalisation semiconductor test-equipment issuer trading at an elevated realised-volatility level on a few hundred million dollars of turnover a session with 4,342,530 shares disclosed short at 1.702902 published days to cover, where order flow arriving in size moves the quoted price rather than being absorbed, and where a disclosed short base of that size supplies forced two-way flow once the price leaves its recent range. {{claim:analysis-2:claim.mechanism}}

The conditions under which it fires are ordinary for this issuer: a scheduled quarterly results announcement, a customer or qualification announcement in the silicon-carbide and artificial-intelligence test markets it serves, a change in the fortnightly short interest disclosure, or an index or sector move large enough to force the disclosed short base to trade. The magnitude the mechanism supports is set by the realised variation itself: at 0.0847535946 a day, twenty-one trading sessions of independent moves of that size would carry the price well past either threshold, and the record says the move usually arrives in two or three sessions rather than accumulating evenly.

The case is falsified by a quiet month: if AEHR closes every session to 2026-09-24 inside the band from 84.1192 to 107.0608 United States dollars the forecast is wrong, and the leading warning of that outcome is the mean absolute daily logarithmic return falling back below 0.0678028757. {{claim:analysis-2:claim.falsifier}}

## How the probability was formed

The probability comes from a two-parameter logistic in one volatility feature, fitted on a panel of other securities and then held fixed, so that nothing about AEHR's own outcome history entered the number that is issued for it.

The catalogue the panel is drawn from is the Nasdaq stock screener, which served 7109 listed common-stock rows at retrieval on 2026-08-27, of which 397 carry a symbol field that is not a plain one-to-five-letter ticker, being 383 caret forms, 12 solidus forms and 2 whitespace-padded fields. {{claim:analysis-2:claim.population}}

The fitting panel is 27 Nasdaq-listed common stocks drawn from the 2242 screener rows whose symbol is a plain one-to-five-letter ticker and whose reported market capitalisation is at least 2000000000 United States dollars, sorted ascending by symbol, taking every 74th row from the first, keeping the first 30 drawn and discarding the 3 whose retrieved daily trades table holds 400 or fewer session rows; AEHR is not a member, so neither the fitted model nor the scored corpus contains any observation of the analysed security. {{claim:analysis-2:claim.panel}}

The panel is: A, AGNCP, APPF, AZO, BKNG, CHH, CORZZ, DASH, DYN, ETN, FNB, GL, HHH, ILMN, KBR, LGND, MRVL, NMRK, OMF, PEN, RJF, SEZL, SONY, TAL, TRN, USFD, WBD.

One window convention governs every case, the fit and the forecast alike, and Table 2 states it. A two-parameter logistic in the case feature was fitted once by Newton-Raphson maximum likelihood on the 11104 panel cases whose case session falls in 2023-09-01 to 2025-04-30, of which 2832 realised the outcome, giving an intercept of 5.7511558362 and a slope of 1.6857651056, and was then held fixed with its output clipped to the interval 0.01 to 0.95; each case feature is the natural logarithm of the mean of the 30 absolute daily logarithmic close-to-close returns ending at that case's own session, and the case outcome is measured from the close of that same session, so the feature window and the outcome reference close end together. {{claim:analysis-2:claim.fit}}

Table 2. The case construction and the fitted model, as of the 2026-08-26T00:00:00Z analysis instant.

| Element | Definition or value |
| --- | --- |
| Case date | one session, written F |
| Feature | natural logarithm of the mean of the 30 absolute daily logarithmic close-to-close returns ending at F, formed from the 31 closes F-30 through F |
| Outcome | 1 if the absolute change between the F close and the last daily close on or before the calendar day 30 days after F reaches 12 percent, else 0 |
| Fit window of case dates | 2023-09-01 to 2025-04-30 |
| Fit cases | 11104, of which 2832 realised |
| Intercept | 5.7511558362 |
| Slope | 1.6857651056 |
| Output clip | 0.01 to 0.95 |
| Anchor reading fed to the model | -2.4680071197, the logarithm of 0.0847535946 |

Scoring is out of sample and comes after the fit window. The frozen model was scored on 108 resolved cases, four from each of the 27 panel instruments on a per-instrument staggered grid, with case sessions from 2025-05-01 to 2026-07-15 and resolution dates from 2025-05-30 to 2026-08-14, all inside the calibration window 2025-05-01 to 2026-08-26, of which 26 realised the outcome. {{claim:analysis-2:claim.corpus}}

The calibration base rate, being the outcome mean of those 108 cases, is 0.2407407407. {{claim:analysis-2:claim.baserate}}

Table 3 gives the calibration result. Over the 108 resolved cases the mean squared error of the issued probabilities is 0.1657269637 against a climatology score of 0.1827846365 for the 0.2407407407 base rate over the same outcomes, a margin of 0.0170576728 in favour of the model. {{claim:analysis-2:claim.brier}}

Table 3. The out-of-sample calibration result over the window 2025-05-01 to 2026-08-26, as of the 2026-08-26T00:00:00Z analysis instant.

| Reading | Value |
| --- | --- |
| Resolved cases | 108 |
| Cases that realised the outcome | 26 |
| Base rate | 0.2407407407 |
| Brier score of the issued probabilities | 0.1657269637 |
| Climatology Brier score of the base rate | 0.1827846365 |
| Margin in favour of the model | 0.0170576728 |

Against that base rate the issued probability of 0.8307111 is 3.4506461083 times the calibration base rate of 0.2407407407, against a required minimum multiple of 2. {{claim:analysis-2:claim.lift}}

The interval around the point estimate is stated at the corpus size rather than from the fitted parameters. The 95 percent interval around the issued probability of 0.8307111 for AEHR runs from 0.7518731494 to 0.8918952770, formed as the Wilson interval for the 90 realised cases that the issued probability corresponds to at the corpus size of 108. {{claim:analysis-2:claim.band}}

## What the security's own record says, and where it disagrees

The model is fitted on other securities, so AEHR's own record is an independent check rather than an input. Across the retrieved AEHR history the same outcome definition resolves 862 cases with sessions ending 2026-07-24, of which 560 realised a 12 percent absolute move, an unconditional realised rate of 0.6496519722. {{claim:analysis-2:claim.ownhist}}

Narrowing to comparable conditions, Table 4 shows the disagreement. Restricting that history to the 47 sessions whose mean absolute daily logarithmic return lies between 0.0678028757 and 0.1059419932, a factor of 1.25 either side of the live reading, leaves 34 realised outcomes, a frequency of 0.7234042553 whose 95 percent Wilson interval runs from 0.5824143626 to 0.8306343670. {{claim:analysis-2:claim.ownband}}

Table 4. The security's own resolved record under the identical outcome definition, as of the 2026-08-25 anchor session.

| Reading | Cases | Realised | Frequency |
| --- | --- | --- | --- |
| All resolved sessions to 2026-07-24 | 862 | 560 | 0.6496519722 |
| Sessions within a factor of 1.25 of the live reading | 47 | 34 | 0.7234042553 |

That matters, and it cuts against the published number. The issued probability of 0.8307111 lies above the highest probability the scored corpus contains, 0.704942, and marginally above the 0.8306343670 upper bound of the security's own comparable-volatility frequency, so it is an extrapolation beyond the range in which the model was measured. {{claim:analysis-2:claim.extrapolation}}

Read against the security's own unconditional rate of 0.6496519722 rather than the panel base rate, the same probability is a multiple of about 1.28 rather than 3.45; a reader should hold both denominators in view.

## The window convention, and the number it costs

Only one alignment of feature window and outcome reference close is defensible, and Table 5 shows what the other one is worth. Under the alternative convention in which each case feature is taken over the 30 returns ending one session after the outcome reference close, the same 11104 cases fit an intercept of 5.8871297408 and a slope of 1.7205179328 and issue 0.8376545 at the same anchor reading, 0.0069434 above the figure published here. {{claim:analysis-2:claim.altconv}}

Table 5. The two window conventions and the figures each produces, as of the 2026-08-26T00:00:00Z analysis instant.

| Convention | Intercept | Slope | Issued probability |
| --- | --- | --- | --- |
| Feature window ends at the outcome reference close, used here | 5.7511558362 | 1.6857651056 | 0.8307111 |
| Feature window ends one session after the outcome reference close | 5.8871297408 | 1.7205179328 | 0.8376545 |

The higher number is not published because its feature window contains the first close of the outcome path, which is information no observer holds at the reference close; the lower one is the honest reading of the same data.

## How the security was selected

The selection was systematic and its rule was fixed before the ranking was read. The security reached this analysis through a systematic screen of a 9685-line catalogue of United States dollar quoted crypto pairs on three venues and Nasdaq-listed common stocks, whose Nasdaq leg is the 7109 rows reproduced here, ranked on the logarithm of the mean absolute daily return over the 30 buckets ending 2026-08-25, selectable only with 200 daily buckets ending at that bucket and a trailing 30-bucket median quote turnover of at least 5000000 United States dollars, taking the three highest-ranked selectable distinct assets that stand at or above the 95th percentile of the 744 ranked lines and reach at least twice the calibration base rate on a citable driver; AEHR stands at the 99.4623655914 percentile and was admitted on the structural-condition driver of its 2026-08-14 settlement-dated short interest disclosure. {{claim:analysis-2:claim.selection}}

## What it means

Three findings carry the case. The security's realised daily variation of 0.0847535946 is higher than any of the 862 comparable readings in its own record, which is the strongest single argument that the coming month will not be quiet. A disclosed short base of 4,342,530 shares at 1.702902 published days to cover, rebuilt rather than covered across the three most recent settlement dates, supplies forced flow in whichever direction the price breaks. And the model that issues 0.8307111 beats its own climatology out of sample, 0.1657269637 against 0.1827846365, on a corpus that contains no observation of this security.

What would change the verdict is the extrapolation. The issued probability sits above every probability the scoring corpus contains and marginally above the upper bound of the security's own comparable-volatility frequency of 0.7234042553; if the true rate at this reading is the neighbourhood frequency rather than the model's, the honest number is nearer 0.72 than 0.83. The direction of the case does not change, but its confidence would.

The single observable to watch next is the mean absolute daily logarithmic return itself. While it holds above 0.0678028757 the case stands; a fall below that level, sustained for a week, is the first evidence that the quiet month has begun and that the 84.1192 to 107.0608 United States dollar band will hold to 2026-09-24.
