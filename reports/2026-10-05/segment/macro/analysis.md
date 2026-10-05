# Macro segment: 5 October 2026

This report covers the UTC day of Monday 5 October 2026 and is asserted as of 22:31:58 UTC on that day. Levels are anchored on official publisher data from Treasury, Cboe, the ECB, the Federal Reserve and ISM, with CME FedWatch for rate expectations and the Reuters Trading Day column for the session narrative.

## Session status

Monday 5 October 2026 was a regular US session, with no NYSE holiday on the date and an official Treasury par yield curve published for it {{claim:macro:clm.session-regular}}.

## Rates

The official par yield curve put the 10-year Treasury at 5.31 percent on the reporting day {{claim:macro:clm.ust10y}}. The 2-year tenor printed 4.84 percent on the same official curve {{claim:macro:clm.ust2y}}. The 30-year tenor stood at 5.66 percent on that curve as well {{claim:macro:clm.ust30y}}. Against the 2 October curve, the 3-month, 10-year and 30-year tenors each rose 3 basis points, the 2-year rose 1 basis point and the 5-year was unchanged {{claim:macro:clm.curve-moves}}. The 2s10s spread widened to 0.47 percentage point from 0.45 on 2 October, a steepening of 0.02 percentage point on the official curve {{claim:macro:clm.2s10s}}. The 10-year reading of 5.31 percent was the highest daily reading of 2026 so far in the official file {{claim:macro:clm.ust10y-year-high}}. Reuters' Trading Day column described the 10-year and 30-year as posting their highest closes in over two decades {{claim:macro:clm.col-bonds-two-decades}}.

## Fed policy and expectations

The federal funds target range in force on the reporting day was 3.75 to 4.00 percent, set by the quarter-point increase the FOMC decided on 16 September {{claim:macro:clm.policy-range}}. CME FedWatch, at a data vintage of 10:17:10 UTC on 5 October, priced a 22.7 percent probability of a quarter-point hike at the 28 October meeting {{claim:macro:clm.fedwatch-hike}}. The same view put the probability of an unchanged rate at 77.3 percent and assigned no probability to a cut {{claim:macro:clm.fedwatch-hold}}. Its comparator columns put the hike probability at 22.1 percent a day earlier, 70.9 percent a week earlier and 15.8 percent a month earlier in the same view {{claim:macro:clm.fedwatch-comparators}}. A Reuters report on the ISM release, read later in the day, said markets were pricing a roughly 26 percent chance of a hike this month, down from about 71 percent last week, citing FedWatch {{claim:macro:clm.wire-fedwatch-26}}.

## Data

The ISM Services PMI registered 54.9 percent for September, down from 55.4 percent in August, in the report released on 5 October {{claim:macro:clm.ism-pmi}}. The ISM services Prices Index rose to 74 percent from 72.6 percent in August, its highest reading since July 2022 according to the report {{claim:macro:clm.ism-prices}}.

## Volatility

The Cboe Volatility Index closed at 15.52 on Cboe's delayed quote, with the last trade stamped at 20:15:01 UTC {{claim:macro:clm.vix-close}}. The day-over-day change in the VIX close is 1.3717 percent against the 2 October archive close of 15.31, matching the change Cboe publishes for the index {{claim:macro:clm.vix-change}}.

## Dollar and FX

The ECB euro reference rate for 5 October was 1.1204 US dollars per euro in the official daily release {{claim:macro:clm.eurusd-ref}}. The day-over-day change in that reference rate is -0.19 percent, measured from the 2 October fixing of 1.1225 dollars per euro in the ECB history {{claim:macro:clm.eurusd-change}}. Reuters' Trading Day column reported the euro down 0.3 percent at a 17-month low around 1.12 dollars, and the dollar index at an 18-month high {{claim:macro:clm.wire-euro-dollar}}. The same column reported the Brazilian real up 4 percent, its biggest rise in four years {{claim:macro:clm.wire-real}}. Its author argued that the dollar is again proving the cleanest dirty shirt as the big beneficiary of political and bond-market uncertainty across Europe, the UK and Japan {{claim:macro:clm.wire-dollar-narrative}}.

## Commodities

The column reported oil down 2 percent and gold little changed above 4,100 dollars an ounce {{claim:macro:clm.wire-oil-gold}}.

## Next session

As read on 5 October, the column lists US August trade data, a 58 billion dollar auction of 3-year notes and remarks by Fed officials John Williams, Lorie Logan and Michelle Bowman for the next session {{claim:macro:clm.next-session}}.

## Gaps and limitations

- The reporting window runs to 2026-10-06T00:00:00Z, but the report is asserted at 2026-10-05T22:31:58Z; market moves after that instant, including late trading in currencies and futures, are not observed.
- Cboe's VIX_History.csv ended with the 10/02/2026 row when read, so the 5 October VIX close comes from Cboe's delayed quote, a record regenerated at one URL that is not expected to reproduce once the next session opens; the archive row anchors only the 2 October prior close of 15.31, which equals the quote's prev_day_close.
- The Reuters column markup answered HTTP 401 to a browser-header request and the ISM report page returned a 922-byte document without the report, so excerpts from the Reuters column, the Reuters ISM article and the ISM report are figure-free text from the Firecrawl-rendered extraction, located by paragraph, with the figures carried in the provenance statements; the Reuters article was treated like the same publisher's column and not separately probed.
- No per-date primary artifact states a dollar index level and the column reports only an 18-month high, so no index level is asserted. Spot currencies have no official close: the euro level is anchored on the ECB reference rate, while the column's 0.3 percent euro fall and its level around $1.12 are session observations on a different basis from the change between two ECB fixings.
- The FedWatch view carries a data vintage of 5 Oct 2026 05:17:10 CT (2026-10-05T10:17:10Z), a morning reading taken before the 10:00 a.m. ET ISM release and hours before the US close, beside a QuikStrike entitlement notice; its probabilities are not an end-of-day reading, and a Reuters report on the ISM release later cited roughly 26 percent for a hike.
- The target range comes from the FOMC decision released on 16 September 2026 at 2:00 p.m. EDT, outside the window; it is carried forward as the range in force on 5 October, consistent with FedWatch naming 375-400 basis points the current target rate.
- The ISM figures measure September 2026, with August for comparison, while the release itself fell inside the window on 5 October; the report page breadcrumb still reads September 2025 while its body heading reads September 2026, and the body is used.
- The ECB publishes reference-rate levels and no change figure, so the -0.19 percent change is computed from the 2 and 5 October fixings and has no published percentage to reproduce.
- No per-date settlement for crude oil or gold was retrieved; the oil and gold moves are the column's session observations and no settlement level is asserted.
