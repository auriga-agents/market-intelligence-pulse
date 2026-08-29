# Security-risk screening — 2026-08-28

## Scope

At 2026-08-28T23:59:59Z, the provider-limited screen contained 80 evidence-eligible securities: 32 stocks, 24 bonds and 24 crypto assets. Eligibility was worldwide across addressable issuer, official-market, exchange and protocol sources, but this was not a census of every global security. {{claim:screening:claim.population}}

*Table 1. Asset-class composition of the provider-limited 80-security population.*

| Asset class | Candidates | Bounds |
|---|---:|---|
| Stocks | 32 | Exchange-listed issuers in North America, Europe and Asia-Pacific with an addressable event or structural driver |
| Bonds | 24 | Identifiable sovereign and corporate issues with an ISIN and an addressable macro, refinancing, rating or transaction driver |
| Crypto | 24 | Exchange-observable assets with an official project or protocol driver |
| **Total** | **80** | One security counted once |

## Selection systematics

Method `security-risk/catalyst-repricing` version 2.1.0 estimates the probability that absolute return will exceed the class-specific strong-move threshold within the stated event window. Candidates were ranked on one 80-security denominator; selection required the 95th percentile, at least 1.50 times the 13.394919% calibration base rate, and an admissible scheduled, structural, disclosed-idiosyncratic or anchor-dislocation driver. The half-open calibration window was 2025-08-01 through 2026-08-01. It contained all 866 eligible rolling-origin cases from the three source series: a 10% absolute HPE close return over five trading observations, a 15% absolute SOL/USD close return over 14 daily candles, or a 0.25-percentage-point absolute 10-year par-yield move over ten Treasury observations, used as an approximately 2% price-move duration proxy. Forecasts were Gaussian two-sided tail probabilities from the preceding 30 increments, multiplied by the factor 0.7706153908 learned from 116 disjoint pre-window cases. The resulting Brier score was 0.1151060641, beating the same-corpus climatology score of 0.1160068057; the base rate was 116 qualifying outcomes divided by 866 resolved cases. {{claim:screening:claim.method}}

*Table 2. Probability-ranking basis for the 80-candidate screen.*

| Rank | Security | Asset class | Strong-move probability | Percentile | Disposition |
|---:|---|---|---:|---:|---|
| 1 | Hewlett Packard Enterprise | Stock | 41% | 100.00 | Slot 1 |
| 2 | Solana | Crypto | 34% | 98.75 | Slot 2 |
| 3 | U.S. Treasury 4.625% due 2036-08-15 | Bond | 26% | 97.50 | Slot 3 |
| 4 | Zscaler | Stock | 24% | 96.25 | Near miss |
| 5 | Sui | Crypto | 22% | 95.00 | Near miss |
| 6 | Sei | Crypto | 20% | 93.75 | Near miss |

## Selected securities

### Slot 1 — Hewlett Packard Enterprise

Identifier: `stock:isin:US42824C1099`. Asset class: stock. Direction: two-sided. Event interval: `[2026-09-02T20:00:00Z, 2026-09-05T00:00:00Z)`. The admitting driver is the issuer-confirmed fiscal 2026 third-quarter earnings event on September 2 after the U.S. market close. The screen assigns a 41% probability of an absolute move of at least 10% over the interval; the dated secondary options check priced a 12.2% move. {{claim:screening:claim.hpe-forecast}}

Counter-evidence: options already embed substantial event risk, and the cited ten-year average earnings move is about 8.2%, below the strong-move threshold. {{claim:screening:claim.hpe-counter}}

### Slot 2 — Solana

Identifier: `crypto:id:solana`. Asset class: crypto. Direction: two-sided. Event interval: `[2026-08-29T00:00:00Z, 2026-11-28T00:00:00Z)`. The admitting driver is the structural protocol transition from 400-millisecond to 200-millisecond slots and its validator-economics consequences. The screen assigns a 34% probability of an absolute SOL/USD move of at least 15% over the interval. {{claim:screening:claim.solana-forecast}}

Counter-evidence: the official analysis also identifies doubled vote frequency and less timing margin, so implementation and validator-cost frictions can offset latency benefits. {{claim:screening:claim.solana-counter}}

### Slot 3 — United States Treasury 4.625% note due 2036-08-15

Identifier: `bond:isin:US91282CRF04`. Asset class: bond. Direction: two-sided. Event interval: `[2026-09-01T00:00:00Z, 2026-09-19T00:00:00Z)`. TreasuryDirect identifies the issue by CUSIP 91282CRF0. The official Daily Treasury Par Yield Curve recorded 4.59% for the 7-year maturity and 4.73% for the 10-year maturity on August 28, 2026. {{claim:screening:claim.treasury-yield}}

The admitting drivers are the September 11 CPI release and September 15-16 FOMC meeting with Summary of Economic Projections. The screen assigns a 26% probability of an absolute note-price move of at least 2% over the interval. {{claim:screening:claim.treasury-forecast}}

Counter-evidence: the issue's auction high yield was already 4.683% and the official 10-year par yield stood at 4.73% on August 28, so elevated term premium may persist without crossing the price threshold. {{claim:screening:claim.treasury-counter}}

## Near misses and selection-bias record

The near-miss order is Zscaler at 24% and the 96.25th percentile, Sui at 22% and the 95.00th percentile, and Sei at 20% and the 93.75th percentile. No displayed higher probability is placed below a lower selected probability: Zscaler and Sui remain below the selected Treasury probability, while Sei also falls below the percentile gate. {{claim:screening:claim.near-misses}}

*Table 3. Near-miss order and disposition.*

| Order | Security | Probability | Percentile | Driver | Disposition |
|---:|---|---:|---:|---|---|
| 1 | Zscaler | 24% | 96.25 | Fiscal 2026 fourth-quarter earnings after market close on September 3 | Below the third selected probability |
| 2 | Sui | 22% | 95.00 | tZERO regulated digital-securities infrastructure expansion announced August 25 | Below the third selected probability |
| 3 | Sei | 20% | 93.75 | Staged Eidos storage upgrade with later components still pending | Below the percentile gate and the 20.092379% lift floor |

## Use

This is a repricing-risk screen, not a recommendation to buy or sell. Probabilities describe threshold-crossing risk, not expected direction, and no price target is asserted.
