## Scope

This macro segment covers the UTC reporting day of 20 October 2026, from 00:00 to 24:00 UTC, and is asserted as of 22:27:03 UTC. It draws on the official Treasury par yield curve, the Cboe VIX record, the ECB euro reference rate, the Reuters Trading Day column, the FOMC statement and calendar, and CME FedWatch.

## Session status

Tuesday, 20 October 2026 was a regular US session for stocks and Treasuries, since the NYSE holiday table lists no closure between Labor Day and Thanksgiving and Treasury published an official par yield curve for the date {{claim:macro:clm.session}}.

## Treasury yields

On Treasury's official daily par yield curve for 20 October, the 2-year yield stood at 4.79 percent at the short end of the curve {{claim:macro:clm.ust2y}}. The 10-year yield printed 5.12 percent on the same official curve {{claim:macro:clm.ust10y}}. The 30-year yield printed 5.42 percent on that curve for the date {{claim:macro:clm.ust30y}}.

Against the 19 October curve, the 2-year yield rose 2 basis points from 4.77 percent while the 10-year fell 3 basis points from 5.15 percent and the 20-year and 30-year tenors each fell 6 basis points {{claim:macro:clm.ust-moves}}. The gap between the 10-year and 2-year yields therefore narrowed to 0.33 percentage point from 0.38 the day before, a flattening in which the 3-basis-point fall at 10 years outweighed the 2-basis-point rise at 2 years {{claim:macro:clm.ust-2s10s}}.

In the Reuters Trading Day column, US yields were summarised as 5 basis points lower at the long end and 2 basis points higher at the short end {{claim:macro:clm.ust-column}}. Those column figures agree in direction with the official curve, the short-end figure equals the official 2-year rise, and the long-end figure lies between the official 10-year fall of 3 basis points and the 6-basis-point falls at 20 and 30 years {{claim:macro:clm.ust-reconcile}}. The column attributed the decline in longer-dated yields to oil prices pulling back sharply from six-month highs {{claim:macro:clm.yields-oil-driver}}.

## Volatility

The Cboe Volatility Index closed at 17.31 index points on 20 October, according to Cboe's delayed-quote record for the session {{claim:macro:clm.vix-close}}. Against the 19 October close of 18.44 points in Cboe's daily archive, the day-over-day change is -6.128 percent, matching the change Cboe itself states {{claim:macro:clm.vix-pct}}. During the session the index opened at 18.63 and traded between 17.25 and 18.86, per the same Cboe record {{claim:macro:clm.vix-range}}.

## Dollar

The Reuters Trading Day column, published at 21:00 UTC, described the dollar as down broadly, with sterling at a five-week high and the Canadian dollar at a one-month high among the biggest G10 gainers {{claim:macro:clm.dollar-column}}. The ECB euro reference rate for 20 October was 1.1215 US dollars per euro, against 1.1225 dollars per euro at the fixing of the previous day {{claim:macro:clm.eurusd}}. That fixing comes from a concertation the ECB says normally takes place around 14:10 CET, hours before the column was published, so its firmer dollar against the euro and the broad dollar decline in the column describe different instants and comparison bases and are reported side by side rather than as a conflict {{claim:macro:clm.dollar-reconcile}}.

## Fed policy and rate expectations

The federal funds target range in force through the session was 3-3/4 to 4 percent, set at the FOMC decision of 16 September, with the next decision due at the 27-28 October meeting {{claim:macro:clm.fed-range}}. A CME FedWatch view with data as of 05:12:28 CT on 20 October (10:12:28 UTC) priced an 83.9 percent probability that the Fed leaves the range unchanged at the 28 October decision {{claim:macro:clm.fedwatch-hold}}. The same view put the probability of a quarter-point hike to 4.00-4.25 percent at 16.1 percent, with no probability assigned to a cut {{claim:macro:clm.fedwatch-hike}}. The hold probability stood at 81.2 percent one day earlier, 77.9 percent one week earlier and 42.4 percent one month earlier on 18 September, when the view priced a hike as more likely than a hold {{claim:macro:clm.fedwatch-trend}}.

## Oil as the driver of the day

According to the Reuters Trading Day column, Brent and WTI crude futures touched fresh six-month peaks during the day, with Brent nudging 112 dollars a barrel and WTI rising above 110 dollars, before oil closed lower {{claim:macro:clm.oil}}. The column put the declines of the day at 0.7 percent for Brent and 1.8 percent for WTI crude futures at the close {{claim:macro:clm.oil-close}}.

## Gaps and caveats

- The reporting window runs to 2026-10-21T00:00:00Z, but this report is asserted as of 2026-10-20T22:27:03Z; nothing after that instant is observed, so the closing stretch of the window is not covered.
- Cboe's VIX_History.csv, the named anchor for the VIX close, ended at its 10/19/2026 row on every read for this report, so the 20 October close of 17.31 is taken from Cboe's delayed-quote record, a deviation within the same publisher; that record is regenerated at one URL and is not expected to reproduce once the next session opens, while the 10/19/2026 archive row anchors the prior close of 18.44.
- Reuters refused a browser-header fetch of the Trading Day column markup (HTTP 401), so each column excerpt is a figure-free span checked against cache-bypassed Firecrawl text and markdown renderings, and the column figures for yields and oil, with the rest of its FX line, are carried in provenance statements under paragraph locators, which weakens independent reproduction of those figures.
- No per-date artifact states a dollar-index level for 20 October: the Trading Day column gives only the direction of the dollar and the ECB reference rate covers the euro cross alone, fixed in the European afternoon, so no dollar-index or end-of-day cross-rate level is asserted.
- The 3-3/4 to 4 percent target range comes from the FOMC decision released on 16 September 2026, outside the reporting window; it is carried forward as the range in force on 20 October because the FOMC calendar lists no meeting between 15-16 September and 27-28 October.
- The CME FedWatch view carries a data vintage of 20 Oct 2026 05:12:28 CT (2026-10-20T10:12:28Z), hours before the US cash close, so its probabilities are a morning reading of the reporting day rather than an end-of-day one; the view is re-rendered on each request, so its readings are cited by typed locators without excerpts.
- No exchange settlement file was retrieved for Brent or WTI futures; the oil peaks and closing moves are figures of the Reuters Trading Day column, attributed to it and not anchored to an official settlement.
