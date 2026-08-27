# Aehr Test Systems: a two-sided repricing case to 2026-09-24

Expect a large move in either direction rather than a particular direction. With probability 0.8737602 the last daily close of Aehr Test Systems Common Stock on or before 2026-09-24 will differ from its 2026-08-25 close of 95.59 United States dollars by at least 12 percent in absolute terms, up or down, carried by the one mechanism that dominates this security: an announcement-driven repricing of a very small revenue base against a disclosed short position. {{claim:analysis-2:cl.verdict}}

## The security and where it stands

The security is Aehr Test Systems Common Stock, ticker AEHR on the Nasdaq Capital Market venue NASDAQ-CM, an equity quoted in United States dollars, and its published 52-week range of the share price runs from 18.70 to 147.40 United States dollars. {{claim:analysis-2:cl.identity}}

Its last close before the decision instant is 95.59 United States dollars, on the 2026-08-25 session. {{claim:analysis-2:cl.close}}

The daily record used here was truncated at that session: the retrieved table already carried a 2026-08-26 row, that session lies after the decision instant of 2026-08-26T00:00:00Z, and the series retained for every figure below is the 623 sessions from 2024-03-01 through 2026-08-25. {{claim:analysis-2:cl.series}}

Table 1 lists the sessions of the recent window that carry the argument, with the close each one moved from and the percentage change it produced.

Table 1. Selected sessions of the 30-session window from 2026-07-15 through 2026-08-25, as of 2026-08-26T00:00:00Z.

| Session | Previous close (USD) | Close (USD) | Change |
| --- | --- | --- | --- |
| 2026-07-21 | 77.36 | 98.91 | +27.86% |
| 2026-08-18 | 145.61 | 123.25 | -15.36% |
| 2026-08-25, the reference close | - | 95.59 | - |

The largest single-session advance of that window, shown in Table 1, is 27.86 percent on 2026-07-21, from a preceding close of 77.36 to a close of 98.91 United States dollars. {{claim:analysis-2:cl.pct.maxup}}

The largest single-session decline of the same window, also in Table 1, is a fall of 15.36 percent on 2026-08-18, from a preceding close of 145.61 to a close of 123.25 United States dollars. {{claim:analysis-2:cl.pct.maxdown}}

The most recent fully resolved application of the same outcome definition ran from the 2026-07-24 close of 76.32 United States dollars to the 2026-08-21 close of 101.73 United States dollars, the last daily close within 30 calendar days of it, a rise of 33.29 percent and so nearly three times the 12 percent threshold this case is measured against. {{claim:analysis-2:cl.pct.horizon}}

Across the whole window, 14 of the 30 sessions closed at least 8 percent away from the preceding close and 8 of them closed at least 12 percent away, so the move that must happen once over thirty calendar days has happened eight times inside single sessions of the last thirty. {{claim:analysis-2:cl.moves}}

Expressed as one number, the mean absolute daily logarithmic close-to-close return over those 30 sessions is 0.0847535946, that is 8.47535946 percent of value on an average session. {{claim:analysis-2:cl.feature}}

Liquidity is not the constraint: the two central sessions by quote turnover in the window are 2026-08-03 at 218063727.63 dollars and 2026-07-22 at 256143201.12 dollars, so the median quote turnover of the window is 237103464.38 United States dollars. {{claim:analysis-2:cl.turnover}}

## Why the selection was systematic

The ranking metric is the natural logarithm of the mean absolute daily logarithmic close-to-close return over the 30 daily sessions ending at the 2026-08-25 anchor session, and a two-parameter logistic in that metric was fitted once on 125975 resolved cases with feature dates between 2024-09-15 and 2025-05-20, held fixed thereafter, with its output clipped to the interval 0.01 to 0.95. {{claim:analysis-2:cl.method}}

The screen ranked the 744 instrument lines that survived a fixed eight-stage partition of a 9685-line catalogue, required 200 daily buckets ending at the anchor bucket and a trailing 30-bucket median quote turnover of at least 5000000 United States dollars for a line to be selectable, took the three highest-ranked selectable distinct assets, and required each of them to stand at or above the 95th percentile of the ranked lines, to reach at least twice the calibration base rate and to be admitted on a citable driver. {{claim:analysis-2:cl.systematics}}

Against that rule this security stands at the 99.4623655914 percentile of the 744 ranked lines. {{claim:analysis-2:cl.percentile}}

It was admitted on a structural condition, an extreme in realised volatility at or above the 99th percentile of those lines, corroborated by the settlement-dated disclosure of 4,342,530 shares sold short against 2,550,077 shares of reported average daily share volume at the 2026-08-14 settlement date. {{claim:analysis-2:cl.driver}}

## What licenses the probability

The probability comes from a model scored out of sample on 90 resolved cases, drawn as a 30-instrument systematic panel with three staggered feature dates each and all resolving between 2025-07-01 and 2026-08-26, of which 27 realised the outcome. {{claim:analysis-2:cl.calibration}}

The base rate against which everything is measured is the outcome mean of those 90 cases, 0.3000000000. {{claim:analysis-2:cl.baserate}}

The Brier score of the issued probabilities over those cases is 0.1713906036. {{claim:analysis-2:cl.brier}}

The climatology score of the 0.3000000000 base rate over exactly the same cases is 0.2100000000. {{claim:analysis-2:cl.bench}}

The method therefore beats simply quoting the base rate by 0.0386093964 of Brier score, which is what licenses issuing a probability at all rather than a base rate. {{claim:analysis-2:cl.skill}}

The issued figure is that AEHR moves by at least 12 percent in absolute terms between its 2026-08-25 close of 95.59 United States dollars and its last daily close on or before 2026-09-24, with probability 0.8737602, which is 2.9125 times that 0.3000000000 base rate. {{claim:analysis-2:cl.forecast}}

The lower bound of the 95 percent interval around that probability, taken at 79 equivalent realised cases in 90, is 0.7942625751. {{claim:analysis-2:cl.wlo}}

The upper bound of the same interval is 0.9303638407. {{claim:analysis-2:cl.whi}}

Even the lower edge of that interval stands well above the 0.3000000000 base rate, which is the whole content of the claim being made here. {{claim:analysis-2:cl.band}}

## The repricing case, both ways

The rise mechanism is that on a revenue base of 50,001,000 United States dollars a single order, customer or capacity announcement reprices the entire equity, and buyers arriving on such news meet 4,342,530 shares sold short against a reported average daily share volume of 2,550,077 shares that has to be bought back into a thin book, exactly as the 27.86 percent advance of 2026-07-21 showed. {{claim:analysis-2:cl.mech.rise}}

The fall mechanism is that reported revenue fell 15.21 percent into the year ended 2026-05-29 while the price still carries an expectation those accounts have not met, that 13 notices of proposed sale under Rule 144 and 15 beneficial-ownership statements were filed between 2026-08-01 and 2026-08-25, and that the price has already retraced from a published 52-week high of 147.40 dollars to 95.59 dollars including a 15.36 percent single-session decline on 2026-08-18. {{claim:analysis-2:cl.mech.fall}}

Table 2 gives the reported revenue behind both mechanisms, and Table 3 the disclosed short position.

Table 2. Reported revenue from contracts with customers by fiscal year, as of 2026-08-26T00:00:00Z.

| Fiscal year ended | Revenue (USD) |
| --- | --- |
| 2024-05-31 | 66,218,000 |
| 2025-05-30 | 58,968,000 |
| 2026-05-29 | 50,001,000 |

The three annual figures in Table 2 are reported revenue from contracts with customers of 50,001,000 United States dollars for the fiscal year ended 2026-05-29, 58,968,000 for the year ended 2025-05-30 and 66,218,000 for the year ended 2024-05-31. {{claim:analysis-2:cl.revenue}}

Between the last two of those years reported revenue fell by 15.21 percent, from 58,968,000 to 50,001,000 United States dollars. {{claim:analysis-2:cl.revpct}}

Table 3. Settlement-dated short interest disclosures for AEHR, as of 2026-08-26T00:00:00Z.

| Settlement date | Shares sold short | Reported average daily share volume | Published days to cover |
| --- | --- | --- | --- |
| 2026-07-31 | 4,292,682 | 3,093,545 | 1.387626 |
| 2026-08-14 | 4,342,530 | 2,550,077 | 1.702902 |

As Table 3 shows, AEHR carried 4,342,530 shares sold short at the 2026-08-14 settlement date against a reported average daily share volume of 2,550,077 shares with published days to cover of 1.702902, against 4,292,682 shares short at the 2026-07-31 settlement date against 3,093,545 shares of average daily volume with days to cover of 1.387626. {{claim:analysis-2:cl.si}}

Between 2026-08-01 and 2026-08-25 the company's filers lodged 13 notices of proposed sale under Rule 144 and 15 statements of changes in beneficial ownership on Form 4. {{claim:analysis-2:cl.filings}}

The conditions under which either mechanism fires are unscheduled, because the results announcements for the quarter ending in August were filed on 2022-10-06, 2023-10-05, 2024-10-10 and 2025-10-06 in the four most recent comparable years, and the most recent announcement of any quarter was filed on 2026-07-14. {{claim:analysis-2:cl.releases}}

On that four-year cadence the next scheduled announcement falls after the horizon closes on 2026-09-24, so this case does not rest on a scheduled disclosure and must be carried by unscheduled news and by the volatility already in the price. {{claim:analysis-2:cl.catalyst}}

The observable that would prove the case wrong is simple: the case is falsified if the last daily close on or before 2026-09-24 lies within 12 percent of the 95.59 dollar close of 2026-08-25 in both directions, and it is under pressure well before that if the count of sessions closing at least 12 percent away from the preceding close, which stands at 8 of the last 30, falls to zero over a run of comparable length. {{claim:analysis-2:cl.falsifier}}

## What the security's own record says

Applying the identical outcome definition to this security's own retained history yields 571 resolved reference sessions from 2024-04-15 through 2026-07-24, of which 379 realised a move of at least 12 percent. {{claim:analysis-2:cl.ownhistory}}

Table 4 sets that own record beside the corpus the probability was scored on.

Table 4. Realised strong-move frequencies from three reference populations, as of 2026-08-26T00:00:00Z.

| Reference population | Cases | Realised | Frequency | 95% interval |
| --- | --- | --- | --- | --- |
| Scoring corpus, all instruments | 90 | 27 | 0.3000000000 | - |
| AEHR own history, all readings | 571 | 379 | 0.6637478109 | - |
| AEHR own history, readings within a factor 1.25 of the live one | 47 | 34 | 0.7234042553 | 0.5824143626 to 0.8306343670 |

The unconditional own frequency in Table 4 is 0.6637478109 over those 571 resolved reference sessions. {{claim:analysis-2:cl.ownfreq}}

Restricted to the 47 reference sessions whose 30-session volatility reading lies within a multiplicative factor of 1.25 of the live reading of 0.0847535946, the own frequency in Table 4 rises to 0.7234042553 on 34 realised cases. {{claim:analysis-2:cl.ownband}}

The lower bound of the 95 percent interval around that in-band frequency is 0.5824143626. {{claim:analysis-2:cl.bandwlo}}

The upper bound of the same in-band interval is 0.8306343670. {{claim:analysis-2:cl.bandwhi}}

That upper bound is the sharpest piece of counter-evidence in this analysis, because the issued probability of 0.8737602 lies above it and also above 0.8614770, the largest probability the 90-case scoring corpus contains, so the issued figure is an extrapolation beyond the range in which the method was scored. {{claim:analysis-2:cl.outside}}

Cutting the other way, the live volatility reading of 0.0847535946 exceeds the largest reading attained at any of the 571 resolved reference sessions of this security's own history, 0.0792508232 at the 2026-04-09 session, so the security is currently more agitated than at any case its own record is able to resolve. {{claim:analysis-2:cl.ownextreme}}

## What it means

Three findings carry the case. The security has already moved at least 12 percent within a single session eight times in the last thirty; its own record realises a 12 percent move over thirty calendar days in roughly two cases in three, and closer to three in four in comparable volatility states; and the method that issues the probability beats the base rate it would otherwise quote by 0.0386093964 of Brier score.

What would change the verdict is a return to ordinary volatility rather than a particular piece of news. If the daily record stops producing double-digit sessions, the reading that drives the probability collapses toward the population median and the case goes with it, and the honest reading of the security's own record is a probability nearer 0.72 than the issued 0.8737602.

The single observable to watch next is the daily close itself: the first ten sessions after 2026-08-26 either contain another session closing 12 percent away from the one before it, or they do not, and that is the earliest evidence the case is working or failing.
