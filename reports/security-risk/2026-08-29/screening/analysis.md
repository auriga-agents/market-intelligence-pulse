# Security-risk screening — 29 August 2026

## Selection systematics

At 2026-08-29T10:00:00Z, the screen covered a provider-bounded slate of 61 dated event candidates across stocks, bonds and crypto; it did not constitute complete global-universe coverage. {{claim:screening:claim.population}}

The security-event-repricing/v1 method ranks the estimated probability of exceeding an instrument-specific absolute-move threshold, retains only candidates at or above the 95th percentile and at least 1.25 times the positive base rate, and admits scheduled events, structural conditions, disclosed idiosyncratic conditions or documented price-anchor dislocations. Its calibration window was [2026-07-01T00:00:00Z, 2026-08-01T00:00:00Z): 30 resolved Coinbase BTC-USD daily observations, Brier score 0.123750, climatology benchmark 0.138889 and base rate 0.1666666666666667. {{claim:screening:claim.method}}

Table 1. Resolved calibration observations (all values are Coinbase BTC-USD open and close in USD; the forecast is 0.30 when the preceding five-candle mean absolute move is below 1.2%, otherwise 0.05; outcome is one when the absolute daily move is at least 2%).

| # | Window start (UTC) | Open USD | Close USD | Forecast | Outcome |
|---:|---|---:|---:|---:|---:|
| 1 | 2026-07-01 | 58523.93 | 59961.45 | 0.30 | 1 |
| 2 | 2026-07-02 | 59961.46 | 61484.02 | 0.05 | 1 |
| 3 | 2026-07-03 | 61484.02 | 62520.22 | 0.05 | 0 |
| 4 | 2026-07-04 | 62520.22 | 63086.45 | 0.05 | 0 |
| 5 | 2026-07-05 | 63086.46 | 63580.44 | 0.05 | 0 |
| 6 | 2026-07-06 | 63580.45 | 64001.84 | 0.05 | 0 |
| 7 | 2026-07-07 | 64001.85 | 63323.27 | 0.05 | 0 |
| 8 | 2026-07-08 | 63322.07 | 62237.70 | 0.30 | 0 |
| 9 | 2026-07-09 | 62237.70 | 63175.25 | 0.30 | 0 |
| 10 | 2026-07-10 | 63175.25 | 64128.49 | 0.30 | 0 |
| 11 | 2026-07-11 | 64128.49 | 63773.04 | 0.05 | 0 |
| 12 | 2026-07-12 | 63773.05 | 63740.32 | 0.05 | 0 |
| 13 | 2026-07-13 | 63740.32 | 62264.94 | 0.30 | 1 |
| 14 | 2026-07-14 | 62264.94 | 64988.64 | 0.30 | 1 |
| 15 | 2026-07-15 | 64988.65 | 64716.63 | 0.05 | 0 |
| 16 | 2026-07-16 | 64712.04 | 63770.60 | 0.05 | 0 |
| 17 | 2026-07-17 | 63770.60 | 63894.00 | 0.05 | 0 |
| 18 | 2026-07-18 | 63893.99 | 64796.36 | 0.05 | 0 |
| 19 | 2026-07-19 | 64796.36 | 64681.78 | 0.05 | 0 |
| 20 | 2026-07-20 | 64681.79 | 65213.05 | 0.30 | 0 |
| 21 | 2026-07-21 | 65213.05 | 66516.18 | 0.30 | 0 |
| 22 | 2026-07-22 | 66516.17 | 66086.61 | 0.30 | 0 |
| 23 | 2026-07-23 | 66086.60 | 65051.23 | 0.30 | 0 |
| 24 | 2026-07-24 | 65051.24 | 64083.32 | 0.30 | 0 |
| 25 | 2026-07-25 | 64083.31 | 64295.61 | 0.05 | 0 |
| 26 | 2026-07-26 | 64295.61 | 65341.07 | 0.05 | 0 |
| 27 | 2026-07-27 | 65341.07 | 63694.43 | 0.30 | 1 |
| 28 | 2026-07-28 | 63693.44 | 63847.12 | 0.05 | 0 |
| 29 | 2026-07-29 | 63847.12 | 63896.14 | 0.05 | 0 |
| 30 | 2026-07-30 | 63896.14 | 64721.90 | 0.30 | 0 |

Calibration case 01: BTC-USD opened at 58523.93 USD and closed at 59961.45 USD in the daily window beginning 2026-07-01; its absolute move was 2.456294%. {{claim:screening:claim.calibration.01}}

Calibration case 02: BTC-USD opened at 59961.46 USD and closed at 61484.02 USD in the daily window beginning 2026-07-02; its absolute move was 2.539231%. {{claim:screening:claim.calibration.02}}

Calibration case 03: BTC-USD opened at 61484.02 USD and closed at 62520.22 USD in the daily window beginning 2026-07-03; its absolute move was 1.685316%. {{claim:screening:claim.calibration.03}}

Calibration case 04: BTC-USD opened at 62520.22 USD and closed at 63086.45 USD in the daily window beginning 2026-07-04; its absolute move was 0.905675%. {{claim:screening:claim.calibration.04}}

Calibration case 05: BTC-USD opened at 63086.46 USD and closed at 63580.44 USD in the daily window beginning 2026-07-05; its absolute move was 0.783021%. {{claim:screening:claim.calibration.05}}

Calibration case 06: BTC-USD opened at 63580.45 USD and closed at 64001.84 USD in the daily window beginning 2026-07-06; its absolute move was 0.662767%. {{claim:screening:claim.calibration.06}}

Calibration case 07: BTC-USD opened at 64001.85 USD and closed at 63323.27 USD in the daily window beginning 2026-07-07; its absolute move was 1.060251%. {{claim:screening:claim.calibration.07}}

Calibration case 08: BTC-USD opened at 63322.07 USD and closed at 62237.70 USD in the daily window beginning 2026-07-08; its absolute move was 1.712468%. {{claim:screening:claim.calibration.08}}

Calibration case 09: BTC-USD opened at 62237.70 USD and closed at 63175.25 USD in the daily window beginning 2026-07-09; its absolute move was 1.506402%. {{claim:screening:claim.calibration.09}}

Calibration case 10: BTC-USD opened at 63175.25 USD and closed at 64128.49 USD in the daily window beginning 2026-07-10; its absolute move was 1.508882%. {{claim:screening:claim.calibration.10}}

Calibration case 11: BTC-USD opened at 64128.49 USD and closed at 63773.04 USD in the daily window beginning 2026-07-11; its absolute move was 0.554278%. {{claim:screening:claim.calibration.11}}

Calibration case 12: BTC-USD opened at 63773.05 USD and closed at 63740.32 USD in the daily window beginning 2026-07-12; its absolute move was 0.051323%. {{claim:screening:claim.calibration.12}}

Calibration case 13: BTC-USD opened at 63740.32 USD and closed at 62264.94 USD in the daily window beginning 2026-07-13; its absolute move was 2.314673%. {{claim:screening:claim.calibration.13}}

Calibration case 14: BTC-USD opened at 62264.94 USD and closed at 64988.64 USD in the daily window beginning 2026-07-14; its absolute move was 4.374372%. {{claim:screening:claim.calibration.14}}

Calibration case 15: BTC-USD opened at 64988.65 USD and closed at 64716.63 USD in the daily window beginning 2026-07-15; its absolute move was 0.418565%. {{claim:screening:claim.calibration.15}}

Calibration case 16: BTC-USD opened at 64712.04 USD and closed at 63770.60 USD in the daily window beginning 2026-07-16; its absolute move was 1.454814%. {{claim:screening:claim.calibration.16}}

Calibration case 17: BTC-USD opened at 63770.60 USD and closed at 63894.00 USD in the daily window beginning 2026-07-17; its absolute move was 0.193506%. {{claim:screening:claim.calibration.17}}

Calibration case 18: BTC-USD opened at 63893.99 USD and closed at 64796.36 USD in the daily window beginning 2026-07-18; its absolute move was 1.412292%. {{claim:screening:claim.calibration.18}}

Calibration case 19: BTC-USD opened at 64796.36 USD and closed at 64681.78 USD in the daily window beginning 2026-07-19; its absolute move was 0.176831%. {{claim:screening:claim.calibration.19}}

Calibration case 20: BTC-USD opened at 64681.79 USD and closed at 65213.05 USD in the daily window beginning 2026-07-20; its absolute move was 0.821344%. {{claim:screening:claim.calibration.20}}

Calibration case 21: BTC-USD opened at 65213.05 USD and closed at 66516.18 USD in the daily window beginning 2026-07-21; its absolute move was 1.998266%. {{claim:screening:claim.calibration.21}}

Calibration case 22: BTC-USD opened at 66516.17 USD and closed at 66086.61 USD in the daily window beginning 2026-07-22; its absolute move was 0.645798%. {{claim:screening:claim.calibration.22}}

Calibration case 23: BTC-USD opened at 66086.60 USD and closed at 65051.23 USD in the daily window beginning 2026-07-23; its absolute move was 1.566687%. {{claim:screening:claim.calibration.23}}

Calibration case 24: BTC-USD opened at 65051.24 USD and closed at 64083.32 USD in the daily window beginning 2026-07-24; its absolute move was 1.487935%. {{claim:screening:claim.calibration.24}}

Calibration case 25: BTC-USD opened at 64083.31 USD and closed at 64295.61 USD in the daily window beginning 2026-07-25; its absolute move was 0.331288%. {{claim:screening:claim.calibration.25}}

Calibration case 26: BTC-USD opened at 64295.61 USD and closed at 65341.07 USD in the daily window beginning 2026-07-26; its absolute move was 1.626021%. {{claim:screening:claim.calibration.26}}

Calibration case 27: BTC-USD opened at 65341.07 USD and closed at 63694.43 USD in the daily window beginning 2026-07-27; its absolute move was 2.520069%. {{claim:screening:claim.calibration.27}}

Calibration case 28: BTC-USD opened at 63693.44 USD and closed at 63847.12 USD in the daily window beginning 2026-07-28; its absolute move was 0.241281%. {{claim:screening:claim.calibration.28}}

Calibration case 29: BTC-USD opened at 63847.12 USD and closed at 63896.14 USD in the daily window beginning 2026-07-29; its absolute move was 0.076777%. {{claim:screening:claim.calibration.29}}

Calibration case 30: BTC-USD opened at 63896.14 USD and closed at 64721.90 USD in the daily window beginning 2026-07-30; its absolute move was 1.292347%. {{claim:screening:claim.calibration.30}}

## Selected securities

Table 2. Stable slot assignment and forecast parameters.

| Slot | Security | Asset class | Direction | Exact event interval (UTC) | Strong threshold | Probability | 80% uncertainty | Base rate | Percentile |
|---:|---|---|---|---|---:|---:|---:|---:|---:|
| 1 | NIO Inc. ADR — US62914V1061 | Stock | Two-sided | [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z) | 8% | 0.55 | 0.40–0.68 | 0.1666666666666667 | 100 |
| 2 | Palo Alto Networks — US6974351057 | Stock | Two-sided | [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z) | 7% | 0.45 | 0.33–0.57 | 0.1666666666666667 | 98.360656 |
| 3 | Broadcom — US11135F1012 | Stock | Two-sided | [2026-09-02T00:00:00Z, 2026-09-05T00:00:00Z) | 6% | 0.38 | 0.28–0.49 | 0.1666666666666667 | 96.721311 |

### Slot 1 — NIO

NIO scheduled second-quarter results for 1 September; the NYSE ADR is identified by ISIN US62914V1061. {{claim:screening:claim.nio.driver}}

The forecast is a 0.55 probability of an absolute move of at least 8% over the exact three-day event interval, with two-sided risk and medium author confidence. {{claim:screening:claim.nio.forecast}}

Counter-evidence is that first-quarter vehicle margin and second-quarter delivery guidance were already public, reducing the genuinely new information set. {{claim:screening:claim.nio.counter}}

### Slot 2 — Palo Alto Networks

Palo Alto Networks scheduled fiscal-fourth-quarter and full-year results after the U.S. close on 1 September; the shares are identified by ISIN US6974351057. {{claim:screening:claim.panw.driver}}

The forecast is a 0.45 probability of an absolute move of at least 7% over the exact three-day event interval, with two-sided risk and medium author confidence. {{claim:screening:claim.panw.forecast}}

Counter-evidence is the already narrow Q4 revenue and EPS guidance. {{claim:screening:claim.panw.counter}}

### Slot 3 — Broadcom

Broadcom scheduled fiscal-third-quarter results for 2 September; the shares are identified by ISIN US11135F1012. {{claim:screening:claim.avgo.driver}}

The forecast is a 0.38 probability of an absolute move of at least 6% over the exact three-day event interval, with two-sided risk and medium author confidence. {{claim:screening:claim.avgo.forecast}}

Counter-evidence is the detailed Q3 revenue, AI-revenue and margin guidance already disclosed. {{claim:screening:claim.avgo.counter}}

## Near misses

Table 3. Near-miss ledger.

| Candidate | Asset class | Disposition | Reason |
|---|---|---|---|
| Dell Technologies | Stock | Rejected | Lower estimated probability than slot 3 after event-window and disclosure adjustment. |
| Medtronic | Stock | Rejected | Lower estimated probability than slot 3. |
| Science Applications International | Stock | Rejected | Lower liquidity-adjusted strong-move probability. |
| KT Corporation | Stock | Rejected | Calendar time not supplied; exact event interval not independently confirmed. |
| KNOT Offshore Partners | Stock | Rejected | Lower estimated probability and weaker catalyst specificity. |
| Imperial Petroleum | Stock | Rejected | Calendar time not supplied; exact event interval not independently confirmed. |
| Children’s Place | Stock | Rejected | Calendar time not supplied and official event confirmation not closed. |
| EIGEN | Crypto | Rejected | Unlock notice was exchange/aggregator evidence, not a protocol-primary schedule. |
| HYPE | Crypto | Rejected | Only secondary unlock-calendar evidence was found. |
| SUI | Crypto | Rejected | No exact protocol-primary September unlock record was resolved. |
| U.S. 10-year note event | Bond | Rejected | No single eligible ISIN-linked security/event pair cleared the probability threshold. |
| U.S. 30-year bond event | Bond | Rejected | Auction schedule was citable, but no single ISIN-linked event pair cleared the threshold. |

The near misses were fixed before slot assignment and were not used as replacements after ranking. {{claim:screening:claim.near-misses}}

This screening is a repricing-risk assessment, not a recommendation to buy or sell, and it gives no price target.
