# Security-risk screening — 2026-08-27

## Selection systematics

At 2026-08-28T08:59:26Z, the provider-limited screen counted 649 candidates: 235 Nasdaq-listed scheduled-earnings securities, 401 online Coinbase USD crypto base assets, and 13 current nominal non-TIPS Treasury bonds. It covers stocks, bonds, and crypto but is not a census of the global investable universe, as Table 1 summarizes. {{claim:screening:claim:population}}

The security-risk/triasset-repricing method version 1.2.0 ranked the probability of breaching an asset-specific strong-move threshold, required the 95th percentile and a minimum 1.25× lift over the positive base rate, and admitted only scheduled, structural, disclosed-idiosyncratic, or documented-dislocation drivers. Its 47 resolved cases produced a Brier score of 0.1365957447 versus the same-corpus climatology score of 0.1412403803, with base rate 0.1702127660; Table 2 reports the method and calibration. {{claim:screening:claim:method}}

*Table 1. Provider-limited candidate funnel at the selection instant.*

| Asset class | Provider-bound inclusion | Candidates | Important bound |
|---|---|---:|---|
| Stock | Unique Nasdaq earnings-calendar symbols with supplied market cap, 2026-08-31 through 2026-09-18 | 235 | U.S.-listed calendar coverage, including foreign issuers where listed; not all world venues |
| Crypto | Distinct base assets in online, trading-enabled Coinbase USD spot products | 401 | Coinbase product coverage only |
| Bond | Distinct current nominal, non-TIPS Treasury bond CUSIPs | 13 | U.S. Treasury bonds only; no corporate or non-U.S. government bonds |
| Total | Disjoint provider inventories | 649 | Provider-limited rather than global |

*Table 2. Selection method and calibration.*

| Field | Value |
|---|---|
| Method | security-risk/triasset-repricing 1.2.0 |
| Ranking rule | Probability of breaching the declared absolute-move threshold, descending |
| Percentile threshold | 95th |
| Minimum lift | 1.25× base rate |
| Calibration window | [2023-09-01T00:00:00Z, 2026-08-13T00:00:00Z) |
| Resolved cases | 47 |
| Outcomes / base rate | 8 / 0.1702127660 |
| Brier score | 0.1365957447 |
| Climatology Brier | 0.1412403803 |
| Outcome families | AVGO five-session ≥7% absolute move; SUI seven-day ≤−10% move; 30-year Treasury ten-session ≥2% absolute clean-price-equivalent move |

## Verdict

Broadcom ranks first at probability 0.42 for a two-sided move of at least 7% through the event interval ending 2026-09-05T00:00:00Z. {{claim:screening:claim:avgo-forecast}}

SUI ranks second at probability 0.36 for a downside move of at least 10% through the event interval ending 2026-09-08T00:00:00Z. {{claim:screening:claim:sui-forecast}}

The U.S. Treasury 5.125% bond due 2056 ranks third at probability 0.30 for a two-sided clean-price move of at least 2% through the event interval ending 2026-09-18T00:00:00Z. {{claim:screening:claim:treasury-forecast}}

Against the 0.1702127660 base rate, the three probabilities imply lifts of 2.47×, 2.12×, and 1.76×, respectively; Table 3 lists the stable assignments, exact intervals, identifiers, directions, and admitting drivers. {{claim:screening:claim:method}}

*Table 3. Selected securities and event windows.*

| Selection | Canonical identifier | Asset class | Direction | Exact event interval | Driver | Probability | Percentile |
|---|---|---|---|---|---|---:|---:|
| First | stock:isin:US11135F1012 | Stock | Two-sided | [2026-08-28T08:59:26Z, 2026-09-05T00:00:00Z) | Broadcom fiscal-Q3 results on 2026-09-02 | 0.42 | 100.0000 |
| Second | crypto:id:sui | Crypto | Downside | [2026-08-28T08:59:26Z, 2026-09-08T00:00:00Z) | Scheduled September circulating-supply step | 0.36 | 99.8459 |
| Third | bond:isin:US912810UW61 | Bond | Two-sided | [2026-08-28T08:59:26Z, 2026-09-18T00:00:00Z) | 2026-09-15/16 FOMC meeting acting on a long-duration new issue | 0.30 | 99.6918 |

This is a repricing-risk screen, not a recommendation to buy or sell and not a set of expected price targets.

## Evidence anchors and counter-evidence

Broadcom's issuer announcement fixes the fiscal-third-quarter release at 2026-09-02T21:00:00Z. {{claim:screening:claim:avgo-event}}

AVGO closed at $371.54 on 2026-08-27T20:00:00Z. {{claim:screening:claim:avgo-close}}

The 4.49% one-day rise into that close may already reflect pre-positioning, which is the principal counter-evidence. {{claim:screening:claim:avgo-counter}}

The official SUI schedule rises from 4,074,529,886.4415293 tokens in August to 4,096,537,146.5409594 in September. {{claim:screening:claim:sui-driver}}

That is a calculated 0.540118% increase. {{claim:screening:claim:sui-supply-change}}

The Coinbase daily candle ending 2026-08-28 closed at $0.7566. {{claim:screening:claim:sui-price}}

Because the step is modest and preannounced, prior discounting or absorption is material counter-evidence. {{claim:screening:claim:sui-counter}}

The 5.125% Treasury bond due 2056 was auctioned at 98.627017 per $100 on 2026-08-13. {{claim:screening:claim:treasury-auction}}

The Federal Reserve scheduled its next FOMC meeting for 2026-09-15 and 2026-09-16. {{claim:screening:claim:treasury-event}}

The known date and benchmark liquidity could suppress the move if policy is unsurprising. {{claim:screening:claim:treasury-counter}}

Table 4 consolidates these source-dated anchors.

*Table 4. Source-dated evidence anchors.*

| Security | Dated anchor | Value or event | Risk-bearing interpretation |
|---|---|---|---|
| Broadcom | 2026-08-27T20:00:00Z / 2026-09-02T21:00:00Z | $371.54 close / fiscal-Q3 results | Scheduled earnings plus elevated pre-event movement creates two-sided gap risk |
| SUI | 2026-08-28T00:00:00Z / September 2026 | $0.7566 close / 0.540118% scheduled supply increase | Supply step creates downside asymmetry but can be absorbed |
| U.S. Treasury 5.125% 2056 | 2026-08-13 / 2026-09-15–16 | 98.627017 auction price / FOMC meeting | Long duration turns policy surprise into two-sided clean-price risk |

## Near misses

The screen retained Lululemon, Zscaler, and Bitcoin as the nearest exclusions, but none cleared both the ranking and independently cited driver rule; Table 5 records why. {{claim:screening:claim:near-misses}}

*Table 5. Recorded near misses.*

| Candidate | Asset class | Identifiable driver | Rejection reason |
|---|---|---|---|
| Lululemon (LULU) | Stock | Scheduled 2026-09-03 earnings | Earnings date was citable, but no stronger structural or disclosed co-driver lifted it into the top three |
| Zscaler (ZS) | Stock | Scheduled 2026-09-03 earnings | Scheduled event cleared admission but ranked below Broadcom on catalyst intensity and two-sided repricing risk |
| Bitcoin | Crypto | Structural liquidity and positioning only | No dated protocol event fell inside the issued horizon, and the structural evidence did not outrank SUI's scheduled supply step |

## Calibration corpus and limitations

Table 6 reproduces all 47 resolved observations behind the Brier score: each identifier is distinct, each probability is the issued coarse-grid value, each outcome is binary, and every resolution lies inside the half-open calibration window. {{claim:screening:claim:method}}

*Table 6. Resolved calibration observations.*

| Observation id | Forecast probability | Outcome | Resolved at |
|---|---:|---:|---|
| avgo-five-session-2023-09-01 | 0.20 | 0 | 2023-09-11T00:00:00Z |
| avgo-five-session-2023-10-01 | 0.10 | 0 | 2023-10-09T00:00:00Z |
| avgo-five-session-2023-11-01 | 0.20 | 0 | 2023-11-08T00:00:00Z |
| avgo-five-session-2023-12-01 | 0.30 | 0 | 2023-12-08T00:00:00Z |
| avgo-five-session-2024-01-01 | 0.20 | 0 | 2024-01-09T00:00:00Z |
| avgo-five-session-2024-02-01 | 0.20 | 0 | 2024-02-08T00:00:00Z |
| avgo-five-session-2024-03-01 | 0.20 | 0 | 2024-03-08T00:00:00Z |
| avgo-five-session-2024-04-01 | 0.10 | 0 | 2024-04-08T00:00:00Z |
| avgo-five-session-2024-05-01 | 0.20 | 0 | 2024-05-08T00:00:00Z |
| avgo-five-session-2024-06-01 | 0.30 | 1 | 2024-06-10T00:00:00Z |
| avgo-five-session-2024-07-01 | 0.20 | 0 | 2024-07-09T00:00:00Z |
| avgo-five-session-2024-08-01 | 0.20 | 0 | 2024-08-08T00:00:00Z |
| avgo-five-session-2024-09-01 | 0.30 | 0 | 2024-09-10T00:00:00Z |
| avgo-five-session-2024-10-01 | 0.30 | 1 | 2024-10-08T00:00:00Z |
| avgo-five-session-2024-11-01 | 0.20 | 1 | 2024-11-08T00:00:00Z |
| sui-monthly-release-2025-05-01 | 0.20 | 0 | 2025-05-08T00:00:00Z |
| sui-monthly-release-2025-06-01 | 0.20 | 0 | 2025-06-08T00:00:00Z |
| sui-monthly-release-2025-07-01 | 0.20 | 0 | 2025-07-08T00:00:00Z |
| sui-monthly-release-2025-08-01 | 0.20 | 0 | 2025-08-08T00:00:00Z |
| sui-monthly-release-2025-09-01 | 0.20 | 0 | 2025-09-08T00:00:00Z |
| sui-monthly-release-2025-10-01 | 0.20 | 0 | 2025-10-08T00:00:00Z |
| sui-monthly-release-2025-11-01 | 0.20 | 1 | 2025-11-08T00:00:00Z |
| sui-monthly-release-2025-12-01 | 0.20 | 0 | 2025-12-08T00:00:00Z |
| sui-monthly-release-2026-01-01 | 0.20 | 0 | 2026-01-08T00:00:00Z |
| sui-monthly-release-2026-02-01 | 0.20 | 1 | 2026-02-08T00:00:00Z |
| sui-monthly-release-2026-03-01 | 0.20 | 0 | 2026-03-08T00:00:00Z |
| sui-monthly-release-2026-04-01 | 0.20 | 0 | 2026-04-08T00:00:00Z |
| sui-monthly-release-2026-05-01 | 0.20 | 0 | 2026-05-08T00:00:00Z |
| sui-monthly-release-2026-06-01 | 0.20 | 1 | 2026-06-08T00:00:00Z |
| sui-monthly-release-2026-07-01 | 0.20 | 0 | 2026-07-08T00:00:00Z |
| sui-monthly-release-2026-08-01 | 0.20 | 0 | 2026-08-08T00:00:00Z |
| ust30-fomc-2024-09-18 | 0.20 | 0 | 2024-10-02T00:00:00Z |
| ust30-fomc-2024-11-07 | 0.20 | 0 | 2024-11-22T00:00:00Z |
| ust30-fomc-2024-12-18 | 0.20 | 1 | 2025-01-03T00:00:00Z |
| ust30-fomc-2025-01-29 | 0.20 | 0 | 2025-02-12T00:00:00Z |
| ust30-fomc-2025-03-19 | 0.20 | 0 | 2025-04-02T00:00:00Z |
| ust30-fomc-2025-05-07 | 0.20 | 1 | 2025-05-21T00:00:00Z |
| ust30-fomc-2025-06-18 | 0.20 | 0 | 2025-07-03T00:00:00Z |
| ust30-fomc-2025-07-30 | 0.20 | 0 | 2025-08-13T00:00:00Z |
| ust30-fomc-2025-09-17 | 0.20 | 0 | 2025-10-01T00:00:00Z |
| ust30-fomc-2025-10-29 | 0.20 | 0 | 2025-11-13T00:00:00Z |
| ust30-fomc-2025-12-10 | 0.20 | 0 | 2025-12-24T00:00:00Z |
| ust30-fomc-2026-01-28 | 0.20 | 0 | 2026-02-11T00:00:00Z |
| ust30-fomc-2026-03-18 | 0.20 | 0 | 2026-04-01T00:00:00Z |
| ust30-fomc-2026-04-29 | 0.20 | 0 | 2026-05-13T00:00:00Z |
| ust30-fomc-2026-06-17 | 0.20 | 0 | 2026-07-02T00:00:00Z |
| ust30-fomc-2026-07-29 | 0.20 | 0 | 2026-08-12T00:00:00Z |

The issued event windows are event-aligned and longer than the calibration horizons: Broadcom spans six trading sessions versus the five-session calibration, SUI spans roughly ten days versus seven days, and the Treasury case spans fourteen bond-market sessions versus ten sessions. No mechanical probability scaling was applied for those extra days, so the longer-window transfer is an explicit limitation rather than a claim of horizon equivalence. {{claim:screening:claim:method}}

The population is provider-limited rather than global: it excludes non-Nasdaq-listed equities without a calendar row, crypto assets without an online Coinbase USD product, corporate and non-U.S. sovereign bonds, and Treasury securities outside nominal bonds. {{claim:screening:claim:population}}
