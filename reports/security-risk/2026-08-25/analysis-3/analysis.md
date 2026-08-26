# Biconomy (BICO-USD): two-sided repricing risk into 2026-08-31

## The call

Biconomy's dollar spot book on Coinbase Exchange carries a two-sided repricing risk into the last week of August: the probability that its daily closing price moves at least 15 percent away from its reference close, in either direction, on at least one of the five daily closes from 2026-08-27 through 2026-08-31, is 0.453453, and the mechanism that carries the case is volatility clustering in a book whose trailing 30-day realised volatility has just been driven to 0.162041 per day by a violent round trip earlier in the month. {{claim:analysis-3:cl.forecast}}

The reference close the move is measured against is the close of the daily bucket beginning 2026-08-26T00:00:00Z, the bucket that completes at 2026-08-27T00:00:00Z and therefore at the instant the five-day window opens, so the threshold is a symmetric band of 15 percent around a level that is not yet observable at the decision instant of 2026-08-25T23:59:59Z. {{claim:analysis-3:cl.outcome}}

At 0.453453 the issued probability is 2.2893 times the unconditional rate of 0.198075 at which the comparison panel produces such a move over any five daily closes, which clears the declared minimum lift of 1.25 by a wide margin. {{claim:analysis-3:cl.lift}}

This is an estimate of how likely a large move is in either direction over a dated five-day window. It is not a recommendation to buy or sell the token, and no price target is stated anywhere in this report.

## The instrument

The security analysed here is the BICO-USD spot book of Coinbase Exchange, the Biconomy token quoted against the US dollar under the crypto asset id bico-usd and the ticker BICO on that venue, and every price, level and turnover figure in this report is stated in US dollars. {{claim:analysis-3:cl.instrument}}

Its last daily bucket complete at the decision instant, the bucket beginning 2026-08-24T00:00:00Z, closed at 0.018589 USD. {{claim:analysis-3:cl.close}}

That book is not thin by the standards of the venue: its trailing 30-bucket median daily turnover, close times base volume, is 1787236.76 USD as at 2026-08-25T23:59:59Z. {{claim:analysis-3:cl.turnover}}

Table 1 sets out the twelve complete daily buckets ending at that close, over which the token fell 31.60 percent from the 0.027176 USD close of the bucket beginning 2026-08-13T00:00:00Z. {{claim:analysis-3:cl.drop}}

Table 1. BICO-USD daily bucket closes, base volume and turnover, for the twelve complete daily buckets ending with the bucket beginning 2026-08-24T00:00:00Z, as at 2026-08-25T23:59:59Z.

| Bucket start (UTC) | Close (USD) | Base volume (BICO) | Turnover (USD) | Change on previous close |
| --- | --- | --- | --- | --- |
| 2026-08-13 | 0.027176 | 63386958.95 | 1722604.00 | -18.99% |
| 2026-08-14 | 0.025092 | 64784546.06 | 1625573.83 | -7.67% |
| 2026-08-15 | 0.020585 | 94272858.90 | 1940606.80 | -17.96% |
| 2026-08-16 | 0.022789 | 103117391.01 | 2349942.22 | +10.71% |
| 2026-08-17 | 0.019841 | 93335493.42 | 1851869.52 | -12.94% |
| 2026-08-18 | 0.018838 | 33986398.84 | 640235.78 | -5.06% |
| 2026-08-19 | 0.017119 | 67954963.92 | 1163321.03 | -9.13% |
| 2026-08-20 | 0.019016 | 100375309.56 | 1908736.89 | +11.08% |
| 2026-08-21 | 0.020519 | 115772443.83 | 2375534.77 | +7.90% |
| 2026-08-22 | 0.019611 | 47403403.94 | 929628.15 | -4.43% |
| 2026-08-23 | 0.019188 | 32457064.62 | 622786.16 | -2.16% |
| 2026-08-24 | 0.018589 | 13191769.55 | 245221.80 | -3.12% |

The month behind that slide is what loaded the feature: the five largest single-bucket closing moves of the trailing 30 buckets are 43.22 percent up on 2026-08-06, 39.62 percent up on 2026-08-07, 37.61 percent up on 2026-08-02, 29.06 percent up on 2026-08-05 and 25.98 percent up on 2026-08-04, every one of them larger than the 15 percent threshold this analysis forecasts. {{claim:analysis-3:cl.moves}}

Measured on the sample standard deviation, with Bessel correction, of the 30 most recent daily logarithmic closing returns ending at that 2026-08-24 bucket, the book's realised volatility is 0.162041 per day. {{claim:analysis-3:cl.vol}}

## How this candidate was selected

The candidate came out of a single cross-asset screen of 190 instruments observable at 2026-08-25T23:59:59Z: 80 Coinbase Exchange dollar spot books that survive a history and liquidity filter, the 102 members of the Nasdaq-100 membership snapshot dated Aug 25, 2026, and the 8 nominal coupon tenors of the Daily Treasury Par Yield Curve Rates release from one year to thirty years, the crypto leg of which narrows from 835 listed products to 391 dollar-quoted books that are online with all five trading-restriction flags false, to 389 once dollar-pegged and wrapped or tokenised bitcoin books are removed, to 346 carrying at least 200 contiguous complete daily buckets ending at the 2026-08-24 bucket, and to 80 whose trailing 30-bucket median turnover reaches 250000 USD. {{claim:analysis-3:cl.pop}}

The ranking rule is mechanical and identical across the three asset classes: all 190 instruments are sorted once in descending order of that one realised-volatility metric, a candidate must stand at or above the 95th percentile of the ranking, its issued probability must be at least 1.25 times the base rate it is measured against, and the only driver class exercised is the structural one, a trailing realised-volatility extreme rather than a dated corporate or protocol event. {{claim:analysis-3:cl.rule}}

On that single ranking this book stands at the 98.421053rd percentile of the 190 instruments, third from the top and comfortably above the 95th-percentile admission threshold. {{claim:analysis-3:cl.pct}}

## The repricing case

The mechanism is volatility clustering with a mean-reverting decay: a book that has just realised 0.162041 of daily logarithmic dispersion has, empirically, an elevated but decaying probability of continuing to produce daily moves of that order, and five consecutive daily closes at anything close to that dispersion make a cumulative 15 percent displacement from a fixed reference the ordinary case rather than the exception, which is why the condition under which the case fires is simply that realised dispersion does not collapse back towards the panel norm within the window, and the magnitude the mechanism supports is exactly the order of move the book has already been producing, single daily closes between 15 and 43 percent away from the previous one. {{claim:analysis-3:cl.mechanism}}

Both directions genuinely have to be given their due, and the analogue evidence says the downside is the slightly more frequent of the two: of the 302 analogue cases that produced a qualifying move, 173 produced only a downward move of at least 15 percent, 128 produced only an upward move of at least 15 percent, and 1 produced both inside the same five closes. {{claim:analysis-3:cl.updown}}

This book's own record is more nearly symmetric still: over the 1691 five-close windows of its own history in the panel, 426 produced a qualifying move, an unconditional rate of 0.251922, and of those 426 windows 213 were upward only, 208 downward only and 5 both. {{claim:analysis-3:cl.ownuncond}}

The observable that would falsify the case is the realised dispersion itself: if the book's trailing 30-bucket realised volatility decays below 0.129633 per day, the lower edge of the analogue band, before the window closes, or if three or more of the five daily closes from 2026-08-27 through 2026-08-31 come in within 3 percent of the reference close, then the volatility-clustering mechanism has not fired and the 0.453453 probability was too high; equally, a single close beyond the 15 percent band inside the window settles the question the other way and no further evidence is needed. {{claim:analysis-3:cl.falsifier}}

## The probability and its reference class

The probability is a conditional-analogue frequency, and the comparison panel it is drawn from is every one of the 80 screened dollar books that also carries at least 1000 contiguous complete daily buckets ending at the 2026-08-24 bucket, which is 42 products and 74906 resolved five-close observations in total. {{claim:analysis-3:cl.panel}}

The analogue set is every panel observation whose trailing 30-bucket realised volatility lies within a multiplicative factor of 1.25 of this book's 0.162041, that is between 0.129633 and 0.202551, which is 666 observations drawn from 21 distinct products and spanning feature dates from 2020-03-12 to 2026-08-17. {{claim:analysis-3:cl.analogue}}

Of those 666 analogue observations, 302 went on to produce a move of at least 15 percent away from their reference close within the following five daily closes, a realised frequency of 0.453453, and that frequency is the probability issued here. {{claim:analysis-3:cl.prob}}

The reference class it has to beat is the panel's unconditional rate: across all 74906 panel observations, 14837 produced such a move, a rate of 0.198075. {{claim:analysis-3:cl.base}}

The two-sided 95 percent Wilson lower bound of the analogue frequency is 0.416019. {{claim:analysis-3:cl.wlo}}

The two-sided 95 percent Wilson upper bound of the same analogue frequency is 0.491421. {{claim:analysis-3:cl.whi}}

The narrower and more specific reference class, this book's own observations inside the same volatility band, agrees with the panel analogue but on far less evidence: 27 of 65 such windows produced a qualifying move, a frequency of 0.415385. {{claim:analysis-3:cl.ownfreq}}

The two-sided 95 percent Wilson lower bound of that own-history frequency is 0.303602. {{claim:analysis-3:cl.ownwlo}}

The two-sided 95 percent Wilson upper bound of that own-history frequency is 0.536610, and the union of the two intervals, 0.303602 to 0.536610, is the uncertainty declared for the issued probability, because the honest question is which of the two reference classes this book belongs to rather than how precisely either frequency is measured. {{claim:analysis-3:cl.ownwhi}}

Table 2 gives the four reference classes side by side, and Table 3 shows what the choice of analogue band width does to the estimate: at a factor of 1.10 the analogue frequency is 0.546875 on 128 observations, at 1.25 it is 0.453453 on 666, at 1.50 it is 0.416368 on 1674 and at 2.00 it is 0.382883 on 5328, so the declared band is not the most favourable of the four and the estimate moves by roughly 0.09 across the range. {{claim:analysis-3:cl.bandsens}}

Table 2. Reference classes for the issued probability, with case counts, qualifying moves, realised frequency and two-sided 95 percent Wilson interval, as at 2026-08-25T23:59:59Z.

| Reference class | Observations | Qualifying moves | Frequency | Wilson 95% interval |
| --- | --- | --- | --- | --- |
| Panel, unconditional | 74906 | 14837 | 0.198075 | not declared |
| Analogue set, band factor 1.25 | 666 | 302 | 0.453453 | 0.416019 to 0.491421 |
| BICO-USD inside the same band | 65 | 27 | 0.415385 | 0.303602 to 0.536610 |
| BICO-USD, unconditional | 1691 | 426 | 0.251922 | not declared |

Table 3. Sensitivity of the analogue frequency to the width of the multiplicative volatility band, as at 2026-08-25T23:59:59Z.

| Band factor | Observations | Qualifying moves | Frequency |
| --- | --- | --- | --- |
| 1.10 | 128 | 70 | 0.546875 |
| 1.25 (declared) | 666 | 302 | 0.453453 |
| 1.50 | 1674 | 697 | 0.416368 |
| 2.00 | 5328 | 2040 | 0.382883 |

## Calibration

The calibration is separate from the estimator and its job is only to certify that the feature carries forward information: a two-parameter logistic on the logarithm of the same realised-volatility feature is refitted every 30 days on every panel observation resolved strictly before the issue instant, its output clipped to the interval 0.02 to 0.60, and it is scored on a corpus of 410 resolved cases drawn from all 42 panel products on a grid of one observation every 180 daily buckets, staggered so that product k of the 42 starts round(k times 180 divided by 42) buckets earlier than the anchor and no two products share a sampling calendar, with resolution instants running from 2020-07-14T00:00:00Z to 2026-08-25T00:00:00Z. {{claim:analysis-3:cl.corpus}}

Of those 410 cases, 88 resolved positive, an outcome mean of 0.214634, and that mean is the climatology the calibration has to beat. {{claim:analysis-3:cl.corpusbase}}

The issued walk-forward probabilities score a Brier value of 0.161457 over exactly those 410 cases. {{claim:analysis-3:cl.brier}}

The climatology benchmark at that same 0.214634 base rate scores 0.168566 over the same 410 outcomes, so the model beats its own climatology by 0.007109. {{claim:analysis-3:cl.bench}}

Table 4 shows what the sampling grid does to that margin, and the answer is that it matters: across nine strides from 120 to 420 daily buckets, seven cells are positive and two are negative, the declared stride of 180 gives 0.007109 and is not the most favourable cell, the most favourable is stride 320 at 0.011647, and the two negative cells are stride 240 at -0.000131 and stride 420 at -0.004563. {{claim:analysis-3:cl.stridesens}}

Table 4. Calibration corpus and Brier skill at each sampling stride of the staggered observation grid, as at 2026-08-25T23:59:59Z.

| Stride (buckets) | Cases | Outcome mean | Brier score | Climatology benchmark | Margin |
| --- | --- | --- | --- | --- | --- |
| 120 | 615 | 0.204878 | 0.156076 | 0.162903 | +0.006827 |
| 150 | 493 | 0.219067 | 0.167028 | 0.171077 | +0.004049 |
| 180 (declared) | 410 | 0.214634 | 0.161457 | 0.168566 | +0.007109 |
| 210 | 353 | 0.206799 | 0.153273 | 0.164033 | +0.010760 |
| 240 | 308 | 0.162338 | 0.136115 | 0.135984 | -0.000131 |
| 280 | 263 | 0.167300 | 0.136558 | 0.139311 | +0.002753 |
| 320 | 230 | 0.160870 | 0.123344 | 0.134991 | +0.011647 |
| 365 | 205 | 0.224390 | 0.166082 | 0.174039 | +0.007957 |
| 420 | 175 | 0.165714 | 0.142816 | 0.138253 | -0.004563 |

## Evidence against the call

Three things argue against the 0.453453 estimate and none of them is cosmetic: the analogue set is a reference class rather than this book in particular, and this book's own record inside the same volatility band realises a lower 0.415385 on only 65 windows; the estimate moves from 0.546875 to 0.382883 as the analogue band widens from a factor of 1.10 to 2.00, which is a wider spread than the Wilson interval of the declared band; and the calibration margin of 0.007109 is thin enough that two of the nine sampling strides examined turn it negative, so the evidence that the feature carries forward information is real but not overwhelming. {{claim:analysis-3:cl.counter}}

A fourth point belongs here because it is the one thing the evidence cannot supply: no dated corporate, index or protocol event inside 2026-08-27 to 2026-09-01 was established from a primary-official source for this token, so the entire case rests on the structural volatility extreme and nothing else, and a reader who wants a catalyst-driven story will not find one here.

## What it means

Three findings carry the case. The book has just realised 0.162041 of daily logarithmic dispersion, third highest of the 190 instruments screened and at the 98.421053rd percentile of that ranking. Panel observations at that dispersion have gone on to move at least 15 percent away from their reference close within five daily closes 302 times in 666 cases, a frequency of 0.453453 against an unconditional 0.198075. And the direction is genuinely two-sided, 173 down-only against 128 up-only among the 302 qualifying analogue cases, so the risk is a large move rather than a large fall.

What would change the verdict is a collapse in realised dispersion. If the trailing 30-bucket realised volatility falls back below 0.129633 per day, the lower edge of the analogue band, this book leaves the analogue band entirely and the applicable frequency drops towards the panel's unconditional 0.198075; the same conclusion follows if the first three closes of the window sit within 3 percent of the reference close.

The single observable to watch next is the close of the daily bucket beginning 2026-08-26T00:00:00Z. It is the reference close the whole 15 percent threshold is measured from, it completes at 2026-08-27T00:00:00Z, and until it prints, the band that defines a qualifying move is not yet fixed.
