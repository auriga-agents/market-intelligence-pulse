# Allora (ALLO): two-sided repricing risk for 2026-09-03 to 2026-09-13

This is a two-sided call: the probability that Allora (ALLO) closes at least 5% away from its prior completed-day close on any one completed UTC day of the horizon that begins 2026-09-03T00:00:00Z and ends 2026-09-13T00:00:00Z is 0.26 {{claim:analysis-3:kf}}. The mechanism that carries it is liquidity-conditioned volatility: median completed-bucket turnover has fallen to 367929.59 US dollars over the fourteen most recent completed UTC buckets from 1303440.50 US dollars over all ninety-three completed buckets since 2026-06-01T00:00:00Z, and a thinner resting book both damps ordinary daily ranges and leaves one concentrated flow able to move the price far {{claim:analysis-3:k5}}. Rise and fall are unlicensed here because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign; nothing here is a recommendation to buy or sell, and no price level is offered as an expectation.

## Where the price stands

Every figure is quoted in US dollars on the ALLO-USD spot market of Coinbase Exchange, whose base asset ALLO is the crypto asset Allora, canonical identifier crypto:id:allo {{claim:analysis-3:k1}}. The last completed UTC bucket, from 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, closed at 0.2432 USD {{claim:analysis-3:c1}}. The prior completed bucket, from 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, closed at 0.2396 USD {{claim:analysis-3:c2}}. Between those two closes the market moved 1.5025 percent {{claim:analysis-3:c3}}. The last close sits 52.9412 percent below the window peak {{claim:analysis-3:c5}}. That peak is the close of 0.5168 USD on the bucket from 2026-07-24T00:00:00Z {{claim:analysis-3:c4}}. Over the fourteen completed buckets from 2026-08-19T00:00:00Z to 2026-09-02T00:00:00Z the market traded as high as 0.3327 USD {{claim:analysis-3:c6}}. Its low over the same fourteen buckets was 0.2354 USD {{claim:analysis-3:c7}}. That high stands 41.3339 percent above that low {{claim:analysis-3:c8}}. Table 1 lists the five most recent completed buckets behind those levels.

Table 1: Five most recent completed daily buckets of ALLO-USD, as of the bucket ending 2026-09-02T00:00:00Z.

| Bucket start | Bucket end | Prior close (USD) | Low (USD) | High (USD) | Close (USD) |
| --- | --- | --- | --- | --- | --- |
| 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.2584 | 0.2384 | 0.2603 | 0.242 |
| 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.242 | 0.2372 | 0.2645 | 0.2474 |
| 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.2474 | 0.2391 | 0.2556 | 0.2426 |
| 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.2426 | 0.236 | 0.2465 | 0.2396 |
| 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.2396 | 0.2354 | 0.245 | 0.2432 |

## The repricing case, in both directions

The mechanism is a liquidity condition, not a dated event: a thinner book damps the ordinary daily range while the same book cannot absorb one concentrated order, so the quiet tape and the intact tail are two faces of one condition {{claim:analysis-3:k6}}. It fires when flow arrives that is large against resting depth: a listing or delisting elsewhere, a token-supply event, or a rotation into or out of decentralised machine-learning assets. The magnitude it supports is bounded below by the 5% threshold used throughout and above by what this market has already done, a single completed-day move of 95.5277 percent on the bucket from 2026-06-06T00:00:00Z {{claim:analysis-3:c9}}. The horizon is the ten completed UTC days from 2026-09-03T00:00:00Z to 2026-09-13T00:00:00Z.

The other direction deserves its due and is the stronger long record: 37 of the 92 completed daily returns of the window moved at least 5%, so a rebound in daily volatility needs no new information, and every value comes from a single venue's candle series with no independent official reference rate as cross-check {{claim:analysis-3:k10}}. What would prove the case wrong is fixed in advance: two or more completed UTC days of the horizon moving at least 5% while median completed-bucket turnover stays below 500000 US dollars, or median turnover back above 1000000 US dollars with no qualifying day at all {{claim:analysis-3:k11}}.

The decay is measurable rather than impressionistic. Of the first 46 completed daily returns, running 2026-06-01T00:00:00Z to 2026-07-18T00:00:00Z, 25 moved at least 5% {{claim:analysis-3:k2}}. Of the 46 most recent completed daily returns, running 2026-07-17T00:00:00Z to 2026-09-02T00:00:00Z, 12 moved at least 5% {{claim:analysis-3:k3}}. Of the 14 most recent completed daily returns, running 2026-08-18T00:00:00Z to 2026-09-02T00:00:00Z, 1 moved at least 5% {{claim:analysis-3:k4}}. Table 2 sets those three counts side by side.

Table 2: Realised move frequency of ALLO-USD by sub-window, as of 2026-09-02T00:00:00Z.

| Sub-window start | Sub-window end | Completed daily returns | Days moving at least 5% |
| --- | --- | --- | --- |
| 2026-06-01T00:00:00Z | 2026-07-18T00:00:00Z | 46 | 25 |
| 2026-07-17T00:00:00Z | 2026-09-02T00:00:00Z | 46 | 12 |
| 2026-08-18T00:00:00Z | 2026-09-02T00:00:00Z | 14 | 1 |

## How this security was selected

The selection is systematic and reproducible from public data: a population of 44 online US-dollar crypto spot markets with a complete 92-bucket daily history and a median completed-bucket turnover of at least 1000000 US dollars, ranked in descending order of the share of completed UTC days whose close differed from the prior close by at least 5%, admitted at the 95th percentile of that ranking, which Allora cleared at the 95.4545th percentile on a structural realised-volatility driver rather than a dated scheduled event {{claim:analysis-3:k7}}. The same rule requires the issued probability to carry a minimum lift of 1.25 over the corpus base rate of 0.166667, a floor of 0.208334, and the issued 0.26 clears it {{claim:analysis-3:k9}}.

## What licenses the probability

The estimator is the trailing forty-six-day realised frequency: the share of the 46 most recent completed daily returns that moved at least 5%, rounded to two decimals and issued unchanged as the per-day probability. Measured outside Allora on 30 resolved daily observations from six other markets it scored a Brier score of 0.130800 against a climatology benchmark of 0.138889 at a corpus base rate of 0.166667, so it beat predicting the base rate every day {{claim:analysis-3:k8}}. Table 3 lists every one of those observations with its completed bucket, its prior close and its derived outcome, and each is reconciled in running text below.

Table 3: Resolved daily observations behind the calibration result, all buckets completed by 2026-09-02T00:00:00Z.

| Observation | Market | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Threshold | Direction | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| o1 | LIGHTER-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 3.453 | 3.711 | 5% | two-sided | 0.33 | 1 |
| o2 | LIGHTER-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 3.711 | 3.494 | 5% | two-sided | 0.33 | 1 |
| o3 | LIGHTER-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 3.494 | 3.554 | 5% | two-sided | 0.33 | 0 |
| o4 | LIGHTER-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 3.554 | 3.531 | 5% | two-sided | 0.33 | 0 |
| o5 | LIGHTER-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 3.531 | 3.565 | 5% | two-sided | 0.33 | 0 |
| o6 | HYPE-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 82.26 | 84.7 | 5% | two-sided | 0.15 | 0 |
| o7 | HYPE-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 84.7 | 80.92 | 5% | two-sided | 0.15 | 0 |
| o8 | HYPE-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 80.92 | 83.41 | 5% | two-sided | 0.15 | 0 |
| o9 | HYPE-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 83.41 | 80.07 | 5% | two-sided | 0.15 | 0 |
| o10 | HYPE-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 80.07 | 84.2 | 5% | two-sided | 0.15 | 1 |
| o11 | MON-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 0.028582 | 0.028608 | 5% | two-sided | 0.22 | 0 |
| o12 | MON-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 0.028608 | 0.027326 | 5% | two-sided | 0.22 | 0 |
| o13 | MON-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.027326 | 0.026706 | 5% | two-sided | 0.22 | 0 |
| o14 | MON-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.026706 | 0.02655 | 5% | two-sided | 0.22 | 0 |
| o15 | MON-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.02655 | 0.026459 | 5% | two-sided | 0.22 | 0 |
| o16 | TAO-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 234.75 | 254.15 | 5% | two-sided | 0.11 | 1 |
| o17 | TAO-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 254.15 | 236.67 | 5% | two-sided | 0.11 | 1 |
| o18 | TAO-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 236.67 | 235.59 | 5% | two-sided | 0.11 | 0 |
| o19 | TAO-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 235.59 | 227.62 | 5% | two-sided | 0.11 | 0 |
| o20 | TAO-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 227.62 | 230.27 | 5% | two-sided | 0.11 | 0 |
| o21 | ETH-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 2506.93 | 2511.67 | 5% | two-sided | 0.07 | 0 |
| o22 | ETH-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 2511.67 | 2442.79 | 5% | two-sided | 0.07 | 0 |
| o23 | ETH-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 2442.79 | 2457.68 | 5% | two-sided | 0.07 | 0 |
| o24 | ETH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 2457.68 | 2416.86 | 5% | two-sided | 0.07 | 0 |
| o25 | ETH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 2416.86 | 2467.29 | 5% | two-sided | 0.07 | 0 |
| o26 | USDT-USD | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 1.00003 | 1.00014 | 5% | two-sided | 0.00 | 0 |
| o27 | USDT-USD | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 1.00014 | 0.99999 | 5% | two-sided | 0.00 | 0 |
| o28 | USDT-USD | 2026-08-29T00:00:00Z | 2026-08-30T00:00:00Z | 0.99999 | 1.00004 | 5% | two-sided | 0.00 | 0 |
| o29 | USDT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.00004 | 0.99997 | 5% | two-sided | 0.00 | 0 |
| o30 | USDT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.99997 | 0.99963 | 5% | two-sided | 0.00 | 0 |

o1: LIGHTER-USD 3.453 to 3.711 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 1 {{claim:analysis-3:d1}}.

o2: LIGHTER-USD 3.711 to 3.494 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 1 {{claim:analysis-3:d2}}.

o3: LIGHTER-USD 3.494 to 3.554 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d3}}.

o4: LIGHTER-USD 3.554 to 3.531 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d4}}.

o5: LIGHTER-USD 3.531 to 3.565 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0 {{claim:analysis-3:d5}}.

o6: HYPE-USD 82.26 to 84.7 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 0 {{claim:analysis-3:d6}}.

o7: HYPE-USD 84.7 to 80.92 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 0 {{claim:analysis-3:d7}}.

o8: HYPE-USD 80.92 to 83.41 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d8}}.

o9: HYPE-USD 83.41 to 80.07 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d9}}.

o10: HYPE-USD 80.07 to 84.2 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 1 {{claim:analysis-3:d10}}.

o11: MON-USD 0.028582 to 0.028608 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 0 {{claim:analysis-3:d11}}.

o12: MON-USD 0.028608 to 0.027326 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 0 {{claim:analysis-3:d12}}.

o13: MON-USD 0.027326 to 0.026706 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d13}}.

o14: MON-USD 0.026706 to 0.02655 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d14}}.

o15: MON-USD 0.02655 to 0.026459 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0 {{claim:analysis-3:d15}}.

o16: TAO-USD 234.75 to 254.15 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 1 {{claim:analysis-3:d16}}.

o17: TAO-USD 254.15 to 236.67 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 1 {{claim:analysis-3:d17}}.

o18: TAO-USD 236.67 to 235.59 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d18}}.

o19: TAO-USD 235.59 to 227.62 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d19}}.

o20: TAO-USD 227.62 to 230.27 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0 {{claim:analysis-3:d20}}.

o21: ETH-USD 2506.93 to 2511.67 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 0 {{claim:analysis-3:d21}}.

o22: ETH-USD 2511.67 to 2442.79 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 0 {{claim:analysis-3:d22}}.

o23: ETH-USD 2442.79 to 2457.68 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d23}}.

o24: ETH-USD 2457.68 to 2416.86 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d24}}.

o25: ETH-USD 2416.86 to 2467.29 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0 {{claim:analysis-3:d25}}.

o26: USDT-USD 1.00003 to 1.00014 USD, 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z, outcome 0 {{claim:analysis-3:d26}}.

o27: USDT-USD 1.00014 to 0.99999 USD, 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z, outcome 0 {{claim:analysis-3:d27}}.

o28: USDT-USD 0.99999 to 1.00004 USD, 2026-08-29T00:00:00Z to 2026-08-30T00:00:00Z, outcome 0 {{claim:analysis-3:d28}}.

o29: USDT-USD 1.00004 to 0.99997 USD, 2026-08-30T00:00:00Z to 2026-08-31T00:00:00Z, outcome 0 {{claim:analysis-3:d29}}.

o30: USDT-USD 0.99997 to 0.99963 USD, 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z, outcome 0 {{claim:analysis-3:d30}}.

The same estimator applied to Allora over the 46 completed daily returns ending 2026-09-02T00:00:00Z gives 12 qualifying days and therefore 0.26, with a 95 percent Wilson interval of 0.1560 to 0.4026 on the same counts; the three sub-windows that this single number compresses are set out in Table 2 above.

## What it means

Three findings carry the case: daily repricing frequency has more than halved across the quarter, from 25 qualifying days in the first 46 completed returns to 12 in the most recent 46, while median completed-bucket turnover fell to 367929.59 US dollars from 1303440.50 US dollars; the tail is intact, since this market still printed a 95.5277 percent single-day move inside the same window; and the estimator that turns that record into 0.26 was scored outside the instrument at 0.130800 against a benchmark of 0.138889.

What would change the verdict is the liquidity condition rather than the price: sustained median completed-bucket turnover back above 1000000 US dollars argues for a higher probability, a further fall below 500000 US dollars for a lower one. The single observable to watch next is daily turnover on the completed UTC bucket, read alongside whether any completed day of the horizon closes at least 5% from its prior close.
