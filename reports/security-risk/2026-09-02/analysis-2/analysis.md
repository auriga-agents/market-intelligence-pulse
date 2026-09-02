Snowflake Inc. carries a **two-sided** probability of **0.68** that its price moves by at least **5%** in absolute terms away from the 319.80 USD reference close, over the horizon from **2026-09-02T12:00:00Z** to **2026-09-05T00:00:00Z**, driven by the guidance repricing at its scheduled second-quarter fiscal 2027 results release inside that window; a rise or fall call is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this instrument. {{claim:analysis-2:c.fc}}

That **two-sided** **0.68** probability of an absolute move of at least **5%** between **2026-09-02T12:00:00Z** and **2026-09-05T00:00:00Z** resolves magnitude only: the corpus licenses no sign, so a rise or fall call stays unlicensed until an out-of-sample, overlap-corrected directional calibration exists for this instrument. {{claim:analysis-2:c.limit}}

## What is being analysed

The security is Snowflake Inc. common stock, ISIN US8334451098, trading as SNOW on the New York Stock Exchange, asset class stock, and every figure in this analysis is stated in US dollars. {{claim:analysis-2:c.isin}}

The last completed regular session closed at 319.80 USD in the UTC bucket from 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z, and that close is the reference against which the move is measured. {{claim:analysis-2:c.pre}}

The analysis instant is 2026-09-02T12:00:00Z, while the 2 September regular session is still open, so no close is claimed for that day and no running-session price is used anywhere in this analysis.

## The driver

The driver is a dated results release. The issuer has scheduled second-quarter fiscal 2027 results for 2 September 2026, with the conference call at 2 p.m. Pacific Time, after the regular session closes. {{claim:analysis-2:c.call}}

The release therefore falls inside the declared horizon, and its effect is expressed in the regular sessions of 3 and 4 September 2026.

## The repricing case

The mechanism is a guidance repricing at a dated release: the quarter and the accompanying full-year outlook resolve the forward revenue path in a single instant, and for a consumption-priced software issuer a revised path is capitalised across all future periods rather than discounted once. {{claim:analysis-2:c.mech}}

The condition under which the case fires is arithmetic and dated. Resolution compares the regular-session close at the end of the horizon against the 319.80 USD reference close, so the case fails only if that close lands strictly inside the band from 303.81 to 335.79 USD, a span of 31.98 USD. {{claim:analysis-2:c.cond}}

The magnitude the mechanism plausibly supports is a break of that band; the horizon runs from 2026-09-02T12:00:00Z to 2026-09-05T00:00:00Z, and the two regular sessions of 3 and 4 September 2026 carry the resolution.

Both directions are given their due. Against the case stands the plain possibility that the release confirms what the price already discounted: the shares closed at 319.80 USD after advancing from 267.80 USD over the corpus, so a large part of an improving outlook may already be paid for. {{claim:analysis-2:c.x1}}

The corpus adds its own caution: only 1 of 30 completed sessions cleared the 5 percent threshold, a base rate of 0.0333333333333333, so the entire case rests on the event premium rather than on this instrument's ordinary behaviour. {{claim:analysis-2:c.x2}}

These are the reasons the probability is 0.68 and not higher, with an 0.80-level interval of 0.50 to 0.82.

The case states what would prove it wrong. A regular-session close on 4 September 2026 strictly inside the band from 303.81 to 335.79 USD falsifies the case outright. {{claim:analysis-2:c.fals}}

A regular-session close on 3 September 2026 already inside that band indicates the repricing is not occurring.

## How this security was selected

The population screened at the selection instant 2026-09-02T12:00:00Z held 41 investable candidates carrying a dated driver, made up of 33 equity earnings events, 1 bond maturity and 7 crypto supply unlocks. {{claim:analysis-2:c.pop}}

The metric and ranking rule are fixed in advance: candidates are ranked by the probability of an absolute move of at least 5 percent inside their declared window, only those at or above the 95th percentile of the ranked set are retained, and each must carry a probability of at least 1.25 times the derived base rate. {{claim:analysis-2:c.met}}

This security cleared that rule at the 98th percentile of the ranked candidate set, admitted by the scheduled-earnings driver class. {{claim:analysis-2:c.pct}}

The calibration that licenses the probability is stated in full. Across 30 completed daily observations of this instrument from 22 July 2026 to 1 September 2026, 1 session moved at least 5 percent in absolute terms, giving a base rate of 0.0333333333333333, and the issuing rule scores a Brier score of 0.0253466666666667 against a climatology benchmark of 0.0322222222222222, so the rule beats its benchmark. {{claim:analysis-2:c.calib}}

The stated probability of 0.68 is 20.40 times that base rate, well clear of the 1.25 minimum lift. {{claim:analysis-2:c.lift}}

Table 1 restates these parameters and Table 2 lists the full resolved corpus.

Table 1: Selection and calibration parameters, as of 2026-09-02T12:00:00Z.

| parameter | value |
|---|---|
| Screened population | 41 dated-driver candidates |
| Ranking metric | probability of an absolute move of at least 5% in the declared window |
| Percentile cleared | 98th |
| Minimum lift required | 1.25 x base rate |
| Base rate (derived) | 0.0333333333333333 |
| Probability | 0.68 |
| Achieved lift | 20.40 x |
| Uncertainty interval (0.80 level) | 0.50 to 0.82 |
| Brier score | 0.0253466666666667 |
| Climatology benchmark | 0.0322222222222222 |
| Sample size | 30 completed daily observations |
| Driver class | scheduled earnings release |

The issuing rule is deliberately simple: a probability of 0.25 is issued for a session that follows a prior-session absolute move of 4 percent or more, and 0.02 otherwise, including the first observation of the corpus where no prior move is available.

Table 2: Resolved calibration observations on completed UTC daily buckets, threshold 5 percent, direction two-sided, covering 2026-07-22 to 2026-09-01.

| observation | bucket start | bucket end | prior close | close | probability | outcome |
|---|---|---|---|---|---|---|
| analysis-2:o01 | 2026-07-22T00:00:00Z | 2026-07-23T00:00:00Z | 271.73 | 267.80 | 0.02 | 0 |
| analysis-2:o02 | 2026-07-23T00:00:00Z | 2026-07-24T00:00:00Z | 267.80 | 265.13 | 0.02 | 0 |
| analysis-2:o03 | 2026-07-24T00:00:00Z | 2026-07-25T00:00:00Z | 265.13 | 268.06 | 0.02 | 0 |
| analysis-2:o04 | 2026-07-27T00:00:00Z | 2026-07-28T00:00:00Z | 268.06 | 272.92 | 0.02 | 0 |
| analysis-2:o05 | 2026-07-28T00:00:00Z | 2026-07-29T00:00:00Z | 272.92 | 270.36 | 0.02 | 0 |
| analysis-2:o06 | 2026-07-29T00:00:00Z | 2026-07-30T00:00:00Z | 270.36 | 282.90 | 0.02 | 0 |
| analysis-2:o07 | 2026-07-30T00:00:00Z | 2026-07-31T00:00:00Z | 282.90 | 298.10 | 0.25 | 1 |
| analysis-2:o08 | 2026-07-31T00:00:00Z | 2026-08-01T00:00:00Z | 298.10 | 293.28 | 0.25 | 0 |
| analysis-2:o09 | 2026-08-03T00:00:00Z | 2026-08-04T00:00:00Z | 293.28 | 307.53 | 0.02 | 0 |
| analysis-2:o10 | 2026-08-04T00:00:00Z | 2026-08-05T00:00:00Z | 307.53 | 316.77 | 0.25 | 0 |
| analysis-2:o11 | 2026-08-05T00:00:00Z | 2026-08-06T00:00:00Z | 316.77 | 316.84 | 0.02 | 0 |
| analysis-2:o12 | 2026-08-06T00:00:00Z | 2026-08-07T00:00:00Z | 316.84 | 318.00 | 0.02 | 0 |
| analysis-2:o13 | 2026-08-07T00:00:00Z | 2026-08-08T00:00:00Z | 318.00 | 330.49 | 0.02 | 0 |
| analysis-2:o14 | 2026-08-10T00:00:00Z | 2026-08-11T00:00:00Z | 330.49 | 334.70 | 0.02 | 0 |
| analysis-2:o15 | 2026-08-11T00:00:00Z | 2026-08-12T00:00:00Z | 334.70 | 334.14 | 0.02 | 0 |
| analysis-2:o16 | 2026-08-12T00:00:00Z | 2026-08-13T00:00:00Z | 334.14 | 332.26 | 0.02 | 0 |
| analysis-2:o17 | 2026-08-13T00:00:00Z | 2026-08-14T00:00:00Z | 332.26 | 337.38 | 0.02 | 0 |
| analysis-2:o18 | 2026-08-14T00:00:00Z | 2026-08-15T00:00:00Z | 337.38 | 328.92 | 0.02 | 0 |
| analysis-2:o19 | 2026-08-17T00:00:00Z | 2026-08-18T00:00:00Z | 328.92 | 330.11 | 0.02 | 0 |
| analysis-2:o20 | 2026-08-18T00:00:00Z | 2026-08-19T00:00:00Z | 330.11 | 325.33 | 0.02 | 0 |
| analysis-2:o21 | 2026-08-19T00:00:00Z | 2026-08-20T00:00:00Z | 325.33 | 325.01 | 0.02 | 0 |
| analysis-2:o22 | 2026-08-20T00:00:00Z | 2026-08-21T00:00:00Z | 325.01 | 321.29 | 0.02 | 0 |
| analysis-2:o23 | 2026-08-21T00:00:00Z | 2026-08-22T00:00:00Z | 321.29 | 332.78 | 0.02 | 0 |
| analysis-2:o24 | 2026-08-24T00:00:00Z | 2026-08-25T00:00:00Z | 332.78 | 322.78 | 0.02 | 0 |
| analysis-2:o25 | 2026-08-25T00:00:00Z | 2026-08-26T00:00:00Z | 322.78 | 317.02 | 0.02 | 0 |
| analysis-2:o26 | 2026-08-26T00:00:00Z | 2026-08-27T00:00:00Z | 317.02 | 315.37 | 0.02 | 0 |
| analysis-2:o27 | 2026-08-27T00:00:00Z | 2026-08-28T00:00:00Z | 315.37 | 329.11 | 0.02 | 0 |
| analysis-2:o28 | 2026-08-28T00:00:00Z | 2026-08-29T00:00:00Z | 329.11 | 328.00 | 0.25 | 0 |
| analysis-2:o29 | 2026-08-31T00:00:00Z | 2026-09-01T00:00:00Z | 328.00 | 331.43 | 0.02 | 0 |
| analysis-2:o30 | 2026-09-01T00:00:00Z | 2026-09-02T00:00:00Z | 331.43 | 319.80 | 0.02 | 0 |

Because a claim marker cannot attach inside a table, each resolved bucket of Table 2 is restated below as its own assertion, carrying the closing value on which the outcome was derived.

Bucket 2026-07-22T00:00:00Z to 2026-07-23T00:00:00Z: prior 271.73, close 267.80 USD. {{claim:analysis-2:c.o01}}

Bucket 2026-07-23T00:00:00Z to 2026-07-24T00:00:00Z: prior 267.80, close 265.13 USD. {{claim:analysis-2:c.o02}}

Bucket 2026-07-24T00:00:00Z to 2026-07-25T00:00:00Z: prior 265.13, close 268.06 USD. {{claim:analysis-2:c.o03}}

Bucket 2026-07-27T00:00:00Z to 2026-07-28T00:00:00Z: prior 268.06, close 272.92 USD. {{claim:analysis-2:c.o04}}

Bucket 2026-07-28T00:00:00Z to 2026-07-29T00:00:00Z: prior 272.92, close 270.36 USD. {{claim:analysis-2:c.o05}}

Bucket 2026-07-29T00:00:00Z to 2026-07-30T00:00:00Z: prior 270.36, close 282.90 USD. {{claim:analysis-2:c.o06}}

Bucket 2026-07-30T00:00:00Z to 2026-07-31T00:00:00Z: prior 282.90, close 298.10 USD. {{claim:analysis-2:c.o07}}

Bucket 2026-07-31T00:00:00Z to 2026-08-01T00:00:00Z: prior 298.10, close 293.28 USD. {{claim:analysis-2:c.o08}}

Bucket 2026-08-03T00:00:00Z to 2026-08-04T00:00:00Z: prior 293.28, close 307.53 USD. {{claim:analysis-2:c.o09}}

Bucket 2026-08-04T00:00:00Z to 2026-08-05T00:00:00Z: prior 307.53, close 316.77 USD. {{claim:analysis-2:c.o10}}

Bucket 2026-08-05T00:00:00Z to 2026-08-06T00:00:00Z: prior 316.77, close 316.84 USD. {{claim:analysis-2:c.o11}}

Bucket 2026-08-06T00:00:00Z to 2026-08-07T00:00:00Z: prior 316.84, close 318.00 USD. {{claim:analysis-2:c.o12}}

Bucket 2026-08-07T00:00:00Z to 2026-08-08T00:00:00Z: prior 318.00, close 330.49 USD. {{claim:analysis-2:c.o13}}

Bucket 2026-08-10T00:00:00Z to 2026-08-11T00:00:00Z: prior 330.49, close 334.70 USD. {{claim:analysis-2:c.o14}}

Bucket 2026-08-11T00:00:00Z to 2026-08-12T00:00:00Z: prior 334.70, close 334.14 USD. {{claim:analysis-2:c.o15}}

Bucket 2026-08-12T00:00:00Z to 2026-08-13T00:00:00Z: prior 334.14, close 332.26 USD. {{claim:analysis-2:c.o16}}

Bucket 2026-08-13T00:00:00Z to 2026-08-14T00:00:00Z: prior 332.26, close 337.38 USD. {{claim:analysis-2:c.o17}}

Bucket 2026-08-14T00:00:00Z to 2026-08-15T00:00:00Z: prior 337.38, close 328.92 USD. {{claim:analysis-2:c.o18}}

Bucket 2026-08-17T00:00:00Z to 2026-08-18T00:00:00Z: prior 328.92, close 330.11 USD. {{claim:analysis-2:c.o19}}

Bucket 2026-08-18T00:00:00Z to 2026-08-19T00:00:00Z: prior 330.11, close 325.33 USD. {{claim:analysis-2:c.o20}}

Bucket 2026-08-19T00:00:00Z to 2026-08-20T00:00:00Z: prior 325.33, close 325.01 USD. {{claim:analysis-2:c.o21}}

Bucket 2026-08-20T00:00:00Z to 2026-08-21T00:00:00Z: prior 325.01, close 321.29 USD. {{claim:analysis-2:c.o22}}

Bucket 2026-08-21T00:00:00Z to 2026-08-22T00:00:00Z: prior 321.29, close 332.78 USD. {{claim:analysis-2:c.o23}}

Bucket 2026-08-24T00:00:00Z to 2026-08-25T00:00:00Z: prior 332.78, close 322.78 USD. {{claim:analysis-2:c.o24}}

Bucket 2026-08-25T00:00:00Z to 2026-08-26T00:00:00Z: prior 322.78, close 317.02 USD. {{claim:analysis-2:c.o25}}

Bucket 2026-08-26T00:00:00Z to 2026-08-27T00:00:00Z: prior 317.02, close 315.37 USD. {{claim:analysis-2:c.o26}}

Bucket 2026-08-27T00:00:00Z to 2026-08-28T00:00:00Z: prior 315.37, close 329.11 USD. {{claim:analysis-2:c.o27}}

Bucket 2026-08-28T00:00:00Z to 2026-08-29T00:00:00Z: prior 329.11, close 328.00 USD. {{claim:analysis-2:c.o28}}

Bucket 2026-08-31T00:00:00Z to 2026-09-01T00:00:00Z: prior 328.00, close 331.43 USD. {{claim:analysis-2:c.o29}}

Bucket 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z: prior 331.43, close 319.80 USD. {{claim:analysis-2:c.o30}}

## What it means

Three findings carry the case. A dated results release falls inside the declared window and is the only scheduled event capable of repricing the forward path in one instant; the threshold requires a close outside 303.81 to 335.79 USD, which a guidance revision of ordinary size can produce; and the instrument's own history shows such moves are possible but rare, at 1 session in 30.

What would change the verdict is the market's response rather than any reinterpretation here. If the 4 September 2026 regular-session close settles inside the 303.81 to 335.79 USD band, the case is simply wrong.

The single observable to watch next is the 3 September 2026 regular-session close, measured against the 319.80 USD reference close: it is the first settled exchange evidence of how the release is being priced.

This analysis measures the size of a possible price move. It is not a recommendation to buy or sell anything, it states no price target, and it expresses no view on direction.
