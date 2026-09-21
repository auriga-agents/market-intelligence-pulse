# Sentiment segment — 2026-09-21

## Session context

Monday 2026-09-21 was a regular US cash equity session: the Cboe volatility complex disseminated its final index values for the date at 16:15:01 US Eastern, which is 20:15:01 UTC at the offset then in force {{claim:sentiment:clm.session}}. All reporting-day volatility readings below are stamped to that dissemination instant, and the survey gauges are carried under their own release intervals.

## Volatility complex

The Cboe Volatility Index closed the session at 14.87 index points on the publisher's delayed-quote record {{claim:sentiment:clm.vix-close}}. Measured against the archived close of the previous session, the index gained 0.4051 percent over the day {{claim:sentiment:clm.vix-change}}. The move leaves the thirty-day gauge in the mid-teens, a level associated with an untroubled options market rather than a hedging bid.

The near-dated nine-day tenor moved much harder. VIX9D closed at 13.14 index points in the publisher's own daily archive {{claim:sentiment:clm.vix9d-close}}, gaining 7.0905 percent against its archived prior close {{claim:sentiment:clm.vix9d-change}}. Volatility-of-volatility went the other way: VVIX closed at 85.77 index points in its daily archive {{claim:sentiment:clm.vvix-close}}, and its day-over-day change was -1.8425 percent on the same archived pair {{claim:sentiment:clm.vvix-change}}.

Read together, the near-dated end of the implied-volatility curve repriced upward from a low base while still finishing below the thirty-day tenor, so the structure stayed upward sloping and carried no near-term stress premium into the close {{claim:sentiment:clm.term-structure}}.

## Composite gauge

The CNN Fear & Greed composite read 33.71 on its hundred-point scale at the publisher's reporting-day stamp, reported on an other basis because the gauge is neither an exchange close nor a dated release {{claim:sentiment:clm.fng-score}}. The publisher labels that reading fear {{claim:sentiment:clm.fng-rating}}. The same record states a previous close of 29.11 for the gauge, a figure the publisher's own historical series offers no datapoint to verify {{claim:sentiment:clm.fng-previous-close}}. That series returned exactly one datapoint, the current reading itself, on both reads of the resource {{claim:sentiment:clm.fng-historical-single}}.

Underneath the headline the components disagree sharply. The put/call options component scored 37.8 and is rated fear by the publisher {{claim:sentiment:clm.fng-putcall}}. Across the remainder, market volatility is rated neutral at a score of 50, breadth and strength extreme fear at scores of 0 and 1.8, momentum fear at 40.4, junk bond demand neutral at 49 and safe haven demand greed at 57 {{claim:sentiment:clm.fng-components}}.

That spread is the day's real sentiment signal: the composite's fear reading rests on the breadth and strength components rather than on the price of options protection, since the gauge's own volatility component sits at neutral while the volatility complex closed in the mid-teens {{claim:sentiment:clm.divergence}}.

## Survey gauges (context, outside the reporting day)

No investor survey reports the reporting day itself. The newest AAII Investor Sentiment Survey release covers the voting week ended Wednesday 2026-09-16 and was published the following Thursday; in that week bearish respondents made up 53.3 percent of the panel {{claim:sentiment:clm.aaii-bearish}}, against bullish respondents at 28.8 percent of the panel {{claim:sentiment:clm.aaii-bullish}}. The resulting bull-bear spread of -24.5 percentage points stands against a preceding week that had read 38.0 percent bullish and 39.3 percent bearish, and the publisher's stated Thursday-through-Wednesday cadence is what makes this the newest release available on a Monday rather than a reading of Monday {{claim:sentiment:clm.aaii-context}}.

One element of that page is not usable. Its historical-view panel labels the one-year bearish extreme against a week ending on a Thursday, which the publisher's own voting cadence cannot produce, and the element's bar has been observed moving while those labels hold {{claim:sentiment:clm.aaii-bearish-high-conflict}}. No percentage is carried from it here.

Manager positioning is unavailable rather than unchanged: the NAAIM Exposure Index has been behind subscription-based access since August 1, 2026, leaving no current public reading of active-manager equity exposure {{claim:sentiment:clm.naaim-gate}}.

## Gaps and deviations

- The VIX daily archive still ended at the previous session at report time, so the reporting-day VIX close is taken from the same publisher's delayed-quote resource — a within-publisher deviation, not a fallback to an aggregator. That resource is regenerated at one URL and is not expected to reproduce after the next session opens.
- No public path to the exchange's own daily put/call statistics was available, so no exchange-level put/call ratio is asserted. The composite's put/call component is reported in its own right and is not a substitute for it.
- The Fear & Greed historical series carried a single datapoint, so the stated previous close could not be cross-checked and no day-over-day change of the composite is asserted.
- The AAII release lies outside the reporting day and is carried as marked context under its own voting-week interval.
- The survey page's one-year bearish extreme is reported as a publisher self-contradiction on the cadence of its own label, with no percentage carried from that element.
- The NAAIM Exposure Index is gated; no stale public row is carried forward as a proxy.
