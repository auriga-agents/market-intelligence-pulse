# Sentiment segment — 2026-10-07

Reporting window 2026-10-07T00:00:00Z to 2026-10-08T00:00:00Z, asserted as of 2026-10-07T22:26:17Z.

## Session status

Wednesday, 7 October 2026 was a regular US trading session, with no closure on the NYSE holiday table between Labor Day and Thanksgiving and a last VIX trade recorded that afternoon on Cboe's quote {{claim:sentiment:clm.cal.session}}.

## Volatility complex

The Cboe Volatility Index (VIX) closed the session at 15.08 on Cboe's own delayed quote for the index {{claim:sentiment:clm.vix.close}}. That close was 0.4664 percent above the prior session's close of 15.01 in Cboe's daily archive for the index {{claim:sentiment:clm.vix.chg}}.

VIX9D closed at 11.78 on its Cboe delayed quote for the session {{claim:sentiment:clm.vix9d.close}}. It finished 2.0781 percent below the prior session's close of 12.03 in Cboe's daily archive for that index {{claim:sentiment:clm.vix9d.chg}}.

VVIX closed at 83.18 on Cboe's delayed quote for that index {{claim:sentiment:clm.vvix.close}}. It ended 0.7144 percent above the prior session's close of 82.59 in Cboe's daily archive for the index {{claim:sentiment:clm.vvix.chg}}.

VIX9D therefore closed below VIX, 11.78 against 15.08 on the day, and fell while VIX rose over the session {{claim:sentiment:clm.vol.compare}}.

## Options positioning

Cboe had not yet published its daily put/call ratios for trade date 7 October 2026 when its statistics page was read, the page showing no data for the selected date {{claim:sentiment:clm.pcr.d7}}.

As marked prior-session context, Cboe's total put/call ratio for trade date 6 October 2026 was 0.82 on the exchange's daily statistics page for that date {{claim:sentiment:clm.pcr.d6.total}}. The equity put/call ratio for that prior session was 0.57 on the same statistics page {{claim:sentiment:clm.pcr.d6.equity}}.

## Composite gauge

CNN's Fear & Greed Index read 44.6, rated fear, in the reading stamped 22:07:59 UTC on 7 October 2026, a composite gauge reading rather than an exchange close {{claim:sentiment:clm.cnn.fg}}. The resource states a previous-close reading of 47.2, above the current level, but its historical series held no prior datapoint to confirm that figure {{claim:sentiment:clm.cnn.prev}}. The resource's one-week comparator puts the gauge at 30.26 one week before the reporting day, below the current reading {{claim:sentiment:clm.cnn.week}}.

Stock price strength (1.8, extreme fear), stock price breadth (2.4, extreme fear) and put/call options (30.4, fear) were the three of seven components rated fear or extreme fear in the same reading {{claim:sentiment:clm.cnn.comp.fear}}. Market volatility (50, neutral) was the one neutral component, while market momentum (63.6, greed), safe haven demand (70.8, greed) and junk bond demand (93.2, extreme greed) were the three components rated greed or extreme greed in that reading {{claim:sentiment:clm.cnn.comp.greed}}.

## Surveys

AAII's latest published survey, for the week ending September 30, 2026, found 46.5% of respondents bearish on where the market will be in six months, carried here as out-of-window context {{claim:sentiment:clm.aaii.bear}}. The same release put bullish sentiment at 34.6% and neutral at 18.9%, a bull-bear spread of -11.9 percentage points, with bearish sentiment above the 31.5% average the results panel displays {{claim:sentiment:clm.aaii.mix}}. Bearish sentiment had eased from 48.1% in the week ending September 23, 2026, a decline of 1.6 percentage points week over week {{claim:sentiment:clm.aaii.wow}}.

Because AAII voting runs Thursday through Wednesday with results published on Thursday, the survey week containing 7 October 2026 publishes only on 8 October, outside this reporting window {{claim:sentiment:clm.aaii.cadence}}.

The NAAIM Exposure Index has been subscription-based since August 2026 and its public table runs three months behind, so no current reading is available to report {{claim:sentiment:clm.naaim.gate}}.

Michigan's final September 2026 Index of Consumer Sentiment stood at 48.1, down from 51.7 in August, according to the survey's own front table {{claim:sentiment:clm.umich.sep}}. The next Michigan release, preliminary October data, is scheduled for Friday, 9 October 2026, after this reporting window closes {{claim:sentiment:clm.umich.next}}.

## Gaps

- Reporting window: The reporting window runs to 2026-10-08T00:00:00Z but the report is asserted at 2026-10-07T22:26:17Z; the remaining hours of the UTC day are unobserved, after the US sessions these gauges measure had closed.
- Volatility complex: Anchor deviation within the publisher: at the read Cboe's daily archives ended at the prior session (VIX_History.csv at 10/06/2026, VIX9D_History.csv at 10/06/2026, VVIX_History.csv at 10/06/2026), so the 2026-10-07 closes of VIX, VIX9D, VVIX come from Cboe's delayed-quote resources rather than archive rows. Those quote records are regenerated at one URL and are not expected to reproduce once the next session opens; the archives' 10/06/2026 rows anchor the prior closes.
- Options positioning: Cboe's daily put/call ratios for trade date 7 October 2026 were not yet published at the read, the page showing no data for the selected date; no aggregator print is substituted, and the prior session's ratios appear only as marked context.
- Options positioning: The 6 October 2026 total and equity put/call ratios predate the window and are carried as marked context scoped to their own trade date.
- Composite gauge: CNN's fear_and_greed_historical series carried a single datapoint, the current reading, so the stated previous_close of 47.2 could not be cross-checked; the day-over-day comparison is reported at medium confidence and no day-over-day percentage is derived. The previous_1_week comparator is not dated by the resource and is scoped to the day one week before the reporting day, also at medium confidence.
- Surveys: AAII publishes on Thursday for a Thursday-to-Wednesday voting week, so its latest release, for the week ending September 30, 2026, predates the window and is carried as context; no survey reading exists for 7 October 2026 itself, whose voting week publishes on 8 October.
- Surveys: The NAAIM Exposure Index is subscription-gated since August 1, 2026 and its public table is delayed three months, so no current public reading exists; the stale public row is not carried forward as a proxy.
- Surveys: Michigan's latest published results, the September 2026 final, predate the window and are carried as context; the next release, preliminary October data, falls on 9 October 2026, after the window.
- Surveys: Michigan's page dates neither the release nor the interview period of the September results it shows, so those figures are scoped to their survey months and are not described as released on any particular day.
