# Macro segment — 2026-10-09

This report covers the UTC day from 2026-10-09T00:00:00Z to 2026-10-10T00:00:00Z and is asserted at 2026-10-09T22:21:08Z; levels are anchored on per-date official files wherever the publisher provides one.

## Session status

Friday, 9 October 2026 was a regular US trading session, with no closure in the NYSE 2026 holiday table, no SIFMA early close and a Treasury par yield curve row published for the date {{claim:macro:clm.session}}.

## Treasury yields

The 10-year Treasury par yield stood at 5.24 percent on the official daily curve for 9 October {{claim:macro:clm.ust-10y}}. The 2-year par yield printed 4.80 percent on the same official curve {{claim:macro:clm.ust-2y}}. Compared with the 8 October row, the 2-year rose 5 basis points, the 5-year 3 basis points and the 10-year 2 basis points, while the 30-year held its level {{claim:macro:clm.ust-moves}}. The 2s10s spread therefore narrowed from 0.47 to 0.44 percentage point, a flattening led by the front end of the curve {{claim:macro:clm.ust-2s10s}}.

## Volatility

The Cboe Volatility Index closed at 14.84 on the Cboe delayed quote, with the last trade stamped 16:15:01 US Eastern {{claim:macro:clm.vix-close}}. Measured against the prior close of 15.41 in the Cboe daily archive, the day-over-day change is -3.6989 percent as published by Cboe {{claim:macro:clm.vix-change}}.

## Dollar

The ECB euro reference rate for 9 October was 1.1206 US dollars per euro in the official daily release {{claim:macro:clm.eurusd-level}}. That is 0.18 percent above the rate of 1.1186 dollars for 8 October, meaning the dollar weakened against the euro between the two reference rates {{claim:macro:clm.eurusd-change}}. No dollar-index level or wire session narrative is asserted for the day, as the gaps below explain.

## Fed expectations

In its data vintage stamped 9 Oct 2026 05:07:43 CT (2026-10-09T10:07:43Z), CME FedWatch put the probability of a hike at the 28 October 2026 meeting at 17.2 percent, a morning reading of the reporting day {{claim:macro:clm.fed-hike}}. The same vintage priced no change at 82.8 percent and a cut at 0.0 percent, against a current target rate of 375-400 basis points {{claim:macro:clm.fed-hold}}. Hike pricing has eased over the past week, down from 22.1 percent in the column dated 2 October and 17.7 percent in the column dated 8 October {{claim:macro:clm.fed-trend}}.

## Consumer sentiment and inflation expectations

The preliminary October 2026 University of Michigan Index of Consumer Sentiment stood at 46.3 on the survey results page {{claim:macro:clm.umich-ics}}. Against the September reading of 48.1, the month-over-month change is -3.7 percent as printed in the survey table {{claim:macro:clm.umich-ics-change}}. Current Economic Conditions fell to 44.7 from 50.9 while the Index of Consumer Expectations rose to 47.3 from 46.3 in the same preliminary results table {{claim:macro:clm.umich-components}}. Year-ahead inflation expectations rose to 4.7 percent from 4.6 percent and long-run expectations to 3.5 percent from 3.4 percent, according to the survey director commentary {{claim:macro:clm.umich-inflation}}.

## Calendar ahead

SIFMA lists Columbus Day on Monday 12 October among its US holiday recommendations for trading in dollar-denominated government securities, while the NYSE 2026 holiday table lists no closure in October {{claim:macro:clm.sifma-columbus}}.

## Gaps and deviations

- Reporting window: The report is asserted at 2026-10-09T22:21:08Z while the reporting window runs to 2026-10-10T00:00:00Z, so the rest of the UTC day is unobserved. No US cash session trades in those hours, but currency and futures prices can still move after the asserted instant.
- Dollar: The Reuters Trading Day column, the preferred dollar anchor, answered HTTP 404 at both known slugs for 2026-10-09 (the graphic and the plain form) on cache-bypassed Firecrawl scrapes at 22:08Z. The dollar is anchored instead on the ECB euro reference rate, a primary-official per-date release, so the deviation resolves upward rather than to an aggregator; no wire session narrative, dollar threshold or driver attribution is carried.
- Dollar: No primary publisher states a per-date dollar-index level, and an aggregator ICE DXY print lags by a day and is not a same-day anchor, so no dollar-index level is asserted. Spot currency trading has no official close; the ECB file states one reference rate per date, not an end-of-session price.
- Volatility: Cboe VIX_History.csv ended at its 10/08/2026 row when read at 2026-10-09T22:07:35Z, so the 9 October VIX close is taken from the Cboe delayed-quote resource, a deviation within the publisher rather than a downgrade to an aggregator. That record is regenerated at one URL and is not expected to reproduce once the next session opens; the prior close of 15.41 rests on the immutable 10/08/2026 archive row, which equals the quote prev_day_close.
- Fed expectations: The FedWatch target-rate table carries the vintage 9 Oct 2026 05:07:43 CT (2026-10-09T10:07:43Z), hours before the US cash close, so its probabilities are a morning reading of the reporting day rather than an end-of-day one. The view is re-rendered on every request under a trial-entitlement notice, so its figures are cited by table and timestamp locators without excerpts. An earlier read at 2026-10-09T22:08:53Z carried the vintage 9 Oct 2026 04:57:29 CT with every cited probability unchanged.
- Dollar: The ECB publishes reference-rate levels and no change figure, so the 0.18 percent move is computed from the two dated levels with no published percentage to reproduce.
- Consumer sentiment: The Surveys of Consumers page states no release date or interview period for its preliminary October 2026 results and names only the next release, final October data on Friday, 23 October 2026 at 10am ET. The figures are scoped to their survey months and are not described as released on the reporting day.
