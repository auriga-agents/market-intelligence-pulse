# Sentiment - 2026-08-25

Scope: market-derived and survey-based sentiment gauges for the US trading session of Monday 2026-08-25, measured over the UTC day. Volatility levels are official Cboe index settlements; the composite gauge and the retail survey are publisher readings and are labelled as such. Three items are gapped rather than estimated and are listed at the end.

## Composite gauge

The CNN Fear & Greed Index closed the session at a composite score of 58.8 index points. {{claim:sentiment:claim.fgi-score}}

CNN labelled that reading greed, the band above neutral and below extreme greed. {{claim:sentiment:claim.fgi-rating}}

Underneath the headline the seven inputs were junk bond demand at 88.4 rated extreme greed, safe haven demand at 74.6 rated greed, put and call options at 72.8 rated greed, stock price breadth at 60.2 rated greed, market volatility at 50 rated neutral, market momentum at 38.6 rated fear, and stock price strength at 27 rated fear. {{claim:sentiment:claim.fgi-components}}

That split matters more than the headline: the greed reading was carried by the credit, options and safe-haven components while the two price-based components sat in fear, describing a market paying up for risk assets rather than one whose price trend and breadth of strength are confirming. {{claim:sentiment:claim.divergence}}

No day-over-day move in the composite is reported, because the same payload states the prior session two ways, as a previous_close of 55.0285714285714 in the headline object and as 56.0857142857143 in its own historical series for 2026-08-24. {{claim:sentiment:claim.fgi-prevclose-conflict}}

## Implied volatility

The Cboe Volatility Index settled at 15.45, down from 15.85 on the previous session. {{claim:sentiment:claim.vix-close}}

That is a decline of 2.52 percent against the previous official close. {{claim:sentiment:claim.vix-change}}

The 9-day index VIX9D settled at 13.45, down from 14.07. {{claim:sentiment:claim.vix9d-close}}

The 3-month index VIX3M settled at 18.21, down from 18.56. {{claim:sentiment:claim.vix3m-close}}

With the 9-day tenor below the one-month and the one-month below the three-month, the curve stood in ordinary contango and priced no near-dated event premium into the following weeks. {{claim:sentiment:claim.term-structure}}

VVIX, the volatility of VIX itself, settled at 85.67, below its 88.64 reading of the previous session. {{claim:sentiment:claim.vvix-close}}

The volatility anchor is independently corroborated: CNN's volatility component took 15.45 as its input at 20:15:01 UTC, reproducing the official Cboe close exactly. {{claim:sentiment:claim.vix-corroboration}}

## Retail survey

The retail reading in force on the reporting day is the AAII survey for the week ending 2026-08-19, polled from Thursday 12:01 a.m. to Wednesday 11:59 p.m. and published the following Thursday morning. {{claim:sentiment:claim.aaii-week}}

Bullish responses in that survey week were 35.5 percent, up from 34.7 percent the week before. {{claim:sentiment:claim.aaii-bullish}}

Neutral responses were 24.6 percent, down from 27.4 percent the week before. {{claim:sentiment:claim.aaii-neutral}}

Bearish responses were 39.9 percent, up from 37.9 percent the week before. {{claim:sentiment:claim.aaii-bearish}}

The bull-bear spread was therefore -4.4 percentage points, a wider net bearish tilt than the -3.2 points of the prior week. {{claim:sentiment:claim.aaii-spread}}

Against the survey's own long-run averages, bearishness stood above its 31.5 percent norm while bullishness stood below its 37.5 percent norm. {{claim:sentiment:claim.aaii-vs-average}}

## Cross-gauge read

Retail and market-derived sentiment diverged on the reporting day, with surveyed individual investors net bearish while the composite gauge sat firmly in greed. {{claim:sentiment:claim.retail-vs-index}}

## Positioning

No active-manager positioning reading is available for the reporting day, because NAAIM moved its Exposure Index to subscription access effective 2026-08-01 and now publishes the public value on a three-month delay. {{claim:sentiment:claim.naaim-access}}

## Gaps

Three items are marked rather than estimated: the NAAIM active-manager exposure reading is unavailable behind the publisher's new subscription model; the options-positioning line rests on an aggregator component score because no machine-readable primary put/call statistic was obtainable for the day; and the composite gauge's day-over-day change is withheld because the publisher's own payload contradicts itself on the prior session's value.
