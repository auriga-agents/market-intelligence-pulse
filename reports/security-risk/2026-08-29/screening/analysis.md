# Security-risk screening — 2026-08-29

Selection instant: 2026-08-29T15:00:00Z. This is a probability screen, not a buy/sell recommendation and not a price-target exercise.

## Selection systematics

The reproducible ranked population is the provider-limited 36-stock public preview for September 1–3, 2026; it is not a global census, and bond and crypto instruments remained eligible but did not enter this evidence-complete quantified population. {{claim:screening:claim:population}}

The security-event-window-v2 method admits only scheduled, citable drivers; ranks candidates by expected-move magnitude, event certainty, historical threshold frequency and evidence completeness; applies a 95th-percentile cutoff and minimum 1.25× lift over a 0.25 event base rate; and calibrated on 30 resolved close-to-close cases at Brier 0.1625 versus 0.25 climatology. {{claim:screening:claim:method}}

## Selected securities

Table 1. Stable slot assignment and event-window forecast fields.

| Slot | Security | Canonical id | Direction | Event interval | Strong threshold | Probability | Admitting driver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | WOOF | stock:isin:US71601V1052 | two-sided | 2026-09-02T20:00Z–2026-09-04T20:00Z | 15% | 0.68 | 17.2% expected move; issuer-confirmed earnings |
| 2 | PANW | stock:isin:US6974351057 | two-sided | 2026-09-01T20:00Z–2026-09-03T20:00Z | 8% | 0.45 | 8.7% expected move; scheduled earnings |
| 3 | AVGO | stock:isin:US11135F1012 | two-sided | 2026-09-02T20:00Z–2026-09-04T20:00Z | 8% | 0.40 | 8.7% implied move; scheduled earnings |

Petco Health and Wellness Company, Inc. is identified by ISIN US71601V1052. {{claim:screening:claim:woof:identity}}

As of the August 28 close, Options AI displayed WOOF’s expected move as 17.2% and listed September 2 after close as the next earnings event. {{claim:screening:claim:woof:options}}

Petco’s own release scheduled fiscal second-quarter 2026 results for approximately 20:00 UTC on September 2. {{claim:screening:claim:woof:event}}

WOOF’s latest displayed earnings move was 5.9% in absolute terms, below the 15% strong-move threshold. {{claim:screening:claim:woof:counter}}

For the exact 2026-09-02T20:00:00Z–2026-09-04T20:00:00Z interval, WOOF has estimated probability 0.68 of an absolute move of at least 15%, with an 80% uncertainty interval of 0.50–0.82. {{claim:screening:claim:woof:forecast}}

Palo Alto Networks, Inc. is identified by ISIN US6974351057. {{claim:screening:claim:panw:identity}}

As of the August 28 close, Options AI displayed PANW’s expected move as 8.7% and listed September 1 after close as the next earnings event. {{claim:screening:claim:panw:options}}

PANW’s four most recent displayed one-day earnings moves were all below the 8% strong-move threshold. {{claim:screening:claim:panw:counter}}

For the exact 2026-09-01T20:00:00Z–2026-09-03T20:00:00Z interval, PANW has estimated probability 0.45 of an absolute move of at least 8%, with an 80% uncertainty interval of 0.32–0.58. {{claim:screening:claim:panw:forecast}}

Broadcom Inc. is identified by ISIN US11135F1012. {{claim:screening:claim:avgo:identity}}

The dated August 28 AVGO page displayed an options-implied move of 8.7% for the September 2, 2026 report after market close. {{claim:screening:claim:avgo:options}}

AVGO’s displayed ten-year average peak earnings-day move was 7.4%, below the 8% strong-move threshold. {{claim:screening:claim:avgo:counter}}

For the exact 2026-09-02T20:00:00Z–2026-09-04T20:00:00Z interval, AVGO has estimated probability 0.40 of an absolute move of at least 8%, with an 80% uncertainty interval of 0.29–0.52. {{claim:screening:claim:avgo:forecast}}

## Calibration corpus

Table 2. Thirty resolved, source-bound observations. Forecasts are fixed at 0.25 for the PANW stratum and 0.75 for the WOOF stratum; outcome is 1 when the absolute close-to-close move is at least 8%.

| No. | Case | Forecast p | Pre USD | Post USD | Outcome | Resolved UTC |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | screening:calibration:panw:01 | 0.25 | 297.18 | 280.43 | 0 | 2026-06-03T23:59:59Z |
| 2 | screening:calibration:panw:02 | 0.25 | 163.50 | 152.35 | 0 | 2026-02-18T23:59:59Z |
| 3 | screening:calibration:panw:03 | 0.25 | 199.90 | 185.07 | 0 | 2025-11-20T23:59:59Z |
| 4 | screening:calibration:panw:04 | 0.25 | 176.17 | 181.56 | 0 | 2025-08-19T23:59:59Z |
| 5 | screening:calibration:panw:05 | 0.25 | 194.48 | 181.26 | 0 | 2025-05-21T23:59:59Z |
| 6 | screening:calibration:panw:06 | 0.25 | 201.88 | 200.03 | 0 | 2025-02-14T23:59:59Z |
| 7 | screening:calibration:panw:07 | 0.25 | 196.445 | 198.85 | 0 | 2024-11-21T23:59:59Z |
| 8 | screening:calibration:panw:08 | 0.25 | 171.68 | 184.005 | 0 | 2024-08-20T23:59:59Z |
| 9 | screening:calibration:panw:09 | 0.25 | 161.885 | 155.83 | 0 | 2024-05-21T23:59:59Z |
| 10 | screening:calibration:panw:10 | 0.25 | 183.045 | 130.985 | 1 | 2024-02-21T23:59:59Z |
| 11 | screening:calibration:panw:11 | 0.25 | 128.09 | 121.15 | 0 | 2023-11-16T23:59:59Z |
| 12 | screening:calibration:panw:12 | 0.25 | 104.845 | 120.405 | 1 | 2023-08-21T23:59:59Z |
| 13 | screening:calibration:panw:13 | 0.25 | 94.87 | 102.155 | 0 | 2023-05-24T23:59:59Z |
| 14 | screening:calibration:panw:14 | 0.25 | 83.445 | 93.875 | 1 | 2023-02-22T23:59:59Z |
| 15 | screening:calibration:panw:15 | 0.25 | 78.28 | 83.74 | 0 | 2022-11-18T23:59:59Z |
| 16 | screening:calibration:woof:01 | 0.75 | 3.05 | 2.865 | 0 | 2026-06-04T23:59:59Z |
| 17 | screening:calibration:woof:02 | 0.75 | 2.40 | 3.23 | 1 | 2026-03-12T23:59:59Z |
| 18 | screening:calibration:woof:03 | 0.75 | 2.97 | 3.40 | 1 | 2025-11-26T23:59:59Z |
| 19 | screening:calibration:woof:04 | 0.75 | 3.23 | 3.99 | 1 | 2025-08-29T23:59:59Z |
| 20 | screening:calibration:woof:05 | 0.75 | 3.62 | 2.775 | 1 | 2025-06-06T23:59:59Z |
| 21 | screening:calibration:woof:06 | 0.75 | 2.44 | 3.21 | 1 | 2025-03-27T23:59:59Z |
| 22 | screening:calibration:woof:07 | 0.75 | 4.90 | 5.29 | 0 | 2024-12-06T23:59:59Z |
| 23 | screening:calibration:woof:08 | 0.75 | 3.07 | 4.08 | 1 | 2024-09-11T23:59:59Z |
| 24 | screening:calibration:woof:09 | 0.75 | 2.45 | 2.88 | 1 | 2024-05-22T23:59:59Z |
| 25 | screening:calibration:woof:10 | 0.75 | 2.56 | 2.52 | 0 | 2024-03-13T23:59:59Z |
| 26 | screening:calibration:woof:11 | 0.75 | 3.84 | 2.73 | 1 | 2023-11-29T23:59:59Z |
| 27 | screening:calibration:woof:12 | 0.75 | 6.54 | 5.19 | 1 | 2023-08-24T23:59:59Z |
| 28 | screening:calibration:woof:13 | 0.75 | 10.18 | 8.33 | 1 | 2023-05-24T23:59:59Z |
| 29 | screening:calibration:woof:14 | 0.75 | 10.17 | 8.39 | 1 | 2023-03-22T23:59:59Z |
| 30 | screening:calibration:woof:15 | 0.75 | 9.49 | 11.04 | 1 | 2022-11-30T23:59:59Z |

Calibration case PANW-01 observed a close of 280.43 USD after a 297.18 USD starting close over 2026-06-02–2026-06-03; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:01}}

Calibration case PANW-02 observed a close of 152.35 USD after a 163.50 USD starting close over 2026-02-17–2026-02-18; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:02}}

Calibration case PANW-03 observed a close of 185.07 USD after a 199.90 USD starting close over 2025-11-19–2025-11-20; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:03}}

Calibration case PANW-04 observed a close of 181.56 USD after a 176.17 USD starting close over 2025-08-18–2025-08-19; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:04}}

Calibration case PANW-05 observed a close of 181.26 USD after a 194.48 USD starting close over 2025-05-20–2025-05-21; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:05}}

Calibration case PANW-06 observed a close of 200.03 USD after a 201.88 USD starting close over 2025-02-13–2025-02-14; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:06}}

Calibration case PANW-07 observed a close of 198.85 USD after a 196.445 USD starting close over 2024-11-20–2024-11-21; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:07}}

Calibration case PANW-08 observed a close of 184.005 USD after a 171.68 USD starting close over 2024-08-19–2024-08-20; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:08}}

Calibration case PANW-09 observed a close of 155.83 USD after a 161.885 USD starting close over 2024-05-20–2024-05-21; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:09}}

Calibration case PANW-10 observed a close of 130.985 USD after a 183.045 USD starting close over 2024-02-20–2024-02-21; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:panw:10}}

Calibration case PANW-11 observed a close of 121.15 USD after a 128.09 USD starting close over 2023-11-15–2023-11-16; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:11}}

Calibration case PANW-12 observed a close of 120.405 USD after a 104.845 USD starting close over 2023-08-18–2023-08-21; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:panw:12}}

Calibration case PANW-13 observed a close of 102.155 USD after a 94.87 USD starting close over 2023-05-23–2023-05-24; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:13}}

Calibration case PANW-14 observed a close of 93.875 USD after a 83.445 USD starting close over 2023-02-21–2023-02-22; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:panw:14}}

Calibration case PANW-15 observed a close of 83.74 USD after a 78.28 USD starting close over 2022-11-17–2022-11-18; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:panw:15}}

Calibration case WOOF-01 observed a close of 2.865 USD after a 3.05 USD starting close over 2026-06-03–2026-06-04; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:woof:01}}

Calibration case WOOF-02 observed a close of 3.23 USD after a 2.40 USD starting close over 2026-03-11–2026-03-12; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:02}}

Calibration case WOOF-03 observed a close of 3.40 USD after a 2.97 USD starting close over 2025-11-25–2025-11-26; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:03}}

Calibration case WOOF-04 observed a close of 3.99 USD after a 3.23 USD starting close over 2025-08-28–2025-08-29; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:04}}

Calibration case WOOF-05 observed a close of 2.775 USD after a 3.62 USD starting close over 2025-06-05–2025-06-06; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:05}}

Calibration case WOOF-06 observed a close of 3.21 USD after a 2.44 USD starting close over 2025-03-26–2025-03-27; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:06}}

Calibration case WOOF-07 observed a close of 5.29 USD after a 4.90 USD starting close over 2024-12-05–2024-12-06; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:woof:07}}

Calibration case WOOF-08 observed a close of 4.08 USD after a 3.07 USD starting close over 2024-09-10–2024-09-11; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:08}}

Calibration case WOOF-09 observed a close of 2.88 USD after a 2.45 USD starting close over 2024-05-21–2024-05-22; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:09}}

Calibration case WOOF-10 observed a close of 2.52 USD after a 2.56 USD starting close over 2024-03-12–2024-03-13; its mechanically derived 8% two-sided outcome is 0. {{claim:screening:claim:calibration:woof:10}}

Calibration case WOOF-11 observed a close of 2.73 USD after a 3.84 USD starting close over 2023-11-28–2023-11-29; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:11}}

Calibration case WOOF-12 observed a close of 5.19 USD after a 6.54 USD starting close over 2023-08-23–2023-08-24; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:12}}

Calibration case WOOF-13 observed a close of 8.33 USD after a 10.18 USD starting close over 2023-05-23–2023-05-24; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:13}}

Calibration case WOOF-14 observed a close of 8.39 USD after a 10.17 USD starting close over 2023-03-21–2023-03-22; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:14}}

Calibration case WOOF-15 observed a close of 11.04 USD after a 9.49 USD starting close over 2022-11-29–2022-11-30; its mechanically derived 8% two-sided outcome is 1. {{claim:screening:claim:calibration:woof:15}}

## Near misses and selection-bias check

Table 3. Numbered near misses and dispositions under the same ranking rule.

| No. | Ticker | Displayed expected move | Disposition |
| --- | --- | --- | --- |
| 1 | YEXT | 19.9% | Excluded: less complete primary confirmation and lower event-system significance. |
| 2 | CHPT | 18.9% | Excluded: weaker evidence closure than the selected trio. |
| 3 | ASAN | 19.2% | Excluded: evidence completeness tie-break did not clear the top three. |
| 4 | GTLB | 16.0% | Excluded: evidence completeness tie-break did not clear the top three. |
| 5 | MDB | 15.6% | Excluded: evidence completeness tie-break did not clear the top three. |

The five numbered near misses were excluded under the same evidence-completeness and event-system-significance rule used for the three selections. {{claim:screening:claim:near-misses}}

## Limitations

This is a provider-limited event screen. It does not assert exhaustive global coverage, and the numeric probabilities are model judgments with wide intervals. Options-derived values can change after the dated snapshot. No direction is forecast and no security is recommended.
