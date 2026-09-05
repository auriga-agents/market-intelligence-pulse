# Micron Technology on 2026-09-05: a record close, a volatility record, and a 10 percent week that keeps almost happening

Micron Technology, Inc. — a stock, ticker MU on NASDAQ, ISIN US5951121038, every figure below quoted in US dollars — carries a two-sided call for the coming week: over the window that opens 2026-09-06T00:00:00Z and ends 2026-09-13T00:00:00Z, that is from 2026-09-06 up to but not including 2026-09-13, the probability that its price moves by at least 10% in absolute terms, measured between the last close before the window opens and the last close before it closes, is 0.3765, in either direction {{claim:analysis-3:zmu}}. The mechanism that carries the case is regime persistence rather than a dated event: Micron Technology, Inc. completed 55 of its last 120 trailing seven-day windows with an absolute move of at least 10 percent, measured to 6 September 2026 {{claim:analysis-3:wmu}}. Rise and fall are unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method; 0.3765 says a large move is more likely than usual and says nothing at all about which way it goes. This is not a recommendation to buy or sell Micron Technology, Inc., and no price target is stated or implied.

Around that probability the 0.9 interval runs from a lower bound of 0.3164 to an upper bound of 0.4407, and the number it has to beat is the base rate: across the resolved record the share of seven-day windows that reached the 10 percent threshold is 0.2333333333, and a candidate is admitted only when its probability is at least 1.25 times that base rate. Those two bounds are the two-sided Wilson score interval at level 0.9, taken with z = 1.6448536269514722 over the same shrunk count that produces the probability itself, 55 qualifying windows plus the prior of 6 over 120 windows plus the prior of 42, that is 61 of 162, and rounded half-up to four decimal places: centre (p + z²/2n) / (1 + z²/n) and half-width z√(p(1−p)/n + z²/4n²) / (1 + z²/n) with p = 61/162 and n = 162, which gives 0.3164 and 0.4407. At 0.3765 Micron Technology, Inc. clears the floor by a comfortable but not overwhelming margin. Over a calibration sample of 30 resolved observations the method scores a Brier score of 0.1678214407 against a climatology benchmark of 0.1788888889 at a calibration base rate of 0.2333333333 {{claim:analysis-3:qc}} — better than always predicting the base rate, but by roughly one hundredth of a Brier point, which is itself a caution and not a boast.

## The mechanism

The mechanism is stated here exactly as it enters the case. Micron Technology, Inc. is in a high realized-volatility regime: 55 of its last 120 trailing seven-day windows moved at least 10 percent, and two of its six most recent completed weekly buckets did so, at -10.6325 percent over the bucket ending 2026-08-01T00:00:00Z and 10.7217 percent over the bucket ending 2026-08-15T00:00:00Z, so another move of that size needs no new catalyst, only the continuation of the prevailing regime. Every figure in that sentence is sourced. The bucket from 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z moved -10.6325 percent, from a prior close of 920.95 USD to 823.03 USD {{claim:analysis-3:pm1}}. The bucket from 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z moved 10.7217 percent, from a prior close of 877.57 USD to 971.66 USD {{claim:analysis-3:pm3}}.

The second mechanism is the one most readers will expect, and it is the weaker of the two. The positioning channel is thin rather than explosive: short interest of 30016025 shares at the 14 August 2026 settlement is 1.0 days of average daily volume, so forced short covering is not the amplifier here and the case rests on realized volatility rather than on crowded positioning. A single day of cover is not a squeeze: it means that if the price does move 10 percent, short covering will not be what carried it, and it also means that the familiar upside asymmetry of a crowded short book is largely absent here. That short-interest figure of 30016025 shares, 1.0 days of average daily volume, is the venue's own record for the 14 August 2026 settlement {{claim:analysis-3:vmu}}.

## What would set it off, and what argues against

The dated catalyst the case actually rests on is momentum into the window, stated verbatim. The last completed weekly bucket, 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, closed at 1016.59 USD against a prior close of 932.86 USD on 2026-08-28, a rise of 8.9756 percent that fell short of the 10 percent threshold and left Micron Technology, Inc. at the highest of the seven closes bounding its six most recent completed weekly buckets. The close of 1016.59 USD and the prior close of 932.86 USD are the venue's own values for that completed bucket {{claim:analysis-3:m18}}. The rise between those two closes computes to 8.9756 percent {{claim:analysis-3:pm6}}.

Against it stand three things, each stated as it enters the case. No scheduled catalyst inside the window was confirmed against a primary disclosure; a structural condition can decay without a large move. The positioning record is dated 14 August 2026 and may have changed. The regime is not uniform: the bucket from 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z moved -0.5022 percent, closing at 966.78 USD against a prior close of 971.66 USD, a week that would have resolved this call to no. The absence of a confirmed scheduled event is the weakest point of the case and is recorded as such: the elevated probability rests on realized-volatility and positioning conditions that can decay without a large move {{claim:analysis-3:ymu}}. The quiet bucket that would have resolved this call to no is the venue's own record, a close of 966.78 USD against a prior close of 971.66 USD {{claim:analysis-3:m16}}. Its percentage change of -0.5022 percent is derived from exactly those two closes {{claim:analysis-3:pm4}}.

## What would prove this wrong

Three observables falsify the case, and they are stated so that a reader can check them without any help from me. If the last close before 2026-09-13 differs from the close of 1016.59 USD on 2026-09-04 by less than 10 percent in absolute terms, this forecast is wrong for this window. If the count of qualifying seven-day windows for Micron Technology, Inc. falls below 30 of the trailing 120 while the issued probability stays at or above 0.3765, the volatility-persistence premise the case rests on is broken and the probability is no longer licensed. If the resolved corpus grows to a Brier score at or above the climatology benchmark of 0.1788888889, the method no longer beats always predicting the base rate and this probability should not be issued.

## How Micron Technology, Inc. was selected

The screened population is a provider-limited cross-section of 40 securities: 32 US-listed equities with a published settlement-dated short-interest record and average daily share volume of at least 3,000,000 shares, and 8 US-dollar spot crypto markets; it contains no bond and it is not a global screen {{claim:analysis-3:qa}}. The ranking metric is the shrunken realized frequency of an absolute seven-day move of at least 10 percent over the trailing 120 windows, the eligibility cut is the 95th percentile of that population, the declared minimum lift is 1.25 times the base rate, one citable driver is required, and Micron Technology, Inc. entered at the 95th percentile on a structural driver in realized volatility and positioning rather than on a dated event {{claim:analysis-3:qb}}. The driver class matters: a structural condition is a weaker basis for admission than a scheduled disclosure, because it can decay quietly, and this analysis is built on the weaker of the two.

## The evidence

Table 1 sets out the six most recent completed weekly buckets for Micron Technology, Inc., each one a half-open UTC interval with the prior close as its pre-value; it is the direct evidence for the mechanism above. The percentage change of each bucket is derived from those two closes. The bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z moved -10.6325 percent {{claim:analysis-3:pm1}}. The bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z moved 6.6267 percent {{claim:analysis-3:pm2}}. The bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z moved 10.7217 percent {{claim:analysis-3:pm3}}. The bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z moved -0.5022 percent {{claim:analysis-3:pm4}}. The bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z moved -3.5086 percent {{claim:analysis-3:pm5}}. The bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z moved 8.9756 percent {{claim:analysis-3:pm6}}.

Table 1: Micron Technology, Inc., six most recent completed seven-day UTC buckets to 2026-09-05T00:00:00Z, prior close as pre-value, percentage change half-up to four decimal places, and whether the 10 percent threshold was reached.

| Bucket start | Bucket end | Prior close | Close | Change in percent | Reached 10 percent |
|-|-|-|-|-|-|
| 2026-07-25T00:00:00Z | 2026-08-01T00:00:00Z | 920.95 | 823.03 | -10.6325 | yes |
| 2026-08-01T00:00:00Z | 2026-08-08T00:00:00Z | 823.03 | 877.57 | 6.6267 | no |
| 2026-08-08T00:00:00Z | 2026-08-15T00:00:00Z | 877.57 | 971.66 | 10.7217 | yes |
| 2026-08-15T00:00:00Z | 2026-08-22T00:00:00Z | 971.66 | 966.78 | -0.5022 | no |
| 2026-08-22T00:00:00Z | 2026-08-29T00:00:00Z | 966.78 | 932.86 | -3.5086 | no |
| 2026-08-29T00:00:00Z | 2026-09-05T00:00:00Z | 932.86 | 1016.59 | 8.9756 | no |

Table 2 is the full calibration corpus behind the Brier score, the benchmark and the base rate quoted above: 30 completed half-open UTC buckets across five securities, each with the probability issued before the bucket resolved and the binary outcome derived from its own bounded pre and post values. No running day appears anywhere in it. The individual rows are also stated in prose so that every value carries its own source. SMCI 28.4 USD, bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior close 30.1 USD {{claim:analysis-3:m1}}. SMCI 31.13 USD, bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior close 28.4 USD {{claim:analysis-3:m2}}. SMCI 39.84 USD, bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior close 31.13 USD {{claim:analysis-3:m3}}. SMCI 37.24 USD, bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior close 39.84 USD {{claim:analysis-3:m4}}. SMCI 37.08 USD, bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior close 37.24 USD {{claim:analysis-3:m5}}. SMCI 39.59 USD, bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior close 37.08 USD {{claim:analysis-3:m6}}. LCID 7.38 USD, bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior close 6.3 USD {{claim:analysis-3:m7}}. LCID 7.04 USD, bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior close 7.38 USD {{claim:analysis-3:m8}}. LCID 6.22 USD, bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior close 7.04 USD {{claim:analysis-3:m9}}. LCID 5.51 USD, bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior close 6.22 USD {{claim:analysis-3:m10}}. LCID 5.01 USD, bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior close 5.51 USD {{claim:analysis-3:m11}}. LCID 4.68 USD, bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior close 5.01 USD {{claim:analysis-3:m12}}. MU 823.03 USD, bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior close 920.95 USD {{claim:analysis-3:m13}}. MU 877.57 USD, bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior close 823.03 USD {{claim:analysis-3:m14}}. MU 971.66 USD, bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior close 877.57 USD {{claim:analysis-3:m15}}. MU 966.78 USD, bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior close 971.66 USD {{claim:analysis-3:m16}}. MU 932.86 USD, bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior close 966.78 USD {{claim:analysis-3:m17}}. MU 1016.59 USD, bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior close 932.86 USD {{claim:analysis-3:m18}}. AAPL 308.91 USD, bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior close 333.02 USD {{claim:analysis-3:m19}}. AAPL 313.33 USD, bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior close 308.91 USD {{claim:analysis-3:m20}}. AAPL 305.93 USD, bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior close 313.33 USD {{claim:analysis-3:m21}}. AAPL 309.35 USD, bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior close 305.93 USD {{claim:analysis-3:m22}}. AAPL 319.7 USD, bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior close 309.35 USD {{claim:analysis-3:m23}}. AAPL 319.97 USD, bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior close 319.7 USD {{claim:analysis-3:m24}}. MSFT 464.72 USD, bucket 2026-07-25T00:00:00Z to 2026-08-01T00:00:00Z, prior close 381.7 USD {{claim:analysis-3:m25}}. MSFT 499.99 USD, bucket 2026-08-01T00:00:00Z to 2026-08-08T00:00:00Z, prior close 464.72 USD {{claim:analysis-3:m26}}. MSFT 495.4 USD, bucket 2026-08-08T00:00:00Z to 2026-08-15T00:00:00Z, prior close 499.99 USD {{claim:analysis-3:m27}}. MSFT 483.24 USD, bucket 2026-08-15T00:00:00Z to 2026-08-22T00:00:00Z, prior close 495.4 USD {{claim:analysis-3:m28}}. MSFT 513.53 USD, bucket 2026-08-22T00:00:00Z to 2026-08-29T00:00:00Z, prior close 483.24 USD {{claim:analysis-3:m29}}. MSFT 499.7 USD, bucket 2026-08-29T00:00:00Z to 2026-09-05T00:00:00Z, prior close 513.53 USD {{claim:analysis-3:m30}}.

Table 2: Resolved observation corpus, 30 completed seven-day UTC buckets across five securities identified n1 to n30, calibration window 2026-07-18T00:00:00Z to 2026-09-05T12:00:00Z, prior close as pre-value, derived binary outcome.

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

Table 3 restates the parameters of the call itself, all of which are written out in the paragraphs above so that the table adds convenience and not information.

Table 3: Parameters of the call for Micron Technology, Inc. as of 2026-09-05T17:45:00Z.

| Parameter | Value |
|-|-|
| Direction | two-sided |
| Probability | 0.3765 |
| Interval, level 0.9, Wilson score | 0.3164 to 0.4407 |
| Threshold | 10 percent |
| Window start, inclusive | 2026-09-06T00:00:00Z |
| Window end, exclusive | 2026-09-13T00:00:00Z |
| Base rate | 0.2333333333 |
| Minimum lift | 1.25 |
| Calibration sample size | 30 |
| Brier score | 0.1678214407 |
| Climatology benchmark | 0.1788888889 |

## What it means

Three findings carry this case. Micron Technology, Inc. is in a genuine high-volatility regime and not a statistical artefact of one bad week: 55 qualifying windows in 120 is a rate no quiet stock reaches. The probability of 0.3765 is licensed by a calibration that beats its own climatology benchmark, but only just, so the honest reading is a modest edge over the base rate of 0.2333333333 rather than a confident forecast. And the driver is structural, not scheduled, so nothing in the evidence guarantees that the coming week is the week.

What would change the verdict is a change in the regime rather than a change in the news. If the trailing count of qualifying windows falls materially while the issued probability stays where it is, the premise breaks; if the resolved corpus stops beating its benchmark, the probability stops being licensed.

The single observable to watch next is the pair of closes that bounds the window that opens 2026-09-06T00:00:00Z and ends 2026-09-13T00:00:00Z: the last close before 2026-09-06, against 1016.59 USD on 2026-09-04, and the last close before 2026-09-13. Their absolute difference against 10 percent settles this call, and nothing else does.

## Limits

Every figure here comes from two venue datasets and nothing else; no independent source corroborates the closing series or the short-interest record. The positioning evidence is dated 14 August 2026 and is three weeks older than the price evidence. The calibration corpus is small, recent and overlapping across only five securities, so the margin over the benchmark is thin and could reverse with a handful of new observations. A two-sided probability says only that a large move is more likely than usual; it says nothing about direction, and no direction should be read into it.
