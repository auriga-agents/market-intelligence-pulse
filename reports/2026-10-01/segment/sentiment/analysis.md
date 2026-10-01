# Sentiment segment — 2026-10-01

Reporting window 2026-10-01T00:00:00Z to 2026-10-02T00:00:00Z, asserted as of 2026-10-01T22:24:19Z; the remainder of the UTC day after that instant was not observed.

## Overview

Sentiment on 1 October leaned defensive, with CNN's composite gauge rated fear and AAII bears outnumbering bulls in the survey week released that day, while implied volatility stayed contained as the VIX finished the session little changed {{claim:sentiment:clm.overview}}.

## CNN Fear & Greed Index

CNN's Fear & Greed Index composite stood at 28.1 with a fear rating in the post-close reading of its graph-data resource {{claim:sentiment:clm.cnn-composite}}. The same resource lists previous-close, one-week, one-month and one-year comparator scores of 30.8, 35.7, 44.9 and 52.5, each above the current reading, though its historical series held no earlier datapoint against which to cross-check them {{claim:sentiment:clm.cnn-comparators}}. Stock price strength and stock price breadth were the weakest components, both rated extreme fear with scores of 0.4 and 0.2 respectively in that same reading {{claim:sentiment:clm.cnn-components-extreme-fear}}. Market momentum, put and call options and safe-haven demand were rated fear at 28.2, 36 and 35.8, while market volatility and junk bond demand were rated neutral at 50 and 46 in the same reading {{claim:sentiment:clm.cnn-components-other}}. With five of the seven components in fear or extreme fear and none in greed, the composite's fear rating reflects broad rather than isolated weakness across its inputs {{claim:sentiment:clm.cnn-component-balance}}.

## AAII Sentiment Survey

AAII publishes weekly results on Thursdays for voting that runs Thursday through Wednesday, so its survey for the week ending 30 September 2026 is the release that fell on the reporting day {{claim:sentiment:clm.aaii-release-day}}. Bullish sentiment stood at 34.6 percent of that week's votes in the survey {{claim:sentiment:clm.aaii-bullish}}. Neutral sentiment stood at 18.9 percent of the votes cast that week {{claim:sentiment:clm.aaii-neutral}}. Bearish sentiment stood at 46.5 percent, the largest of the three shares that week {{claim:sentiment:clm.aaii-bearish}}. The bull-bear spread was -11.9 percentage points, as printed on the survey page for that week {{claim:sentiment:clm.aaii-bull-bear-spread}}.

Week over week, bullish sentiment rose 1.9 percentage points from 32.7 percent, bearish sentiment fell 1.6 percentage points from 48.1 percent and neutral sentiment slipped 0.3 percentage point from 19.2 percent in the prior week's results {{claim:sentiment:clm.aaii-week-over-week}}. Bearish sentiment ran well above its historical average of 31.5 percent, while bullish and neutral readings sat below their averages of 37.5 and 31.0 percent as shown on the survey page {{claim:sentiment:clm.aaii-versus-average}}.

AAII's historical-view panel dates its one-year bearish high to a week ending 10/1/2026, a Thursday that matches neither the survey's Thursday-through-Wednesday voting weeks nor any of the weekly rows shown on the page, so this report carries no figure from that element {{claim:sentiment:clm.aaii-bearish-high-conflict}}.

## Cboe volatility indexes

The Cboe Volatility Index closed the session at 16.39 index points according to Cboe's delayed quote for the index {{claim:sentiment:clm.vix-close}}. That close was 0.306 percent above the prior close of 16.34 recorded in Cboe's daily history file for the index {{claim:sentiment:clm.vix-change}}.

Cboe's VVIX index closed at 92.01 index points on its delayed quote for the session {{claim:sentiment:clm.vvix-close}}. VVIX rose 2.8274 percent from the prior close of 89.48 in Cboe's daily history file for that index {{claim:sentiment:clm.vvix-change}}.

Cboe's nine-day VIX9D index closed at 14.0 index points on its delayed quote for the session {{claim:sentiment:clm.vix9d-close}}. VIX9D fell 1.4085 percent from the prior close of 14.2 in Cboe's daily history file for that index {{claim:sentiment:clm.vix9d-change}}.

With VIX9D closing below the VIX, the shorter-dated volatility gauge ended the session under the benchmark, a shape that points to no acute near-term stress being priced {{claim:sentiment:clm.vix-term-structure}}.

## Options positioning

Cboe's daily options statistics page for 1 October 2026 showed no put/call ratios table when read after the close, so no exchange put/call ratio is reported for the reporting day {{claim:sentiment:clm.cboe-put-call-2026-10-01-absent}}. The latest published total put/call ratio, for the 30 September 2026 trade date, was 0.88 and is carried here only as prior-session context {{claim:sentiment:clm.cboe-total-put-call-2026-09-30}}. On that same trade date the equity put/call ratio was 0.53 and the index put/call ratio was 1.03 on Cboe's daily statistics page {{claim:sentiment:clm.cboe-equity-index-put-call-2026-09-30}}.

## Gaps and caveats

- The window after 2026-10-01T22:24:19Z was not observed, and no gauge reading from that remainder of the UTC day is included.
- The VIX, VVIX and VIX9D closes come from Cboe's delayed-quote records because the daily history files still ended at 30 September at both reads; those records are regenerated at one address and are not expected to reproduce after the next session opens.
- CNN's historical series held only the current datapoint, so the comparator scores are reported as published without a cross-check and no day-over-day change is derived.
- Cboe had not published put/call ratios for 1 October at either read; the 30 September ratios appear only as prior-session context, and no aggregator print is substituted.
- The NAAIM Exposure Index moved to subscription-based access on 1 August 2026 and its public data runs three months behind, so no current reading is available.
- AAII's one-year bearish high is dated to a week that conflicts with the survey's own cadence, so no figure is carried from it.
