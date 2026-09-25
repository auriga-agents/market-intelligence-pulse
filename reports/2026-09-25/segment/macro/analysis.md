# Macro segment — 2026-09-25

Reporting day: 25 September 2026 (UTC). This report is asserted as of 22:23:25 UTC on that day, and the hours of the UTC day after that instant are not observed.

## Summary

Taken together, the official anchors show a lower 2-year par yield, a steeper 2s10s curve, a lower VIX close and a weaker dollar against the euro at the ECB fixings, while the morning FedWatch reading showed lower October hike odds than on the prior day {{claim:macro:clm.summary}}.

## Calendar

Friday 25 September 2026 was a regular US trading session, with no closure in the NYSE 2026 holiday table and an official Treasury par yield curve published for the date {{claim:macro:clm.session-regular}}.

## Treasury yields

The 2-year par yield stood at 4.81 percent on the official Treasury curve for the day {{claim:macro:clm.tsy-2y}}. The 10-year par yield stood at 5.17 percent on that same official curve {{claim:macro:clm.tsy-10y}}. The 30-year par yield stood at 5.49 percent on that same official curve {{claim:macro:clm.tsy-30y}}.

Against the 24 September curve, the 2-year yield fell 6 basis points from its reading of 4.87 percent on the prior official curve {{claim:macro:clm.tsy-2y-move}}. The 10-year yield was 1 basis point lower than its 5.18 percent reading of the prior day, while the 30-year yield was 2 basis points higher than its 5.47 percent reading of the prior day {{claim:macro:clm.tsy-long-end}}. The 10-year over 2-year spread therefore widened from 0.31 to 0.36 percentage point, a 5 basis point steepening driven by the fall in the 2-year yield {{claim:macro:clm.tsy-2s10s}}.

The Reuters global markets wrap, updated after the New York stock market close, described Treasury yields as stabilising on Friday, with the benchmark 10-year yield edging lower on the day as oil prices dropped after yields had earlier set fresh multi-decade highs {{claim:macro:clm.wire-yields}}. The same wrap said the 10-year Treasury yield had reached its highest level since 2007 earlier in the day {{claim:macro:clm.wire-10y-high}}.

## Volatility

The Cboe delayed quote gives a VIX close of 14.87 index points, last traded at 16:15:01 US Eastern time {{claim:macro:clm.vix-close}}. Measured against the prior close of 15.67 index points, the day-over-day change is -5.1053 percent, matching the change Cboe publishes {{claim:macro:clm.vix-change}}.

## Dollar

The ECB euro reference rate dated 25 September 2026 was 1.1403 US dollars per euro in the official release {{claim:macro:clm.ecb-eurusd}}. The rate rose 0.32 percent from 1.1367 dollars per euro at the previous fixing on 24 September {{claim:macro:clm.ecb-change}}. A higher dollar price of one euro means the dollar weakened against the euro between the two official fixings {{claim:macro:clm.ecb-dollar-weaker}}.

The Reuters dollar report, in its version updated to afternoon trading, said the dollar declined on Friday as oil prices eased but was set for a second straight weekly advance on growing rate hike bets {{claim:macro:clm.wire-dollar}}. The same report said the dollar index was on track for its biggest daily percentage drop in about three weeks {{claim:macro:clm.wire-dollar-index}}. It also reported that the yen strengthened against the dollar as Japan stepped up its intervention warnings {{claim:macro:clm.wire-yen}}.

## Policy and rate expectations

The federal funds target range in force on the reporting day was 3-3/4 to 4 percent, set when the FOMC raised it by 1/4 percentage point on 16 September {{claim:macro:clm.policy-range}}.

In the morning FedWatch reading, with data as of 04:54:18 Central time, the probability of a hike at the 28 October 2026 FOMC meeting was 64.2 percent on the reporting day {{claim:macro:clm.fedwatch-hike}}. The same reading put the probability of no change at 35.8 percent and of a cut at 0.0 percent, with the current target rate shown as 375-400 basis points {{claim:macro:clm.fedwatch-no-change}}. That hike probability was 4.4 percentage points below the 68.6 percent in the tool's 1 Day column dated 24 September and 6.6 percentage points above the 57.6 percent in its 1 Week column dated 18 September {{claim:macro:clm.fedwatch-shift}}.

The Reuters afternoon dollar report, citing CME FedWatch, put expectations for an October Fed rate hike at about 66 percent, up from about 58 percent a week earlier {{claim:macro:clm.wire-fedwatch}}.

## Drivers

The Reuters global markets wrap said oil prices fell on mounting hopes for a truce between the US and Iran {{claim:macro:clm.wire-oil}}.

## Coverage notes

- **Reporting window:** The reporting window runs to 2026-09-26T00:00:00Z, but this report is asserted at 2026-09-25T22:23:25Z; the remaining hours of the UTC day are unobserved and no value from them is asserted.
- **Dollar:** The Reuters Trading Day column named as the dollar anchor was not retrievable for 25 September 2026: its dated URL answered HTTP 404 to a rendered scrape, and a Reuters-restricted search returned column items only up to 24 September. The dollar is anchored instead on the ECB euro reference rate, a deviation resolved upward to a primary-official per-date release, with the Reuters dollar and global markets wraps as narrative context.
- **Dollar:** No per-date artifact states a dollar-index or dollar-yen level for the day, and spot FX has no official close. The Reuters intraday prints (dollar index 100.95 in the dollar report; 157.13 yen per dollar in the dollar report and 157.22 in the global markets wrap) are recorded only in provenance statements, and the claims built on them assert direction only.
- **Volatility:** Cboe VIX_History.csv ended at 09/24/2026 when read after the 25 September close, so the reporting-day VIX close is taken from the Cboe delayed-quote record, a deviation within the publisher. That record is regenerated at one URL and is not expected to reproduce once the next session opens; the archive row for 24 September anchors the prior close and matches the quote prev_day_close of 15.67.
- **Rate expectations:** The FedWatch table carries the vintage 25 Sep 2026 04:54:18 CT (09:54:18Z), hours before the US cash close, so its probabilities are a morning reading of the reporting day rather than an end-of-day one. The view is re-rendered on every request, so its figures are carried through typed locators without excerpts; the Reuters afternoon dollar report, citing FedWatch, put October hike expectations at about 66%.
- **Policy:** The target range rests on the FOMC decision released at 2:00 p.m. EDT (18:00Z) on 16 September 2026, outside the reporting window. It is carried forward as the level in force on 25 September because the next scheduled meeting is 28 October 2026 and the reporting-day FedWatch view still shows 375-400 basis points as the current target rate.
- **Wire context:** Reuters article markup refused a browser-header request (HTTP 401), so no raw-markup scan could clear its figure spans, and the rendered text carries U+200B, U+200C and U+2060 characters inside several lines. Wire excerpts are therefore figure-free printable-ASCII text from the rendered article beside paragraph or section locators, gated against the rendered text only, with the figures carried in provenance statements.
- **Dollar:** The ECB publishes reference-rate levels and no change figure between them, so the 0.32 percent change is computed from the two dated levels and has no published figure to reproduce.
