# Sentiment Segment — 2099-01-02 (FIXTURE / SYNTHETIC — DO NOT PUBLISH)

> **Fixture proof only.** Report date 2099-01-02 is a synthetic, non-trading
> future date with **no real market data**. Every reading below is an
> obviously-synthetic placeholder that exists solely to exercise the
> Market-Pulse content-bridge source/claim contract for the sentiment segment.
> Nothing here is a market observation and none of it may be published.

## Composite sentiment

On the synthetic fixture date the placeholder **CNN-style Fear & Greed
composite** is pinned at a neutral **50 / 100** ("Neutral"), a deliberately
round stand-in reading [C-2099-01-02-SENT-FEAR-GREED]. Because no session
actually occurs, the fixture composite directional drift is **0 points**
day-over-day [C-2099-01-02-SENT-FEAR-GREED-CHANGE].

## Volatility and positioning proxies

The fixture **VIX-equivalent synthetic implied-volatility index** settles at
a fixed **20.00 points**, a neutral mid-range placeholder
[C-2099-01-02-SENT-VIX]. The CBOE-equivalent **equity put/call ratio** is
pinned at **1.00** — a deliberately balanced placeholder that signals neither
hedging nor speculative dominance [C-2099-01-02-SENT-PUTCALL].

## Retail survey and flows

The AAII-equivalent **bull/bear spread** fixture is set to **0.00 percentage
points** (bulls equal bears), an explicitly neutral stand-in
[C-2099-01-02-SENT-AAII]. Aggregate **ETF fund flows** across the proxy
SPY/QQQ/TLT/GLD/USO basket are pinned at **0.00 million USD** net — neither
inflows nor outflows [C-2099-01-02-SENT-FLOWS].

## Read

Synthetic fixture read: **neutral**, by construction. Every indicator is
anchored to its midpoint so the claim ledger exercises the full sentiment
field set without emulating any real market regime.

## Provenance

- `S-2099-01-02-3` — fixture Fear & Greed composite record.
- `S-2099-01-02-4` — fixture VIX / volatility record.
- `S-2099-01-02-5` — fixture put/call ratio record.
- `S-2099-01-02-6` — fixture AAII bull/bear survey record.
- `S-2099-01-02-7` — fixture ETF fund-flow record.

All values are traceable through `sources.yaml` and `claims.jsonl`. Confidence
is marked `low` on every claim to reflect its synthetic origin.
