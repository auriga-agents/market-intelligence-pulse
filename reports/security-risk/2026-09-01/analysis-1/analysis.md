# Useless Coin (USELESS): two-sided repricing-risk analysis as of 2026-09-01

Two-sided call: the probability that Useless Coin closes at least 5% away from its prior completed-day close on any single completed UTC day of the horizon that begins 2026-09-03 and ends 2026-09-13 is 0.53 {{claim:analysis-1:cfore}}. Only the size of the move is forecast and never its sign, because rise and fall are unlicensed for this method until a separately reviewed out-of-sample, overlap-corrected directional calibration exists; the threshold that defines the move is an absolute close-to-close change of 5% or more, and the one mechanism carrying the case is a reflexive volume-and-attention loop in a thin, unbacked meme market {{claim:analysis-1:cmech}}.

## The instrument

The security is Useless Coin, ticker USELESS, crypto asset id useless, canonical id crypto:id:useless, asset class crypto, quoted in US dollars on the venue spot market USELESS-USD, which was online and tradable at the analysis instant of 2026-09-02T09:00:00Z {{claim:analysis-1:cid1}}. Every figure below is stated in US dollars or in percent of the stated prior close, and every level is taken from a completed 86400-second UTC bucket, never from a running day.

## Current state

The last completed daily bucket before this analysis started 2026-09-01T00:00:00Z and ended 2026-09-02T00:00:00Z, and it closed at 0.11171 US dollars {{claim:analysis-1:cs1}}. Its pre-value, the close of the bucket that started 2026-08-31T00:00:00Z and ended 2026-09-01T00:00:00Z, was 0.08969 US dollars {{claim:analysis-1:cs2}}. That is a move of 24.55 percent over the last completed bucket {{claim:analysis-1:cs3}}. It followed a move of 31.57 percent over the bucket that started 2026-08-31T00:00:00Z and ended 2026-09-01T00:00:00Z {{claim:analysis-1:cs4}}. Table 1 collects those levels with their exact bucket boundaries.

Table 1: Useless Coin completed daily buckets around the analysis instant, as of 2026-09-02T09:00:00Z.

| Bucket start | Bucket end | Prior close (USD) | Close (USD) | Move (%) |
| --- | --- | --- | --- | --- |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.06817 | 0.08969 | 31.57 |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.08969 | 0.11171 | 24.55 |

## The repricing case

The mechanism is reflexivity in a market with almost no fundamental anchor: an attention shock lifts traded volume, thin resting depth turns that volume into a large close-to-close displacement, and the displacement renews the attention. The two largest recent displacements, 31.57 percent and 24.55 percent, fell exactly on the two largest traded-volume buckets of the window, which is the observable signature of that loop rather than of a news revaluation {{claim:analysis-1:cmech}}. The condition under which it fires is that daily volume stays elevated; the magnitude the mechanism supports is the one the record already shows, daily displacements far beyond 5% and repeatedly beyond 20%, and the horizon is the dated interval 2026-09-03 to 2026-09-13.

Both directions get their due, because the loop is symmetric: the same thin depth that produced the 31.57 percent and 24.55 percent up-buckets produced comparable down-buckets earlier in the window, which is why the call is two-sided and why no price level is implied in either direction. Against the case stands the quiet record: Useless Coin stayed inside the 5% band on 43 of the 91 completed daily returns of the calibration window, the admitting driver is a structural volatility extreme with no dated resolution event, and the whole series comes from one venue with no independent official reference rate {{claim:analysis-1:cquiet}}. The forecast is falsified by five or more consecutive completed UTC buckets inside the 5% band inside the horizon, or by the daily traded volume collapsing back to its pre-shock level while move sizes contract with it {{claim:analysis-1:cfals}}. Table 2 states the case in the same terms.

Table 2: Structure of the repricing case, as of 2026-09-02T09:00:00Z.

| Element | Statement |
| --- | --- |
| Mechanism | Reflexive volume-and-attention loop in a thin, unbacked meme market |
| Condition | Daily traded volume stays at or above the elevated post-shock level |
| Magnitude | Absolute close-to-close daily move of 5% or more, repeatedly beyond 20% in the record |
| Horizon | 2026-09-03T00:00:00Z to 2026-09-13T00:00:00Z, completed UTC days |
| Direction | two-sided; rise and fall unlicensed without a directional calibration |
| Falsifier | Five or more consecutive completed UTC buckets inside the 5% band, or a return to pre-shock daily volume |

## How this candidate was selected

The screened population is 44 online US-dollar crypto spot markets, each with a complete 92-bucket daily history over 2026-06-01 to 2026-09-01 and a median completed-bucket turnover of at least 1,000,000 US dollars. The metric is the share of completed UTC days whose close differs from the prior completed close by at least 5%, the ranking rule is strictly descending in that share, and the admission cut is the 95th percentile of the ranked population; Useless Coin ranks 1 of 44 at the 100th percentile {{claim:analysis-1:csel}}. On the metric itself it produced a qualifying move on 48 of the 91 completed daily returns of that window {{claim:analysis-1:cfreq}}. The issued probability of 0.53 must clear a minimum lift of 1.25 over the derived base rate of 0.166667, which it does with room to spare, and the licence for issuing a probability at all is the calibration result: over 30 resolved daily observations the method scores a Brier score of 0.126550 against a climatology benchmark of 0.138889 {{claim:analysis-1:ccal}}. The driver class that admitted this candidate is structural, a sustained extreme of realised daily volatility relative to the screened population, not a dated scheduled event. Table 3 collects the selection systematics.

Table 3: Selection systematics and forecast envelope, as of 2026-09-02T09:00:00Z.

| Quantity | Value |
| --- | --- |
| Screened population | 44 US-dollar crypto spot markets |
| Rank on the metric | 1 of 44 |
| Percentile | 100 |
| Admission cut | 95th percentile |
| Qualifying days | 48 of 91 |
| Probability | 0.53 |
| 95% interval | 0.4259 to 0.6268 |
| Derived base rate | 0.166667 |
| Minimum lift | 1.25 |
| Brier score | 0.126550 |
| Climatology benchmark | 0.138889 |
| Threshold | 5% |
| Horizon | 2026-09-03T00:00:00Z to 2026-09-13T00:00:00Z |

## The resolved observation corpus

The calibration corpus holds 30 resolved daily observations drawn from six members of the same screened population, spaced across the ranking and deliberately excluding the analysed instrument, so the calibration is measured outside the selected case. Each observation is a completed half-open UTC day; the outcome is derived from the bounded pre and post closes by comparing the absolute change times 100 against the prior close times the 5% threshold, with equality counting as a hit, and never asserted. Table 4 lists every observation with its bucket start, its bucket end, the prior close used as the pre-value, and the derived outcome; the outcome mean over those 30 observations is the base rate of 0.166667.

Table 4: Resolved daily observations behind the calibration result, as of 2026-09-02T09:00:00Z.

| Observation | Market | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Threshold | Direction | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| o1 | LIGHTER-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 3.453 | 3.711 | 5% | two-sided | 0.38 | 1 |
| o2 | LIGHTER-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 3.711 | 3.494 | 5% | two-sided | 0.38 | 1 |
| o3 | LIGHTER-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 3.494 | 3.554 | 5% | two-sided | 0.38 | 0 |
| o4 | LIGHTER-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 3.554 | 3.531 | 5% | two-sided | 0.38 | 0 |
| o5 | LIGHTER-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 3.531 | 3.565 | 5% | two-sided | 0.38 | 0 |
| o6 | HYPE-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 82.26 | 84.7 | 5% | two-sided | 0.27 | 0 |
| o7 | HYPE-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 84.7 | 80.92 | 5% | two-sided | 0.27 | 0 |
| o8 | HYPE-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 80.92 | 83.41 | 5% | two-sided | 0.27 | 0 |
| o9 | HYPE-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 83.41 | 80.07 | 5% | two-sided | 0.27 | 0 |
| o10 | HYPE-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 80.07 | 84.2 | 5% | two-sided | 0.27 | 1 |
| o11 | MON-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.028582 | 0.028608 | 5% | two-sided | 0.20 | 0 |
| o12 | MON-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.028608 | 0.027326 | 5% | two-sided | 0.20 | 0 |
| o13 | MON-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.027326 | 0.026706 | 5% | two-sided | 0.20 | 0 |
| o14 | MON-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.026706 | 0.02655 | 5% | two-sided | 0.20 | 0 |
| o15 | MON-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.02655 | 0.026459 | 5% | two-sided | 0.20 | 0 |
| o16 | TAO-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 234.75 | 254.15 | 5% | two-sided | 0.14 | 1 |
| o17 | TAO-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 254.15 | 236.67 | 5% | two-sided | 0.14 | 1 |
| o18 | TAO-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 236.67 | 235.59 | 5% | two-sided | 0.14 | 0 |
| o19 | TAO-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 235.59 | 227.62 | 5% | two-sided | 0.14 | 0 |
| o20 | TAO-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 227.62 | 230.27 | 5% | two-sided | 0.14 | 0 |
| o21 | ETH-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 5% | two-sided | 0.08 | 0 |
| o22 | ETH-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 5% | two-sided | 0.08 | 0 |
| o23 | ETH-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 5% | two-sided | 0.08 | 0 |
| o24 | ETH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 5% | two-sided | 0.08 | 0 |
| o25 | ETH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 5% | two-sided | 0.08 | 0 |
| o26 | USDT-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 1.00003 | 1.00014 | 5% | two-sided | 0.00 | 0 |
| o27 | USDT-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 1.00014 | 0.99999 | 5% | two-sided | 0.00 | 0 |
| o28 | USDT-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.99999 | 1.00004 | 5% | two-sided | 0.00 | 0 |
| o29 | USDT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.00004 | 0.99997 | 5% | two-sided | 0.00 | 0 |
| o30 | USDT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.99997 | 0.99963 | 5% | two-sided | 0.00 | 0 |

Every row of Table 4 is reconciled below in running text, so each derived outcome also stands on its own source-rooted quantitative claim.

On LIGHTER-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 3.711 US dollars from 3.453 US dollars, outcome 1 {{claim:analysis-1:c1}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 3.494 US dollars from 3.711 US dollars, outcome 1 {{claim:analysis-1:c2}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 3.554 US dollars from 3.494 US dollars, outcome 0 {{claim:analysis-1:c3}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 3.531 US dollars from 3.554 US dollars, outcome 0 {{claim:analysis-1:c4}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 3.565 US dollars from 3.531 US dollars, outcome 0 {{claim:analysis-1:c5}}.

On HYPE-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 84.7 US dollars from 82.26 US dollars, outcome 0 {{claim:analysis-1:c6}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 80.92 US dollars from 84.7 US dollars, outcome 0 {{claim:analysis-1:c7}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 83.41 US dollars from 80.92 US dollars, outcome 0 {{claim:analysis-1:c8}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 80.07 US dollars from 83.41 US dollars, outcome 0 {{claim:analysis-1:c9}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 84.2 US dollars from 80.07 US dollars, outcome 1 {{claim:analysis-1:c10}}.

On MON-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 0.028608 US dollars from 0.028582 US dollars, outcome 0 {{claim:analysis-1:c11}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 0.027326 US dollars from 0.028608 US dollars, outcome 0 {{claim:analysis-1:c12}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 0.026706 US dollars from 0.027326 US dollars, outcome 0 {{claim:analysis-1:c13}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 0.02655 US dollars from 0.026706 US dollars, outcome 0 {{claim:analysis-1:c14}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 0.026459 US dollars from 0.02655 US dollars, outcome 0 {{claim:analysis-1:c15}}.

On TAO-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 254.15 US dollars from 234.75 US dollars, outcome 1 {{claim:analysis-1:c16}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 236.67 US dollars from 254.15 US dollars, outcome 1 {{claim:analysis-1:c17}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 235.59 US dollars from 236.67 US dollars, outcome 0 {{claim:analysis-1:c18}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 227.62 US dollars from 235.59 US dollars, outcome 0 {{claim:analysis-1:c19}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 230.27 US dollars from 227.62 US dollars, outcome 0 {{claim:analysis-1:c20}}.

On ETH-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 2511.67 US dollars from 2506.93 US dollars, outcome 0 {{claim:analysis-1:c21}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 2442.79 US dollars from 2511.67 US dollars, outcome 0 {{claim:analysis-1:c22}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 2457.68 US dollars from 2442.79 US dollars, outcome 0 {{claim:analysis-1:c23}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 2416.86 US dollars from 2457.68 US dollars, outcome 0 {{claim:analysis-1:c24}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 2467.29 US dollars from 2416.86 US dollars, outcome 0 {{claim:analysis-1:c25}}.

On USDT-USD the five most recent completed buckets resolve as follows. Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z closed 1.00014 US dollars from 1.00003 US dollars, outcome 0 {{claim:analysis-1:c26}}. Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z closed 0.99999 US dollars from 1.00014 US dollars, outcome 0 {{claim:analysis-1:c27}}. Bucket 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z closed 1.00004 US dollars from 0.99999 US dollars, outcome 0 {{claim:analysis-1:c28}}. Bucket 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z closed 0.99997 US dollars from 1.00004 US dollars, outcome 0 {{claim:analysis-1:c29}}. Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z closed 0.99963 US dollars from 0.99997 US dollars, outcome 0 {{claim:analysis-1:c30}}.

## What it means

Three findings carry the case. The first is frequency: Useless Coin moved at least 5% on 48 of the 91 completed daily returns of the calibration window, the highest realised frequency in the screened population {{claim:analysis-1:cfreq}}. The second is the shape of the two most recent buckets, a move of 24.55 percent over the bucket that started 2026-09-01T00:00:00Z, on the second-largest traded volume of the window {{claim:analysis-1:cs3}}. The third is that the probability issued on that record is licensed by a Brier score of 0.126550 against a climatology benchmark of 0.138889 {{claim:analysis-1:ccal}}. What would change the verdict is the quiet case, because the same window already contains 43 days inside the band and a run of five consecutive quiet completed buckets, or a return to pre-shock daily volume, retires the loop {{claim:analysis-1:cfals}}. The single observable to watch next is the daily traded volume on the completed UTC bucket, because while it stays at the post-shock level the displacement stays with it and when it falls back the probability of 0.53 should be re-derived rather than carried {{claim:analysis-1:cfore}}.

This analysis is not a recommendation to buy or sell anything, carries no price target, and states no expected direction. It is a magnitude forecast with a stated horizon, a stated threshold and a stated falsifier, resting on one venue's published daily candles.
