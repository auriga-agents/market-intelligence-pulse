# Security repricing risk — Hashflow (HFT-USD), 2026-08-24

## What this is

This is the calibrated repricing-risk analysis for the security that the approved 2026-08-24 screening placed in slot two. {{claim:analysis-2:claim:slot}}

The instrument is Hashflow, the Coinbase Exchange spot product HFT-USD, quoted in USD, an Ethereum ERC-20 token that the venue still lists as online and unrestricted. {{claim:analysis-2:claim:identity}}

It is a two-sided question — how likely is a large move in either direction — and it is not a recommendation to buy or sell, nor a price target. The honest short version is that the case for a large move is weaker than the number this analysis is obliged to carry, and the rest of this report says why in numbers.

## Where the price stands

The last complete daily bucket closed at 0.0061 USD. {{claim:analysis-2:claim:close-0824}}

The following bucket was still open when the series was retrieved, so nothing from it is quoted here as a close. {{claim:analysis-2:claim:open-bucket}}

## What happened in August

Two issuing venues published removal notices for Hashflow on the same day. Binance scheduled a chain of deadlines: futures force-settled on 2026-08-07, spot trading ceased on 2026-08-17, deposits stopped a day later, withdrawals end on 2026-10-17, and residual balances may be converted after 2026-10-18. {{claim:analysis-2:claim:binance}} Crypto.com went further and faster, disabling deposits and withdrawals permanently and converting residual balances automatically, effective 2026-08-07. {{claim:analysis-2:claim:cryptocom}}

The market had been flat at 0.0087 USD on the last close struck fully before either notice. {{claim:analysis-2:claim:close-0801}} Over the next four sessions the close rose 247.1264 percent. {{claim:analysis-2:claim:squeeze}} Turnover in the peak session reached 27.75 million USD, some thirteen hundred times the pre-notice level. {{claim:analysis-2:claim:turnover-0806}} Then, on the single bucket that carried both the Crypto.com forced conversion and the Binance futures settlement, the close fell 57.6159 percent. {{claim:analysis-2:claim:collapse}}

Read together, that is a venue-exit dislocation and not a repricing of anything about the protocol: a thin book squeezed into two dated forced-liquidity events, broken on the day they landed, and thinning ever since. {{claim:analysis-2:claim:mechanism}}

## The state of the volatility that admitted this slot

The screening admitted HFT-USD on a trailing thirty-bucket realised volatility of 0.216222, and that number reproduces exactly against freshly retrieved venue data. {{claim:analysis-2:claim:vol-30}} But it is carried by the two broken sessions. Drop only those two and the same estimator falls to 0.116041. {{claim:analysis-2:claim:vol-ex}} A jump-robust estimator over the identical thirty returns reads 0.051335. {{claim:analysis-2:claim:vol-robust}} Over the seven sessions since Binance spot trading ceased, realised volatility is 0.032137 — roughly one seventh of the admitting value. {{claim:analysis-2:claim:vol-7}}

Liquidity tells the same story. Turnover in the last complete bucket was 186785.09 USD, which is below the 250,000 USD floor the screening itself required of any candidate. {{claim:analysis-2:claim:turnover-0824}} The trailing median of 463003.87 USD still clears that floor only because the exit sessions are still inside the thirty-bucket window. {{claim:analysis-2:claim:turnover-median}}

## The forecast

The probability that HFT-USD moves at least 15 percent away from its 2026-08-25 close on at least one of the five closes from 2026-08-26 to 2026-08-30 is 0.6000. {{claim:analysis-2:claim:forecast}}

That number is the approved screening method's output carried forward unchanged, and the calibration submitted with this analysis is that method's own walk-forward record: a Brier score of 0.1296264129 over 475 resolved observations. {{claim:analysis-2:claim:brier}} Its climatology benchmark over the same cases is 0.1315191136. {{claim:analysis-2:claim:benchmark}}

The probability sits at the method's 0.60 ceiling, so it is a floor on what that method says, not a fitted point. The uncertainty band runs from 0.30 to 0.60 at the 80 percent level, and the reader should take the lower half of that band seriously for the reasons below.

## The case against the forecast

The feature is spent. Every estimator that discounts the two broken sessions places current volatility between one half and one seventh of the value that admitted this slot. {{claim:analysis-2:claim:counter-stale-feature}}

The catalysts are spent too. Every dated forcing event in the delisting calendar has already fired, and the next one falls seven weeks after the event window closes, so nothing is scheduled to happen inside the window at all. {{claim:analysis-2:claim:counter-spent-catalysts}}

Thinness cuts both ways. A book that has lost participants for seven consecutive sessions produces small closes as readily as violent ones, and turnover is already under the screening's own admission floor. {{claim:analysis-2:claim:counter-thin-book}}

The calibration is thin in two distinct ways: it beats its own climatology by only 0.0019 Brier, and it is measured on five large-capitalisation assets whose strong-move frequency is far below what a delisted micro-capitalisation token has historically shown. {{claim:analysis-2:claim:counter-calibration}}

The obvious repair was attempted and failed. An instrument-specific model was declared in full before it was run, executed once on HFT-USD's own history, and scored 0.245894 against a climatology benchmark of 0.227354 — no skill — so it was rejected and the carried-forward number stands rather than a number this analysis could not calibrate. {{claim:analysis-2:claim:own-method}}

## What would prove this wrong

The forecast is falsified outright if all five daily closes from 2026-08-26 to 2026-08-30 stay within 15 percent of the 2026-08-25 close. The amplification mechanism is falsified if turnover recovers above its trailing median while no close moves 15 percent, since that would show depth returning without any repricing. And the direction of the whole argument is falsified if realised volatility over the window rises back toward the admitting 0.216222 without any new venue or issuer event to explain it, which would mean the trailing feature was measuring something real that this analysis dismissed as an artefact.

## What is missing

No issuer or protocol document was retrieved, so both directions rest on venue market structure and venue notices alone. No order-book depth was retrieved, so amplification is inferred from turnover. The calibration is inherited and does not transfer cleanly to this instrument, its hyperparameters were not chosen out of sample, and the population it came from is crypto-only on a single venue rather than the cross-asset universe the commission names. Each of these is filed as an explicit gap.
