# Sentiment segment — 2026-09-17

## Summary

Risk sentiment on Thursday 17 September 2026 split cleanly between what the options market paid for protection and what investors said they expected: priced volatility collapsed across the curve while survey pessimism reached its highest level of the three most recent published weeks {{claim:sentiment:clm.divergence}}. The day was a regular US session rather than a market holiday, which two official Cboe daily archives confirm by carrying dated settlement rows for it {{claim:sentiment:clm.session}}.

## Volatility complex

The Cboe Volatility Index ended the session at 15.44 index points on the publisher's delayed-quote record {{claim:sentiment:clm.vix-close}}. Measured against the prior session that is a day-over-day change of -12.8176 percent, reproducing the percentage Cboe itself states {{claim:sentiment:clm.vix-change}}. The 17.71 comparison base is corroborated independently by the final dated row of the official VIX daily archive {{claim:sentiment:clm.vix-prev-archive}}.

The volatility-of-volatility gauge moved the same way: VVIX closed at 87.72 index points on its own dated archive row {{claim:sentiment:clm.vvix-close}}. That is a day-over-day change of -8.06 percent, again matching the publisher's stated figure {{claim:sentiment:clm.vvix-change}}.

The nine-day gauge fell hardest. VIX9D closed at 13.39 index points on its own dated archive row for the reporting day {{claim:sentiment:clm.vix9d-close}}. The equivalent row for the prior session had carried a close of 17.40 index points on that same nine-day gauge {{claim:sentiment:clm.vix9d-prev}}. Taken together the front end of the curve gave up more than the 30-day measure and settled beneath it, the shape that follows near-term event risk draining away rather than fresh hedging demand {{claim:sentiment:clm.term-structure}}.

## Composite gauge

The CNN Business Fear & Greed composite read 28.6857 points on its hundred-point scale, a gauge that is neither an exchange close nor a dated release {{claim:sentiment:clm.fng-score}}. CNN bands that reading as "fear", one step up from extreme fear {{claim:sentiment:clm.fng-rating}}. The publisher states a previous close of 26.4857 points for the same composite gauge {{claim:sentiment:clm.fng-prevclose}}. Measured against that base the composite improved slightly over the day, by a computed 8.3064 percent on the publisher's own scale {{claim:sentiment:clm.fng-change}}.

The components are far more split than the headline: breadth and strength sit at the extreme-fear floor while volatility and credit demand score neutral {{claim:sentiment:clm.fng-components}}.

## Survey sentiment

The AAII Sentiment Survey released on the reporting day covers the voting week ending 16 September, and it puts bearish responses at 53.3 percent of the votes cast {{claim:sentiment:clm.aaii-bearish}}. Bullish responses came to 28.8 percent of that same week's votes {{claim:sentiment:clm.aaii-bullish}}. Neutral responses made up the remaining 17.9 percent of the votes cast {{claim:sentiment:clm.aaii-neutral}}. One week earlier bearish responses had stood far lower, at 39.3 percent of the votes cast {{claim:sentiment:clm.aaii-bearish-prior}}. The week before that the same table records a bearish share of 37.6 percent, so the current reading is the highest of the three most recent published survey weeks {{claim:sentiment:clm.divergence}}. Pessimism among surveyed individual investors therefore widened sharply over a single survey week.

AAII publishes the resulting bull-bear spread as -24.5 percentage points, far below its own long-run averages {{claim:sentiment:clm.aaii-spread}}. The survey's Thursday-to-Wednesday voting cadence means this release describes the preceding week rather than the reporting day, which is why its figures are scoped to that survey week here {{claim:sentiment:clm.aaii-cadence}}.

## Positioning gauges

The composite gauge's options component rests on a publisher-computed put/call ratio value of 0.7872 on its own scale {{claim:sentiment:clm.putcall-ratio}}. The exchange-level put/call statistic that would corroborate it was not publicly reachable, and active-manager exposure is unavailable altogether: the NAAIM Exposure Index moved to subscription-based access with effect from 1 August 2026, leaving no current public reading of manager positioning {{claim:sentiment:clm.naaim-gated}}.

## Evidence notes and gaps

- The VIX daily archive still ended at the prior session after the close, so the VIX level was anchored on the publisher's delayed-quote record, which is regenerated at one URL and will not reproduce once the next session opens.
- The composite gauge's historical series returned a single datapoint, so its stated previous close could not be cross-checked and the day-over-day change is computed rather than published.
- No public path to the Cboe daily exchange put/call statistics was reachable, so no exchange-level ratio is reported.
- The NAAIM Exposure Index carries no current public reading and no stale row is carried forward.
- The AAII page's one-year bearish extreme is not reportable: its historical panel labels that extreme with a Thursday week-ending date the publisher's own cadence rules out, and the percentage shown there changed between readings of the one URL that carries it while the dated weekly rows held unchanged; the dated weekly row is reported instead {{claim:sentiment:clm.aaii-extreme-conflict}}.
