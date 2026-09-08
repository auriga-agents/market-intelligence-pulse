# Sentiment — 2026-09-08

## Headline read

The day's sentiment picture is one of contained, equity-specific risk aversion rather than a broad flight to safety {{claim:sentiment:clm.risk-appetite}}. Equity volatility demand rose sharply into the close, while the two cross-asset reads available under public-display rights — Treasuries and crypto sentiment — did not confirm a systemic risk-off move.

## Volatility complex

The Cboe Volatility Index closed at 15.72 index points on 2026-09-08 {{claim:sentiment:clm.vix-close}}. That is a gain of 8.19 percent against the preceding US session close {{claim:sentiment:clm.vix-change}}. The reference close was 14.53 index points, set on 2026-09-04 {{claim:sentiment:clm.vix-prior-close}}.

Near-dated volatility moved considerably more than the one-month gauge. The Cboe 9-Day Volatility Index closed at 14.81 index points {{claim:sentiment:clm.vix9d-close}}. That is a rise of 23.73 percent from its 2026-09-04 close {{claim:sentiment:clm.vix9d-change}}. Even after that jump the nine-day gauge stayed below the 30-day gauge: the front of the term structure flattened toward the 30-day gauge without inverting, contango narrowing from 2.56 index points at the 2026-09-04 close to 0.91 index points at the 2026-09-08 close {{claim:sentiment:clm.front-end-slope}}.

## Cross-asset risk appetite

The 10-year U.S. Treasury par yield stood at 4.80 percent on 2026-09-08 {{claim:sentiment:clm.ust10y}}. The comparable reading for the preceding session, 2026-09-04, was 4.78 percent {{claim:sentiment:clm.ust10y-prior}}. Long yields therefore rose into the volatility spike instead of falling, which is inconsistent with a flight to safety {{claim:sentiment:clm.no-safe-haven}}.

Outside equities, the Crypto Fear & Greed Index published by Alternative.me read 69 for the 2026-09-08 daily bucket, still classified Greed and two points below the previous day's 71 {{claim:sentiment:clm.crypto-fear-greed}}. Source: Alternative.me Crypto Fear & Greed Index (https://alternative.me/crypto/fear-and-greed-index/).

## Calendar and data integrity

Monday 2026-09-07 was the Labor Day holiday and a full no-session day for US markets, so every day-over-day comparison above runs against 2026-09-04 {{claim:sentiment:clm.session-calendar}}. This is a closed market, not missing data.

One publisher contradiction is carried openly rather than smoothed. Cboe's public VIX history file carries an open-high-low-close row dated 09/07/2026, which conflicts with the exchange holiday calendar, with the VIX9D, SKEW and Treasury files that all skip the date, and with Cboe's own previous-day close of 14.53, so that row is treated as spurious and is not used as the day-over-day base {{claim:sentiment:clm.vix-history-anomaly}}.

## Coverage gaps

- Headline equity-sentiment composite: a same-day CNN Fear & Greed record exists, but the source carries no evidenced public-display right, so no value from it is reported here.
- Retail survey sentiment: the AAII survey's newest release covers the week ending 2026-09-02, outside this window, and is likewise restricted to internal use.
- Active-manager positioning: the NAAIM Exposure Index is subscription-gated since 2026-08-01, with a three-month delay on its public page.
- Options put/call positioning: Cboe's daily options market statistics were unreachable at report time, and no aggregator print was substituted for a primary-official positioning value.
- Report-day VIX close: taken from Cboe's delayed-quote endpoint because the preferred history file had not yet published a 2026-09-08 row.
