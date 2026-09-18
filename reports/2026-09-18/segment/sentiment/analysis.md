# Sentiment segment — 2026-09-18

Reporting window 2026-09-18T00:00:00Z to 2026-09-19T00:00:00Z, asserted as of 2026-09-18T22:20:00Z. The US cash session had closed before every reading below, so the index and volatility levels are settled closes rather than intraday prints.

## Composite risk-appetite gauge

The CNN Fear & Greed composite stood at 29.11 on its hundred-point scale in the publisher's data resource for the reporting day, a level the publisher itself treats as neither an exchange close nor a dated release {{claim:sentiment:clm.cnn-composite-score}}. CNN labelled that reading with its 'fear' rating rather than a neutral or greed band {{claim:sentiment:clm.cnn-composite-rating}}.

The same resource carries a prior-session comparator of 28.69 as its stated previous close {{claim:sentiment:clm.cnn-previous-close}}. Against that comparator the current reading is 1.49 percent higher, a change derived here rather than published by the source {{claim:sentiment:clm.cnn-dod-change}}. That comparator could not be checked against the publisher's own history, because the historical series returned a single datapoint on both retrievals and therefore offered no prior-session value to agree or disagree with {{claim:sentiment:clm.cnn-historical-singleton}}.

## Options and breadth components

Underneath the composite the options-positioning component scored 33.8 on the publisher's component scale, which keeps it inside the 'fear' band without reaching an extreme {{claim:sentiment:clm.cnn-putcall}}. The market-breadth and price-strength components were the weakest parts of the gauge, scoring 0 and 2 respectively and both carrying the publisher's 'extreme fear' rating {{claim:sentiment:clm.cnn-breadth-strength}}. Three further components were markedly less defensive, with implied volatility at a neutral 50, junk-bond demand at a neutral 52.6, and safe-haven demand at a fearful 37.8 on the same scale {{claim:sentiment:clm.cnn-other-components}}.

No exchange-level put/call ratio is asserted for the day: no public path to the options exchange's own daily statistics was reachable, and the composite's component is reported in its own right rather than as a substitute for it.

## Volatility complex

The Cboe Volatility Index closed the session at 14.81 index points, below the prior session's close on the same publisher's record {{claim:sentiment:clm.vix-close}}. Against that prior close the move is a decline of 4.0803 percent, which reproduces the publisher's own stated change to four decimals {{claim:sentiment:clm.vix-change-pct}}. The VVIX, which prices the volatility of the VIX itself, closed at 87.38 index points on its per-date archive row {{claim:sentiment:clm.vvix-close}}. The nine-day VIX9D gauge closed at 12.27 index points on its own per-date archive row {{claim:sentiment:clm.vix9d-close}}. With the short-dated gauge below the one-month gauge and both lower on the day, the near end of the volatility curve carried no weekend stress premium {{claim:sentiment:clm.term-structure}}.

One anchor deviated. The publisher's per-date VIX archive had not yet published the reporting day's row when it was retrieved after the close, although its VVIX and VIX9D siblings already had, so the VIX close is taken from the same publisher's delayed-quote resource instead {{claim:sentiment:clm.vix-archive-lag}}.

## Price action for contrast

The S&P 500 Index closed the same session at 7650.5 index points, above its prior close {{claim:sentiment:clm.spx-close}}. Sentiment gauges were thus more defensive than the day's tape, with the composite in its 'fear' band while the index rose and implied volatility fell {{claim:sentiment:clm.divergence}}.

## Retail survey sentiment

The retail investor sentiment survey's newest release covers the voting week that closed on the Wednesday before the reporting day and, under the publisher's stated Thursday cadence, was published the day before it, so it is carried here as context rather than as a reading of the reporting day {{claim:sentiment:clm.aaii-release-timing}}. In that voting week the bearish share was 53.3 percent of respondents {{claim:sentiment:clm.aaii-bearish}}. The bullish share of the same panel was 28.8 percent of respondents {{claim:sentiment:clm.aaii-bullish}}. The neutral share of that panel was 17.9 percent of respondents {{claim:sentiment:clm.aaii-neutral}}. The publisher prints the resulting bull-bear spread as -24.5 percentage points, and that published figure is used rather than one differenced here {{claim:sentiment:clm.aaii-spread}}.

One week earlier the bearish share had been 39.3 percent of respondents {{claim:sentiment:clm.aaii-prior-bearish}}. The panel therefore moved from a near-even split to a bearish majority within a single weekly cycle, with bears rising as bulls fell {{claim:sentiment:clm.aaii-shift}}.

The survey page also contradicts itself, and the contradiction is recorded rather than resolved: its one-year bearish extreme is labelled with a week ending on a Thursday, which no voting week can end on under the publisher's own Thursday-through-Wednesday cadence, and which matches none of the Wednesday-dated weekly rows printed beside it {{claim:sentiment:clm.aaii-cadence-conflict}}. The percentage that element renders is deliberately not carried in this report, because readings of that moving element have been observed to disagree between retrievals.

## Positioning coverage

The active-manager exposure index that would otherwise cover professional positioning has been behind a subscription since the first of August, leaving no current public reading of it for the reporting day and no stale row carried forward as a proxy {{claim:sentiment:clm.naaim-gated}}.

## Synthesis

Read together, the day's sentiment evidence is defensive in positioning and calm in option pricing at the same time, an uneasy combination underneath a rising index {{claim:sentiment:clm.regime}}.

## Declared gaps

- The per-date VIX archive lagged the reporting day, so the VIX close rests on a resource regenerated at one URL rather than on a dated artifact.
- The composite's historical series returned a single datapoint, leaving its stated prior-session comparator uncross-checked.
- The composite publisher states no day-over-day percentage, so the change reported above reproduces no published figure.
- No public exchange-level daily put/call statistic was reachable for the reporting day.
- The retail survey's newest release falls outside the reporting window and is carried as context.
- The survey page's one-year bearish extreme conflicts with its own stated cadence and dated rows.
- The active-manager exposure index is gated behind a subscription and has no current public reading.
