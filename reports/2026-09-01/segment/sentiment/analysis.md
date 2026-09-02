# Sentiment — 2026-09-01

## Headline

Sentiment deteriorated across volatility, options positioning, breadth and the composite gauge in the same session, which is a broad risk-off signature rather than a single-gauge move {{claim:sentiment:claim.risk-off}}. Crypto sentiment did not follow: the crypto gauge stayed in Greed and rose against the previous day while the equity composite fell, so the risk-off move was not cross-asset on this day {{claim:sentiment:claim.divergence}}.

## Volatility

The Cboe VIX Index closed at 16.34 on 2026-09-01 {{claim:sentiment:claim.vix-close}}. The preceding session had closed at 14.92 {{claim:sentiment:claim.vix-prior-close}}. Measured on that same publisher series, implied volatility rose 9.52 percent day over day into the close {{claim:sentiment:claim.vix-change}}.

## Composite gauge

The CNN Fear & Greed Index closed the session at 44.5714285714286, below the neutral midpoint of its 0 to 100 range {{claim:sentiment:claim.cnn-fng-close}}. The publisher's one-week reference value for the same gauge, corresponding to 2026-08-26, was 53.9428571428571 {{claim:sentiment:claim.cnn-fng-week-earlier}}. The gauge has continued to fall since, printing a mutable intraday 31.2571428571429 rated fear at 2026-09-02T11:44:31Z {{claim:sentiment:claim.cnn-fng-live}}. That print lies outside the reporting window, is an intraday value that can still move, and is recorded here as context only. The retrieved payload is internally inconsistent for this gauge, because its historical series carries the live value at both the 2026-09-01 and 2026-09-02 keys while the settled previous-close field reports 44.5714285714286 for the session, and the settled field is used here {{claim:sentiment:claim.cnn-fng-conflict}}.

## Options positioning

The five-day average put/call ratio component stood at 0.742723254290966 for the session, with the component scored 44 and rated fear {{claim:sentiment:claim.put-call}}. Hedging demand therefore moved in the same direction as implied volatility over the session.

## Market internals

Declining issues outnumbered advancers by 2.8 to 1 on the NYSE, with 143 new highs against 410 new lows {{claim:sentiment:claim.breadth}}. All three major U.S. equity indexes closed lower, the Dow down 0.79 percent, the S&P 500 down 0.71 percent to 7,631.47 and the Nasdaq Composite down 1.03 percent {{claim:sentiment:claim.index-closes}}. Volume on U.S. exchanges was 14.38 billion shares against a 15.35 billion average over the preceding 20 full sessions, so the decline came on below-average participation {{claim:sentiment:claim.volume}}. Rate expectations hardened over the session, with about a 68.2 percent implied probability of a 25 basis point September hike against 39.6 percent a week earlier {{claim:sentiment:claim.rate-expectations}}. That figure reaches this report through the session wrap rather than through the rate-expectation publisher itself and is carried at low confidence.

## Retail survey sentiment

Retail bearishness stood at 44.4 percent in the AAII survey week ending 2026-08-26, against a historical average of 31.5 percent {{claim:sentiment:claim.aaii-bearish}}. Bullishness in the same week was 32.9 percent, down from 35.5 percent a week earlier and below its 37.5 percent historical average {{claim:sentiment:claim.aaii-bullish}}. The resulting bull-bear spread was -11.5 percentage points {{claim:sentiment:claim.aaii-spread}}. The survey week ends before the reporting window opens, so this reading is prevailing context for 2026-09-01 rather than a window value, and no newer survey release fell inside the window {{claim:sentiment:claim.aaii-out-of-window}}. Read that way, retail positioning was already defensive before the session began, with bearishness roughly 13 percentage points above its long-run average {{claim:sentiment:claim.retail-defensive}}.

## Cross-asset sentiment

The Crypto Fear & Greed Index read 69 for 2026-09-01, classified Greed {{claim:sentiment:claim.crypto-fng}}. The same gauge read 62 for 2026-08-31 and 63 for 2026-09-02, so the window value was the local high of that three-day sequence {{claim:sentiment:claim.crypto-fng-prior}}. Source: Alternative.me Crypto Fear & Greed Index (https://alternative.me/crypto/fear-and-greed-index/).

## Interpretation

The session reads as a risk-off repricing driven by rate and geopolitical news rather than as a sentiment capitulation. The gauges moved together, but they moved on below-average volume and from a retail base that was already bearish before the window opened. Crypto sentiment stayed in Greed, which argues against reading this as a broad cross-asset de-risking.

## Evidence and publication constraints

Only the crypto gauge carries an evidenced public-display grant, conditional on attribution shown next to the data, while the volatility, composite-gauge and session-wrap values carry no evidenced public-display right and may not support a published claim without a licence {{claim:sentiment:claim.publication-rights}}. The values behind the volatility, composite-gauge, survey and internals sections are therefore admissible for internal analysis in this report, and any downstream publication of those numbers needs a licence first.
