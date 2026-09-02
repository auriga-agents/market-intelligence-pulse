# Pump.fun (PUMP): how likely is a 5 percent day between 3 and 13 September 2026?

The call is two-sided: probability 0.44 that Pump.fun closes at least 5% away from the prior completed-day close on any completed UTC day of the horizon that begins 2026-09-03T00:00:00Z and ends 2026-09-13T00:00:00Z {{claim:analysis-2:cFO}}. The mechanism carrying it is a reflexive, liquidity-thin order book in which one concentrated flow shock reprices the market by several percent inside a single UTC day {{claim:analysis-2:cME}}. Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign, and nothing here is a recommendation to buy or sell.

## The instrument

The security analysed is Pump.fun, trading as the PUMP-USD spot market on Coinbase Exchange, asset class crypto, crypto asset id pump, canonical id crypto:id:pump, quoted in US dollars {{claim:analysis-2:cIN}}. Every figure is stated in US dollars and every daily observation uses a completed half-open UTC bucket of 86400 seconds.

The last completed daily close was 0.004377 US dollars for the bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z {{claim:analysis-2:cp0901}}, against a prior close of 0.00445 US dollars for the bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z {{claim:analysis-2:cp0831}}, a change of -1.6404 percent {{claim:analysis-2:cmL}}. Median completed-bucket turnover over the calibration window was 2797717.013049 US dollars, so the frequency below is not a thin-market artefact {{claim:analysis-2:cLQ}}.

## The repricing case

The mechanism is order-book reflexivity where displayed depth is small relative to incoming flow: a concentrated order walks the book, the move attracts momentum flow, and the clearing price settles several percent from the prior close before the UTC day ends. The clearest episode of the window ran from a close of 0.003003 US dollars on the bucket beginning 2026-08-19T00:00:00Z {{claim:analysis-2:cp0819}} to 0.003835 US dollars on the next completed bucket {{claim:analysis-2:cp0820}}, a move of 27.7056 percent {{claim:analysis-2:cmB}}. That is the magnitude the mechanism supports, and the 5 percent threshold used here sits far below it.

The condition fires when flow concentrates, and it concentrates in clusters: after a qualifying day another followed on 23 of 40 occasions, a share of 0.575, against 16 of 50 or 0.32 after a quiet day {{claim:analysis-2:cCL}}. That is also the weakness of this entry point, because the horizon opens from a quiet state rather than an active episode {{claim:analysis-2:cST}}.

Both directions get their due, and the submitted direction is two-sided because the evidence supports a magnitude claim and not a sign. Against the case stands the record of quiet days: PUMP-USD stayed inside the 5 percent band on 51 of the 91 completed daily returns, so a strong move is the minority outcome on any single day {{claim:analysis-2:cQU}}. The admitting condition is a volatility extreme and not a dated event, so it can decay with no observable catalyst {{claim:analysis-2:cCD}}. And every level rests on one venue with no independent official reference rate {{claim:analysis-2:cCV}}.

The falsifier is stated in advance: fewer than 2 qualifying completed UTC days across the 10 completed days of the horizon, against the roughly 4.4 that a per-day probability of 0.44 implies, with a lower interval bound of 0.3421 {{claim:analysis-2:cFA}}.

## How this candidate was selected

The population screened was 44 US-dollar crypto spot markets on one venue, online on 2026-09-02, with a complete 92-bucket daily history from 2026-06-01 to 2026-09-01 UTC and median completed-bucket turnover above 1000000 US dollars; it covers no equities and no bonds {{claim:analysis-2:cPO}}. The ranking metric is the share of completed UTC days whose close differs from the previous completed day's close by at least 5 percent, ranked strictly descending, with the admission cut at the 95th percentile {{claim:analysis-2:cMT}}. Pump.fun ranked 2 of 44 at the 97.7273rd percentile, clearing that cut {{claim:analysis-2:cRN}}, on 40 qualifying days out of 91 completed daily returns, a realised share of 0.4396 {{claim:analysis-2:cFQ}}. The admitting driver class is structural: a sustained extreme of realised close-to-close volatility, not a dated scheduled event and not a disclosure {{claim:analysis-2:cDR}}.

The probability floor is a lift rule. Over 30 resolved daily observations the issued probabilities scored a Brier score of 0.1265500 against a climatology benchmark of 0.1388889 at a corpus base rate of 0.166667, so the method beat its own climatology {{claim:analysis-2:cCA}}, and the issued probability of 0.44 is 2.6400 times that base rate, clearing the required minimum lift of 1.25 {{claim:analysis-2:cLF}}. Table 1 states the verdict envelope and Table 2 the resolved corpus.

Table 1: The submitted call for Pump.fun and its calibration envelope, as of 2026-09-02T05:00:00Z.

| Field | Value |
| --- | --- |
| Instrument | Pump.fun (PUMP), crypto:id:pump |
| Venue and quote currency | Coinbase Exchange, USD |
| Direction | two-sided |
| Probability per completed UTC day | 0.44 |
| 95 percent interval | 0.3421 to 0.5419 |
| Threshold | 5 percent absolute close-to-close |
| Horizon start, inclusive | 2026-09-03T00:00:00Z |
| Horizon end, exclusive | 2026-09-13T00:00:00Z |
| Corpus base rate | 0.166667 |
| Minimum lift | 1.25 |
| Brier score | 0.1265500 |
| Climatology benchmark | 0.1388889 |

## The calibration corpus

The corpus holds 30 resolved daily observations from 6 markets of the same population ranked below the admitted set, each contributing its 5 most recent completed UTC buckets. Pump.fun does not appear in it, so the calibration is measured outside the selected instrument. Every observation is a completed half-open UTC day and every outcome is derived from the bounded pre and post values by comparing the absolute change times 100 against the prior close times the 5 percent threshold, equality counting as a hit. Table 2 lists all 30 with bucket start, bucket end and prior close.

Table 2: Resolved daily observations behind the Brier score, each with its bucket start, bucket end and prior close.

| Observation | Market | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Threshold percent | Direction | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| o01 | LIGHTER-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 3.453 | 3.711 | 5 | two-sided | 0.38 | 1 |
| o02 | LIGHTER-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 3.711 | 3.494 | 5 | two-sided | 0.38 | 1 |
| o03 | LIGHTER-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 3.494 | 3.554 | 5 | two-sided | 0.38 | 0 |
| o04 | LIGHTER-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 3.554 | 3.531 | 5 | two-sided | 0.38 | 0 |
| o05 | LIGHTER-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 3.531 | 3.565 | 5 | two-sided | 0.38 | 0 |
| o06 | HYPE-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 82.26 | 84.7 | 5 | two-sided | 0.27 | 0 |
| o07 | HYPE-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 84.7 | 80.92 | 5 | two-sided | 0.27 | 0 |
| o08 | HYPE-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 80.92 | 83.41 | 5 | two-sided | 0.27 | 0 |
| o09 | HYPE-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 83.41 | 80.07 | 5 | two-sided | 0.27 | 0 |
| o10 | HYPE-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 80.07 | 84.2 | 5 | two-sided | 0.27 | 1 |
| o11 | MON-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.028582 | 0.028608 | 5 | two-sided | 0.20 | 0 |
| o12 | MON-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.028608 | 0.027326 | 5 | two-sided | 0.20 | 0 |
| o13 | MON-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.027326 | 0.026706 | 5 | two-sided | 0.20 | 0 |
| o14 | MON-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.026706 | 0.02655 | 5 | two-sided | 0.20 | 0 |
| o15 | MON-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.02655 | 0.026459 | 5 | two-sided | 0.20 | 0 |
| o16 | TAO-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 234.75 | 254.15 | 5 | two-sided | 0.14 | 1 |
| o17 | TAO-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 254.15 | 236.67 | 5 | two-sided | 0.14 | 1 |
| o18 | TAO-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 236.67 | 235.59 | 5 | two-sided | 0.14 | 0 |
| o19 | TAO-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 235.59 | 227.62 | 5 | two-sided | 0.14 | 0 |
| o20 | TAO-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 227.62 | 230.27 | 5 | two-sided | 0.14 | 0 |
| o21 | ETH-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 5 | two-sided | 0.08 | 0 |
| o22 | ETH-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 5 | two-sided | 0.08 | 0 |
| o23 | ETH-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 5 | two-sided | 0.08 | 0 |
| o24 | ETH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 5 | two-sided | 0.08 | 0 |
| o25 | ETH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 5 | two-sided | 0.08 | 0 |
| o26 | USDT-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 1.00003 | 1.00014 | 5 | two-sided | 0.00 | 0 |
| o27 | USDT-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 1.00014 | 0.99999 | 5 | two-sided | 0.00 | 0 |
| o28 | USDT-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.99999 | 1.00004 | 5 | two-sided | 0.00 | 0 |
| o29 | USDT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.00004 | 0.99997 | 5 | two-sided | 0.00 | 0 |
| o30 | USDT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.99997 | 0.99963 | 5 | two-sided | 0.00 | 0 |

Each row of Table 2 is reconciled below, so every derived outcome carries its own source-rooted quantitative claim.

Row o01 outcome 1 {{claim:analysis-2:c01}}. Row o02 outcome 1 {{claim:analysis-2:c02}}. Row o03 outcome 0 {{claim:analysis-2:c03}}. Row o04 outcome 0 {{claim:analysis-2:c04}}. Row o05 outcome 0 {{claim:analysis-2:c05}}. Row o06 outcome 0 {{claim:analysis-2:c06}}. Row o07 outcome 0 {{claim:analysis-2:c07}}. Row o08 outcome 0 {{claim:analysis-2:c08}}. Row o09 outcome 0 {{claim:analysis-2:c09}}. Row o10 outcome 1 {{claim:analysis-2:c10}}.

Row o11 outcome 0 {{claim:analysis-2:c11}}. Row o12 outcome 0 {{claim:analysis-2:c12}}. Row o13 outcome 0 {{claim:analysis-2:c13}}. Row o14 outcome 0 {{claim:analysis-2:c14}}. Row o15 outcome 0 {{claim:analysis-2:c15}}. Row o16 outcome 1 {{claim:analysis-2:c16}}. Row o17 outcome 1 {{claim:analysis-2:c17}}. Row o18 outcome 0 {{claim:analysis-2:c18}}. Row o19 outcome 0 {{claim:analysis-2:c19}}. Row o20 outcome 0 {{claim:analysis-2:c20}}.

Row o21 outcome 0 {{claim:analysis-2:c21}}. Row o22 outcome 0 {{claim:analysis-2:c22}}. Row o23 outcome 0 {{claim:analysis-2:c23}}. Row o24 outcome 0 {{claim:analysis-2:c24}}. Row o25 outcome 0 {{claim:analysis-2:c25}}. Row o26 outcome 0 {{claim:analysis-2:c26}}. Row o27 outcome 0 {{claim:analysis-2:c27}}. Row o28 outcome 0 {{claim:analysis-2:c28}}. Row o29 outcome 0 {{claim:analysis-2:c29}}. Row o30 outcome 0 {{claim:analysis-2:c30}}.

## What it means

Three findings carry the case. Pump.fun repriced by at least 5 percent on 40 of 91 completed days, a frequency 2.6400 times the base rate of its own scored corpus. Those moves cluster, at 0.575 after a qualifying day against 0.32 after a quiet day, and reach 27.7056 percent in a single completed day. And the issuing method beat its climatology at a Brier score of 0.1265500 against 0.1388889.

What would change the verdict is a persistent compression of realised volatility: if turnover thins toward the 1000000 US dollar screening floor while daily ranges narrow, the frequency carrying this probability decays and the call goes stale rather than wrong. A second independent official reference rate would also change how much weight any single level can bear.

The single observable to watch next is the first completed UTC bucket of the horizon, beginning 2026-09-03T00:00:00Z: whether it closes at least 5 percent from the close of 2026-09-02 is the first resolved test, and a quiet start pushes the count toward the falsifier.
