# Security screening for 2026-08-26: three securities with an unusually large repricing probability

Three securities are put forward, each on the same two-sided event: an absolute change of at least 12 percent between the reference close of 2026-08-25 and the last daily close completed on or before 2026-09-24, the event interval running from 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z. Direction is not part of the statement; only the size of the move is.

First, AXT Inc, listed as AXTI, carries an issued probability of 0.8902491 that its close moves at least 12 percent in absolute terms over that interval, in either direction. {{claim:screening:claim.fc.1}}

Second, Aehr Test Systems, listed as AEHR, carries an issued probability of 0.8742869 on the same 12 percent two-sided event over the same dated interval. {{claim:screening:claim.fc.2}}

Third, Applied Optoelectronics, Inc., listed as AAOI, carries an issued probability of 0.8597203 on that same event and interval. {{claim:screening:claim.fc.3}}

Each of the three probabilities is at least twice the historical frequency of such a move, which on the corpus scored below is 0.2777777778, the three lifts being 3.2049, 3.1474 and 3.0950 times. {{claim:screening:claim.lift}}

Table 1 sets out the three in presented order with their identifiers, percentiles and drivers.

Table 1. The three selected securities, presented order, at the selection instant 2026-08-26T00:00:00Z.

| Place | Security | Canonical identifier | Asset class | Direction | Reference close (USD) | Probability | Percentile | Event interval | Admitting driver |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| First | AXT Inc | stock:ticker:XNAS:AXTI | stock | two-sided | 67.45 | 0.8902491 | 99.563319 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z | realised-volatility extreme and settlement-dated short interest |
| Second | Aehr Test Systems | stock:ticker:XNAS:AEHR | stock | two-sided | 95.59 | 0.8742869 | 99.417758 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z | realised-volatility extreme and settlement-dated short interest |
| Third | Applied Optoelectronics, Inc. | stock:ticker:XNAS:AAOI | stock | two-sided | 113.15 | 0.8597203 | 99.272198 | 2026-08-26T00:01:00Z to 2026-09-25T00:00:00Z | realised-volatility extreme and settlement-dated short interest |

All three are Nasdaq listings, which is what fixes the market identifier code carried in each canonical identifier. {{claim:screening:claim.identity}}

## How the ranking is made

The screen ranks a single number across every asset class it covers: the modelled probability that an instrument closes at least 12 percent away from its reference close, in either direction, within the following 30 calendar days. The one input is how violently the instrument has been moving lately, measured as the average size of its daily moves over the previous 30 sessions and read from the trading venue that quotes it. That number is turned into a probability by a curve fitted on an earlier and strictly separate stretch of history, so the period used to judge the curve never overlaps the period used to build it. Every instrument in the population is sorted by that probability and the list is walked from the top; an instrument is taken only if its typical daily turnover, the median of its last thirty sessions, is at least 5,000,000 United States dollars, so that a violent but thin market cannot buy its way into the result. Only assets in the top five percent of the ranking are eligible, and a taken probability must be at least twice the historical frequency of such a move. A candidate is admitted only on a driver that can be cited: a dated scheduled event, a disclosed structural condition such as a volatility, positioning or liquidity extreme, a disclosed company-specific condition, or a documented gap between price and a stated anchor. The result is a statement about the size of a move, not its direction, and it is not a recommendation. {{claim:screening:claim.systematics}}

Stated in full technical detail, the metric, the fitted model, the inclusion rules and the selectable-turnover floor are as follows. The metric is a model probability that the absolute close-to-close change over the 30 calendar days following the reference close reaches or exceeds 12 percent. One feature is used: the natural logarithm of the mean absolute daily logarithmic return over the 30 daily returns ending at the anchor bar of 2026-08-25. A two-parameter logistic was fitted by Newton-Raphson with a 1e-6 ridge on 5526 resolved cases whose feature dates lie in 2024-09-15 to 2025-05-20, strictly before the calibration window, and its probabilities are clipped to the interval 0.01 to 0.95. Inclusion required 200 consecutive daily bars ending at the anchor bar and a trailing 30-bar median quote turnover of at least 250,000 United States dollars. Selection walks the ranked list in strict descending probability and takes an instrument only if its trailing 30-bar median quote turnover is at least 5,000,000 United States dollars. Reported uncertainty is the 95 percent Wilson interval around the issued probability at the corpus size, using the standard normal quantile 1.959964. {{claim:screening:claim.method}}

## What was screened

The population is described here exactly as it was executed, including what was removed and why. The screen covers 723 separately quoted instruments that passed inclusion: 629 United States listed equities from the Nasdaq screener snapshot with a market capitalisation of at least 2,000,000,000 United States dollars and a screener session turnover of at least 150,000,000 United States dollars, and 94 United States dollar quoted cryptoasset pairs across Coinbase Exchange, Kraken and Bitstamp. Fiat foreign-exchange pairs, United States dollar pegged stablecoins and wrapped or liquid-staked derivatives were removed before any history was retrieved: Coinbase Exchange CBETH, JITOSOL, LSETH, MSOL, USDT; Kraken AUD, DAI, EUR, EURC, GBP, JITOSOL, LSETH, MSOL, PYUSD, RLUSD, USDC, USDG, USDS, USDT, WBTC; Bitstamp EUR, GBP, PYUSD, RLUSD, SGD, USDC, USDG, USDT. After deduplication to one row per distinct asset, keeping the highest-probability venue, 687 distinct assets were ranked. No bond was screened and no non-United-States equity venue was screened; the population is provider-limited and is not a global universe. {{claim:screening:claim.population}}

Table 2 gives the funnel leg by leg.

Table 2. Population funnel by leg, at the retrieval instant 2026-08-27T03:52Z.

| Leg | Enumerated | USD-quoted and tradable | After fiat, peg and wrapper exclusions | Retrieved in full | Passed inclusion |
| --- | --- | --- | --- | --- | --- |
| Coinbase Exchange | 836 | 392 | 387 | 67 | see combined crypto row |
| Kraken | 1437 | 637 | 622 | 37 | see combined crypto row |
| Bitstamp | 303 | 140 | 132 | 14 | see combined crypto row |
| Crypto combined | 2576 | 1169 | 1141 | 118 | 94 |
| United States listed equities | 7109 | 7109 | not applicable | 638 | 629 |
| Total ranked instruments | | | | | 723 |
| Distinct assets after deduplication | | | | | 687 |

Beyond the two assets named further below, the screen rejected instruments at four earlier stages, the last two of which dropped 7 retrieved instruments on the 200-consecutive-bar rule and 16 on the 250,000 United States dollar median turnover rule; the earlier two are counted in Table 2. {{claim:screening:claim.rejects}}

## How well the method is calibrated

The resolved observation corpus submitted with this screen holds 90 cases and its Brier score is 0.1849826225. {{claim:screening:claim.calib.brier}}

Scored against its own climatology over the same cases, the benchmark Brier score is 0.2006172840, so the model beats the base rate on this corpus. {{claim:screening:claim.calib.bench}}

That base rate, which is the outcome mean of the corpus itself, is 0.2777777778. {{claim:screening:claim.calib.baserate}}

Table 3 collects the calibration figures and the reliability bands.

Table 3. Calibration of the submitted 90-case corpus, calibration window 2025-07-01T00:00:00Z to 2026-08-26T00:00:00Z.

| Quantity | Value |
| --- | --- |
| Cases | 90 |
| Positive outcomes | 25 |
| Base rate (outcome mean) | 0.2777777778 |
| Brier score | 0.1849826225 |
| Climatology benchmark Brier score | 0.2006172840 |
| Margin over climatology | 0.0156346615 |
| Reliability band at 0.70 and above | 10 cases, 6 positive, frequency 0.6000000000 |

The band figure is the strongest evidence against the three issued probabilities and is carried as counter-evidence for every one of them. {{claim:screening:claim.band}}

The margin over climatology is thin and is reported as such rather than presented as a strong result. {{claim:screening:claim.margin}}

## The three securities in turn

### First place: AXT Inc (AXTI)

The reference close from which the event is measured is 67.45 United States dollars on 2026-08-25. {{claim:screening:claim.close.1}}

That places AXT Inc at the 99.563319 percentile of the 687 distinct assets ranked, comfortably inside the top five percent the method requires. {{claim:screening:claim.pct.1}}

The driver that admits it is a disclosed structural condition rather than a dated event: a mean absolute daily logarithmic return of 9.2075 percent over the 30 returns ending 2026-08-25, together with the short position disclosed at the 2026-08-14 settlement date. {{claim:screening:claim.driver.1}}

At that settlement date AXT Inc carried 10,751,824 shares short against an average daily share volume of 13,541,082, 1.000000 days to cover. {{claim:screening:claim.si.1}}

Liquidity is not the binding constraint here: the 2026-08-25 session turned over 439975338.25 United States dollars and the trailing 30-session median quote turnover is 586707768.45 United States dollars, both far above the 5,000,000 United States dollar selectable floor. {{claim:screening:claim.turn.1}}

The 95 percent Wilson interval around the issued probability at the corpus size begins at 0.8074221490. {{claim:screening:claim.unc.lo.1}}

It ends at 0.9385168084, and that interval is estimation precision at the corpus size, not a statement about how reliable the model is in this range. {{claim:screening:claim.unc.hi.1}}

Against it stands that same disclosure: at 1.000000 days to cover the short position could be closed inside a single session, so positioning imposes no mechanical squeeze, and the record is twelve days older than the reference close. {{claim:screening:claim.ce.1}}

### Second place: Aehr Test Systems (AEHR)

The reference close from which the event is measured is 95.59 United States dollars on 2026-08-25. {{claim:screening:claim.close.2}}

That places Aehr Test Systems at the 99.417758 percentile of the 687 distinct assets ranked, comfortably inside the top five percent the method requires. {{claim:screening:claim.pct.2}}

The driver that admits it is a disclosed structural condition rather than a dated event: a mean absolute daily logarithmic return of 8.4754 percent over the 30 returns ending 2026-08-25, together with the short position disclosed at the 2026-08-14 settlement date. {{claim:screening:claim.driver.2}}

At that settlement date Aehr Test Systems carried 4,342,530 shares short against an average daily share volume of 2,550,077, 1.702902 days to cover. {{claim:screening:claim.si.2}}

Liquidity is not the binding constraint here: the 2026-08-25 session turned over 170674702.33 United States dollars and the trailing 30-session median quote turnover is 237103464.38 United States dollars, both far above the 5,000,000 United States dollar selectable floor. {{claim:screening:claim.turn.2}}

The 95 percent Wilson interval around the issued probability at the corpus size begins at 0.7942625751. {{claim:screening:claim.unc.lo.2}}

It ends at 0.9303638407, and that interval is estimation precision at the corpus size, not a statement about how reliable the model is in this range. {{claim:screening:claim.unc.hi.2}}

Against it stands that same disclosure: at 1.702902 days to cover the short position could be closed inside a single session, so positioning imposes no mechanical squeeze, and the record is twelve days older than the reference close. {{claim:screening:claim.ce.2}}

### Third place: Applied Optoelectronics, Inc. (AAOI)

The reference close from which the event is measured is 113.15 United States dollars on 2026-08-25. {{claim:screening:claim.close.3}}

That places Applied Optoelectronics, Inc. at the 99.272198 percentile of the 687 distinct assets ranked, comfortably inside the top five percent the method requires. {{claim:screening:claim.pct.3}}

The driver that admits it is a disclosed structural condition rather than a dated event: a mean absolute daily logarithmic return of 7.9176 percent over the 30 returns ending 2026-08-25, together with the short position disclosed at the 2026-08-14 settlement date. {{claim:screening:claim.driver.3}}

At that settlement date Applied Optoelectronics, Inc. carried 10,421,985 shares short against an average daily share volume of 15,117,634, 1.000000 days to cover. {{claim:screening:claim.si.3}}

Liquidity is not the binding constraint here: the 2026-08-25 session turned over 762127143.05 United States dollars and the trailing 30-session median quote turnover is 1227714198.90 United States dollars, both far above the 5,000,000 United States dollar selectable floor. {{claim:screening:claim.turn.3}}

The 95 percent Wilson interval around the issued probability at the corpus size begins at 0.7684012200. {{claim:screening:claim.unc.lo.3}}

It ends at 0.9136001125, and that interval is estimation precision at the corpus size, not a statement about how reliable the model is in this range. {{claim:screening:claim.unc.hi.3}}

Against it stands that same disclosure: at 1.000000 days to cover the short position could be closed inside a single session, so positioning imposes no mechanical squeeze, and the record is twelve days older than the reference close. {{claim:screening:claim.ce.3}}

## What was passed over

The list was walked from rank 1 and two assets above the first taken place were skipped, both on the pre-registered selectable-turnover floor: BICO-USD on Coinbase Exchange at an issued probability of 0.9342264 with a trailing 30-bucket median quote turnover of 1867149.48 United States dollars, and AKE/USD on Kraken at 0.8954954 with 1034664.66 United States dollars. {{claim:screening:claim.nearmiss}}

Table 4 records them with the figures that decided the pass-over, each read from the venue's own archived daily bars rather than from a mutable intraday statistic.

Table 4. Assets ranked above a taken place and passed over, with the turnover figures that decided it.

| Rank | Asset | Venue | Probability | 2026-08-25 quote turnover (USD) | Trailing 30-bar median quote turnover (USD) | Selectable floor (USD) | Outcome |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | BICO-USD | Coinbase Exchange | 0.9342264 | 1974868.91 | 1867149.48 | 5000000.00 | passed over |
| 2 | AKE/USD | Kraken | 0.8954954 | 528330.99 | 1034664.66 | 5000000.00 | passed over |
| 3 | AXTI | Nasdaq | 0.8902491 | 439975338.25 | 586707768.45 | 5000000.00 | taken, first place |
| 4 | AEHR | Nasdaq | 0.8742869 | 170674702.33 | 237103464.38 | 5000000.00 | taken, second place |
| 5 | AAOI | Nasdaq | 0.8597203 | 762127143.05 | 1227714198.90 | 5000000.00 | taken, third place |

## What this screen does not cover

No bond and no non-United-States equity venue entered the population, so this is a provider-limited screen over United States listed equities and United States dollar quoted pairs on three crypto venues, and it should not be read as a global universe.

The directory snapshots that fix membership were retrieved after the reporting window closed, while every value supporting a selection comes from an archived bar of 2026-08-25 or from a disclosure dated 2026-08-14.

The corpus behind the calibration was rebuilt for this work item and is not case-by-case comparable with any earlier corpus.

None of the above is a recommendation to buy or sell anything, and no price target is stated or implied.
