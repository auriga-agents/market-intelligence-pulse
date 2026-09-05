# Adobe between a succession shock and the 2026-09-10 earnings call: how much repricing is still ahead — 2026-09-04

The call is direction two-sided: from the 266.51 USD close of 2026-09-04, Adobe Inc. carries probability 0.24 of an absolute move of at least 5% (5 percent, threshold 5) over the dated horizon from 2026-09-04 to 2026-09-12, that is between 2026-09-04T23:59:59Z inclusive and 2026-09-12T00:00:00Z exclusive, with a 0.95-level uncertainty interval from 0.14 to 0.34, and rise/fall is unlicensed because no out-of-sample, overlap-corrected directional calibration exists. {{claim:analysis-1:c.forecast}}

The mechanism that carries the case is this. A scheduled quarterly earnings release lands inside the window while the identity of the company's next chief executive has just changed, so the release is read both as a results event and as the first guidance point of a leadership transition, which widens the distribution of outcomes around it. {{claim:analysis-1:c.mechanism}}

Nothing in this report is a recommendation to buy or sell, and no price target is presented as an expectation.

## The instrument and where it stands

The security is Adobe Inc., common stock, ticker ADBE on the Nasdaq Global Select Market, canonical id stock:ticker:NASDAQ:ADBE, with every figure in this report quoted in US dollars. {{claim:analysis-1:c.instrument}}

The last completed close before the window opens is 266.51 USD, dated 2026-09-04. {{claim:analysis-1:c.close.post}} The prior close, dated 2026-09-03, was 285.75 USD. {{claim:analysis-1:c.close.pre}} Across the completed UTC bucket that starts 2026-09-04T00:00:00Z and ends before 2026-09-05T00:00:00Z, measured against that prior close of 285.75 USD, the change was -6.733158 percent. {{claim:analysis-1:c.move}} Table 1 states those three values together.

Table 1: Adobe closes and the completed single-session change, as of the completed UTC bucket ending 2026-09-05T00:00:00Z.

| Measure | UTC bucket start | UTC bucket end (exclusive) | Value |
| --- | --- | --- | ---: |
| Close, session dated 2026-09-03, the pre-value of the next bucket | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 285.75 USD |
| Close, session dated 2026-09-04, the last completed close before the window | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 266.51 USD |
| Percent change against the prior close of 285.75 USD | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | -6.733158 % |

## The two dated disclosures

Adobe will release its third quarter fiscal year 2026 results after the market closes on Thursday, 2026-09-10, followed by an investor conference call from 2-3 p.m. Pacific Time. {{claim:analysis-1:c.driver.earnings}} That release sits four trading days inside the window, and it is the dated driver on which this case rests.

Adobe's Board of Directors announced on 2026-09-03 that Anil Chakravarthy will become president and chief executive officer effective 2026-12-01, with Shantanu Narayen moving to executive chair. {{claim:analysis-1:c.driver.ceo}} The session that followed is the one that fell 6.733158 percent. No primary-official source states a cause for that move, so the connection is presented here as a dated coincidence read as evidence of sensitivity, not as an established cause.

## The repricing case, both ways

The mechanism is stated above and repeats here in the terms it will be tested on. A scheduled quarterly earnings release lands inside the window while the identity of the company's next chief executive has just changed, so the release is read both as a results event and as the first guidance point of a leadership transition, which widens the distribution of outcomes around it. The second mechanism is narrower and empirical. The 2026-09-04 session repriced the shares by 6.733158 percent on governance news alone, which shows that the current holder base revises its valuation quickly and in size when leadership assumptions move.

The conditions under which the case fires are specific. The release must occur as scheduled on 2026-09-10 after the close, and the results or the accompanying commentary must contain enough new information — on the quarter, on the outlook, or on what the incoming chief executive intends — to move the closing price at least 5 percent away from 266.51 USD before 2026-09-12T00:00:00Z. The magnitude the mechanism plausibly supports is exactly that threshold: at least 5 percent in absolute terms, which is what the single completed session of 2026-09-04 already delivered at 6.733158 percent. The horizon is the dated interval from 2026-09-04T23:59:59Z inclusive to 2026-09-12T00:00:00Z exclusive, and the direction stays two-sided across all of it.

The other side deserves the same space. Both the release date and the leadership change were public before the window opened, so part of the anticipated move may already sit inside the 266.51 USD close of 2026-09-04. Only 2 of the 30 resolved calibration observations reached the threshold, so a move of at least 5 percent remains the minority outcome even at the issued 0.24. A quarter that lands close to expectations, delivered by a chief executive who does not take office until 2026-12-01, is an entirely ordinary way for this window to resolve below the threshold — which is why the issued probability is 0.24 and not a number that would imply the move is likely.

What would prove this wrong is written out rather than implied. If every Adobe close from 2026-09-05 through 2026-09-11 stays within 5 percent of the 266.51 USD close of 2026-09-04, this case did not fire in its window. If Adobe moves or cancels the 2026-09-10 release, the dated driver that carries this case disappears and the elevated probability is no longer supported. If the resolved observation corpus is recomputed and the issued 0.24 falls below the 0.0833333333333334 minimum-lift floor, the ranking no longer licenses this probability.

## How this security was selected

The ranked candidate set that admitted Adobe held 191 instruments across stocks, US Treasury tenor exposures and US-dollar crypto books, formed from a published 190-instrument screen plus one additional NYSE-listed global equity, and it is a provider-bounded population rather than the entire global security master. {{claim:analysis-1:c.population}}

The ranking metric is the issued two-sided probability of an absolute price move of at least 5 percent inside a dated event window. Method event-volatility-screen version 1.0 ranks candidates by that metric, breaks ties by event proximity, admits only the 95th percentile and above, requires 1.25 times the base rate, and over 30 completed daily observations from 2026-08-05T00:00:00Z to 2026-09-04T23:59:59Z scored a Brier score of 0.05228 against a climatology benchmark of 0.0622222222222222 at a base rate of 0.0666666666666667. {{claim:analysis-1:c.method}} The score is below the benchmark, which is what licenses issuing a probability at all rather than defaulting to climatology.

Adobe entered at rank 1 and percentile 100 of that 191-instrument set on the driver class of a dated, issuer-disclosed scheduled corporate event, and its issued probability of 0.24 clears the minimum-lift floor of 0.0833333333333334 obtained by multiplying the base rate of 0.0666666666666667 by the minimum lift of 1.25. {{claim:analysis-1:c.selection}} A reader can therefore check the selection without holding anything internal: the population is 191, the metric is the 5 percent two-sided move probability, the rule is rank then percentile then lift, the percentile cleared is 100, the minimum lift is 1.25, the calibration sample size is 30, the Brier score is 0.05228, the benchmark score is 0.0622222222222222, and the calibration base rate is 0.0666666666666667.

Only 2 of the 30 resolved calibration observations reached the threshold, a base rate of 0.0666666666666667, so a threshold move stays the minority outcome even at the issued 0.24. {{claim:analysis-1:c.counter.baserate}} And both the release date and the leadership change were public before the window opened, so part of the anticipated move may already sit inside the 266.51 USD close of 2026-09-04 and the window may resolve without a 5 percent move. {{claim:analysis-1:c.counter.pricedin}}

## The calibration corpus

Table 2 lists the resolved corpus behind the calibration, which holds 30 completed daily observations of which 2 reached the 5 percent threshold, which is the base rate of 0.0666666666666667 that the Brier score of 0.05228 and the climatology benchmark score of 0.0622222222222222 are computed against. {{claim:analysis-1:c.corpus}} Each row of Table 2 is one completed half-open UTC daily bucket for the ETH-USD reference series carried by the ranking method, stated with its bucket start, its exclusive bucket end, the prior close used as the pre-value, the post value, the issued probability and the outcome derived by comparing the absolute change times 100 against the prior close times 5. Equality counts as a hit.

Table 2: The 30 resolved observations of the calibration window from 2026-08-05T00:00:00Z inclusive to 2026-09-04T23:59:59Z exclusive, all values in US dollars at a 5 percent two-sided threshold.

| Observation | UTC bucket start | UTC bucket end (exclusive) | Prior close USD | Post close USD | Issued probability | Outcome |
| --- | --- | --- | ---: | ---: | ---: | ---: |
| e1 | 2026-08-05T00:00:00Z | 2026-08-06T00:00:00Z | 1868.39 | 1907.29 | 0.2 | 0 |
| e2 | 2026-08-06T00:00:00Z | 2026-08-07T00:00:00Z | 1907.29 | 1902.42 | 0.02 | 0 |
| e3 | 2026-08-07T00:00:00Z | 2026-08-08T00:00:00Z | 1902.42 | 1913.15 | 0.2 | 0 |
| e4 | 2026-08-08T00:00:00Z | 2026-08-09T00:00:00Z | 1913.15 | 1915.4 | 0.02 | 0 |
| e5 | 2026-08-09T00:00:00Z | 2026-08-10T00:00:00Z | 1915.4 | 1909.09 | 0.02 | 0 |
| e6 | 2026-08-10T00:00:00Z | 2026-08-11T00:00:00Z | 1909.09 | 1871.44 | 0.02 | 0 |
| e7 | 2026-08-11T00:00:00Z | 2026-08-12T00:00:00Z | 1871.44 | 1880.72 | 0.02 | 0 |
| e8 | 2026-08-12T00:00:00Z | 2026-08-13T00:00:00Z | 1880.72 | 1877.59 | 0.2 | 0 |
| e9 | 2026-08-13T00:00:00Z | 2026-08-14T00:00:00Z | 1877.59 | 1884.61 | 0.02 | 0 |
| e10 | 2026-08-14T00:00:00Z | 2026-08-15T00:00:00Z | 1884.61 | 1880.41 | 0.2 | 0 |
| e11 | 2026-08-15T00:00:00Z | 2026-08-16T00:00:00Z | 1880.41 | 1880.94 | 0.02 | 0 |
| e12 | 2026-08-16T00:00:00Z | 2026-08-17T00:00:00Z | 1880.94 | 1874.13 | 0.02 | 0 |
| e13 | 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | 1874.13 | 1911.94 | 0.02 | 0 |
| e14 | 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 1911.94 | 1916.72 | 0.02 | 0 |
| e15 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 1916.72 | 2251.69 | 0.2 | 1 |
| e16 | 2026-08-20T00:00:00Z | 2026-08-21T00:00:00Z | 2251.69 | 2326.35 | 0.02 | 0 |
| e17 | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 2326.35 | 2515.8 | 0.2 | 1 |
| e18 | 2026-08-22T00:00:00Z | 2026-08-23T00:00:00Z | 2515.8 | 2422 | 0.02 | 0 |
| e19 | 2026-08-23T00:00:00Z | 2026-08-24T00:00:00Z | 2422 | 2463.39 | 0.02 | 0 |
| e20 | 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 2463.39 | 2482.2 | 0.02 | 0 |
| e21 | 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 2482.2 | 2442.55 | 0.02 | 0 |
| e22 | 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 2442.55 | 2506.93 | 0.2 | 0 |
| e23 | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 0.02 | 0 |
| e24 | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 0.2 | 0 |
| e25 | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 0.02 | 0 |
| e26 | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 0.02 | 0 |
| e27 | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 0.02 | 0 |
| e28 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.29 | 2417.25 | 0.02 | 0 |
| e29 | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.25 | 2390.83 | 0.2 | 0 |
| e30 | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.83 | 2507.47 | 0.02 | 0 |

Each row of Table 2 is asserted separately below, so that every value carries its own source-bound reference outside the table.

Observation e1, completed UTC bucket 2026-08-05T00:00:00Z to 2026-08-06T00:00:00Z: 1868.39 USD to 1907.29 USD, outcome 0. {{claim:analysis-1:o1}}

Observation e2, completed UTC bucket 2026-08-06T00:00:00Z to 2026-08-07T00:00:00Z: 1907.29 USD to 1902.42 USD, outcome 0. {{claim:analysis-1:o2}}

Observation e3, completed UTC bucket 2026-08-07T00:00:00Z to 2026-08-08T00:00:00Z: 1902.42 USD to 1913.15 USD, outcome 0. {{claim:analysis-1:o3}}

Observation e4, completed UTC bucket 2026-08-08T00:00:00Z to 2026-08-09T00:00:00Z: 1913.15 USD to 1915.4 USD, outcome 0. {{claim:analysis-1:o4}}

Observation e5, completed UTC bucket 2026-08-09T00:00:00Z to 2026-08-10T00:00:00Z: 1915.4 USD to 1909.09 USD, outcome 0. {{claim:analysis-1:o5}}

Observation e6, completed UTC bucket 2026-08-10T00:00:00Z to 2026-08-11T00:00:00Z: 1909.09 USD to 1871.44 USD, outcome 0. {{claim:analysis-1:o6}}

Observation e7, completed UTC bucket 2026-08-11T00:00:00Z to 2026-08-12T00:00:00Z: 1871.44 USD to 1880.72 USD, outcome 0. {{claim:analysis-1:o7}}

Observation e8, completed UTC bucket 2026-08-12T00:00:00Z to 2026-08-13T00:00:00Z: 1880.72 USD to 1877.59 USD, outcome 0. {{claim:analysis-1:o8}}

Observation e9, completed UTC bucket 2026-08-13T00:00:00Z to 2026-08-14T00:00:00Z: 1877.59 USD to 1884.61 USD, outcome 0. {{claim:analysis-1:o9}}

Observation e10, completed UTC bucket 2026-08-14T00:00:00Z to 2026-08-15T00:00:00Z: 1884.61 USD to 1880.41 USD, outcome 0. {{claim:analysis-1:o10}}

Observation e11, completed UTC bucket 2026-08-15T00:00:00Z to 2026-08-16T00:00:00Z: 1880.41 USD to 1880.94 USD, outcome 0. {{claim:analysis-1:o11}}

Observation e12, completed UTC bucket 2026-08-16T00:00:00Z to 2026-08-17T00:00:00Z: 1880.94 USD to 1874.13 USD, outcome 0. {{claim:analysis-1:o12}}

Observation e13, completed UTC bucket 2026-08-17T00:00:00Z to 2026-08-18T00:00:00Z: 1874.13 USD to 1911.94 USD, outcome 0. {{claim:analysis-1:o13}}

Observation e14, completed UTC bucket 2026-08-18T00:00:00Z to 2026-08-19T00:00:00Z: 1911.94 USD to 1916.72 USD, outcome 0. {{claim:analysis-1:o14}}

Observation e15, completed UTC bucket 2026-08-19T00:00:00Z to 2026-08-20T00:00:00Z: 1916.72 USD to 2251.69 USD, outcome 1. {{claim:analysis-1:o15}}

Observation e16, completed UTC bucket 2026-08-20T00:00:00Z to 2026-08-21T00:00:00Z: 2251.69 USD to 2326.35 USD, outcome 0. {{claim:analysis-1:o16}}

Observation e17, completed UTC bucket 2026-08-21T00:00:00Z to 2026-08-22T00:00:00Z: 2326.35 USD to 2515.8 USD, outcome 1. {{claim:analysis-1:o17}}

Observation e18, completed UTC bucket 2026-08-22T00:00:00Z to 2026-08-23T00:00:00Z: 2515.8 USD to 2422 USD, outcome 0. {{claim:analysis-1:o18}}

Observation e19, completed UTC bucket 2026-08-23T00:00:00Z to 2026-08-24T00:00:00Z: 2422 USD to 2463.39 USD, outcome 0. {{claim:analysis-1:o19}}

Observation e20, completed UTC bucket 2026-08-24T00:00:00Z to 2026-08-25T00:00:00Z: 2463.39 USD to 2482.2 USD, outcome 0. {{claim:analysis-1:o20}}

Observation e21, completed UTC bucket 2026-08-25T00:00:00Z to 2026-08-26T00:00:00Z: 2482.2 USD to 2442.55 USD, outcome 0. {{claim:analysis-1:o21}}

Observation e22, completed UTC bucket 2026-08-26T00:00:00Z to 2026-08-27T00:00:00Z: 2442.55 USD to 2506.93 USD, outcome 0. {{claim:analysis-1:o22}}

Observation e23, completed UTC bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z: 2506.93 USD to 2511.67 USD, outcome 0. {{claim:analysis-1:o23}}

Observation e24, completed UTC bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z: 2511.67 USD to 2442.79 USD, outcome 0. {{claim:analysis-1:o24}}

Observation e25, completed UTC bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: 2442.79 USD to 2457.68 USD, outcome 0. {{claim:analysis-1:o25}}

Observation e26, completed UTC bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: 2457.68 USD to 2416.86 USD, outcome 0. {{claim:analysis-1:o26}}

Observation e27, completed UTC bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: 2416.86 USD to 2467.29 USD, outcome 0. {{claim:analysis-1:o27}}

Observation e28, completed UTC bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: 2467.29 USD to 2417.25 USD, outcome 0. {{claim:analysis-1:o28}}

Observation e29, completed UTC bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: 2417.25 USD to 2390.83 USD, outcome 0. {{claim:analysis-1:o29}}

Observation e30, completed UTC bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: 2390.83 USD to 2507.47 USD, outcome 0. {{claim:analysis-1:o30}}

## What it means

Three findings carry this case. First, Adobe is entering a scheduled results date on 2026-09-10 with an unresolved leadership question, and that combination is what puts the issued probability at 0.24 rather than near the 0.0666666666666667 base rate. Second, the market has already demonstrated in this exact security that governance news alone moves it beyond the threshold: -6.733158 percent in a single completed session on 2026-09-04. Third, the calibration that licenses the number is thin and cross-asset — 30 observations, Brier score 0.05228 against a benchmark of 0.0622222222222222 — so the 0.14 to 0.34 interval is wide on purpose and should be read as the honest width of the estimate.

What would change the verdict is a change in any one of those three. A postponed or cancelled release removes the driver. A quiet week of closes inside 5 percent of 266.51 USD resolves the window against the case. A recomputation of the observation corpus that pushes the issued 0.24 below the 0.0833333333333334 floor withdraws the licence for the number itself.

The single observable to watch next is the closing price of Adobe on each session from 2026-09-05 through 2026-09-11, measured in absolute percent against the 266.51 USD close of 2026-09-04. That series, and nothing else, resolves this window.
