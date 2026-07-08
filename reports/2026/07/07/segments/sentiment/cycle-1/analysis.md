# Sentiment Segment - 2026-07-07

> Tuesday 2026-07-07 cracked the calm. After Monday's post-holiday relief rally pulled sentiment from fear toward neutral, the Samsung-led chip selloff and the Iran/Hormuz oil shock pushed the CNN Fear & Greed Index back down to fear territory. Volatility rose, put/call ratios jumped, and the options surface tilted noticeably more defensive — but the slow AAII retail survey, still stuck on last week's bearish reading, had not yet caught up to either the bounce or the reversal.

## Composite sentiment

The **CNN Fear & Greed Index printed 43** ('fear is driving the US market') after the 2026-07-07 session, **down 2 points from 45** ('neutral') at the July 6 close [C-2026-07-07-SENT-FEAR-GREED, C-2026-07-07-SENT-FEAR-GREED-DAY]. The one-week change remained positive at **+13 points from 30 one week earlier**, so the post-holiday rebound survived Tuesday's pullback — just at a lower level [C-2026-07-07-SENT-FEAR-GREED-WEEK]. The index sat just below the neutral band (45–55), meaning the day's damage was enough to flip the composite label from neutral back to fear.

The retail survey layer did not move. The latest AAII survey, released July 2 for the week ending July 1, still showed **bullish sentiment at 31.4%** and **bearish sentiment at 42.3%**, leaving the **bull-bear spread at -10.9 percentage points** [C-2026-07-07-SENT-AAII-BULL, C-2026-07-07-SENT-AAII-BEAR, C-2026-07-07-SENT-AAII-SPREAD]. The next AAII release is July 9, so this reading was already one calendar week stale relative to the July 7 session and should be treated as structural context rather than a real-time signal.

## Volatility

Volatility confirmed the risk-off shift. Cboe's official VIX history file shows **VIX closing at 16.13** on 2026-07-07, **up 0.56 point from 15.57** at the July 6 close [C-2026-07-07-SENT-VIX, C-2026-07-07-SENT-VIX-CHANGE]. The session **intraday high was 16.64**, 0.51 point above the close, indicating that the peak hedging bid arrived mid-session before a modest late pullback [C-2026-07-07-SENT-VIX-INTRADAY-HIGH]. VIX remained below its 50-day moving average (approximately 19.54 per CNN's component chart), so the volatility sub-indicator stayed classified as neutral rather than fear inside the composite.

## Options positioning

The options surface shifted sharply toward protection. Cboe's daily market-statistics snapshot showed a **total put/call ratio of 0.90** and an **equity put/call ratio of 0.69** at collection time, up from **0.79** and **0.53** respectively in the July 6 snapshot [C-2026-07-07-SENT-CBOE-PUTCALL, C-2026-07-07-SENT-CBOE-EQUITY-PUTCALL]. The **index put/call ratio crossed above 1.0 to 1.01**, and the **SPX+SPXW put/call ratio reached 1.24**, the most put-heavy major index ratio in the snapshot [C-2026-07-07-SENT-CBOE-INDEX-PUTCALL, C-2026-07-07-SENT-CBOE-SPX-PUTCALL]. These are mutable daily snapshots rather than dated closes, but the direction is unambiguous: institutional hedging demand picked up on the same day the VIX rose and the chip basket sold off.

The CNN 5-day average put/call ratio was **0.63**, up from **0.62** the prior day, and CNN reclassified it from greed to neutral as the rolling average absorbed Tuesday's heavier put activity [C-2026-07-07-SENT-PUTCALL-5D]. This is the only composite component that moved against the prior day's greed signal.

## Data gaps and conflicts

- ETF.com did not expose a dated 2026-07-07 per-ticker daily-flow article for SPY, QQQ, TLT, GLD, or USO during collection. The latest daily-flow articles on the ETF.com section index are dated July 2 (LQD) and July 1 (SMH). This is a data gap, not a signal: the segment makes no ETF-flow claim rather than inferring flows from price action.
- The Cboe VIX term-structure page did not render dated, usable values during collection; it serves a live-data widget whose current table is populated by client-side JavaScript. No July 7 VXV close or contango/backwardation reading is asserted.
- Cboe daily statistics ratios are mutable snapshots collected after the July 8 session open, not dated July 7 closes. They are kept at medium confidence and clearly labelled as publication snapshots.
- The CNN Fear & Greed July 7 reading (43) was obtained from the 'Previous close' field on the page's July 8 intraday snapshot; the page does not expose a separate timestamp for the previous-close value. The July 7 reading's own publication timestamp is approximated from CNN's usual post-close update pattern (~21:00 ET).

## Read

**A sentiment air pocket, not a panic.** The fast gauges flipped back to fear on cue: Fear & Greed dropped from neutral to 43, VIX rose for the first time in the cycle, and put/call ratios jumped across total, equity, index, and SPX surfaces. But the move is orderly — VIX is still below its 50-day average, the Fear & Greed is still 13 points above its level one week ago, and the index put/call ratio only barely crossed 1.0. The slow AAII survey remains stuck at a bearish -10.9-point spread from before the holiday, so the retail layer has not yet registered either the Monday bounce or the Tuesday crack. Wednesday's FOMC minutes will be the next real sentiment test: if the oil-driven rates backup and the chip-stock wobble are still in the tape, the composite could easily slip deeper into fear.

## Provenance

- `S-2026-07-07-301` - CNN Fear & Greed composite, component readings, and previous-close field.
- `S-2026-07-07-302` - Cboe VIX official history file (VIX_History.csv).
- `S-2026-07-07-303` - Cboe daily options-ratio snapshot.
- `S-2026-07-07-304` - AAII sentiment survey.
- `S-2026-07-07-305` - ETF.com daily-flow section index (flow gap evidence).

All material numbers in this segment are backed by `sources.yaml` and `claims.jsonl`; unavailable flow and fresh term-structure observations are disclosed as gaps rather than estimated.
