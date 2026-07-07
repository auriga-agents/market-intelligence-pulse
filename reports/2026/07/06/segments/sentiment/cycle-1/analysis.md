# Sentiment Segment - 2026-07-06

> US trading session close, Monday 2026-07-06. Values are final closes where
> official daily files were available; lagged survey and ETF-flow series are
> labeled by their own observation windows rather than forced into the July 6
> close.

## Composite sentiment

The **CNN Fear & Greed Index** improved to **45 / 100** ("Neutral") after the
July 6 close, up **2 points** from the prior close reading of 43
[C-2026-07-06-SENT-FEAR-GREED, C-2026-07-06-SENT-FEAR-GREED-CHANGE]. The
headline signal was therefore less fearful than the July 2 pre-holiday reading,
but not yet greed-driven: CNN's own component labels were mixed, with market
momentum in greed while breadth and price strength remained in fear
[C-2026-07-06-SENT-FEAR-GREED].

The latest **AAII Sentiment Survey** available on July 6 still covered the week
ending July 1. It showed **bullish sentiment at 31.4%**, **bearish sentiment at
42.3%**, and a **-10.9 percentage point bull-bear spread**
[C-2026-07-06-SENT-AAII-BULL, C-2026-07-06-SENT-AAII-BEAR,
C-2026-07-06-SENT-AAII-SPREAD]. That survey stayed materially more cautious
than the CNN composite, so the clean read is not "risk-on"; it is a rebound in
market-implied tone against a still-anxious retail survey base.

## Volatility and options positioning

**Cboe VIX** closed at **15.57** on July 6, down **0.24 points** from 15.81 on
July 3 and **0.58 points** from the July 2 pre-holiday close of 16.15
[C-2026-07-06-SENT-VIX, C-2026-07-06-SENT-VIX-CHANGE]. That puts realized
equity volatility sentiment firmly in the calm camp, even while the CNN
composite stayed merely neutral.

The VIX futures curve remained in contango at collection time: Cboe's VIX
futures table showed the July 22 contract settlement at **17.2517** and the
August 19 contract settlement at **18.6039**, both above the July 6 VIX spot
close [C-2026-07-06-SENT-VIX-CURVE]. That structure is consistent with spot
stress receding while forward volatility still prices normal event risk.

For put/call positioning, the durable public data was mixed in freshness. CNN's
Fear & Greed component printed a **5-day average put/call ratio of 0.62** as of
July 6, a greed signal [C-2026-07-06-SENT-PUTCALL-5D]. The Cboe equity
put/call daily feed visible through YCharts still showed **0.53 for July 2**
and named July 6 20:00 ET as the next release, so no fresh July 6 Cboe equity
put/call close was promoted into the claim ledger.

## Fund flows

ETF.com did not expose a same-source July 6 per-ticker flow table for SPY, QQQ,
TLT, GLD, and USO during collection. The most recent accessible ETF.com daily
flow article found in the collection pass was published June 29 and covered the
June 26 flow window. It showed **SPY +$4.104 billion**, **QQQ -$2.292 billion**,
and **TLT +$629 million** [C-2026-07-06-SENT-FLOWS-SPY,
C-2026-07-06-SENT-FLOWS-QQQ, C-2026-07-06-SENT-FLOWS-TLT]. Those observations
are included as lagged flow context only; they are not treated as July 6 flows.
No same-table GLD or USO daily-flow values were available from that source in
the retrieved article.

## Read

**Neutralizing, but bifurcated.** The composite and volatility market softened
meaningfully: Fear & Greed rose to neutral 45 and VIX fell to 15.57. The same
day's stronger signal, however, was not broad euphoria. Retail survey sentiment
remained bearish on the latest AAII release, the VIX curve stayed upward-sloped,
and current per-ticker ETF flow coverage was incomplete. The segment read is
therefore a calm-volatility rebound with stale but still-relevant retail caution
underneath it, not an all-clear risk appetite signal.

## Data gaps / conflicts

- Cboe official VIX history gave a July 6 close of 15.57; CNN's embedded VIX
  component on the Fear & Greed page displayed a different component value, so
  the claim ledger uses the Cboe CSV as the official VIX close.
- Cboe equity put/call daily data visible through YCharts had not advanced past
  July 2 during collection; the July 6 claim ledger uses CNN's 5-day average
  component and discloses the missing fresh equity put/call close.
- ETF.com same-source daily flows for SPY, QQQ, TLT, GLD, and USO on July 6
  were not available in the retrieved pages. Lagged June 26 flows are carried
  only as context.

## Provenance

- `S-2026-07-06-1` - CNN Fear & Greed composite and component readings.
- `S-2026-07-06-2` - Cboe VIX daily history CSV.
- `S-2026-07-06-3` - Cboe VIX futures table.
- `S-2026-07-06-4` - YCharts Cboe equity put/call public lag check.
- `S-2026-07-06-5` - AAII Sentiment Survey.
- `S-2026-07-06-6` - ETF.com daily ETF flows article.

All material figures are traceable through `sources.yaml` and `claims.jsonl`.
