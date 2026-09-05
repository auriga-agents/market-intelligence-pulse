# Super Micro Computer on 2026-09-05: a short base that clears in a day and a half, and a week that has broken 10% in more than half its recent tries

The call for Super Micro Computer, Inc. is two-sided: over the window that opens at 2026-09-06T00:00:00Z and closes at 2026-09-13T00:00:00Z, that is from 2026-09-06 to 2026-09-13, the probability that the stock records an absolute move of at least 10% between the closes bounding that window is 0.4259, in either direction {{claim:analysis-1:z1}}. The mechanism that carries it is positioning. A short base of 91222919 shares against average daily volume of 66756349 shares can be covered in about 1.37 sessions, so a directional shock forces position adjustment inside a single week rather than over weeks, and that compressed adjustment is what turns an ordinary move into a 10 percent move. {{claim:analysis-1:i1}} Rise and fall are unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; the calibration below licenses the size of the move, not its sign. This is not a recommendation to buy or sell and no price target is stated or implied.

## The instrument and where it stands

The security is Super Micro Computer, Inc., a stock trading as SMCI on NASDAQ under ISIN US86800U3023, and every figure below is stated in US dollars. It closed at 39.59 USD in the completed daily bucket from 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z, against the prior close of 37.87 USD of 2026-09-03 {{claim:analysis-1:cl}}. That is a move of 4.5419 percent in one completed UTC day {{claim:analysis-1:cm}}. The venue's session was closed at the analysis as-of instant of 2026-09-05T19:45:00Z, so the 39.59 USD level is a close and not a running quote.

Short interest stood at 91222919 shares at the 14 August 2026 settlement, which is 1.366506 days of the average daily volume of 66756349 shares {{claim:analysis-1:q1}}. Over the trailing period the stock completed 63 of its last 120 seven-day windows with an absolute move of at least 10 percent, measured to 6 September 2026 {{claim:analysis-1:w1}}. Those two numbers are the whole case: an unusually wide recent distribution, held open by a position that has to clear fast when it clears at all.

## The repricing case, both ways

The mechanism fires under a specific condition, not continuously. It needs a directional shock — an order, a supply datapoint, a peer's guidance — large enough to move the stock past the level at which the short base becomes uncomfortable to hold. Once that happens, the size of the base relative to daily turnover means the adjustment cannot be spread out: it lands inside the same week. The magnitude the mechanism supports is exactly the one the record shows, an absolute move of at least 10 percent between the two closes bounding the seven-day window from 2026-09-06 to 2026-09-13. There is a second leg. Realized seven-day volatility in this name is self-sustaining while hedging demand follows the same underlying: 63 of the last 120 trailing seven-day windows already cleared 10 percent, so the conditional distribution of the next week is wide before any news arrives.

The dated evidence behind the mechanism is recent and one-sided in memory, which is a reason for caution rather than confidence. Between 11 and 14 August 2026 Super Micro Computer, Inc. closed from 31.60 USD up to 39.84 USD, with daily volume peaking at 165736400 shares on 12 August 2026. {{claim:analysis-1:cat}} That episode is what a fired mechanism looks like in this name; it is also the single largest contributor to the trailing window count, so a reader should treat the count as partly one event rather than as 63 independent ones.

The case cuts both ways, and the counter-evidence is not decoration. No issuer-scheduled event for Super Micro Computer, Inc. inside 6 to 13 September 2026 was confirmed against a primary disclosure, so the case rests on a structural condition that can decay without a large move. {{claim:analysis-1:y1}} Days to cover of 1.366506 is itself low: a short base that clears in a day and a half can also be unwound quietly, without ever forcing a price move, and the positioning record is three weeks old at the as-of instant. A quiet week is the single most likely individual outcome — 0.4259 is well under a half.

Two observables would show the case to be wrong. If Super Micro Computer, Inc. closes the window from 2026-09-06 to 2026-09-13 within 10 percent of its 2026-09-04 close of 39.59 USD, this case was wrong for that window. If the next published consolidated short-interest record falls materially below 91222919 shares while realized seven-day moves stay under 10 percent, the positioning leg of the mechanism has decayed and the probability must be cut towards the 0.2333333333 base rate.

## Why this security, and what licenses the number

The selection was systematic, not a pick. The screened population was a provider-limited cross-section of 40 securities: 32 US-listed equities with a published settlement-dated short-interest record and average daily volume of at least 3000000 shares, and 8 US-dollar spot crypto markets, and it contained no bond {{claim:analysis-1:pop}}. The ranking metric is the shrunken realized frequency of an absolute seven-day move of at least 10 percent over the trailing 120 windows, the eligibility cut is the 95th percentile of the screened population, the declared minimum lift is 1.25 times the base rate, and this security entered at the 100th percentile {{claim:analysis-1:sel}}. The driver class that admitted it is a structural condition in realized volatility and positioning — not a dated scheduled event, which is the stronger class and is absent here.

The minimum lift of 1.25 over a base rate of 0.2333333333 sets the eligibility floor at 0.2917, and the issued probability of 0.4259 clears it with room; the 0.9 interval around that probability runs from a lower bound of 0.3627 to an upper bound of 0.4902, and even the lower bound stays above the floor. What licenses the probability at all is the calibration: across the 30 resolved observations the method scores a Brier score of 0.1678214407 against a climatology benchmark of 0.1788888889 at a base rate of 0.2333333333 {{claim:analysis-1:cal}}. The method beats always-predicting-the-base-rate, but by 0.0111 on a Brier scale — a real edge, and a thin one. Thirty observations is the floor, not a comfortable sample.

## The resolved observation corpus

Table 1 lists every observation behind those figures. Each row is a completed half-open UTC bucket with its bucket start, its exclusive bucket end, the prior close used as the pre-value, the close at the end, the probability issued beforehand, and the outcome derived from those bounded values by comparing the absolute change times 100 with the pre-value times the 10 percent threshold. No running day appears, and the corpus is deliberately mixed: it holds both high-frequency names and quiet ones, so the score is not flattered by scoring only easy cases.

Table 1: Resolved observation corpus, 30 completed seven-day UTC buckets across 5 securities, prior close as pre-value, derived binary outcome, as of 2026-09-05T19:45:00Z.

| Observation | Security | Bucket start | Bucket end | Prior close | Close | Probability | Outcome |
|-|-|-|-|-|-|-|-|
| n1 | SMCI | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 30.1 | 28.4 | 0.4012 | 0 |
| n2 | SMCI | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 28.4 | 31.13 | 0.4383 | 0 |
| n3 | SMCI | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 31.13 | 39.84 | 0.4506 | 1 |
| n4 | SMCI | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 39.84 | 37.24 | 0.4444 | 0 |
| n5 | SMCI | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 37.24 | 37.08 | 0.4444 | 0 |
| n6 | SMCI | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 37.08 | 39.59 | 0.4444 | 0 |
| n7 | LCID | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 6.3 | 7.38 | 0.3704 | 1 |
| n8 | LCID | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 7.38 | 7.04 | 0.3889 | 0 |
| n9 | LCID | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 7.04 | 6.22 | 0.4136 | 1 |
| n10 | LCID | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 6.22 | 5.51 | 0.4074 | 1 |
| n11 | LCID | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 5.51 | 5.01 | 0.3951 | 0 |
| n12 | LCID | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 5.01 | 4.68 | 0.3827 | 0 |
| n13 | MU | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 920.95 | 823.03 | 0.4321 | 1 |
| n14 | MU | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 823.03 | 877.57 | 0.4259 | 0 |
| n15 | MU | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 877.57 | 971.66 | 0.4198 | 1 |
| n16 | MU | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 971.66 | 966.78 | 0.3889 | 0 |
| n17 | MU | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 966.78 | 932.86 | 0.4074 | 0 |
| n18 | MU | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 932.86 | 1016.59 | 0.4012 | 0 |
| n19 | AAPL | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 333.02 | 308.91 | 0.0494 | 0 |
| n20 | AAPL | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 308.91 | 313.33 | 0.0494 | 0 |
| n21 | AAPL | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 313.33 | 305.93 | 0.0494 | 0 |
| n22 | AAPL | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 305.93 | 309.35 | 0.0494 | 0 |
| n23 | AAPL | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 309.35 | 319.7 | 0.0494 | 0 |
| n24 | AAPL | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 319.7 | 319.97 | 0.0494 | 0 |
| n25 | MSFT | 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 381.7 | 464.72 | 0.0802 | 1 |
| n26 | MSFT | 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 464.72 | 499.99 | 0.0926 | 0 |
| n27 | MSFT | 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 499.99 | 495.4 | 0.1296 | 0 |
| n28 | MSFT | 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 495.4 | 483.24 | 0.1235 | 0 |
| n29 | MSFT | 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 483.24 | 513.53 | 0.1049 | 0 |
| n30 | MSFT | 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 513.53 | 499.7 | 0.1049 | 0 |

The rows of Table 1 in prose, each with its own source-bound claim: SMCI 28.4 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 30.1 {{claim:analysis-1:c1}}. SMCI 31.13 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 28.4 {{claim:analysis-1:c2}}. SMCI 39.84 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 31.13 {{claim:analysis-1:c3}}. SMCI 37.24 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 39.84 {{claim:analysis-1:c4}}. SMCI 37.08 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 37.24 {{claim:analysis-1:c5}}. SMCI 39.59 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 37.08 {{claim:analysis-1:c6}}. LCID 7.38 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 6.3 {{claim:analysis-1:c7}}. LCID 7.04 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 7.38 {{claim:analysis-1:c8}}. LCID 6.22 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 7.04 {{claim:analysis-1:c9}}. LCID 5.51 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 6.22 {{claim:analysis-1:c10}}. LCID 5.01 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 5.51 {{claim:analysis-1:c11}}. LCID 4.68 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 5.01 {{claim:analysis-1:c12}}. MU 823.03 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 920.95 {{claim:analysis-1:c13}}. MU 877.57 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 823.03 {{claim:analysis-1:c14}}. MU 971.66 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 877.57 {{claim:analysis-1:c15}}. MU 966.78 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 971.66 {{claim:analysis-1:c16}}. MU 932.86 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 966.78 {{claim:analysis-1:c17}}. MU 1016.59 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 932.86 {{claim:analysis-1:c18}}. AAPL 308.91 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 333.02 {{claim:analysis-1:c19}}. AAPL 313.33 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 308.91 {{claim:analysis-1:c20}}. AAPL 305.93 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 313.33 {{claim:analysis-1:c21}}. AAPL 309.35 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 305.93 {{claim:analysis-1:c22}}. AAPL 319.7 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 309.35 {{claim:analysis-1:c23}}. AAPL 319.97 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 319.7 {{claim:analysis-1:c24}}. MSFT 464.72 USD, 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior 381.7 {{claim:analysis-1:c25}}. MSFT 499.99 USD, 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior 464.72 {{claim:analysis-1:c26}}. MSFT 495.4 USD, 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior 499.99 {{claim:analysis-1:c27}}. MSFT 483.24 USD, 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior 495.4 {{claim:analysis-1:c28}}. MSFT 513.53 USD, 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior 483.24 {{claim:analysis-1:c29}}. MSFT 499.7 USD, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior 513.53 {{claim:analysis-1:c30}}.

## What it means

Three findings carry this. The distribution of weekly outcomes in this name is genuinely wide and recently realized, at 63 qualifying windows in 120. The positioning that would concentrate an adjustment into one week is present but not extreme, at 91222919 shares and 1.366506 days to cover. And the method that turns those into 0.4259 beats its own climatology benchmark only narrowly, 0.1678214407 against 0.1788888889 over 30 cases.

What would change the verdict: a confirmed scheduled disclosure inside the window would move the driver from a structural condition to a dated event and would justify a higher probability; conversely, a full week of sub-2 percent daily ranges would argue the volatility regime has already broken and the trailing count is stale.

The single observable to watch next is the next semi-monthly consolidated short-interest record after the 14 August 2026 settlement: it is the observable that will confirm or retire the positioning leg of this case. If the base has been cut while the price held, the mechanism has already resolved quietly and the 0.4259 belongs closer to 0.2333333333.
