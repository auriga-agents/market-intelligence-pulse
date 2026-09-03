# Security-risk screening: selection for 2026-09-03

Slot 1: direction two-sided, probability 0.49, horizon 2026-09-04T00:00:00Z to 2026-09-14T00:00:00Z, threshold 5 percent (5%). The call is that Sandisk Corporation (SNDK) closes at least 5 percent (5%) from its prior close, in either direction, on any completed daily bucket of that dated horizon. {{claim:screening:cf1}} Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Sandisk Corporation (SNDK), canonical id stock:ticker:XNAS:SNDK, asset class stock, quoted in USD, admitted on a structural driver: it ranks 1 of 143 at the 99.3007 percentile of realised close-to-close move frequency in the screened population, with 39 qualifying buckets out of 65, against a corpus base rate of 0.166667. Against it stands the record of quiet buckets in the same window. {{claim:screening:cx1}}

Slot 2: direction two-sided, probability 0.47, horizon 2026-09-04T00:00:00Z to 2026-09-14T00:00:00Z, threshold 5 percent (5%). The call is that Useless Coin (USELESS) closes at least 5 percent (5%) from its prior close, in either direction, on any completed daily bucket of that dated horizon. {{claim:screening:cf2}} Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Useless Coin (USELESS), canonical id crypto:id:useless, asset class crypto, quoted in USD, admitted on a structural driver: it ranks 2 of 143 at the 98.6014 percentile of realised close-to-close move frequency in the screened population, with 50 qualifying buckets out of 93, against a corpus base rate of 0.166667. Against it stands the record of quiet buckets in the same window. {{claim:screening:cx2}}

Slot 3: direction two-sided, probability 0.43, horizon 2026-09-04T00:00:00Z to 2026-09-14T00:00:00Z, threshold 5 percent (5%). The call is that Lumentum Holdings Inc. (LITE) closes at least 5 percent (5%) from its prior close, in either direction, on any completed daily bucket of that dated horizon. {{claim:screening:cf3}} Rise and fall are unlicensed for this product because no out-of-sample, overlap-corrected directional calibration exists, so only the size of the move is forecast and never its sign. The instrument is Lumentum Holdings Inc. (LITE), canonical id stock:ticker:XNAS:LITE, asset class stock, quoted in USD, admitted on a structural driver: it ranks 3 of 143 at the 97.9021 percentile of realised close-to-close move frequency in the screened population, with 34 qualifying buckets out of 65, against a corpus base rate of 0.166667. Against it stands the record of quiet buckets in the same window. {{claim:screening:cx3}}

## Selection systematics

The screen ranked 143 instruments across two asset classes on one published metric: the share of completed daily buckets whose close differed from the previous completed close by at least 5 percent in either direction, measured over the calibration window from 2026-06-01T00:00:00Z to 2026-09-03T00:00:00Z. The population was 100 Nasdaq-100 equity constituents quoted in US dollars and 43 Coinbase Exchange US-dollar crypto spot markets, each carrying a complete daily history over that window, and for the crypto leg a median completed-bucket turnover of at least 1,000,000 US dollars. {{claim:screening:cpop}}

Ranking is strictly descending in that share, ties broken by instrument identifier. The cut is the 95th percentile of the ranked population, and every admitted candidate must carry an issued probability of at least 1.25 times the derived corpus base rate of 0.166667, a floor of 0.208334. The issued probability is not the raw frequency: it is that frequency shrunk toward the population climatology of 0.146871 with a prior weight of 20 buckets, which is the estimator that was scored. Over 30 resolved observations drawn from instruments outside the selected set, and issued from a period that ended before those observations began, the method scored a Brier score of 0.112725 against a climatology benchmark of 0.138889, so it improved on simply predicting the base rate. {{claim:screening:cmeth}}

Admissible drivers are a dated scheduled event, a structural condition such as an extreme in realised or implied volatility, positioning, funding or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor. All three selections rest on the structural class: a sustained extreme of realised daily volatility relative to the screened population. Table 1 lists the selections, Table 2 the resolved observation corpus and Table 3 the near misses immediately below the admitted three.

Table 1: Selected securities, horizon and forecast envelope.

| Slot | Rank | Security | Canonical id | Asset class | Percentile | Qualifying buckets | Completed buckets | Probability | 95% interval | Base rate | Threshold | Horizon start | Horizon end |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | 1 | Sandisk Corporation (SNDK) | stock:ticker:XNAS:SNDK | stock | 99.3007 | 39 | 65 | 0.49 | [0.4786, 0.7103] | 0.166667 | 5% | 2026-09-04T00:00:00Z | 2026-09-14T00:00:00Z |
| 2 | 2 | Useless Coin (USELESS) | crypto:id:useless | crypto | 98.6014 | 50 | 93 | 0.47 | [0.4368, 0.6355] | 0.166667 | 5% | 2026-09-04T00:00:00Z | 2026-09-14T00:00:00Z |
| 3 | 3 | Lumentum Holdings Inc. (LITE) | stock:ticker:XNAS:LITE | stock | 97.9021 | 34 | 65 | 0.43 | [0.4038, 0.6398] | 0.166667 | 5% | 2026-09-04T00:00:00Z | 2026-09-14T00:00:00Z |

Table 1 states each slot with its rank, percentile and issued probability. The interval is a 95 percent Wilson interval on that instrument's own realised qualifying-bucket counts, so it measures the sampling uncertainty in the realised frequency; the issued probability is the shrunk estimate and lies inside that interval in every slot. Every selection is two-sided over a ten-day horizon at a 5 percent threshold; none is a direction call and none carries a price target.

## Resolved observation corpus

The calibration corpus holds 30 resolved daily observations from 10 population members, one drawn from the middle of each decile of a ranking computed only on data before 2026-08-14T00:00:00Z, each contributing its 3 most recent completed buckets from the period that followed. The issued probabilities were therefore fixed before any scored observation occurred, and none of the three selected instruments appears in the corpus, so the calibration result is measured out of sample in both instrument and time. Every observation is a completed bucket: bucket start, exclusive bucket end and the prior close used as the pre-value all appear in Table 2, and the outcome is derived from those values rather than asserted. The mean derived outcome over the corpus is the base rate of 0.166667, and 5 of 30 observations resolved to 1.

Table 2: Resolved daily observations behind the calibration result.

| Observation | Instrument | Bucket start | Bucket end | Prior close (USD) | Close (USD) | Threshold | Direction | Issued probability | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| o1 | ARM | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 255.21 | 239.05 | 5% | two-sided | 0.3512 | 1 |
| o2 | ARM | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 239.05 | 241.91 | 5% | two-sided | 0.3512 | 0 |
| o3 | ARM | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 241.91 | 234.82 | 5% | two-sided | 0.3512 | 0 |
| o4 | MSTR | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 137.40 | 127.31 | 5% | two-sided | 0.2949 | 1 |
| o5 | MSTR | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 127.31 | 132.94 | 5% | two-sided | 0.2949 | 0 |
| o6 | MSTR | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 132.94 | 124.88 | 5% | two-sided | 0.2949 | 1 |
| o7 | WDAY | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 193.57 | 204.72 | 5% | two-sided | 0.2104 | 1 |
| o8 | WDAY | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 204.72 | 197.45 | 5% | two-sided | 0.2104 | 0 |
| o9 | WDAY | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 197.45 | 198.38 | 5% | two-sided | 0.2104 | 0 |
| o10 | BCH-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 247.31 | 243.3 | 5% | two-sided | 0.1499 | 0 |
| o11 | BCH-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 243.3 | 247.18 | 5% | two-sided | 0.1499 | 0 |
| o12 | BCH-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 247.18 | 245.91 | 5% | two-sided | 0.1499 | 0 |
| o13 | TSLA | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 354.81 | 348.75 | 5% | two-sided | 0.1259 | 0 |
| o14 | TSLA | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 348.75 | 367.95 | 5% | two-sided | 0.1259 | 1 |
| o15 | TSLA | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 367.95 | 356.09 | 5% | two-sided | 0.1259 | 0 |
| o16 | DOT-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 0.8459 | 0.8196 | 5% | two-sided | 0.0853 | 0 |
| o17 | DOT-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 0.8196 | 0.8401 | 5% | two-sided | 0.0853 | 0 |
| o18 | DOT-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 0.8401 | 0.8713 | 5% | two-sided | 0.0853 | 0 |
| o19 | XRP-USD | 2026-08-30T00:00:00Z | 2026-08-31T00:00:00Z | 1.3966 | 1.3575 | 5% | two-sided | 0.0638 | 0 |
| o20 | XRP-USD | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 1.3575 | 1.3797 | 5% | two-sided | 0.0638 | 0 |
| o21 | XRP-USD | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 1.3797 | 1.3513 | 5% | two-sided | 0.0638 | 0 |
| o22 | AMZN | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 256.26 | 266.43 | 5% | two-sided | 0.0555 | 0 |
| o23 | AMZN | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 266.43 | 259.77 | 5% | two-sided | 0.0555 | 0 |
| o24 | AMZN | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 259.77 | 254.92 | 5% | two-sided | 0.0555 | 0 |
| o25 | ROP | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 422.69 | 426.20 | 5% | two-sided | 0.0555 | 0 |
| o26 | ROP | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 426.20 | 424.64 | 5% | two-sided | 0.0555 | 0 |
| o27 | ROP | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 424.64 | 418.31 | 5% | two-sided | 0.0555 | 0 |
| o28 | MNST | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 46.70 | 46.86 | 5% | two-sided | 0.0414 | 0 |
| o29 | MNST | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 46.86 | 45.92 | 5% | two-sided | 0.0414 | 0 |
| o30 | MNST | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 45.92 | 44.99 | 5% | two-sided | 0.0414 | 0 |

Every Table 2 row is bound to its own source-rooted quantitative claim, so each derived outcome also stands in running text.

- Observation o1: ARM moved from 255.21 USD to 239.05 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 1. {{claim:screening:c1}}
- Observation o2: ARM moved from 239.05 USD to 241.91 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c2}}
- Observation o3: ARM moved from 241.91 USD to 234.82 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c3}}
- Observation o4: MSTR moved from 137.40 USD to 127.31 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 1. {{claim:screening:c4}}
- Observation o5: MSTR moved from 127.31 USD to 132.94 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c5}}
- Observation o6: MSTR moved from 132.94 USD to 124.88 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 1. {{claim:screening:c6}}
- Observation o7: WDAY moved from 193.57 USD to 204.72 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 1. {{claim:screening:c7}}
- Observation o8: WDAY moved from 204.72 USD to 197.45 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c8}}
- Observation o9: WDAY moved from 197.45 USD to 198.38 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c9}}
- Observation o10: BCH-USD moved from 247.31 USD to 243.3 USD over the bucket beginning 2026-08-30T00:00:00Z, so its derived outcome is 0. {{claim:screening:c10}}
- Observation o11: BCH-USD moved from 243.3 USD to 247.18 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c11}}
- Observation o12: BCH-USD moved from 247.18 USD to 245.91 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c12}}
- Observation o13: TSLA moved from 354.81 USD to 348.75 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 0. {{claim:screening:c13}}
- Observation o14: TSLA moved from 348.75 USD to 367.95 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 1. {{claim:screening:c14}}
- Observation o15: TSLA moved from 367.95 USD to 356.09 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c15}}
- Observation o16: DOT-USD moved from 0.8459 USD to 0.8196 USD over the bucket beginning 2026-08-30T00:00:00Z, so its derived outcome is 0. {{claim:screening:c16}}
- Observation o17: DOT-USD moved from 0.8196 USD to 0.8401 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c17}}
- Observation o18: DOT-USD moved from 0.8401 USD to 0.8713 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c18}}
- Observation o19: XRP-USD moved from 1.3966 USD to 1.3575 USD over the bucket beginning 2026-08-30T00:00:00Z, so its derived outcome is 0. {{claim:screening:c19}}
- Observation o20: XRP-USD moved from 1.3575 USD to 1.3797 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c20}}
- Observation o21: XRP-USD moved from 1.3797 USD to 1.3513 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c21}}
- Observation o22: AMZN moved from 256.26 USD to 266.43 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 0. {{claim:screening:c22}}
- Observation o23: AMZN moved from 266.43 USD to 259.77 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c23}}
- Observation o24: AMZN moved from 259.77 USD to 254.92 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c24}}
- Observation o25: ROP moved from 422.69 USD to 426.20 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 0. {{claim:screening:c25}}
- Observation o26: ROP moved from 426.20 USD to 424.64 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c26}}
- Observation o27: ROP moved from 424.64 USD to 418.31 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c27}}
- Observation o28: MNST moved from 46.70 USD to 46.86 USD over the bucket beginning 2026-08-28T00:00:00Z, so its derived outcome is 0. {{claim:screening:c28}}
- Observation o29: MNST moved from 46.86 USD to 45.92 USD over the bucket beginning 2026-08-31T00:00:00Z, so its derived outcome is 0. {{claim:screening:c29}}
- Observation o30: MNST moved from 45.92 USD to 44.99 USD over the bucket beginning 2026-09-01T00:00:00Z, so its derived outcome is 0. {{claim:screening:c30}}

## Near misses and rejections

The 95th-percentile cut falls at rank 7 of 143, so ranks 4 to 7 all stood at or above the bar and above the minimum-lift floor on the same metric, and were rejected for one reason only: the product carries exactly three slots and they were outranked. Rank 8 is the first candidate to fall below the percentile cut itself, and everything below it fell short by a wider margin. Recording the near misses is what makes this screen reviewable for selection bias rather than a list of winners. Instruments that failed the completeness or turnover rules were excluded before ranking, whatever their volatility. {{claim:screening:cnear}}

Table 3: Near misses immediately below the three admitted slots.

| Rank | Security | Asset class | Qualifying buckets | Completed buckets | Frequency | Percentile | Reason not admitted |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 4 | Marvell Technology, Inc. (MRVL) | stock | 30 | 65 | 0.4615 | 97.2028 | At or above the cut; outranked |
| 5 | Pump.fun (PUMP) | crypto | 41 | 93 | 0.4409 | 96.5035 | At or above the cut; outranked |
| 6 | Astera Labs, Inc. (ALAB) | stock | 27 | 65 | 0.4154 | 95.8042 | At or above the cut; outranked |
| 7 | Western Digital Corporation (WDC) | stock | 27 | 65 | 0.4154 | 95.1049 | At or above the cut; outranked |
| 8 | Nebius Group N.V. (NBIS) | stock | 26 | 65 | 0.4000 | 94.4056 | Below the 95th-percentile cut |

Table 3 shows how narrow the cut is: the metric declines smoothly across the ranking, so the boundary between rank 3 and rank 4 is a slot-count decision rather than a gap in the data, and the boundary between rank 7 and rank 8 is where the percentile rule itself bites. One of the five near misses is a crypto market and four are equities, which matches the mixed composition of the admitted three.

## Scope and limits

This is a screen, not a recommendation. It carries no price target, no direction call and no view on value. The population is bounded and must be read as such: it covers the Nasdaq-100 equity constituents and the US-dollar spot markets of one crypto venue. It does not cover bonds at all, and it does not cover equities outside that index or outside the United States, so it must not be read as a global multi-asset screen. The declared gaps state those limitations and the unsettled redistribution status of the market-data sources.
