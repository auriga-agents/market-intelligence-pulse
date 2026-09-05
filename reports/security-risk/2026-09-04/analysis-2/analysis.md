# Oracle before the 2026-09-10 cloud-backlog reset: how much of a 5 percent gap is already in the price — 2026-09-04

For Oracle Corporation the direction is two-sided with probability 0.82 of an absolute move of at least 5% (5 percent, threshold 5) from the 158.78 US dollar close of 2026-09-04, over the dated horizon from 2026-09-04T23:59:59Z inclusive to 2026-09-12T00:00:00Z exclusive — that is, from 2026-09-04 to 2026-09-12 — with a 0.95-level interval from 0.68 to 0.93, and rise/fall is unlicensed because no out-of-sample, overlap-corrected directional calibration exists. {{claim:analysis-2:cl.forecast}}

One mechanism carries that number. An earnings release that resets the disclosed remaining-performance-obligation and capital-expenditure path forces a repricing of the multi-year cloud-infrastructure revenue assumption embedded in the price, and because that assumption dominates the current valuation, the repricing arrives as a single large gap rather than as a drift. {{claim:analysis-2:cl.mechanism}}

Because that directional calibration does not exist, only the magnitude question — does the price move at least 5% in either direction — is answered here, and the mechanism above is read as a magnitude mechanism rather than as a view.

## The instrument and the event

The security is Oracle Corporation, common stock, ticker ORCL on the New York Stock Exchange, quoted in US dollars, and its last completed close before this analysis was 158.78 US dollars on 2026-09-04 at the 20:00:00Z session close. {{claim:analysis-2:cl.lastclose}}

Oracle stated on 2026-09-02 that its first-quarter fiscal year 2027 results will be released on Thursday, 2026-09-10 after the close of the market, followed by a conference call at 4:00 p.m. Central Time. {{claim:analysis-2:cl.driver}}

That date is what makes the window tradable as a magnitude question at all. The window opens at 2026-09-04T23:59:59Z and closes at 2026-09-12T00:00:00Z; 2026-09-07 is a US market holiday, so it contains exactly four trading sessions. The release date has been public since 2026-09-02, so the event is anticipated and part of the expected move is already carried in the price before the window opens. {{claim:analysis-2:cl.counter.pricedin}}

## Why a release moves this price so far

The condition under which the mechanism fires is a quarterly update to figures that are large relative to everything else in the valuation. The 2026-06-10 results disclosed remaining performance obligations of 638 billion US dollars and fiscal-2026 free cash flow of negative 23.7 billion US dollars, the two figures the next release updates. That backlog of 638 billion US dollars was itself up 85 billion US dollars sequentially, against fiscal-2026 free cash flow of negative 23.7 billion US dollars, so a quarterly revision to it is never a rounding difference. {{claim:analysis-2:cl.backlog}}

The timing is just as narrow as the mechanism. The release lands after the close on 2026-09-10, so the whole adjustment is carried by the single 2026-09-11 session inside the window rather than spread across it. The magnitude the mechanism supports is visible in the two most recent releases of the same instrument. Around the 2026-03-10 results release ORCL moved 5.38148459 percent, from 154.79 US dollars on 2026-03-05 to 163.12 US dollars on 2026-03-11. {{claim:analysis-2:cl.react29}}

Around the 2026-06-10 results release ORCL moved -13.84312991 percent, from 213.68 US dollars on 2026-06-05 to 184.10 US dollars on 2026-06-11 — a fall roughly two and a half times the 5 percent threshold, and in the opposite direction to the previous quarter's rise, which is exactly why the case is a magnitude case and not a direction call. {{claim:analysis-2:cl.react30}}

## The other side

The case has a real weak side, and it is not the mechanism but the pricing of it, because an anticipated event is partly discounted before it happens. Three of the thirty scored release windows resolved below 1 percent absolute, so a scheduled release does not guarantee a threshold move. {{claim:analysis-2:cl.counter.quiet}}

Two observable outcomes would show the case was wrong. If the results are released on 2026-09-10 and the 2026-09-11 close is within 5 percent of the 158.78 US dollar close of 2026-09-04, this case is wrong for this window. If the release is postponed so that no earnings-driven session falls inside the window, the mechanism the case rests on does not fire and the probability was misapplied.

## How this security was selected

Oracle Corporation was admitted at rank 2 out of a bounded population of 191 stock, bond-tenor and crypto candidates, at percentile 99.4764397905759, under a rule that ranks candidates by the issued two-sided probability of a move of at least 5 percent, requires a citable dated driver, and admits only probabilities of at least 1.25 times the base rate. {{claim:analysis-2:cl.selection}}

The driver class that admitted it is the scheduled, issuer-disclosed results release — not a rumour, not a price pattern — and the minimum lift of 1.25 over the base rate of 0.5666666666666667 sets an admission floor of 0.7083333333333333, which the issued probability of 0.82 clears. Table 1 states those selection parameters together.

Table 1: Selection and forecast parameters carried by this analysis, as of 2026-09-04T23:59:59Z.

| Parameter | Value |
| --- | --- |
| Instrument | Oracle Corporation, ORCL, NYSE, USD |
| Rank in population | 2 of 191 |
| Percentile | 99.4764397905759 |
| Direction | two-sided |
| Strong threshold | 5 percent absolute |
| Event window start (inclusive) | 2026-09-04T23:59:59Z |
| Event window end (exclusive) | 2026-09-12T00:00:00Z |
| Probability | 0.82 |
| Interval (0.95 level) | 0.68 to 0.93 |
| Base rate | 0.5666666666666667 |
| Minimum lift | 1.25 |
| Admission floor | 0.7083333333333333 |
| Calibration sample size | 30 |
| Brier score | 0.22136 |
| Climatology benchmark score | 0.2455555555555556 |

## The calibration behind the probability

Over the calibration window from 2019-03-11T00:00:00Z to 2026-09-04T23:59:59Z the method scored 30 resolved release windows with a Brier score of 0.22136, a climatology benchmark score of 0.2455555555555556 and a base rate of 0.5666666666666667, so the issued probabilities beat climatology. {{claim:analysis-2:cl.method}}

Each scored window runs from the close three sessions before a results release to the close one session after it, which is exactly the shape of the forward window: from the 2026-09-04 close to the 2026-09-11 close. The probability issued for each window is the share of all strictly earlier windows whose absolute move, scaled by the trailing thirty-session realized daily volatility at that window's start, reached the threshold rescaled by the current volatility; the nine oldest windows are held back as the estimation sample and never scored. Table 2 lists the full scored corpus, and each of its thirty rows is asserted separately below the table, because a claim marker cannot attach inside a table.

Table 2: The thirty scored release windows of ORCL, each a completed half-open UTC interval with its pre close, post close, issued probability and derived outcome, as of 2026-09-04T23:59:59Z.

| Observation | Release date | Window start (inclusive) | Window end (exclusive) | Pre close USD | Post close USD | Issued probability | Outcome |
| --- | --- | --- | --- | ---: | ---: | ---: | ---: |
| orcl-2019-03-14 | 2019-03-14 | 2019-03-11T00:00:00Z | 2019-03-16T00:00:00Z | 52.66 | 52.94 | 0.33 | 0 |
| orcl-2019-06-19 | 2019-06-19 | 2019-06-14T00:00:00Z | 2019-06-21T00:00:00Z | 53.28 | 56.99 | 0.60 | 1 |
| orcl-2019-09-11 | 2019-09-11 | 2019-09-06T00:00:00Z | 2019-09-13T00:00:00Z | 53.16 | 53.89 | 0.64 | 0 |
| orcl-2019-12-12 | 2019-12-12 | 2019-12-09T00:00:00Z | 2019-12-14T00:00:00Z | 55.31 | 54.51 | 0.25 | 0 |
| orcl-2020-03-12 | 2020-03-12 | 2020-03-09T00:00:00Z | 2020-03-14T00:00:00Z | 46.01 | 47.93 | 0.62 | 0 |
| orcl-2020-06-16 | 2020-06-16 | 2020-06-11T00:00:00Z | 2020-06-18T00:00:00Z | 51.31 | 51.52 | 0.57 | 0 |
| orcl-2020-09-10 | 2020-09-10 | 2020-09-04T00:00:00Z | 2020-09-12T00:00:00Z | 55.73 | 57.00 | 0.47 | 0 |
| orcl-2020-12-10 | 2020-12-10 | 2020-12-07T00:00:00Z | 2020-12-12T00:00:00Z | 59.80 | 60.61 | 0.44 | 0 |
| orcl-2021-03-10 | 2021-03-10 | 2021-03-05T00:00:00Z | 2021-03-12T00:00:00Z | 69.97 | 67.41 | 0.47 | 0 |
| orcl-2021-06-15 | 2021-06-15 | 2021-06-10T00:00:00Z | 2021-06-17T00:00:00Z | 82.30 | 77.08 | 0.39 | 1 |
| orcl-2021-09-13 | 2021-09-13 | 2021-09-08T00:00:00Z | 2021-09-15T00:00:00Z | 89.47 | 86.39 | 0.16 | 0 |
| orcl-2021-12-09 | 2021-12-09 | 2021-12-06T00:00:00Z | 2021-12-11T00:00:00Z | 88.94 | 102.63 | 0.30 | 1 |
| orcl-2022-03-10 | 2022-03-10 | 2022-03-07T00:00:00Z | 2022-03-12T00:00:00Z | 74.32 | 77.82 | 0.52 | 0 |
| orcl-2022-06-13 | 2022-06-13 | 2022-06-08T00:00:00Z | 2022-06-15T00:00:00Z | 71.38 | 70.72 | 0.55 | 0 |
| orcl-2022-09-12 | 2022-09-12 | 2022-09-07T00:00:00Z | 2022-09-14T00:00:00Z | 74.49 | 76.04 | 0.43 | 0 |
| orcl-2022-12-12 | 2022-12-12 | 2022-12-07T00:00:00Z | 2022-12-14T00:00:00Z | 78.78 | 80.56 | 0.46 | 0 |
| orcl-2023-03-09 | 2023-03-09 | 2023-03-06T00:00:00Z | 2023-03-11T00:00:00Z | 89.74 | 84.07 | 0.40 | 1 |
| orcl-2023-06-12 | 2023-06-12 | 2023-06-07T00:00:00Z | 2023-06-14T00:00:00Z | 105.25 | 116.68 | 0.42 | 1 |
| orcl-2023-09-11 | 2023-09-11 | 2023-09-06T00:00:00Z | 2023-09-13T00:00:00Z | 124.33 | 109.61 | 0.44 | 1 |
| orcl-2023-12-11 | 2023-12-11 | 2023-12-06T00:00:00Z | 2023-12-13T00:00:00Z | 112.03 | 100.81 | 0.46 | 1 |
| orcl-2024-03-11 | 2024-03-11 | 2024-03-06T00:00:00Z | 2024-03-13T00:00:00Z | 112.27 | 127.54 | 0.48 | 1 |
| orcl-2024-06-11 | 2024-06-11 | 2024-06-06T00:00:00Z | 2024-06-13T00:00:00Z | 123.50 | 140.38 | 0.53 | 1 |
| orcl-2024-09-09 | 2024-09-09 | 2024-09-04T00:00:00Z | 2024-09-11T00:00:00Z | 140.75 | 155.89 | 0.55 | 1 |
| orcl-2024-12-09 | 2024-12-09 | 2024-12-04T00:00:00Z | 2024-12-11T00:00:00Z | 188.19 | 177.74 | 0.56 | 1 |
| orcl-2025-03-10 | 2025-03-10 | 2025-03-05T00:00:00Z | 2025-03-12T00:00:00Z | 161.56 | 144.18 | 0.82 | 1 |
| orcl-2025-06-11 | 2025-06-11 | 2025-06-06T00:00:00Z | 2025-06-13T00:00:00Z | 174.02 | 199.86 | 0.53 | 1 |
| orcl-2025-09-09 | 2025-09-09 | 2025-09-04T00:00:00Z | 2025-09-11T00:00:00Z | 223.00 | 328.33 | 0.66 | 1 |
| orcl-2025-12-10 | 2025-12-10 | 2025-12-05T00:00:00Z | 2025-12-12T00:00:00Z | 217.58 | 198.85 | 0.72 | 1 |
| orcl-2026-03-10 | 2026-03-10 | 2026-03-05T00:00:00Z | 2026-03-12T00:00:00Z | 154.79 | 163.12 | 0.81 | 1 |
| orcl-2026-06-10 | 2026-06-10 | 2026-06-05T00:00:00Z | 2026-06-12T00:00:00Z | 213.68 | 184.10 | 0.84 | 1 |

Around the 2019-03-14 release, the completed window 2019-03-11T00:00:00Z to 2019-03-16T00:00:00Z carried ORCL from 52.66 to 52.94 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.33. {{claim:analysis-2:o1}}

Around the 2019-06-19 release, the completed window 2019-06-14T00:00:00Z to 2019-06-21T00:00:00Z carried ORCL from 53.28 to 56.99 US dollars, which reached the 5 percent threshold at an issued probability of 0.60. {{claim:analysis-2:o2}}

Around the 2019-09-11 release, the completed window 2019-09-06T00:00:00Z to 2019-09-13T00:00:00Z carried ORCL from 53.16 to 53.89 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.64. {{claim:analysis-2:o3}}

Around the 2019-12-12 release, the completed window 2019-12-09T00:00:00Z to 2019-12-14T00:00:00Z carried ORCL from 55.31 to 54.51 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.25. {{claim:analysis-2:o4}}

Around the 2020-03-12 release, the completed window 2020-03-09T00:00:00Z to 2020-03-14T00:00:00Z carried ORCL from 46.01 to 47.93 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.62. {{claim:analysis-2:o5}}

Around the 2020-06-16 release, the completed window 2020-06-11T00:00:00Z to 2020-06-18T00:00:00Z carried ORCL from 51.31 to 51.52 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.57. {{claim:analysis-2:o6}}

Around the 2020-09-10 release, the completed window 2020-09-04T00:00:00Z to 2020-09-12T00:00:00Z carried ORCL from 55.73 to 57.00 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.47. {{claim:analysis-2:o7}}

Around the 2020-12-10 release, the completed window 2020-12-07T00:00:00Z to 2020-12-12T00:00:00Z carried ORCL from 59.80 to 60.61 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.44. {{claim:analysis-2:o8}}

Around the 2021-03-10 release, the completed window 2021-03-05T00:00:00Z to 2021-03-12T00:00:00Z carried ORCL from 69.97 to 67.41 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.47. {{claim:analysis-2:o9}}

Around the 2021-06-15 release, the completed window 2021-06-10T00:00:00Z to 2021-06-17T00:00:00Z carried ORCL from 82.30 to 77.08 US dollars, which reached the 5 percent threshold at an issued probability of 0.39. {{claim:analysis-2:o10}}

Around the 2021-09-13 release, the completed window 2021-09-08T00:00:00Z to 2021-09-15T00:00:00Z carried ORCL from 89.47 to 86.39 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.16. {{claim:analysis-2:o11}}

Around the 2021-12-09 release, the completed window 2021-12-06T00:00:00Z to 2021-12-11T00:00:00Z carried ORCL from 88.94 to 102.63 US dollars, which reached the 5 percent threshold at an issued probability of 0.30. {{claim:analysis-2:o12}}

Around the 2022-03-10 release, the completed window 2022-03-07T00:00:00Z to 2022-03-12T00:00:00Z carried ORCL from 74.32 to 77.82 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.52. {{claim:analysis-2:o13}}

Around the 2022-06-13 release, the completed window 2022-06-08T00:00:00Z to 2022-06-15T00:00:00Z carried ORCL from 71.38 to 70.72 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.55. {{claim:analysis-2:o14}}

Around the 2022-09-12 release, the completed window 2022-09-07T00:00:00Z to 2022-09-14T00:00:00Z carried ORCL from 74.49 to 76.04 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.43. {{claim:analysis-2:o15}}

Around the 2022-12-12 release, the completed window 2022-12-07T00:00:00Z to 2022-12-14T00:00:00Z carried ORCL from 78.78 to 80.56 US dollars, which did not reach the 5 percent threshold at an issued probability of 0.46. {{claim:analysis-2:o16}}

Around the 2023-03-09 release, the completed window 2023-03-06T00:00:00Z to 2023-03-11T00:00:00Z carried ORCL from 89.74 to 84.07 US dollars, which reached the 5 percent threshold at an issued probability of 0.40. {{claim:analysis-2:o17}}

Around the 2023-06-12 release, the completed window 2023-06-07T00:00:00Z to 2023-06-14T00:00:00Z carried ORCL from 105.25 to 116.68 US dollars, which reached the 5 percent threshold at an issued probability of 0.42. {{claim:analysis-2:o18}}

Around the 2023-09-11 release, the completed window 2023-09-06T00:00:00Z to 2023-09-13T00:00:00Z carried ORCL from 124.33 to 109.61 US dollars, which reached the 5 percent threshold at an issued probability of 0.44. {{claim:analysis-2:o19}}

Around the 2023-12-11 release, the completed window 2023-12-06T00:00:00Z to 2023-12-13T00:00:00Z carried ORCL from 112.03 to 100.81 US dollars, which reached the 5 percent threshold at an issued probability of 0.46. {{claim:analysis-2:o20}}

Around the 2024-03-11 release, the completed window 2024-03-06T00:00:00Z to 2024-03-13T00:00:00Z carried ORCL from 112.27 to 127.54 US dollars, which reached the 5 percent threshold at an issued probability of 0.48. {{claim:analysis-2:o21}}

Around the 2024-06-11 release, the completed window 2024-06-06T00:00:00Z to 2024-06-13T00:00:00Z carried ORCL from 123.50 to 140.38 US dollars, which reached the 5 percent threshold at an issued probability of 0.53. {{claim:analysis-2:o22}}

Around the 2024-09-09 release, the completed window 2024-09-04T00:00:00Z to 2024-09-11T00:00:00Z carried ORCL from 140.75 to 155.89 US dollars, which reached the 5 percent threshold at an issued probability of 0.55. {{claim:analysis-2:o23}}

Around the 2024-12-09 release, the completed window 2024-12-04T00:00:00Z to 2024-12-11T00:00:00Z carried ORCL from 188.19 to 177.74 US dollars, which reached the 5 percent threshold at an issued probability of 0.56. {{claim:analysis-2:o24}}

Around the 2025-03-10 release, the completed window 2025-03-05T00:00:00Z to 2025-03-12T00:00:00Z carried ORCL from 161.56 to 144.18 US dollars, which reached the 5 percent threshold at an issued probability of 0.82. {{claim:analysis-2:o25}}

Around the 2025-06-11 release, the completed window 2025-06-06T00:00:00Z to 2025-06-13T00:00:00Z carried ORCL from 174.02 to 199.86 US dollars, which reached the 5 percent threshold at an issued probability of 0.53. {{claim:analysis-2:o26}}

Around the 2025-09-09 release, the completed window 2025-09-04T00:00:00Z to 2025-09-11T00:00:00Z carried ORCL from 223.00 to 328.33 US dollars, which reached the 5 percent threshold at an issued probability of 0.66. {{claim:analysis-2:o27}}

Around the 2025-12-10 release, the completed window 2025-12-05T00:00:00Z to 2025-12-12T00:00:00Z carried ORCL from 217.58 to 198.85 US dollars, which reached the 5 percent threshold at an issued probability of 0.72. {{claim:analysis-2:o28}}

Around the 2026-03-10 release, the completed window 2026-03-05T00:00:00Z to 2026-03-12T00:00:00Z carried ORCL from 154.79 to 163.12 US dollars, which reached the 5 percent threshold at an issued probability of 0.81. {{claim:analysis-2:o29}}

Around the 2026-06-10 release, the completed window 2026-06-05T00:00:00Z to 2026-06-12T00:00:00Z carried ORCL from 213.68 to 184.10 US dollars, which reached the 5 percent threshold at an issued probability of 0.84. {{claim:analysis-2:o30}}

## What it means

Three findings carry this case. The scheduled first-quarter fiscal 2027 release on 2026-09-10 falls inside a window that contains only four trading sessions, so a single session has to absorb the entire adjustment. The figures being updated — a 638 billion US dollar backlog and a negative 23.7 billion US dollar free cash flow — are large enough relative to the valuation that a routine revision is a repricing. And on this instrument's own record the method that issues 0.82 today scored 0.22136 against a climatology benchmark of 0.2455555555555556 over 30 windows, so the number is not a guess dressed as a probability.

What would change the verdict is narrow and dated: a postponement of the release out of the window, or a 2026-09-11 close within 5 percent of 158.78 US dollars, would each falsify the case as stated, and a materially quieter tape into 2026-09-10 — a trailing realized volatility well below the level this estimate was scaled on — would pull the probability back toward the 0.68 lower bound rather than the 0.93 upper one.

The single observable to watch next is the 2026-09-11 close against 158.78 US dollars: a move of at least 5 percent in either direction resolves this window as a hit, and anything inside that band resolves it as a miss, with no third reading available.

This is a magnitude-risk analysis, not a recommendation to buy or sell Oracle Corporation, and it states no price target as an expectation.
