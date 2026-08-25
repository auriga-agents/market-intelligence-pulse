# Hashflow (HFT-USD) — repricing-risk analysis, 2026-08-24

This is an analysis of how large a price move Hashflow could make over five sessions, in either direction. It is not a recommendation to buy or sell anything, and it states no price target.

## The security and the slot

The security is Hashflow, traded as HFT-USD on Coinbase Exchange, quoted in USD, an Ethereum ERC-20 token, and the venue product was open and unrestricted when this analysis was measured. {{claim:analysis-2:claim:instrument}}

It was not chosen here. The approved 2026-08-24 screening assigned it to slot 2, and this analysis carries that assignment and its admitting driver forward. {{claim:analysis-2:claim:slot}}

## Where the price stands

The last complete daily bucket closed at 0.0061 USD. {{claim:analysis-2:claim:close-0824}}

That is not merely a low price for the year; it is the lowest daily close the token has ever printed on this venue. {{claim:analysis-2:claim:series-low}}

## What happened in August

The driver is a dated act by another venue. Binance published a delisting notice for Hashflow in the early hours of 2026-08-03, stopped its spot trading two weeks later, and set two further deadlines for withdrawals and a possible forced conversion. {{claim:analysis-2:claim:announcement}}

Fixing the reference close matters here, because the notice landed mid-bucket. The last complete close before it was published belongs to the 2026-08-02 bucket, at 0.0088 USD. {{claim:analysis-2:claim:close-0802}}

From there the price did not fall. It ran, closing at 0.0302 USD four sessions later. {{claim:analysis-2:claim:close-0806}}

Measured properly against that pre-announcement close, the rise into the peak was 243.1818 percent. {{claim:analysis-2:claim:spike-up}}

Then it gave almost all of it back, falling 79.8013 percent from the peak to the last complete close. {{claim:analysis-2:claim:drawdown}}

Net of the whole episode, the token is down 30.6818 percent against where it stood before the notice was published. {{claim:analysis-2:claim:net}}

Causation cannot be shown from venue data alone. What the series establishes is that the notice and the spike coincided; the alternative reading, a squeeze in a low-float name that would have happened anyway, is not excluded by any source retrieved for this analysis.

## The book

Trailing realised volatility is still elevated at 0.2162, which is exactly the reading that admitted the slot. {{claim:analysis-2:claim:volatility}}

The book underneath it is emptying. Median turnover over the last thirty buckets is around 463,000 USD, but the post-cessation sessions fall away monotonically to under 187,000 USD. {{claim:analysis-2:claim:liquidity}}

## The repricing case

Mechanism: forced migration into a thinner venue. Holders stranded on Binance must move or be converted, the surviving venue absorbs that flow, and depth is falling faster than volatility is decaying — so a given order moves the price further, up or down. {{claim:analysis-2:claim:mechanism}}

The condition under which it fires is the arrival of that migration flow into the five sessions being scored. Magnitude: the mechanism plausibly supports a move of at least 15 percent measured across five daily closes, which is what is being scored; it does not support a directional claim, and none is made.

There is a real weakness in the timing, and it should be stated plainly rather than buried. The deadlines that actually force holders to act sit about seven weeks past the end of the window. {{claim:analysis-2:claim:catalyst-timing}}

## The number

The right hurdle for this security is its own history, not a cross-sectional average: HFT-USD cleared 15 percent in 333 of 1326 comparable windows, a base rate of 0.2511. {{claim:analysis-2:claim:own-base-rate}}

The method that produces the probability is calibrated, and its calibration is submitted in full: a Brier score of 0.1296264129 over 475 resolved observations. {{claim:analysis-2:claim:brier}}

It beats its own climatology, but only just — the benchmark is 0.1315191136. {{claim:analysis-2:claim:benchmark}}

On that method and that calibration, the probability of a 15 percent absolute move on at least one of the five daily closes from 2026-08-26 to 2026-08-30, measured against the 2026-08-25 close, is 0.6000. {{claim:analysis-2:claim:forecast}}

The 80 percent interval around it runs from 0.48 to 0.60, truncated at the top by the method's own probability cap. That cap is the reason the point estimate should not be read as a precise number.

## Against the case

The most serious objection is in the recent tape. Realised movement has collapsed: the last nine buckets contain no 15 percent day, and the two most recent five-close windows scored under this exact metric came in under 6 percent. {{claim:analysis-2:claim:counter-compression}}

The second objection is the calibration itself. The method's edge over climatology is 0.0019 Brier and flips sign at other observation strides. {{claim:analysis-2:claim:counter-calibration}}

The third is that the news is old. Both legs of the repricing are already behind us, and a thin book damps as often as it amplifies. {{claim:analysis-2:claim:counter-absorbed}}

## What would prove this wrong

The falsifier is explicit and dated: if all five daily closes from 2026-08-26 to 2026-08-30 stay within 15 percent of the 2026-08-25 close, this forecast was wrong. Two observables would falsify the mechanism before the outcome resolves — daily turnover recovering above its thirty-bucket median while realised volatility keeps decaying, which would say the venue absorbed the migration without price impact; and trailing thirty-return realised volatility dropping below 0.10 while the close stays inside a 5 percent band, which would say the volatility feature has fully mean-reverted and the slot's admitting driver has expired.

## What is missing

No Hashflow issuer or protocol document was retrieved, so the residual off-Binance holder base and any scheduled supply event are unquantified. The reference close of the metric, the 2026-08-25 bucket, was not yet complete when this was measured. And the calibration corpus is the method's five-asset cross-sectional corpus, not a Hashflow-specific one; its hyperparameters were chosen in-sample upstream, and that limitation is inherited here.
