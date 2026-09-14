# Qualitative repricing-risk screening — 2026-09-14

This is a qualitative repricing-risk screening: it states evidence-based, two-sided scenarios and deliberately carries no calibrated probability estimates, no ranking and no percentile for any instrument. Micron Technology, Inc. (NASDAQ: MU) is screened for a two-sided absolute repricing of at least 15% over 2026-09-15T00:00:00Z to 2026-10-09T00:00:00Z, measured from the close of the completed daily bucket immediately before that window, because the issuer has itself confirmed that its fiscal fourth-quarter earnings call falls on 2026-09-30, inside the window, while the shares are already moving violently around it. {{claim:screening:claim:mu-thesis}}

The Trade Desk, Inc. (NASDAQ: TTD) is screened for a two-sided absolute repricing of at least 12% over 2026-09-15T00:00:00Z to 2026-09-29T00:00:00Z, measured on the same closing basis, because S&P Dow Jones Indices has scheduled its deletion from the S&P 500 prior to the open on 2026-09-21, which forces a dated, mechanical change in index-tracking ownership inside the window. {{claim:screening:claim:ttd-thesis}}

LayerZero (ZRO) is screened for a two-sided absolute repricing of at least 20% over 2026-09-15T00:00:00Z to 2026-10-06T00:00:00Z, measured from the UTC daily close of the completed bucket immediately before the window, because a scheduled cliff vesting tranche falls due on 2026-09-19 or 2026-09-20 and public trackers place its size at a materially disputed fraction of circulating supply. {{claim:screening:claim:zro-thesis}}

## What was screened

The population is bounded and provider-limited rather than global: 62 distinct identifiable instruments, 39 equities and 23 crypto assets, enumerated during the 2026-09-14 session from three retrieved public screens plus one issuer release. Nothing here should be read as a survey of the world's securities. {{claim:screening:claim:population}}

One of those screens was a public option implied-volatility ranking report. It was used strictly to discover candidates carrying a structural volatility condition, never as a price or value anchor; every level that has to reproduce is taken from an exchange-close print or an issuer document. {{claim:screening:claim:iv-scan}}

The selection systematics are fixed and stated once. Method idao-mip.security-screening.qualitative-driver-scan version 1.0.0 admits a candidate only on an identifiable, citable repricing driver whose date falls inside that candidate's event window, and then selects for diversity of driver class across the bounded population — here one earnings event, one index reconstitution, one protocol supply unlock. A driver that cannot be cited is not a driver. {{claim:screening:claim:method}}

Table 1 sets out the three selections, their dated event windows and the two-sided thresholds that would count as a strong move.

Table 1: Selected instruments, dated event windows and two-sided strong-move thresholds.
| Instrument | Asset class | Repricing driver | Event window (UTC) | Two-sided threshold |
| --- | --- | --- | --- | --- |
| Micron Technology, Inc. (NASDAQ: MU) | stock | Issuer-confirmed fiscal Q4 2026 earnings call on 2026-09-30 | 2026-09-15T00:00:00Z to 2026-10-09T00:00:00Z | 15% |
| The Trade Desk, Inc. (NASDAQ: TTD) | stock | S&P 500 deletion effective prior to the open on 2026-09-21 | 2026-09-15T00:00:00Z to 2026-09-29T00:00:00Z | 12% |
| LayerZero (ZRO) | crypto | Scheduled cliff vesting tranche dated 2026-09-19 or 2026-09-20 | 2026-09-15T00:00:00Z to 2026-10-06T00:00:00Z | 20% |

## Micron Technology

The driver is dated by the issuer, not inferred: Micron announced on 2026-08-26 that it will hold its fiscal fourth quarter earnings conference call on 2026-09-30 at 2:30 p.m. Mountain time. {{claim:screening:claim:mu-earnings-date}}

The reference level is the Nasdaq close of 924.03 USD on 2026-09-14, set against a 52-week range of 154.65 to 1,255.00 USD and a beta of 2.22 — on its own history this is not a quiet instrument. {{claim:screening:claim:mu-close}}

That close was -5.2530% against the previous close of 975.26 USD — a single completed session already delivering a third of the 15% threshold, before the scheduled event has even arrived. {{claim:screening:claim:mu-session-move}}

The reason the scenario is two-sided rather than directional sits in the last disclosure: the most recently reported quarter was a record third quarter of fiscal 2026, with revenue of 41.46 billion USD against 23.86 billion USD in the prior quarter. A report against that comparison can validate an extreme growth path or break it, and the screen takes no view on which. {{claim:screening:claim:mu-q3-results}}

## The Trade Desk

The driver here is mechanical and publicly dated: S&P Dow Jones Indices announced on 2026-09-04 that The Trade Desk leaves the S&P 500 prior to the open of trading on 2026-09-21, with Bloom Energy, Everpure and Illumina added on the same date. {{claim:screening:claim:ttd-deletion}}

The reference level is the Nasdaq close of 14.97 USD on 2026-09-14. {{claim:screening:claim:ttd-close}}

That close was 4.3933% against the previous close of 14.34 USD. {{claim:screening:claim:ttd-session-move}}

The context that makes a 12% move plausible in either direction is the scale of the contraction already behind it: a market capitalisation of 7.03 billion USD, reported 68.8 percent lower year over year, on 469.88 million shares outstanding, against a 52-week range of 12.83 to 56.39 USD. {{claim:screening:claim:ttd-capitalisation}}

## LayerZero

The driver is a published vesting cliff: DefiLlama dates a tranche worth 24.43 million USD to 2026-09-19 at 19:04 UTC, split into 10.63 million ZRO for core contributors and 13 million ZRO for strategic partners, and describes it as 6.69 percent of float. {{claim:screening:claim:zro-cliff}}

The reference level is 1.03 USD on the tracker consulted during the 2026-09-14 UTC day, against a circulating supply of 353.31 million ZRO. {{claim:screening:claim:zro-price}}

The evidence does not converge, and that is stated rather than smoothed away: four public trackers place the next tranche at 23.63 million ZRO on 2026-09-19, 25.71 million ZRO on 2026-09-20, 31,250,000 ZRO on 2026-09-20 and 32.61 million ZRO respectively, and no issuer or protocol publication of the tranche was retrieved at all. The screen selects this instrument because of that dispersion, not in spite of it — a supply increment that cannot be pinned down within a third of its own magnitude widens the plausible outcome range on both sides. {{claim:screening:claim:zro-dispersion}}

## Evidence against each scenario

Against Micron: a scheduled earnings date is the most widely anticipated event class in the calendar and carries no informational edge of its own; the last disclosure was a record rather than a deterioration; and the large session move preceded the window, so it may have discharged the repricing instead of announcing it. {{claim:screening:claim:mu-counter}}

Against The Trade Desk: the deletion was announced seventeen days before it takes effect, an unusually long adjustment period for index-tracking holders, and the security rose into the window rather than gapping on the news. {{claim:screening:claim:ttd-counter}}

Against LayerZero: the vesting schedule is public and recurring rather than a surprise; the named tranche holders need not sell on receipt; and no issuer or protocol document for the tranche was retrieved, so the driver's own provenance is the weakest of the three. {{claim:screening:claim:zro-counter}}

## What was rejected

Selection bias is the characteristic failure of a screen that reports only its winners, so the near misses are recorded with their reasons in Table 2. Bloom Energy, Illumina and Builders FirstSource all carry the identical dated index-reconstitution driver as the selected deletion; Cronos carries a dated unlock that is a far smaller fraction of its capitalisation; Hewlett Packard Enterprise and Forgent Power Solutions carry dated events retrieved only from an aggregator print with no issuer document behind them; and five leveraged or inverse exchange-traded products were excluded by rule. {{claim:screening:claim:near-misses}}

Table 2: Near misses and the reason each was not selected.
| Candidate | Surfacing screen | Driver observed | Reason not selected |
| --- | --- | --- | --- |
| Bloom Energy (BE) | Index rebalance announcement | S&P 500 addition effective 2026-09-21 | Same driver class as the selected deletion; only one index-reconstitution case retained |
| Illumina (ILMN) | Index rebalance announcement | S&P 500 addition effective 2026-09-21 | Same driver class; no independent dated catalyst retrieved |
| Builders FirstSource (BLDR) | Index rebalance announcement | S&P 500 deletion effective 2026-09-21 | Duplicate driver class with a thinner retrieved evidence base |
| Cronos (CRO) | Token-unlock calendar | Dated unlock tranche inside the window | Unlock is a much smaller fraction of market capitalisation than the selected crypto case |
| Hewlett Packard Enterprise (HPE) | Volatility ranking report | Networking investor day on 2026-09-30 | Driver retrieved only from an aggregator print; no issuer document retrieved |
| Forgent Power Solutions (FPS) | Volatility ranking report | Earnings on 2026-09-15 with the highest retrieved implied-volatility rank | Event sits on the window boundary and the date was never issuer-confirmed |
| Five leveraged and inverse ETPs | Volatility ranking report | Elevated implied volatility | Excluded by rule: derivative wrappers, not issuer securities |

## Limits

This screening is not a trading recommendation, contains no price target and offers no expectation of direction for any instrument. It deliberately supplies no probability, no uncertainty interval, no base rate and no calibration corpus, because it is a qualitative product: the scenarios are evidence-based and dated, and they are not calibrated forecasts. Coverage stops at the bounded population above — bonds were not screened at all, and the index-rebalance table was truncated in retrieval, so identifiable names beyond the 62 counted here certainly exist.
