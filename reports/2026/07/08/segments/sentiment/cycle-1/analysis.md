# Sentiment Segment - 2026-07-08

> Wednesday 2026-07-08 kept the market in fear, but the signal was uneven rather than capitulatory. CNN's composite slipped only 1 point to 42 after the close, while official Cboe VIX data showed a much sharper intraday hedging bid: VIX reached 18.91 before settling at 16.90. The FOMC minutes added a rate-risk catalyst, but the final sentiment read was still a controlled risk-off tape rather than a disorderly break.

## Composite sentiment

The **CNN Fear & Greed Index printed 42** after the 2026-07-08 session, with CNN still classifying fear as the emotion driving the US market [C-2026-07-08-SENT-FEAR-GREED]. The daily move was modest: **down 1 point from the previous close of 43** [C-2026-07-08-SENT-FEAR-GREED-DAY]. The one-week comparison was still positive at **+12 points from 30 one week earlier**, so the early-July recovery had not disappeared even though the composite stayed below neutral [C-2026-07-08-SENT-FEAR-GREED-WEEK].

The slow retail layer remained stale and bearish. AAII's latest visible survey during collection was still the week ending 2026-07-01: **31.4% bullish**, **42.3% bearish**, and a **-10.9 percentage-point bull-bear spread** [C-2026-07-08-SENT-AAII-BULL, C-2026-07-08-SENT-AAII-BEAR, C-2026-07-08-SENT-AAII-SPREAD]. That reading is structural context for the July 8 report, not a fresh Wednesday reaction, because the next AAII release was not yet visible during collection.

## Volatility

Volatility was the clearest stress channel. Cboe's official VIX history file shows **VIX closing at 16.90** on 2026-07-08, **up 0.77 point from 16.13** at the July 7 close [C-2026-07-08-SENT-VIX, C-2026-07-08-SENT-VIX-CHANGE]. The more important detail is the intraday range: VIX hit **18.91** before settling, a sharp hedging bid that faded before the close [C-2026-07-08-SENT-VIX-INTRADAY-HIGH].

The term-structure layer was not fresh enough for a July 8 claim. FRED showed **VXVCLS at 19.01 for 2026-07-07** as the latest available 3-month volatility close during collection, but no July 8 VXV close was exposed yet [C-2026-07-08-SENT-VXV-PRIOR]. That means the report can say short-volatility demand rose on the day, but it should not assert a fresh contango or backwardation reading for July 8.

## Options positioning

Options positioning stayed defensive in the Cboe snapshot. Cboe's daily market-statistics table showed a **total put/call ratio of 0.90**, **equity put/call at 0.69**, **index put/call at 1.01**, and **SPX+SPXW put/call at 1.24** at collection time [C-2026-07-08-SENT-CBOE-PUTCALL, C-2026-07-08-SENT-CBOE-EQUITY-PUTCALL, C-2026-07-08-SENT-CBOE-INDEX-PUTCALL, C-2026-07-08-SENT-CBOE-SPX-PUTCALL]. These are mutable daily-statistics snapshots, not immutable dated closes, so the interpretation stays medium-confidence: index protection demand remained elevated, while single-stock options were still call-heavy enough to keep equity put/call below 1.0.

CNN's 5-day average put/call ratio was **0.63**, still below the bearish 1.0 threshold and classified as neutral [C-2026-07-08-SENT-PUTCALL-5D]. This fits the composite: fear was present, but not a full options panic.

## Flow and catalyst context

ETF flow evidence was not fresh enough for a July 8 per-ticker claim. The latest ETF.com daily-flow article found during collection covered **July 1 flows**, not July 8 flows, so the segment makes no current SPY, QQQ, TLT, GLD, or USO flow assertion [C-2026-07-08-SENT-ETF-FLOWS-STALE].

The day's macro catalyst was the Fed minutes. Reuters reported that inflation concerns had grown at the June meeting, that a few participants saw a case for raising rates, and that interest-rate futures maintained bets on a September hike even though the immediate market reaction was muted [C-2026-07-08-SENT-FED-MINUTES-RISK]. That explains why the tape could produce a VIX spike without turning into a broad sentiment collapse: the policy risk was real, but not a surprise severe enough to break positioning.

## Data gaps and conflicts

- CNN's component chart showed a VIX component value of 15.94 updated at 4:15 p.m. ET, while Cboe's official history file later showed the July 8 VIX close at 16.90. The official Cboe close is used for VIX claims; CNN is used for CNN's own composite and component classifications.
- FRED had not yet exposed a 2026-07-08 VXVCLS close during collection. The latest visible VXV value was 19.01 for 2026-07-07, so no fresh July 8 term-structure claim is made.
- Cboe daily options ratios are mutable publication snapshots. They are useful for the direction of options demand but are not treated as final, timestamped July 8 closes.
- ETF.com did not expose a fresh July 8 SPY, QQQ, TLT, GLD, or USO daily-flow article during collection. The flow layer is therefore recorded as stale/unavailable rather than inferred from price action.

## Read

**Fear held, but panic did not.** The composite slipped from 43 to 42 and remained in fear, VIX rose on the close and spiked hard intraday, and index put/call ratios stayed put-heavy. But the fear was contained: CNN's one-week Fear & Greed change was still positive, VIX closed well below its intraday high, equity put/call stayed below 1.0, and the AAII survey was stale rather than newly worsening. The clean read is a policy-risk wobble around the Fed minutes, not a capitulation event.

## Provenance

- `S-2026-07-08-301` - CNN Fear & Greed composite, previous close, one-week value, and options component.
- `S-2026-07-08-302` - Cboe VIX official history file (VIX_History.csv).
- `S-2026-07-08-303` - Cboe daily options-ratio snapshot.
- `S-2026-07-08-304` - AAII sentiment survey.
- `S-2026-07-08-305` - FRED VXVCLS 3-month volatility series.
- `S-2026-07-08-306` - Reuters FOMC-minutes catalyst context.
- `S-2026-07-08-307` - ETF.com stale flow-reference evidence.

All material numbers in this segment are backed by `sources.yaml` and `claims.jsonl`; unavailable fresh flow and term-structure observations are disclosed as gaps rather than estimated.
