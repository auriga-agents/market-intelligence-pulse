**Directional verdict.** Hewlett Packard Enterprise (HPE) carries a two-sided 41% probability of an absolute move of at least 10% over [2026-09-02T20:00:00Z, 2026-09-05T00:00:00Z). {{claim:screening:claim.hpe.forecast}}

Solana carries a two-sided 34% probability of an absolute move of at least 15% over [2026-08-29T00:00:00Z, 2026-11-28T00:00:00Z). {{claim:screening:claim.solana.forecast}}

The U.S. Treasury 4.625% note due 2036-08-15 carries a two-sided 26% probability of an absolute price move of at least 2% over [2026-09-01T00:00:00Z, 2026-09-19T00:00:00Z). {{claim:screening:claim.treasury.forecast}}

# Security-risk screening — 2026-08-28

## Scope

The screen used a provider-limited cross-market population of 80 evidence-eligible securities—32 stocks, 24 bonds and 24 crypto assets—as summarized in Table 1; it does not claim an exhaustive census of every listed security worldwide. {{claim:screening:claim.population}}

Table 1. Asset-class composition of the screened population.

| Asset class | Candidate count |
|---|---:|
| Stocks | 32 |
| Bonds | 24 |
| Crypto assets | 24 |
| Total | 80 |

## Selection systematics

Method event-driver-repricing/v4 ranked candidates by the probability of exceeding an asset-specific absolute-move threshold inside a citable event window. Admission required a scheduled, structural, disclosed idiosyncratic or fundamental-dislocation driver, rank in the top three, percentile at or above 95, and probability at least 1.25 times the 20% calibration base rate; Table 2 shows the frozen ranking basis and disposition. The calibration window was [2026-02-26T00:00:00Z, 2026-08-20T00:00:00Z), with 30 resolved walk-forward Solana/USD cases, a Brier score of 0.155 and a same-corpus climatology benchmark of 0.160. {{claim:screening:claim.method}}

Table 2. Probability-ranking basis and selection disposition.

| Rank | Security | Strong-move probability | Percentile | Base rate | Lift | Disposition |
|---:|---|---:|---:|---:|---:|---|
| 1 | HPE | 41% | 100.00 | 20% | 2.05× | Selected, slot 1 |
| 2 | Solana | 34% | 98.75 | 20% | 1.70× | Selected, slot 2 |
| 3 | U.S. Treasury 4.625% due 2036-08-15 | 26% | 97.50 | 20% | 1.30× | Selected, slot 3 |
| 4 | Bitcoin | 23% | 96.25 | 20% | 1.15× | Rejected: lift below 1.25× |
| 5 | NVIDIA | 22% | 95.00 | 20% | 1.10× | Rejected: lift below 1.25× |
| 6 | U.S. 30-year Treasury | 21% | 93.75 | 20% | 1.05× | Rejected: percentile and lift below thresholds |

## Selected securities

### Slot 1 — Hewlett Packard Enterprise Company

Identifier: stock:isin:US42824C1099. Asset class: stock. Direction: two-sided. Event interval: [2026-09-02T20:00:00Z, 2026-09-05T00:00:00Z). The admitting driver is HPE's fiscal 2026 third-quarter earnings call scheduled for 2026-09-02 at 20:30 UTC. {{claim:screening:claim.hpe.driver}}

The principal counter-evidence is HPE's preceding $10.7 billion quarter, 40% year-over-year revenue growth and $11.5 billion–$12.1 billion third-quarter revenue outlook, which could damp a negative surprise. {{claim:screening:claim.hpe.counter}}

### Slot 2 — Solana

Identifier: crypto:id:solana. Asset class: crypto. Direction: two-sided. Event interval: [2026-08-29T00:00:00Z, 2026-11-28T00:00:00Z). The admitting driver is the Agave v4.3 rollout schedule, including a 2026-08-24 devnet target and a 2026-09-04 mainnet-beta upgrade-candidate target. {{claim:screening:claim.solana.driver}}

The principal counter-evidence is the schedule's explicit instruction to wait for operator announcements, so milestone timing could slip without a market-moving incident. {{claim:screening:claim.solana.counter}}

### Slot 3 — U.S. Treasury 4.625% note due 2036-08-15

Identifier: bond:isin:US91282CRF04. Asset class: bond. Direction: two-sided. Event interval: [2026-09-01T00:00:00Z, 2026-09-19T00:00:00Z). The admitting driver is the sequence of the August CPI release on 2026-09-11 and the FOMC decision on 2026-09-16. {{claim:screening:claim.treasury.driver}}

The principal counter-evidence is that CPI and FOMC outcomes could offset one another or validate the prevailing rate path, leaving the note below the 2% threshold. {{claim:screening:claim.treasury.counter}}

## Near misses

Table 3 records the frozen near-miss order: Bitcoin, NVIDIA and the U.S. 30-year Treasury were rejected because their 23%, 22% and 21% probabilities did not meet the 25% minimum implied by the lift rule; the 30-year Treasury also fell below the 95th-percentile threshold. {{claim:screening:claim.near-misses}}

Table 3. Near-miss order and rejection reason.

| Near-miss order | Security | Probability | Rejection reason |
|---:|---|---:|---|
| 1 | Bitcoin | 23% | Lift below 1.25× |
| 2 | NVIDIA | 22% | Lift below 1.25× |
| 3 | U.S. 30-year Treasury | 21% | Percentile below 95 and lift below 1.25× |

This screening identifies repricing risk rather than investment merit. It is not a recommendation to buy or sell and provides no price target.
