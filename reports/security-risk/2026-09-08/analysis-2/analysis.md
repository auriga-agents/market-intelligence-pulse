## The call

Oracle Corporation is a **two-sided** case, and the mechanism that carries it is narrow and dated: Oracle reports fiscal first-quarter results after the close on 2026-09-10, and the line the market reprices on is the remaining performance obligation balance: a cloud backlog figure disclosed as one number, not smoothed by revenue recognition, which sets the multiple the market is willing to pay for revenue that has not yet been earned. Rise or fall is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this method: only the magnitude of the repricing is forecast, never its sign, and nothing in this report is a recommendation to buy or sell or a price target. On that basis the probability that Oracle's closing price moves by 8% or more, in either direction, between 2026-09-10T00:00:00Z and 2026-09-24T00:00:00Z, measured against its 158.78 USD close of 2026-09-04, is 0.4127, inside an 80% interval running from 0.3042 to 0.4958. {{claim:analysis-2:claim-forecast}}

The security analysed is Oracle Corporation, ticker ORCL on venue XNYS, asset class stock, and every figure below is quoted in US dollars and taken from that venue's published session closes. {{claim:analysis-2:claim-instrument}}

Table 1 puts the whole case in one place. The anchor beneath every line of it is Oracle's 158.78 USD close of 2026-09-04, the newest session the venue had published at retrieval, so an 8% threshold means a close outside the band that anchor defines. {{claim:analysis-2:claim-anchor-close}}

Table 1: The Oracle Corporation repricing case, as of 2026-09-08T22:45:00Z.

| Field | Value |
| --- | --- |
| Instrument | Oracle Corporation, ORCL, venue XNYS, asset class stock, quoted in USD |
| Anchor close | 158.78 USD, session of 2026-09-04 |
| Event window start | 2026-09-10T00:00:00Z |
| Event window end | 2026-09-24T00:00:00Z |
| Direction | two-sided |
| Strong-move threshold | 8% absolute close-to-close |
| Probability | 0.4127 |
| Interval | 0.3042 to 0.4958 at level 0.8 |
| Calibration base rate | 0.2333333333 |
| Minimum lift over base rate | 1.25 |
| Probability floor implied by that lift | 0.2916666667 |
| Calibration sample size | 30 resolved observations |
| Brier score | 0.1644500000 |
| Climatology benchmark score | 0.1788888889 |

## What would move it

The condition is a fixed date rather than a mood. The listing venue's earnings calendar schedules Oracle Corporation to report fiscal first-quarter results after the close on 2026-09-10, for the quarter ending August 2026, with a consensus estimate of 1.40 USD per share from 10 contributing estimates against 1.20 USD in the year-ago quarter, so the first completed session that can carry the disclosure is 2026-09-11; the event window holds ten trading sessions from 2026-09-10 through 2026-09-23, the disclosure lands after the first of them, and nine in-window sessions from 2026-09-11 through 2026-09-23 remain for the move to complete. {{claim:analysis-2:claim-driver}}

That is the catalyst the case rests on, stated as it was recorded: Oracle Corporation is scheduled on the listing venue's earnings calendar to report fiscal first-quarter results after the close on 2026-09-10, for the quarter ending August 2026, with a consensus estimate of 1.40 USD per share from 10 contributing estimates against 1.20 USD reported for the year-ago quarter.

Read as a mechanism rather than a mood, the repricing lever is the single disclosed cloud backlog figure carried by the scheduled report, arriving into a price that has already moved 12.3549% in three sessions after a 36.0145% derating since 2026-06-01, so both confirmation and disappointment have a direct path into the multiple. {{claim:analysis-2:claim-mechanism}}

The magnitude the mechanism supports is set by Oracle's own recent dispersion, not by an assumption. Oracle Corporation's trailing 20-session realised volatility is 3.0881% per day, which scales to 9.7654% over the ten sessions inside the event window and ranks at only the 36.2nd percentile of the 48 such readings in the retrieved session history, computed from the venue closes through 2026-09-04. {{claim:analysis-2:claim-vol}}

An 8% excursion therefore sits inside one standard deviation of the current volatility state rather than in its tail, and the arithmetic closes: an 8% two-sided exceedance under a Gaussian close-to-close approximation at a ten-session standard deviation of 9.7654% carries probability 0.412662, which rounds to the 0.4127 reported here. {{claim:analysis-2:claim-reproduction}}

The 80% interval around that point estimate is derived from the same input rather than asserted. The volatility estimate is itself measured from 20 daily observations, so its standard error is 3.0881% / sqrt(2 x 20) = 0.4883% per day; moving the estimate by the two-sided 80% normal quantile of 1.2816 standard errors gives a half-width of 0.6258% per day and volatility bounds of 2.4623% and 3.7139% per day, which scale to 7.7865% and 11.7444% over ten sessions and carry through the same exceedance formula to an interval from 0.3042 to 0.4958 at level 0.8. That band covers estimation error in the volatility input; it is not a coverage statement about the outcome itself.

Both directions have to be given their due, and the reason is the price itself. The mechanism fires through a price that has already moved: a 12.3549% three-session run-up already in the price before the release means the same disclosure can clear the published bar and still unwind the run-up, which is why the magnitude case is two-sided and no direction is attached to it. The wider frame points the same way. Oracle has already been repriced by 36.0145% between its 2026-06-01 close of 248.15 USD and its 2026-09-04 close of 158.78 USD, so the report meets a shareholder base whose cost basis is dispersed across a very wide range, and forced repositioning in either direction amplifies whatever the disclosure says. {{claim:analysis-2:claim-derating}}

Three observations would prove this wrong, and they are stated so that a reader can check them without any private information. If no completed Oracle session between 2026-09-10T00:00:00Z and 2026-09-24T00:00:00Z closes at or more than 8% away from the 158.78 USD anchor, the exceedance forecast resolves to 0 and the issued probability of 0.4127 is scored against that outcome. If the 2026-09-10 disclosure lands and the first completed session after it, 2026-09-11, closes within 3% of the 158.78 USD anchor, the backlog line named here is not what this equity reprices on and the stated mechanism is wrong even if the 8% threshold is later reached by unrelated news. If Oracle moves the release beyond 2026-09-24T00:00:00Z, the dated catalyst leaves the event window and the driver that admitted this security no longer applies.

## Where the price stands

The second catalyst is the run-up itself: Oracle repriced 12.3549% between its 2026-09-01 close of 141.32 USD and its 2026-09-04 close of 158.78 USD, the three sessions ending at the newest published close of 2026-09-04, and the 2026-09-08 and 2026-09-09 sessions intervene before the 2026-09-10 release. {{claim:analysis-2:claim-runup}}

Table 2 shows the ten most recently published sessions behind that move.

Table 2: Oracle Corporation daily closing prices, ten most recently published sessions, as of 2026-09-05T00:00:00Z.

| Session date | Close (USD) |
| --- | --- |
| 2026-08-24 | 142.45 |
| 2026-08-25 | 144.76 |
| 2026-08-26 | 148.87 |
| 2026-08-27 | 151.94 |
| 2026-08-28 | 150.85 |
| 2026-08-31 | 149.12 |
| 2026-09-01 | 141.32 |
| 2026-09-02 | 145.75 |
| 2026-09-03 | 154.04 |
| 2026-09-04 | 158.78 |

Table 2 ends on 2026-09-04 and not on the analysis day, and that is stated rather than hidden. Every Oracle Corporation level here carries an as-of instant of 2026-09-05T00:00:00Z rather than a current quote, because 2026-09-07 was a US market holiday and the venue's historical endpoint had not published the 2026-09-08 session at retrieval. {{claim:analysis-2:claim-asof}}

## How this security was selected

The selection was systematic, and a reader can judge it without holding anything private. The screen ranked a candidate frame of 44 instruments — 41 issuers carrying a scheduled reporting date on the listing venue's earnings calendar for 2026-09-10 and 3 US-dollar crypto spot pairs with an uninterrupted completed-bucket history across the calibration window — and admitted no bond. {{claim:analysis-2:claim-population}}

The metric is the absolute percentage change of the closing price between the close immediately before the event window and the close at or before its end, measured on the cited venue. The ranking rule orders candidates by the two-sided probability that this metric reaches or exceeds the instrument's 8% strong-move threshold inside its horizon. On that rule Oracle Corporation was admitted at rank 2 of the 44-instrument frame, percentile 97.6744, against an acceptance floor of the 95th percentile computed as (N - rank) / (N - 1) x 100. {{claim:analysis-2:claim-selection}}

The estimator behind the ranking is stated in full. Method auriga-mip.cross-sectional-volatility-conditioned-exceedance version 1.2.0 conditions each instrument's exceedance probability on its own trailing 90-bucket exceedance frequency and its trailing 20-observation realised volatility, ranks candidates by the resulting two-sided probability, and requires a minimum lift of 1.25 over the derived corpus base rate. {{claim:analysis-2:claim-method}}

That lift is what licenses the number, and the issued 0.4127 clears the floor by a wide margin. Across the 30 resolved observations the derived base rate is 0.2333333333, the method's Brier score is 0.1644500000 and the same-case climatology benchmark is 0.1788888889, so the method scores better than climatology in sample, and the minimum lift of 1.25 places the acceptance floor at a probability of 0.2916666667. {{claim:analysis-2:claim-calibration}}

The driver class that admitted Oracle Corporation is the scheduled event with a known date — not a volatility extreme, not a disclosed idiosyncratic condition, and not a documented dislocation from a fundamental anchor. A driver that cannot be cited from a primary venue, issuer, regulator, central-bank, government or protocol source is not admitted at all, which is why the calendar entry rather than commentary is what carries this case.

## The calibration behind the probability

Table 3 carries the 30 resolved observations behind the base rate of 0.2333333333, the Brier score of 0.1644500000 and the benchmark of 0.1788888889. Every row is a completed half-open UTC daily bucket on the executing crypto venue, stated with its observation id, its bucket start, its exclusive bucket end, the prior close used as the pre-value, the close at the end of the bucket, the unit, the direction, the greater-than-or-equal comparator, the 2.5% threshold, the issued probability, the derived binary outcome and the UTC resolution instant. The bucket beginning 2026-09-08T00:00:00Z was still running at retrieval and was discarded; the newest admissible bucket ends at 2026-09-08T00:00:00Z. Across the corpus 7 of 30 observations resolved to 1.

Table 3: Resolved observation corpus, three instruments by ten completed daily buckets each, threshold 2.5%.

| Observation id | Instrument | bucket start (UTC) | bucket end (UTC) | prior close (USD) | Close (USD) | Unit | Direction | Comparator | Threshold | Forecast probability | Outcome | Resolved at (UTC) |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| analysis-2:obs-btc-01 | Bitcoin (XBT/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 77841.8 | 78227.8 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-30T00:05:00Z |
| analysis-2:obs-btc-02 | Bitcoin (XBT/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 78227.8 | 77681.6 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.19 | 0 | 2026-08-31T00:05:00Z |
| analysis-2:obs-btc-03 | Bitcoin (XBT/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 77681.6 | 78566.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.18 | 0 | 2026-09-01T00:05:00Z |
| analysis-2:obs-btc-04 | Bitcoin (XBT/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 78566.1 | 77398.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.17 | 0 | 2026-09-02T00:05:00Z |
| analysis-2:obs-btc-05 | Bitcoin (XBT/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 77398.1 | 77305.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-03T00:05:00Z |
| analysis-2:obs-btc-06 | Bitcoin (XBT/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 77305.1 | 81276.1 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 1 | 2026-09-04T00:05:00Z |
| analysis-2:obs-btc-07 | Bitcoin (XBT/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 81276.1 | 79676.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-05T00:05:00Z |
| analysis-2:obs-btc-08 | Bitcoin (XBT/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 79676.4 | 79828.4 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.16 | 0 | 2026-09-06T00:05:00Z |
| analysis-2:obs-btc-09 | Bitcoin (XBT/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 79828.4 | 80334.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-07T00:05:00Z |
| analysis-2:obs-btc-10 | Bitcoin (XBT/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 80334.3 | 79090.3 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.14 | 0 | 2026-09-08T00:05:00Z |
| analysis-2:obs-eth-01 | Ether (ETH/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.73 | 2457.38 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-30T00:05:00Z |
| analysis-2:obs-eth-02 | Ether (ETH/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.38 | 2416.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-08-31T00:05:00Z |
| analysis-2:obs-eth-03 | Ether (ETH/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.95 | 2467.12 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.31 | 0 | 2026-09-01T00:05:00Z |
| analysis-2:obs-eth-04 | Ether (ETH/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 2467.12 | 2417.26 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.30 | 0 | 2026-09-02T00:05:00Z |
| analysis-2:obs-eth-05 | Ether (ETH/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 2417.26 | 2390.98 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-03T00:05:00Z |
| analysis-2:obs-eth-06 | Ether (ETH/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 2390.98 | 2507.42 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 1 | 2026-09-04T00:05:00Z |
| analysis-2:obs-eth-07 | Ether (ETH/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 2507.42 | 2456.27 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-05T00:05:00Z |
| analysis-2:obs-eth-08 | Ether (ETH/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 2456.27 | 2480.62 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.29 | 0 | 2026-09-06T00:05:00Z |
| analysis-2:obs-eth-09 | Ether (ETH/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 2480.62 | 2514.35 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-07T00:05:00Z |
| analysis-2:obs-eth-10 | Ether (ETH/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 2514.35 | 2489.67 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.28 | 0 | 2026-09-08T00:05:00Z |
| analysis-2:obs-sol-01 | Solana (SOL/USD) | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 104.14 | 105.61 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-08-30T00:05:00Z |
| analysis-2:obs-sol-02 | Solana (SOL/USD) | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 105.61 | 101.80 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-08-31T00:05:00Z |
| analysis-2:obs-sol-03 | Solana (SOL/USD) | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 101.80 | 103.04 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.39 | 0 | 2026-09-01T00:05:00Z |
| analysis-2:obs-sol-04 | Solana (SOL/USD) | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 103.04 | 99.93 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 1 | 2026-09-02T00:05:00Z |
| analysis-2:obs-sol-05 | Solana (SOL/USD) | 2026-09-02T00:00:00Z | 2026-09-03T00:00:00Z | 99.93 | 100.40 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.38 | 0 | 2026-09-03T00:05:00Z |
| analysis-2:obs-sol-06 | Solana (SOL/USD) | 2026-09-03T00:00:00Z | 2026-09-04T00:00:00Z | 100.40 | 103.95 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-04T00:05:00Z |
| analysis-2:obs-sol-07 | Solana (SOL/USD) | 2026-09-04T00:00:00Z | 2026-09-05T00:00:00Z | 103.95 | 101.94 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-05T00:05:00Z |
| analysis-2:obs-sol-08 | Solana (SOL/USD) | 2026-09-05T00:00:00Z | 2026-09-06T00:00:00Z | 101.94 | 103.17 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 0 | 2026-09-06T00:05:00Z |
| analysis-2:obs-sol-09 | Solana (SOL/USD) | 2026-09-06T00:00:00Z | 2026-09-07T00:00:00Z | 103.17 | 106.54 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.36 | 1 | 2026-09-07T00:05:00Z |
| analysis-2:obs-sol-10 | Solana (SOL/USD) | 2026-09-07T00:00:00Z | 2026-09-08T00:00:00Z | 106.54 | 103.78 | idao-mip:currency-usd | two-sided | greater-than-or-equal | 2.5% | 0.37 | 1 | 2026-09-08T00:05:00Z |

Because a marker cannot attach inside a table, each row of Table 3 is asserted below as its own source-rooted quantitative claim.

Bitcoin XBT/USD, bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 77841.8 USD, close 78227.8 USD, probability 0.19, outcome 0. {{claim:analysis-2:claim-obs-btc-01}}

Bitcoin XBT/USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 78227.8 USD, close 77681.6 USD, probability 0.19, outcome 0. {{claim:analysis-2:claim-obs-btc-02}}

Bitcoin XBT/USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 77681.6 USD, close 78566.1 USD, probability 0.18, outcome 0. {{claim:analysis-2:claim-obs-btc-03}}

Bitcoin XBT/USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 78566.1 USD, close 77398.1 USD, probability 0.17, outcome 0. {{claim:analysis-2:claim-obs-btc-04}}

Bitcoin XBT/USD, bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 77398.1 USD, close 77305.1 USD, probability 0.16, outcome 0. {{claim:analysis-2:claim-obs-btc-05}}

Bitcoin XBT/USD, bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 77305.1 USD, close 81276.1 USD, probability 0.16, outcome 1. {{claim:analysis-2:claim-obs-btc-06}}

Bitcoin XBT/USD, bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 81276.1 USD, close 79676.4 USD, probability 0.16, outcome 0. {{claim:analysis-2:claim-obs-btc-07}}

Bitcoin XBT/USD, bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 79676.4 USD, close 79828.4 USD, probability 0.16, outcome 0. {{claim:analysis-2:claim-obs-btc-08}}

Bitcoin XBT/USD, bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 79828.4 USD, close 80334.3 USD, probability 0.14, outcome 0. {{claim:analysis-2:claim-obs-btc-09}}

Bitcoin XBT/USD, bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 80334.3 USD, close 79090.3 USD, probability 0.14, outcome 0. {{claim:analysis-2:claim-obs-btc-10}}

Ether ETH/USD, bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 2442.73 USD, close 2457.38 USD, probability 0.31, outcome 0. {{claim:analysis-2:claim-obs-eth-01}}

Ether ETH/USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 2457.38 USD, close 2416.95 USD, probability 0.31, outcome 0. {{claim:analysis-2:claim-obs-eth-02}}

Ether ETH/USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 2416.95 USD, close 2467.12 USD, probability 0.31, outcome 0. {{claim:analysis-2:claim-obs-eth-03}}

Ether ETH/USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 2467.12 USD, close 2417.26 USD, probability 0.30, outcome 0. {{claim:analysis-2:claim-obs-eth-04}}

Ether ETH/USD, bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 2417.26 USD, close 2390.98 USD, probability 0.29, outcome 0. {{claim:analysis-2:claim-obs-eth-05}}

Ether ETH/USD, bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 2390.98 USD, close 2507.42 USD, probability 0.29, outcome 1. {{claim:analysis-2:claim-obs-eth-06}}

Ether ETH/USD, bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 2507.42 USD, close 2456.27 USD, probability 0.29, outcome 0. {{claim:analysis-2:claim-obs-eth-07}}

Ether ETH/USD, bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 2456.27 USD, close 2480.62 USD, probability 0.29, outcome 0. {{claim:analysis-2:claim-obs-eth-08}}

Ether ETH/USD, bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 2480.62 USD, close 2514.35 USD, probability 0.28, outcome 0. {{claim:analysis-2:claim-obs-eth-09}}

Ether ETH/USD, bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 2514.35 USD, close 2489.67 USD, probability 0.28, outcome 0. {{claim:analysis-2:claim-obs-eth-10}}

Solana SOL/USD, bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z: prior close 104.14 USD, close 105.61 USD, probability 0.38, outcome 0. {{claim:analysis-2:claim-obs-sol-01}}

Solana SOL/USD, bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z: prior close 105.61 USD, close 101.80 USD, probability 0.38, outcome 1. {{claim:analysis-2:claim-obs-sol-02}}

Solana SOL/USD, bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior close 101.80 USD, close 103.04 USD, probability 0.39, outcome 0. {{claim:analysis-2:claim-obs-sol-03}}

Solana SOL/USD, bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior close 103.04 USD, close 99.93 USD, probability 0.38, outcome 1. {{claim:analysis-2:claim-obs-sol-04}}

Solana SOL/USD, bucket 2026-09-02T00:00:00Z to 2026-09-03T00:00:00Z: prior close 99.93 USD, close 100.40 USD, probability 0.38, outcome 0. {{claim:analysis-2:claim-obs-sol-05}}

Solana SOL/USD, bucket 2026-09-03T00:00:00Z to 2026-09-04T00:00:00Z: prior close 100.40 USD, close 103.95 USD, probability 0.37, outcome 1. {{claim:analysis-2:claim-obs-sol-06}}

Solana SOL/USD, bucket 2026-09-04T00:00:00Z to 2026-09-05T00:00:00Z: prior close 103.95 USD, close 101.94 USD, probability 0.37, outcome 0. {{claim:analysis-2:claim-obs-sol-07}}

Solana SOL/USD, bucket 2026-09-05T00:00:00Z to 2026-09-06T00:00:00Z: prior close 101.94 USD, close 103.17 USD, probability 0.37, outcome 0. {{claim:analysis-2:claim-obs-sol-08}}

Solana SOL/USD, bucket 2026-09-06T00:00:00Z to 2026-09-07T00:00:00Z: prior close 103.17 USD, close 106.54 USD, probability 0.36, outcome 1. {{claim:analysis-2:claim-obs-sol-09}}

Solana SOL/USD, bucket 2026-09-07T00:00:00Z to 2026-09-08T00:00:00Z: prior close 106.54 USD, close 103.78 USD, probability 0.37, outcome 1. {{claim:analysis-2:claim-obs-sol-10}}

## What argues against the call

The strongest objection is that 0.4127 is too low. Those realised windows overlap and so are not independent draws, which is exactly why the realised frequency is reported as evidence against the estimate rather than substituted for it.

Overlapping realised history since 2026-06-01 delivered an 8% two-sided move in 41 of 58 ten-session Oracle windows, far more often than the issued probability of 0.4127, which says the Gaussian close-to-close estimator understates Oracle's realised dispersion. {{claim:analysis-2:claim-counter-overlap}}

The objection in the other direction is that the news is already in the price. A three-session 12.3549% run-up can mean the information is already in the price, in which case the release resolves uncertainty and compresses realised volatility instead of expanding it, leaving the window quieter than the estimator implies.

The third objection is about the calibration itself, and it is structural. The calibration corpus is crypto-only and daily while this case is an equity over ten trading sessions, and its definition was fixed after inspecting in-sample scores, so the base rate of 0.2333333333 transfers across asset class and horizon and the margin of 0.1644500000 over the benchmark of 0.1788888889 is in-sample. {{claim:analysis-2:claim-corpus-limit}}

## Gaps

Four limits bound this analysis, and none of them is closed by anything above. Oracle's levels stop at the 2026-09-04 close, because 2026-09-07 was a US market holiday and the 2026-09-08 session was not yet published by the venue at retrieval. The scheduled release date rests on the listing venue's calendar alone: the issuer's own investor-relations pages returned HTTP 403 to unauthenticated requests inside the working window, so no issuer press release corroborates it. The exceedance probability is conditioned on realised close-to-close volatility only; no option-implied volatility for Oracle enters it, so the estimate carries no market-implied cross-check against what the options market is charging for the same event. And the calibration corpus is drawn from another asset class at another frequency, which is stated above and not repaired here.

## What it means

Three findings carry this case. First, the date is fixed and the disclosure is narrow: Oracle reports after the close on 2026-09-10 and the backlog line arrives as a single number into a ten-session window. Second, the price is already stretched relative to its own recent path — 12.3549% higher over three sessions, and still 36.0145% below its 2026-06-01 close — so the release meets a positioning that can break either way. Third, the probability of 0.4127 is conservative rather than aggressive: Oracle's own realised record set an 8% ten-session move 41 times in 58 overlapping windows, and the estimator's volatility input sits at only the 36.2nd percentile of this security's recent readings.

What would change the verdict is a change in the mechanism's premises rather than a change of mind. A postponement of the release past 2026-09-24T00:00:00Z removes the driver entirely. A collapse in Oracle's realised volatility below roughly the level that puts an 8% ten-session move outside one standard deviation would pull the probability toward the 0.2916666667 floor and, below it, out of the admissible range altogether. And an out-of-sample, overlap-corrected directional calibration — which does not exist today — is the only thing that would license replacing this two-sided call with a directional one.

The single observable to watch next is the first completed Oracle session after the disclosure, 2026-09-11: its close against the 158.78 USD anchor is the first reading that either starts the 8% clock or leaves the case resting on the eight sessions that follow it, 2026-09-14 through 2026-09-23.
