# Macro segment — 2026-09-18

Reporting window 2026-09-18T00:00:00Z to 2026-09-19T00:00:00Z, asserted as of 2026-09-18T22:19:00Z. All levels are taken from primary-official per-date publications; the one deviation from the segment's preferred anchor set is recorded in the gaps below.

## Rates and the Treasury curve

The U.S. Treasury daily par yield curve for the reporting day put the 2-year tenor at 4.76 percent on the official published curve {{claim:macro:clm.ust-2y-level}}. The same curve put the 10-year tenor at 5.01 percent for the reporting day {{claim:macro:clm.ust-10y-level}}. At the long end the 30-year tenor printed 5.34 percent on that same official curve {{claim:macro:clm.ust-30y-level}}.

Against the preceding business day the front end led the move, with the 2-year up nine basis points, the 10-year up seven basis points and the 30-year up five basis points from their published levels of the day before {{claim:macro:clm.ust-day-change}}. The 2s10s par spread narrowed from 27 basis points to 25 basis points across those two business days, a bear flattening in which both tenors rose and the front end rose more {{claim:macro:clm.curve-2s10s}}. The benchmark tenor therefore regained a 5 percent handle, recovering the whole of the preceding business day's decline in that part of the curve {{claim:macro:clm.10y-five-percent}}.

## Volatility

The Cboe Volatility Index closed the reporting-day session at 14.81 index points on the exchange's own quote record {{claim:macro:clm.vix-close}}. That is a decline of 4.0803 percent measured against the prior session's archived closing level {{claim:macro:clm.vix-change-pct}}. That prior close of 15.44 index points is carried from the exchange's dated daily archive row for the previous business day, which is also the last row that archive holds {{claim:macro:clm.vix-prev-close}}.

## Dollar

The European Central Bank euro foreign exchange reference rate for the reporting day fixed the euro at 1.1460 US dollars per euro in the official daily release {{claim:macro:clm.eurusd-level}}. Against the preceding publication day's reference rate that is a fall of 0.1829 percent in the euro leg of the cross {{claim:macro:clm.eurusd-change-pct}}. On the only primary-official cross retrievable for the reporting day the dollar therefore firmed, and no dollar-index level is asserted anywhere in this segment {{claim:macro:clm.dollar-firmer}}.

## Policy expectations

The CME FedWatch target-rate view for the reporting day carried a 53.1 percent implied probability of a move to the 400-425 basis point range at the October meeting {{claim:macro:clm.fedwatch-hike-prob}}. The same view showed the current target range at 375-400 basis points, with ease, no-change and hike probabilities of 0.0, 46.9 and 53.1 percent on that reading of the October meeting {{claim:macro:clm.fedwatch-current-range}}. Its own comparator columns put the probability of that higher range at 55.4 percent one day earlier, 42.5 percent one week earlier and 7.2 percent one month earlier on the same published comparison {{claim:macro:clm.fedwatch-comparators}}.

## Policy context, outside the window

The reporting day's rate repricing follows a decision taken two business days earlier, when the Federal Open Market Committee raised the federal funds target range by a quarter point to 3-3/4 to 4 percent on a unanimous vote, an event that lies outside this reporting window and is carried as context only {{claim:macro:clm.fomc-hike-context}}.

## Read-through

Taken together, the reporting day reads as a repricing of further policy tightening rather than as a risk-aversion impulse, because rising yields and a firmer dollar coincided with falling implied equity volatility and a still better-than-even October hike probability {{claim:macro:clm.macro-synthesis}}.

## Gaps

- **Preferred dollar anchor unreachable.** The Reuters "Trading Day" column for the reporting day returned HTTP 404 at its constructed address and a targeted search for it timed out; the dollar is anchored instead on the ECB euro reference rates, an official per-date release.
- **No dollar-index level.** Neither primary publisher used here quotes a dollar index, and the ICE DXY aggregator lags the reporting day, so only the euro cross direction is asserted.
- **No publisher-stated euro change figure.** The ECB publishes levels and no day-over-day percentage, so the euro move stands at the precision of the two published levels behind it.
- **VIX archive lag.** The Cboe daily archive still ended at the previous business day after the close, so the reporting-day close comes from the publisher's regenerated delayed-quote resource and is not expected to reproduce once the next session opens.
- **FedWatch vintage.** The target-rate table rendered under a limited entitlement and stamps itself 18 Sep 2026 04:58:03 CT, a morning reading of the reporting day rather than an end-of-day one.
- **FOMC decision out of window.** The 16 September 2026 decision is carried as marked context and is not counted as a reporting-day event.
