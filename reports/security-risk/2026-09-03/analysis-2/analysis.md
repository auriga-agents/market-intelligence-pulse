# Useless Coin after an 80 percent three-day repricing, 2026-09-03: is a 5 percent daily swing now the base case for USELESS, in either direction?

The call for Useless Coin (USELESS) is two-sided: on each completed daily bucket in the horizon that begins 2026-09-04T00:00:00Z and ends 2026-09-14T00:00:00Z, the probability that the close differs from the prior completed close by at least 5 percent (5%), in either direction, is 0.47, while 0.4368 to 0.6354 is the Wilson 95 percent interval of the realised 50-of-93 move frequency. {{claim:analysis-2:cf1}} The mechanism that carries the case is this: A memecoin book with no cash-flow anchor and one quoting venue absorbs incremental flow through price rather than through depth: because there is no valuation to arbitrage the move against, a bucket that trades well above the median completed-bucket base volume of 19668705.15 units resolves into a close-to-close move of 5 percent or more in whichever direction that flow arrives. Rise and fall are unlicensed for this analysis, because no out-of-sample, overlap-corrected directional calibration exists for this method; only the size of the move is forecast, never its sign. Nothing here is a recommendation to buy or sell, and no price target is asserted.

## What is being analysed

The instrument is Useless Coin (USELESS), canonical id crypto:id:useless, asset class crypto, with the crypto asset id useless; the screened market is the USELESS-USD spot pair on Coinbase Exchange, and every figure in this report is stated in US dollars. The venue record read at the analysis as-of instant of 2026-09-03T12:00:00Z shows that market online with trading enabled and no auction, post-only, limit-only or cancel-only restriction. {{claim:analysis-2:cident}} The last daily bucket completed at that as-of instant is the one beginning 2026-09-02T00:00:00Z and ending 2026-09-03T00:00:00Z, whose close is 0.12301 US dollars; the bucket beginning 2026-09-03T00:00:00Z had not yet completed and no value from it is used. {{claim:analysis-2:clast}}

That close is the end of a sharp move rather than a quiet level. Across the three completed buckets from the 0.06817 US dollar close of the bucket beginning 2026-08-30T00:00:00Z to the 0.12301 US dollar close of the bucket beginning 2026-09-02T00:00:00Z, the price rose 80.45 percent. {{claim:analysis-2:crun}} The final of those buckets traded 73208829.2 USELESS base units on the venue. {{claim:analysis-2:cvol}} For scale, the median completed-bucket base volume over the 94 completed buckets of the calibration window from 2026-06-01T00:00:00Z to 2026-09-03T00:00:00Z is 19668705.15 units. {{claim:analysis-2:cvolmed}}

## The repricing case

The mechanism is flow transmission in a book with no valuation anchor. {{claim:analysis-2:cmech}} It fires under one condition: completed-bucket turnover staying above the calibration-window median while the market remains live and unrestricted on its single quoting venue. The dated catalyst is already in the tape: The three completed buckets beginning 2026-08-31T00:00:00Z, 2026-09-01T00:00:00Z and 2026-09-02T00:00:00Z lifted the close by 80.45 percent, from 0.06817 to 0.12301 US dollars, with the final bucket alone trading 73208829.2 base units against a calibration-window median of 19668705.15. The magnitude the mechanism supports is the 5 percent threshold itself and considerably more — the bucket beginning 2026-08-30T00:00:00Z moved 4.235 percent on 21976416.1 base units, 1.117 times the 19668705.15-unit median, while the two buckets beginning 2026-08-31T00:00:00Z and 2026-09-01T00:00:00Z each cleared 10 percent on volume far above that median — and the horizon is the dated interval from 2026-09-04T00:00:00Z to 2026-09-14T00:00:00Z, evaluated bucket by bucket.

A second mechanism runs alongside the first and does not depend on new flow: Realised volatility in this market is persistent rather than mean-reverting on a ten-day view: 50 of the last 93 completed buckets cleared the 5 percent band, so the conditional probability of another such bucket stays far above the population climatology of 0.146871 for as long as the elevated-turnover regime holds. That is what makes the probability of 0.47 a persistence statement rather than an event forecast, and it is also where the case is most vulnerable, because persistence has no resolution date.

Both directions are in the forecast by construction, and neither is privileged. The same book that repriced 80.45 percent upward in three buckets can retrace on the same depth, and the historical record contains large moves of both signs; the metric counts the absolute close-to-close change and is blind to sign. This is why the direction stated here is two-sided and why a reader should not convert the 0.47 into a directional expectation.

The case is falsifiable in two stated ways. First: Nine consecutive completed daily buckets inside the horizon each closing less than 5 percent from the prior close would put the realised hit rate for the horizon below 0.2 and falsify the persistence premise. Second: Completed-bucket base volume falling back to the calibration-window median of 19668705.15 units or below for three consecutive buckets, while the closes stay inside the band, would falsify the flow-transmission mechanism as the driver of the elevated probability.

## How this security was selected

The selection was systematic, not editorial. The screened population was 143 instruments ranked on 2026-09-03: 100 Nasdaq-100 equity constituents and 43 Coinbase Exchange US-dollar crypto spot markets, each with a complete daily history over the calibration window and, for the crypto markets, a median completed-bucket turnover of at least 1,000,000 US dollars. {{claim:analysis-2:cpop}} The ranking metric is the share of completed daily buckets whose close differs from the prior completed close by at least 5 percent in either direction over 2026-06-01T00:00:00Z to 2026-09-03T00:00:00Z; the ranking rule is strictly descending in that share with ties broken by instrument identifier; the cut is the 95th percentile of the ranked population; and every admitted candidate must carry an issued probability of at least 1.25 times the derived corpus base rate of 0.166667, a floor of 0.208334. Over 30 resolved observations the method scored a Brier score of 0.112725 against a climatology benchmark of 0.138889. {{claim:analysis-2:cmeth}} Useless Coin cleared that bar at rank 2 of 143 and the 98.6014 percentile, admitted on the structural driver class — a sustained extreme of realised daily volatility relative to the screened population. {{claim:analysis-2:crank}} On the underlying series itself, 50 of the 93 completed close-to-close returns in the calibration window cleared 5 percent, a realised frequency of 0.537634, which the shrinkage estimator pulls back to the issued 0.47. {{claim:analysis-2:cfreq}}

Table 1 sets out the forecast envelope in one place.

Table 1: Forecast envelope for Useless Coin (USELESS), as of 2026-09-03T12:00:00Z.

| Field | Value |
| --- | --- |
| Instrument | Useless Coin (USELESS), crypto:id:useless, crypto, USD |
| Direction | two-sided |
| Probability | 0.47 |
| Wilson 95 percent interval of realised frequency | 0.4368 to 0.6354 |
| Base rate | 0.166667 |
| Minimum lift | 1.25 |
| Strong threshold | 5% |
| Horizon start | 2026-09-04T00:00:00Z |
| Horizon end | 2026-09-14T00:00:00Z |
| Calibration sample size | 30 |
| Brier score | 0.112725 |
| Climatology benchmark | 0.138889 |

## What the calibration rests on

The calibration corpus holds 30 resolved daily observations from 10 population members, drawn from instruments outside the selected set, with issued probabilities fixed before any scored observation occurred. Recomputed from the recorded pre and post values of each bucket, the derived positive base rate is 0.166667, the Brier score of the issued probabilities is 0.112725 and the climatology benchmark scored on the same observations is 0.138889, so the method beats predicting the base rate. {{claim:analysis-2:ccal}} Table 2 lists every observation with its bucket start, its exclusive bucket end and the prior close used as the pre-value, and each row is restated below in prose with its own primary source so that no outcome rests on the table alone.

Table 2: The 30 resolved daily observations behind the calibration result, each a completed half-open UTC bucket, every one two-sided at a 5 percent threshold.

| Observation | Instrument | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| o1 | ARM | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 255.21 | 239.05 | 0.3512 | 1 |
| o2 | ARM | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 239.05 | 241.91 | 0.3512 | 0 |
| o3 | ARM | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 241.91 | 234.82 | 0.3512 | 0 |
| o4 | MSTR | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 137.40 | 127.31 | 0.2949 | 1 |
| o5 | MSTR | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 127.31 | 132.94 | 0.2949 | 0 |
| o6 | MSTR | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 132.94 | 124.88 | 0.2949 | 1 |
| o7 | WDAY | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 193.57 | 204.72 | 0.2104 | 1 |
| o8 | WDAY | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 204.72 | 197.45 | 0.2104 | 0 |
| o9 | WDAY | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 197.45 | 198.38 | 0.2104 | 0 |
| o10 | BCH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 247.31 | 243.3 | 0.1499 | 0 |
| o11 | BCH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 243.3 | 247.18 | 0.1499 | 0 |
| o12 | BCH-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 247.18 | 245.91 | 0.1499 | 0 |
| o13 | TSLA | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 354.81 | 348.75 | 0.1259 | 0 |
| o14 | TSLA | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 348.75 | 367.95 | 0.1259 | 1 |
| o15 | TSLA | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 367.95 | 356.09 | 0.1259 | 0 |
| o16 | DOT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.8459 | 0.8196 | 0.0853 | 0 |
| o17 | DOT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.8196 | 0.8401 | 0.0853 | 0 |
| o18 | DOT-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.8401 | 0.8713 | 0.0853 | 0 |
| o19 | XRP-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.3966 | 1.3575 | 0.0638 | 0 |
| o20 | XRP-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 1.3575 | 1.3797 | 0.0638 | 0 |
| o21 | XRP-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 1.3797 | 1.3513 | 0.0638 | 0 |
| o22 | AMZN | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 256.26 | 266.43 | 0.0555 | 0 |
| o23 | AMZN | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 266.43 | 259.77 | 0.0555 | 0 |
| o24 | AMZN | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 259.77 | 254.92 | 0.0555 | 0 |
| o25 | ROP | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 422.69 | 426.20 | 0.0555 | 0 |
| o26 | ROP | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 426.20 | 424.64 | 0.0555 | 0 |
| o27 | ROP | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 424.64 | 418.31 | 0.0555 | 0 |
| o28 | MNST | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 46.70 | 46.86 | 0.0414 | 0 |
| o29 | MNST | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 46.86 | 45.92 | 0.0414 | 0 |
| o30 | MNST | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 45.92 | 44.99 | 0.0414 | 0 |

o1 ARM, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 255.21 USD, close 239.05 USD, probability 0.3512, change at least 5 percent, outcome 1. {{claim:analysis-2:c1}} o2 ARM, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 239.05 USD, close 241.91 USD, probability 0.3512, change under 5 percent, outcome 0. {{claim:analysis-2:c2}} o3 ARM, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 241.91 USD, close 234.82 USD, probability 0.3512, change under 5 percent, outcome 0. {{claim:analysis-2:c3}}

o4 MSTR, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 137.40 USD, close 127.31 USD, probability 0.2949, change at least 5 percent, outcome 1. {{claim:analysis-2:c4}} o5 MSTR, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 127.31 USD, close 132.94 USD, probability 0.2949, change under 5 percent, outcome 0. {{claim:analysis-2:c5}} o6 MSTR, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 132.94 USD, close 124.88 USD, probability 0.2949, change at least 5 percent, outcome 1. {{claim:analysis-2:c6}}

o7 WDAY, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 193.57 USD, close 204.72 USD, probability 0.2104, change at least 5 percent, outcome 1. {{claim:analysis-2:c7}} o8 WDAY, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 204.72 USD, close 197.45 USD, probability 0.2104, change under 5 percent, outcome 0. {{claim:analysis-2:c8}} o9 WDAY, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 197.45 USD, close 198.38 USD, probability 0.2104, change under 5 percent, outcome 0. {{claim:analysis-2:c9}}

o10 BCH-USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, prior close 247.31 USD, close 243.3 USD, probability 0.1499, change under 5 percent, outcome 0. {{claim:analysis-2:c10}} o11 BCH-USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 243.3 USD, close 247.18 USD, probability 0.1499, change under 5 percent, outcome 0. {{claim:analysis-2:c11}} o12 BCH-USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 247.18 USD, close 245.91 USD, probability 0.1499, change under 5 percent, outcome 0. {{claim:analysis-2:c12}}

o13 TSLA, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 354.81 USD, close 348.75 USD, probability 0.1259, change under 5 percent, outcome 0. {{claim:analysis-2:c13}} o14 TSLA, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 348.75 USD, close 367.95 USD, probability 0.1259, change at least 5 percent, outcome 1. {{claim:analysis-2:c14}} o15 TSLA, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 367.95 USD, close 356.09 USD, probability 0.1259, change under 5 percent, outcome 0. {{claim:analysis-2:c15}}

o16 DOT-USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, prior close 0.8459 USD, close 0.8196 USD, probability 0.0853, change under 5 percent, outcome 0. {{claim:analysis-2:c16}} o17 DOT-USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 0.8196 USD, close 0.8401 USD, probability 0.0853, change under 5 percent, outcome 0. {{claim:analysis-2:c17}} o18 DOT-USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 0.8401 USD, close 0.8713 USD, probability 0.0853, change under 5 percent, outcome 0. {{claim:analysis-2:c18}}

o19 XRP-USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, prior close 1.3966 USD, close 1.3575 USD, probability 0.0638, change under 5 percent, outcome 0. {{claim:analysis-2:c19}} o20 XRP-USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 1.3575 USD, close 1.3797 USD, probability 0.0638, change under 5 percent, outcome 0. {{claim:analysis-2:c20}} o21 XRP-USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 1.3797 USD, close 1.3513 USD, probability 0.0638, change under 5 percent, outcome 0. {{claim:analysis-2:c21}}

o22 AMZN, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 256.26 USD, close 266.43 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c22}} o23 AMZN, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 266.43 USD, close 259.77 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c23}} o24 AMZN, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 259.77 USD, close 254.92 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c24}}

o25 ROP, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 422.69 USD, close 426.20 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c25}} o26 ROP, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 426.20 USD, close 424.64 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c26}} o27 ROP, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 424.64 USD, close 418.31 USD, probability 0.0555, change under 5 percent, outcome 0. {{claim:analysis-2:c27}}

o28 MNST, bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, prior close 46.70 USD, close 46.86 USD, probability 0.0414, change under 5 percent, outcome 0. {{claim:analysis-2:c28}} o29 MNST, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, prior close 46.86 USD, close 45.92 USD, probability 0.0414, change under 5 percent, outcome 0. {{claim:analysis-2:c29}} o30 MNST, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, prior close 45.92 USD, close 44.99 USD, probability 0.0414, change under 5 percent, outcome 0. {{claim:analysis-2:c30}}

## The case against

The counter-case is quantitative, not rhetorical. Closed inside the 5 percent band on 43 of 93 buckets: a strong move stays a minority outcome on any single bucket, and 0.47 is below one half. {{claim:analysis-2:cquiet}} The second objection is that a realised-volatility extreme is not a dated event: it has no resolution date and can decay with no catalyst, which is how a turnover spike usually ends. The third is the evidence base itself: every close used here comes from one venue's own series, with no independent official reference price as a cross-check, so a venue-specific print cannot be separated from a market-wide move. {{claim:analysis-2:cvenue}} Table 3 shows the most recent completed buckets that carry the case, so a reader can see both the size of the recent moves and the quiet buckets among them.

Table 3: The six most recent completed daily buckets of USELESS-USD at the as-of instant of 2026-09-03T12:00:00Z, from the venue candle series.

| Bucket start | Bucket end | Prior close (USD) | Close (USD) | Base volume | Cleared 5% |
| --- | --- | --- | --- | --- | --- |
| 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.06913 | 0.06017 | 33525189.4 | yes |
| 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.06017 | 0.0654 | 15445316.5 | yes |
| 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.0654 | 0.06817 | 21976416.1 | no |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.06817 | 0.08969 | 104680501.1 | yes |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.08969 | 0.11171 | 96384347.0 | yes |
| 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 0.11171 | 0.12301 | 73208829.2 | yes |

The bucket beginning 2026-08-30T00:00:00Z in Table 3 is the useful one: turnover was ordinary and the close stayed inside the band, which is exactly the state the mechanism predicts and exactly the state that dominated 43 of the last 93 buckets.

## What it means

Three findings carry this case. The realised move frequency of this market is an extreme of its screened population, at 50 of 93 completed returns over the calibration window; the flow that produced the 80.45 percent three-bucket repricing to 0.12301 US dollars arrived on turnover multiples of the 19668705.15-unit median; and the method that converts that record into 0.47 has been scored out of sample at a Brier score of 0.112725 against a 0.138889 benchmark, which is what licenses the number at all.

What would change the verdict is a decay in the regime rather than a move in the price: either of the two stated falsifiers — nine consecutive quiet completed buckets inside the horizon, or three consecutive buckets back at or below the median turnover with closes inside the band — would take the case apart, and the second would take the mechanism with it.

The single observable to watch next is completed-bucket base volume against the 19668705.15-unit calibration median, read at each 00:00:00Z bucket boundary. It is the earliest signal available, because in this market turnover leads the move rather than confirming it.
