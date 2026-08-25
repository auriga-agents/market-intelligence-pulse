# Repricing risk — Hashflow (HFT-USD), analysis as of 2026-08-24

## What is being analysed

Slot two of the approved 2026-08-24 security-risk screening assigns this analysis to Hashflow, traded as the HFT-USD spot product of the Coinbase Exchange venue: a crypto asset with venue ticker HFT and canonical id crypto:id:hft, quoted in US dollars, and every figure below is stated in that currency on that venue. {{claim:analysis-2:claim:slot}}

The security was not chosen here. Instrument, horizon, event window, direction, metric and threshold are carried unchanged from that approved slot, and the headline probability with its interval, the base rate and the minimum lift are the screening method's own figures rather than a fresh estimate made in this analysis. {{claim:analysis-2:claim:carry}}

The identity resolves at the venue itself, which is the only place it needs to: the currency directory names HFT as Hashflow, an Ethereum ERC-20 asset with a published contract address, and the HFT-USD product was online and unrestricted when it was read. {{claim:analysis-2:claim:identity}}

This is an analysis of how far the price may move, in either direction, over five sessions. It is not a view on which direction, it is not a recommendation to buy or sell, and no price target is stated or implied.

## Where the price stands

The last complete UTC daily bucket before the analysis instant closed at 0.0061 USD. {{claim:analysis-2:claim:close-0824}}

That is the lowest daily close in the whole complete-bucket series retrieved from the venue, 349 buckets running from 2025-09-10 through 2026-08-24. {{claim:analysis-2:claim:series-low}}

The reference level the forecast is measured against is not that close but the 2026-08-25 daily close, which had not formed at the analysis instant; the gap is recorded rather than papered over.

## The event that put this security in the slot

Binance ceased trading in all Hashflow spot pairs at 2026-08-17 03:00 UTC, stopped crediting deposits after 2026-08-18 03:00 UTC, will not support withdrawals after 2026-10-17 03:00 UTC, and states that delisted tokens may be converted into stablecoins on behalf of users after 2026-10-18 03:00 UTC without that conversion being guaranteed. {{claim:analysis-2:claim:delisting}}

One small correction to the upstream record while the primary document is open: the article-detail record behind that announcement carries a publish instant of 2026-08-03T03:30:10Z rather than the 2026-08-04 issue date the approved screening recorded, and the difference moves no quantity here. {{claim:analysis-2:claim:announcement-instant}}

In the bucket in which the cessation took effect, HFT-USD closed at 0.0071 USD. {{claim:analysis-2:claim:close-0817}}

## What the announcement did to the price

The last close before the announcement, in the 2026-08-01 bucket, was 0.0087 USD. {{claim:analysis-2:claim:close-0801}}

Five sessions later the price peaked at a daily close of 0.0302 USD. {{claim:analysis-2:claim:close-0806}}

The next bucket closed at 0.0128 USD. {{claim:analysis-2:claim:close-0807}}

The rise into that peak was 247.1264 percent. {{claim:analysis-2:claim:spike-up}}

The single session that followed gave back 57.6159 percent of it. {{claim:analysis-2:claim:spike-down}}

That week is what the admitting feature is made of, and it matters for reading everything below.

## The regime since the cessation

Trailing thirty-bucket realised volatility of daily logarithmic returns as of the 2026-08-24 bucket is 0.216222, and this is the reading that admitted the slot. {{claim:analysis-2:claim:vol30}}

Over the seven sessions since the cessation, from the 2026-08-18 through the 2026-08-24 bucket, the same measure is 0.032137. {{claim:analysis-2:claim:vol-post}}

Daily turnover, taken as the daily close multiplied by the daily base volume, peaked after the cessation in the 2026-08-19 bucket at 913116.83 USD. {{claim:analysis-2:claim:turnover-peak}}

By the 2026-08-24 bucket it was 186785.09 USD. {{claim:analysis-2:claim:turnover-0824}}

That is a fall of 79.5442 percent from the post-cessation peak. {{claim:analysis-2:claim:turnover-decay}}

Trailing thirty-bucket median daily turnover as of the same bucket is 463003.87 USD, so the last session traded at well under half the recent median. {{claim:analysis-2:claim:turnover-median}}

## The repricing case

The mechanism is a venue-set contraction: with every Binance spot pair removed, price discovery concentrates on a much smaller book while holders still at Binance face a dated withdrawal stop and a possible automatic conversion after it, so a given order size moves the close further in either direction than it did before. {{claim:analysis-2:claim:mechanism}}

The condition under which it fires is flow arriving into that smaller book — withdrawal flow anticipating the October deadline, a liquidity or listing announcement on a surviving venue, or a general market move large enough to carry a low-turnover token with it. The magnitude the mechanism supports is bounded by what this instrument has actually done: the fifteen percent threshold sits far inside the 247 percent and 58 percent single-week swings of early August, but also far outside anything the last seven sessions have produced.

Applied to HFT-USD alone over the retrieved series, the screening's own strong-move definition is met in 79 of 343 overlapping cases, a frequency of 0.230321, which is above the pooled base rate the method is calibrated against. {{claim:analysis-2:claim:own-base-rate}}

The horizon is fixed and short: the five UTC daily closes from 2026-08-26 through 2026-08-30, measured against the 2026-08-25 close.

## The case against

The book is thinning rather than tightening: turnover peaked in the 2026-08-19 bucket at 913116.83 USD and has fallen in each of the five buckets since, to 186785.09 USD, below the 250,000 USD trailing-turnover floor the screening itself used to admit candidates, and a thin single-venue book damps realised close-to-close moves as readily as it amplifies them. {{claim:analysis-2:claim:counter-thin-book}}

The volatility reading that admitted the slot is a memory of the announcement week rather than a description of current trading, because the seven post-cessation sessions have run at roughly one seventh of the thirty-bucket level while the close drifted quietly to its series low. {{claim:analysis-2:claim:counter-regime}}

The most recent fully resolvable case under the declared metric, against the 0.00647 USD reference close of 2026-08-19, realised a largest absolute move of 5.7187 percent — well short of what the forecast requires. {{claim:analysis-2:claim:latest-realized}}

And the only dated forcing events in the evidence, the withdrawal stop of 2026-10-17 and the possible conversion after 2026-10-18, lie about seven weeks beyond the end of the event window, so no scheduled catalyst falls inside it and the mechanism has to fire through ordinary flow if it fires at all. {{claim:analysis-2:claim:counter-deadline}}

## Calibration

The carried method scores a walk-forward Brier of 0.1296264129 over the 475-case resolved-observation corpus submitted with this analysis. {{claim:analysis-2:claim:brier}}

Its climatology benchmark over exactly the same cases, scored at the corpus outcome mean of 0.1557894737, is 0.1315191136. {{claim:analysis-2:claim:benchmark}}

The measured advantage is therefore 0.0019 of Brier and it reverses sign at observation strides of twenty-one and forty-two days, so the separation between this probability and the base rate should be read as ordinal rather than exact. {{claim:analysis-2:claim:counter-calibration}}

## What would prove this wrong

The forecast is falsified if all five daily closes from 2026-08-26 through 2026-08-30 stay within fifteen percent of the 2026-08-25 daily close, and two leading observables would show the mechanism failing first: daily turnover staying under the 250,000 USD floor it fell through on 2026-08-24, and trailing seven-session realised volatility staying near 0.032137 instead of expanding towards the thirty-bucket level. {{claim:analysis-2:claim:falsifier}}

## The forecast

The probability that HFT-USD moves at least 15 percent in absolute terms away from its 2026-08-25 UTC daily close on at least one of the five daily closes between 2026-08-26 and 2026-08-30 inclusive is 0.6000, with an interval of 0.48 to 0.60 at the 0.8 level. {{claim:analysis-2:claim:forecast}}

Read it as the screening method's ordinal ranking of this security among eighty candidates, not as a precise odds quote. The measurements above give the reasons to discount it, and they are stated here rather than buried: on the evidence of the seven sessions since the cessation, this is the least active the instrument has been all year.
