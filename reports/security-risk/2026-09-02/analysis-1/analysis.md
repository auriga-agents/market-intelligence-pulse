Broadcom Inc. carries a **two-sided** probability of **0.60**, with an 80 percent interval of 0.38 to 0.80, that its closing price moves by at least **5%** in absolute terms between **2026-09-02T12:00:00Z** and **2026-09-05T00:00:00Z**, because a dated quarterly results release with same-day guidance falls inside that window and resets revenue, margin and order-book expectations in a single step; a rise or a fall is unlicensed here, because no out-of-sample, overlap-corrected directional calibration exists for this instrument, so only the magnitude is scored. {{claim:analysis-1:c.forecast}}

The security is Broadcom Inc., a stock quoted in US dollars, ticker AVGO on NASDAQ, ISIN US11135F1012, canonical identifier `stock:isin:US11135F1012`; every level below is a US dollar closing price and every move is a percentage of the prior close. {{claim:analysis-1:c.identity}}

## Current state and catalyst

The last completed daily close before the analysis instant of 2026-09-02T12:00:00Z was 369.68 USD, in the completed UTC bucket from 2026-09-01T00:00:00Z to 2026-09-02T00:00:00Z; that is a dated level from an earlier session and not a live quote. {{claim:analysis-1:c.state}}

The catalyst is dated and public: The scheduled third-quarter fiscal 2026 results release of 2 September 2026 after the close of the market, with the management call at 21:00 UTC the same day. {{claim:analysis-1:c.driver}}

## The repricing case, and the case against it

The mechanism is expectation reset. A dated quarterly results release with same-day guidance resets revenue, margin and order-book expectations in a single step, so the close can reprice by more than five percent between the last pre-release close and the close two sessions later. {{claim:analysis-1:c.mech}}

Around the second-quarter results of 3 June 2026 the closing price fell by -19.5105 percent over two sessions, from 479.23 USD on 3 June 2026 to 385.73 USD on 5 June 2026, roughly four times the 5 percent threshold. {{claim:analysis-1:c.rq2}}

Around the first-quarter results of 4 March 2026 the closing price rose by 4.0784 percent over two sessions, from 317.53 USD on 4 March 2026 to 330.48 USD on 6 March 2026, which stayed below that same 5 percent threshold. {{claim:analysis-1:c.rq1}}

Table 1 sets those two comparable reactions side by side. The condition under which the mechanism fires is a release whose figures or guidance differ materially from what the price already carries; the magnitude it plausibly supports is bracketed by these two realized outcomes, from about 4 percent to about 20 percent in absolute terms over two sessions; and the horizon is the dated interval from 2026-09-02T12:00:00Z to 2026-09-05T00:00:00Z.

Table 1: Realized two-session closing-price reactions to the two most recent dated results releases of this issuer, as of 2026-09-02T12:00:00Z.

| release | pre-release close date | pre-release close (USD) | second session after | close (USD) | change (percent) | at least 5 percent |
|---|---|---|---|---|---|---|
| first quarter fiscal 2026 | 2026-03-04 | 317.53 | 2026-03-06 | 330.48 | 4.0784 | no |
| second quarter fiscal 2026 | 2026-06-03 | 479.23 | 2026-06-05 | 385.73 | -19.5105 | yes |

The case against the upper end rests on the same evidence. Only one of the two most recent comparable release reactions cleared five percent; the earlier one reached 4.0784 percent, so a release close to already discounted expectations plausibly keeps the two-session move below the threshold. {{claim:analysis-1:c.counter}}

The expectation is falsifiable on exactly one observable. The absolute change from the last close before 2026-09-02T12:00:00Z to the close of the session ending the window before 2026-09-05T00:00:00Z stays below five percent. {{claim:analysis-1:c.fals}}

## How this candidate was selected, and what licenses the probability

The screened population held 41 investable candidates with a dated driver on 2 September 2026; the ranking metric is the probability of an absolute move of at least 5 percent inside the declared window, the ranking rule keeps only candidates at or above the 95th percentile, the minimum lift over the base rate is 1.25, this candidate cleared the cut at the 100th percentile, and the driver class that admitted it is the scheduled-results disclosure. {{claim:analysis-1:c.method}}

The probability is scored against this instrument's own recent history rather than an assumed distribution: across 30 completed daily UTC buckets from 2026-06-04T00:00:00Z to 2026-07-18T00:00:00Z an absolute close-to-close move of at least 5 percent occurred in 4 buckets, so the derived base rate is 0.1333333333333333, the Brier score of the issued probabilities over exactly those buckets is 0.0957500000000000, and the climatology benchmark of always forecasting that base rate scores 0.1155555555555556, so the issued probabilities beat the benchmark. {{claim:analysis-1:c.cal}}

The stated probability of 0.60 is 4.50 times the derived base rate of 0.1333333333333333, well above the required minimum lift of 1.25. The issued regime probabilities behind that Brier score are 0.50 for the bucket carrying a dated results reaction, 0.20 for a bucket following an absolute move of 5 percent or more, and 0.05 for every other bucket.

Three limits belong with those numbers. Only one comparable dated results release falls inside the calibration window, so the 0.50 event-regime probability rests on a very small event sample. The corpus scores completed one-day buckets while the declared window spans about two trading sessions, so the multi-session magnitude probability is not scored on windows of the same length. No out-of-sample, overlap-corrected directional calibration exists, so no rise or fall statement is made. {{claim:analysis-1:c.gaps}}

Table 2 is the full resolved corpus behind those figures: each row is a completed half-open UTC day, the pre-value is the close of the preceding completed session, and the outcome is 1 exactly when the absolute change reaches the 5 percent threshold.

Table 2: Resolved daily calibration observations for this instrument, threshold 5 percent, direction two-sided, over 2026-06-04T00:00:00Z to 2026-07-18T00:00:00Z.

| observation | bucket start | bucket end | prior close | close (USD) | probability | outcome |
|---|---|---|---|---|---|---|
| obs-01 | 2026-06-04T00:00:00Z | 2026-06-05T00:00:00Z | 479.23 | 418.91 | 0.50 | 1 |
| obs-02 | 2026-06-05T00:00:00Z | 2026-06-06T00:00:00Z | 418.91 | 385.73 | 0.20 | 1 |
| obs-03 | 2026-06-08T00:00:00Z | 2026-06-09T00:00:00Z | 385.73 | 396.60 | 0.20 | 0 |
| obs-04 | 2026-06-09T00:00:00Z | 2026-06-10T00:00:00Z | 396.60 | 392.16 | 0.05 | 0 |
| obs-05 | 2026-06-10T00:00:00Z | 2026-06-11T00:00:00Z | 392.16 | 372.10 | 0.05 | 1 |
| obs-06 | 2026-06-11T00:00:00Z | 2026-06-12T00:00:00Z | 372.10 | 385.57 | 0.20 | 0 |
| obs-07 | 2026-06-12T00:00:00Z | 2026-06-13T00:00:00Z | 385.57 | 382.07 | 0.05 | 0 |
| obs-08 | 2026-06-15T00:00:00Z | 2026-06-16T00:00:00Z | 382.07 | 393.94 | 0.05 | 0 |
| obs-09 | 2026-06-16T00:00:00Z | 2026-06-17T00:00:00Z | 393.94 | 376.71 | 0.05 | 0 |
| obs-10 | 2026-06-17T00:00:00Z | 2026-06-18T00:00:00Z | 376.71 | 392.90 | 0.05 | 0 |
| obs-11 | 2026-06-18T00:00:00Z | 2026-06-19T00:00:00Z | 392.90 | 411.35 | 0.05 | 0 |
| obs-12 | 2026-06-22T00:00:00Z | 2026-06-23T00:00:00Z | 411.35 | 392.13 | 0.05 | 0 |
| obs-13 | 2026-06-23T00:00:00Z | 2026-06-24T00:00:00Z | 392.13 | 380.15 | 0.05 | 0 |
| obs-14 | 2026-06-24T00:00:00Z | 2026-06-25T00:00:00Z | 380.15 | 382.07 | 0.05 | 0 |
| obs-15 | 2026-06-25T00:00:00Z | 2026-06-26T00:00:00Z | 382.07 | 378.91 | 0.05 | 0 |
| obs-16 | 2026-06-26T00:00:00Z | 2026-06-27T00:00:00Z | 378.91 | 365.02 | 0.05 | 0 |
| obs-17 | 2026-06-29T00:00:00Z | 2026-06-30T00:00:00Z | 365.02 | 372.45 | 0.05 | 0 |
| obs-18 | 2026-06-30T00:00:00Z | 2026-07-01T00:00:00Z | 372.45 | 377.75 | 0.05 | 0 |
| obs-19 | 2026-07-01T00:00:00Z | 2026-07-02T00:00:00Z | 377.75 | 369.34 | 0.05 | 0 |
| obs-20 | 2026-07-02T00:00:00Z | 2026-07-03T00:00:00Z | 369.34 | 360.45 | 0.05 | 0 |
| obs-21 | 2026-07-06T00:00:00Z | 2026-07-07T00:00:00Z | 360.45 | 373.90 | 0.05 | 0 |
| obs-22 | 2026-07-07T00:00:00Z | 2026-07-08T00:00:00Z | 373.90 | 370.78 | 0.05 | 0 |
| obs-23 | 2026-07-08T00:00:00Z | 2026-07-09T00:00:00Z | 370.78 | 388.69 | 0.05 | 0 |
| obs-24 | 2026-07-09T00:00:00Z | 2026-07-10T00:00:00Z | 388.69 | 401.11 | 0.05 | 0 |
| obs-25 | 2026-07-10T00:00:00Z | 2026-07-11T00:00:00Z | 401.11 | 399.97 | 0.05 | 0 |
| obs-26 | 2026-07-13T00:00:00Z | 2026-07-14T00:00:00Z | 399.97 | 384.05 | 0.05 | 0 |
| obs-27 | 2026-07-14T00:00:00Z | 2026-07-15T00:00:00Z | 384.05 | 389.11 | 0.05 | 0 |
| obs-28 | 2026-07-15T00:00:00Z | 2026-07-16T00:00:00Z | 389.11 | 394.28 | 0.05 | 0 |
| obs-29 | 2026-07-16T00:00:00Z | 2026-07-17T00:00:00Z | 394.28 | 374.45 | 0.05 | 1 |
| obs-30 | 2026-07-17T00:00:00Z | 2026-07-18T00:00:00Z | 374.45 | 370.825 | 0.20 | 0 |

Because a citation cannot attach inside a table, every resolved bucket of Table 2 is restated once below with its own supporting record.

Bucket 2026-06-04 to 2026-06-05: prior close 479.23 USD, close 418.91 USD. {{claim:analysis-1:c.o01}}

Bucket 2026-06-05 to 2026-06-06: prior close 418.91 USD, close 385.73 USD. {{claim:analysis-1:c.o02}}

Bucket 2026-06-08 to 2026-06-09: prior close 385.73 USD, close 396.60 USD. {{claim:analysis-1:c.o03}}

Bucket 2026-06-09 to 2026-06-10: prior close 396.60 USD, close 392.16 USD. {{claim:analysis-1:c.o04}}

Bucket 2026-06-10 to 2026-06-11: prior close 392.16 USD, close 372.10 USD. {{claim:analysis-1:c.o05}}

Bucket 2026-06-11 to 2026-06-12: prior close 372.10 USD, close 385.57 USD. {{claim:analysis-1:c.o06}}

Bucket 2026-06-12 to 2026-06-13: prior close 385.57 USD, close 382.07 USD. {{claim:analysis-1:c.o07}}

Bucket 2026-06-15 to 2026-06-16: prior close 382.07 USD, close 393.94 USD. {{claim:analysis-1:c.o08}}

Bucket 2026-06-16 to 2026-06-17: prior close 393.94 USD, close 376.71 USD. {{claim:analysis-1:c.o09}}

Bucket 2026-06-17 to 2026-06-18: prior close 376.71 USD, close 392.90 USD. {{claim:analysis-1:c.o10}}

Bucket 2026-06-18 to 2026-06-19: prior close 392.90 USD, close 411.35 USD. {{claim:analysis-1:c.o11}}

Bucket 2026-06-22 to 2026-06-23: prior close 411.35 USD, close 392.13 USD. {{claim:analysis-1:c.o12}}

Bucket 2026-06-23 to 2026-06-24: prior close 392.13 USD, close 380.15 USD. {{claim:analysis-1:c.o13}}

Bucket 2026-06-24 to 2026-06-25: prior close 380.15 USD, close 382.07 USD. {{claim:analysis-1:c.o14}}

Bucket 2026-06-25 to 2026-06-26: prior close 382.07 USD, close 378.91 USD. {{claim:analysis-1:c.o15}}

Bucket 2026-06-26 to 2026-06-27: prior close 378.91 USD, close 365.02 USD. {{claim:analysis-1:c.o16}}

Bucket 2026-06-29 to 2026-06-30: prior close 365.02 USD, close 372.45 USD. {{claim:analysis-1:c.o17}}

Bucket 2026-06-30 to 2026-07-01: prior close 372.45 USD, close 377.75 USD. {{claim:analysis-1:c.o18}}

Bucket 2026-07-01 to 2026-07-02: prior close 377.75 USD, close 369.34 USD. {{claim:analysis-1:c.o19}}

Bucket 2026-07-02 to 2026-07-03: prior close 369.34 USD, close 360.45 USD. {{claim:analysis-1:c.o20}}

Bucket 2026-07-06 to 2026-07-07: prior close 360.45 USD, close 373.90 USD. {{claim:analysis-1:c.o21}}

Bucket 2026-07-07 to 2026-07-08: prior close 373.90 USD, close 370.78 USD. {{claim:analysis-1:c.o22}}

Bucket 2026-07-08 to 2026-07-09: prior close 370.78 USD, close 388.69 USD. {{claim:analysis-1:c.o23}}

Bucket 2026-07-09 to 2026-07-10: prior close 388.69 USD, close 401.11 USD. {{claim:analysis-1:c.o24}}

Bucket 2026-07-10 to 2026-07-11: prior close 401.11 USD, close 399.97 USD. {{claim:analysis-1:c.o25}}

Bucket 2026-07-13 to 2026-07-14: prior close 399.97 USD, close 384.05 USD. {{claim:analysis-1:c.o26}}

Bucket 2026-07-14 to 2026-07-15: prior close 384.05 USD, close 389.11 USD. {{claim:analysis-1:c.o27}}

Bucket 2026-07-15 to 2026-07-16: prior close 389.11 USD, close 394.28 USD. {{claim:analysis-1:c.o28}}

Bucket 2026-07-16 to 2026-07-17: prior close 394.28 USD, close 374.45 USD. {{claim:analysis-1:c.o29}}

Bucket 2026-07-17 to 2026-07-18: prior close 374.45 USD, close 370.825 USD. {{claim:analysis-1:c.o30}}

## What it means

Three findings carry the case: one dated results release with same-day guidance sits inside the window from 2026-09-02T12:00:00Z to 2026-09-05T00:00:00Z; the two most recent comparable releases moved this closing price by -19.5105 percent and 4.0784 percent over two sessions, one of them far beyond the 5 percent threshold; and this instrument's own magnitude climatology of 0.1333333333333333, scored at a Brier score of 0.0957500000000000 against a 0.1155555555555556 benchmark, licenses a probability of 0.60 that clears the 1.25 minimum lift. The verdict weakens if the release is postponed or if it lands squarely on expectations already carried in the price, the pattern the 4.0784 percent first-quarter reaction represents. The single observable to watch next is the closing price of the session ending the window before 2026-09-05T00:00:00Z, measured against the last close before 2026-09-02T12:00:00Z.

This is a repricing-risk analysis of magnitude only. It is not a recommendation to buy or sell anything, it states no price target, and it makes no claim about the direction of any move.
