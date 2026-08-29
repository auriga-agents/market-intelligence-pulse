NIO ranks first with probability 0.55 of an absolute move of at least 8 percent, with two-sided risk, over [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z). {{claim:screening:claim:nio:forecast}}

PANW ranks second with probability 0.52 of an absolute move of at least 8 percent, with two-sided risk, over [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z). {{claim:screening:claim:panw:forecast}}

AVGO ranks third with probability 0.48 of an absolute move of at least 8 percent, with two-sided risk, over [2026-09-02T00:00:00Z, 2026-09-08T00:00:00Z). {{claim:screening:claim:avgo:forecast}}

## Selection systematics

At 2026-08-29T10:00:00Z, the provider-bounded screen contained 61 distinct candidates across listed stocks, bonds and crypto assets after requiring an investable identifier, a citable dated or structural driver and reproducible evidence, while excluding stale, duplicate, illiquid, uncitable or identifier-ambiguous candidates. {{claim:screening:claim:population}}

Method repricing-event-score/2.1 ranked the candidate set by source-confirmed catalyst proximity, threshold-relative implied or historical movement and evidence quality; selection required the 95th percentile, a minimum 1.25-times lift over the positive base rate, and one of the admissible scheduled-event, structural, disclosed-idiosyncratic or documented-dislocation driver classes. Table 1 lists the 30 resolved calibration observations over [2026-04-30T20:00:00Z, 2026-08-28T00:00:00Z): Brier score 0.0087866666666667 versus the corpus-climatology benchmark 0.0322222222222222, base rate 0.0333333333333333, and an outcome defined as an absolute close move of at least 8 percent across each submitted interval. {{claim:screening:claim:method}}

Table 1. Resolved calibration observations used by the declared method.

| Case | Forecast probability | Start close (USD) | End close (USD) | Start UTC | End/resolved UTC | Outcome |
|---:|---:|---:|---:|---|---|---:|
| 01 | 0.5 | 6.39 | 4.86 | 2026-04-30T20:00:00Z | 2026-06-26T20:00:00Z | 1 |
| 02 | 0.03 | 4.86 | 4.79 | 2026-06-26T20:00:00Z | 2026-07-02T20:00:00Z | 0 |
| 03 | 0.03 | 4.79 | 4.88 | 2026-07-02T20:00:00Z | 2026-07-07T20:00:00Z | 0 |
| 04 | 0.02 | 4.88 | 4.90 | 2026-07-07T20:00:00Z | 2026-07-08T20:00:00Z | 0 |
| 05 | 0.03 | 4.90 | 4.99 | 2026-07-08T20:00:00Z | 2026-07-16T20:00:00Z | 0 |
| 06 | 0.02 | 4.99 | 4.81 | 2026-07-16T20:00:00Z | 2026-07-20T20:00:00Z | 0 |
| 07 | 0.02 | 4.81 | 4.64 | 2026-07-20T20:00:00Z | 2026-07-23T20:00:00Z | 0 |
| 08 | 0.02 | 4.64 | 4.49 | 2026-07-23T20:00:00Z | 2026-07-24T20:00:00Z | 0 |
| 09 | 0.02 | 4.49 | 4.62 | 2026-07-24T20:00:00Z | 2026-07-27T20:00:00Z | 0 |
| 10 | 0.02 | 4.62 | 4.68 | 2026-07-27T20:00:00Z | 2026-07-28T20:00:00Z | 0 |
| 11 | 0.02 | 4.68 | 4.76 | 2026-07-28T20:00:00Z | 2026-07-29T20:00:00Z | 0 |
| 12 | 0.03 | 4.76 | 4.81 | 2026-07-29T20:00:00Z | 2026-08-03T20:00:00Z | 0 |
| 13 | 0.02 | 4.81 | 4.76 | 2026-08-03T20:00:00Z | 2026-08-04T20:00:00Z | 0 |
| 14 | 0.02 | 4.76 | 4.65 | 2026-08-04T20:00:00Z | 2026-08-05T20:00:00Z | 0 |
| 15 | 0.02 | 4.65 | 4.60 | 2026-08-05T20:00:00Z | 2026-08-06T20:00:00Z | 0 |
| 16 | 0.02 | 4.60 | 4.74 | 2026-08-06T20:00:00Z | 2026-08-07T20:00:00Z | 0 |
| 17 | 0.02 | 4.74 | 4.82 | 2026-08-07T20:00:00Z | 2026-08-10T20:00:00Z | 0 |
| 18 | 0.02 | 4.82 | 4.62 | 2026-08-10T20:00:00Z | 2026-08-11T20:00:00Z | 0 |
| 19 | 0.02 | 4.62 | 4.54 | 2026-08-11T20:00:00Z | 2026-08-12T20:00:00Z | 0 |
| 20 | 0.02 | 4.54 | 4.50 | 2026-08-12T20:00:00Z | 2026-08-13T20:00:00Z | 0 |
| 21 | 0.02 | 4.50 | 4.52 | 2026-08-13T20:00:00Z | 2026-08-14T20:00:00Z | 0 |
| 22 | 0.02 | 4.52 | 4.60 | 2026-08-14T20:00:00Z | 2026-08-17T20:00:00Z | 0 |
| 23 | 0.02 | 4.60 | 4.53 | 2026-08-17T20:00:00Z | 2026-08-18T20:00:00Z | 0 |
| 24 | 0.02 | 4.53 | 4.58 | 2026-08-18T20:00:00Z | 2026-08-19T20:00:00Z | 0 |
| 25 | 0.02 | 4.58 | 4.53 | 2026-08-19T20:00:00Z | 2026-08-20T20:00:00Z | 0 |
| 26 | 0.02 | 4.53 | 4.63 | 2026-08-20T20:00:00Z | 2026-08-21T20:00:00Z | 0 |
| 27 | 0.02 | 4.63 | 4.36 | 2026-08-21T20:00:00Z | 2026-08-24T20:00:00Z | 0 |
| 28 | 0.02 | 4.36 | 4.45 | 2026-08-24T20:00:00Z | 2026-08-25T20:00:00Z | 0 |
| 29 | 0.02 | 4.45 | 4.37 | 2026-08-25T20:00:00Z | 2026-08-26T20:00:00Z | 0 |
| 30 | 0.02 | 4.37 | 4.335 | 2026-08-26T20:00:00Z | 2026-08-27T20:00:00Z | 0 |

Each Table 1 row is source-bound in the claim ledger:

- Case 01 records NIO closes of USD 6.39 and USD 4.86 over [2026-04-30T20:00:00Z, 2026-06-26T20:00:00Z), resolving to outcome 1 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:01}}
- Case 02 records NIO closes of USD 4.86 and USD 4.79 over [2026-06-26T20:00:00Z, 2026-07-02T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:02}}
- Case 03 records NIO closes of USD 4.79 and USD 4.88 over [2026-07-02T20:00:00Z, 2026-07-07T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:03}}
- Case 04 records NIO closes of USD 4.88 and USD 4.90 over [2026-07-07T20:00:00Z, 2026-07-08T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:04}}
- Case 05 records NIO closes of USD 4.90 and USD 4.99 over [2026-07-08T20:00:00Z, 2026-07-16T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:05}}
- Case 06 records NIO closes of USD 4.99 and USD 4.81 over [2026-07-16T20:00:00Z, 2026-07-20T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:06}}
- Case 07 records NIO closes of USD 4.81 and USD 4.64 over [2026-07-20T20:00:00Z, 2026-07-23T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:07}}
- Case 08 records NIO closes of USD 4.64 and USD 4.49 over [2026-07-23T20:00:00Z, 2026-07-24T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:08}}
- Case 09 records NIO closes of USD 4.49 and USD 4.62 over [2026-07-24T20:00:00Z, 2026-07-27T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:09}}
- Case 10 records NIO closes of USD 4.62 and USD 4.68 over [2026-07-27T20:00:00Z, 2026-07-28T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:10}}
- Case 11 records NIO closes of USD 4.68 and USD 4.76 over [2026-07-28T20:00:00Z, 2026-07-29T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:11}}
- Case 12 records NIO closes of USD 4.76 and USD 4.81 over [2026-07-29T20:00:00Z, 2026-08-03T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:12}}
- Case 13 records NIO closes of USD 4.81 and USD 4.76 over [2026-08-03T20:00:00Z, 2026-08-04T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:13}}
- Case 14 records NIO closes of USD 4.76 and USD 4.65 over [2026-08-04T20:00:00Z, 2026-08-05T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:14}}
- Case 15 records NIO closes of USD 4.65 and USD 4.60 over [2026-08-05T20:00:00Z, 2026-08-06T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:15}}
- Case 16 records NIO closes of USD 4.60 and USD 4.74 over [2026-08-06T20:00:00Z, 2026-08-07T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:16}}
- Case 17 records NIO closes of USD 4.74 and USD 4.82 over [2026-08-07T20:00:00Z, 2026-08-10T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:17}}
- Case 18 records NIO closes of USD 4.82 and USD 4.62 over [2026-08-10T20:00:00Z, 2026-08-11T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:18}}
- Case 19 records NIO closes of USD 4.62 and USD 4.54 over [2026-08-11T20:00:00Z, 2026-08-12T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:19}}
- Case 20 records NIO closes of USD 4.54 and USD 4.50 over [2026-08-12T20:00:00Z, 2026-08-13T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:20}}
- Case 21 records NIO closes of USD 4.50 and USD 4.52 over [2026-08-13T20:00:00Z, 2026-08-14T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:21}}
- Case 22 records NIO closes of USD 4.52 and USD 4.60 over [2026-08-14T20:00:00Z, 2026-08-17T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:22}}
- Case 23 records NIO closes of USD 4.60 and USD 4.53 over [2026-08-17T20:00:00Z, 2026-08-18T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:23}}
- Case 24 records NIO closes of USD 4.53 and USD 4.58 over [2026-08-18T20:00:00Z, 2026-08-19T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:24}}
- Case 25 records NIO closes of USD 4.58 and USD 4.53 over [2026-08-19T20:00:00Z, 2026-08-20T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:25}}
- Case 26 records NIO closes of USD 4.53 and USD 4.63 over [2026-08-20T20:00:00Z, 2026-08-21T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:26}}
- Case 27 records NIO closes of USD 4.63 and USD 4.36 over [2026-08-21T20:00:00Z, 2026-08-24T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:27}}
- Case 28 records NIO closes of USD 4.36 and USD 4.45 over [2026-08-24T20:00:00Z, 2026-08-25T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:28}}
- Case 29 records NIO closes of USD 4.45 and USD 4.37 over [2026-08-25T20:00:00Z, 2026-08-26T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:29}}
- Case 30 records NIO closes of USD 4.37 and USD 4.335 over [2026-08-26T20:00:00Z, 2026-08-27T20:00:00Z), resolving to outcome 0 under the 8 percent two-sided comparator. {{claim:screening:claim:calibration:30}}

## Selected securities

Table 2 assigns the three selections in stable rank order.

Table 2. Stable rank assignment for the selected securities.

| Rank | Security | Canonical identifier | Asset class | Direction | Event interval | Driver |
|---:|---|---|---|---|---|---|
| 1 | NIO | stock:ticker:NYSE:NIO | Stock | Two-sided | [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z) | Q2 2026 earnings before the September 1 U.S. open |
| 2 | Palo Alto Networks | stock:ticker:NASDAQ:PANW | Stock | Two-sided | [2026-09-01T00:00:00Z, 2026-09-04T00:00:00Z) | FY2026 results after the September 1 U.S. close |
| 3 | Broadcom | stock:ticker:NASDAQ:AVGO | Stock | Two-sided | [2026-09-02T00:00:00Z, 2026-09-08T00:00:00Z) | Q3 FY2026 results after the September 2 U.S. close |

### Rank 1 — NIO

NIO confirmed second-quarter 2026 results before the U.S. market open on September 1. {{claim:screening:claim:nio:event}}

The cited options report put the earnings move at 7.3 percent and said five of the past eight earnings moves exceeded the implied move. {{claim:screening:claim:nio:options}}

Counter-evidence is material: a prior comparison showed a 7.8 percent implied move but only a 0.2 percent realized move. {{claim:screening:claim:nio:counter}}

### Rank 2 — Palo Alto Networks

Palo Alto Networks confirmed fiscal fourth-quarter and fiscal-year 2026 results after the U.S. market close on September 1. {{claim:screening:claim:panw:event}}

Options AI displayed a 10.1 percent expected move into the September expiry. {{claim:screening:claim:panw:options}}

Counter-evidence is that the displayed history includes several prior one-day earnings-window moves below 8 percent in absolute value. {{claim:screening:claim:panw:counter}}

### Rank 3 — Broadcom

Broadcom confirmed fiscal third-quarter 2026 results after the U.S. market close on September 2. {{claim:screening:claim:avgo:event}}

Earnings Watcher displayed a plus-or-minus 9.0 percent implied move for that report. {{claim:screening:claim:avgo:options}}

Counter-evidence is that the cited ten-year average peak earnings move is 7.4 percent, below the 8 percent threshold. {{claim:screening:claim:avgo:counter}}

## Near misses

Table 3 records the near misses: GTLB, MDB and SNOW were rejected because the available evidence did not establish both a primary-official dated announcement and reproducible threshold-level move evidence before selection. {{claim:screening:claim:near-misses}}

Table 3. Near-miss record.

| Candidate | Asset class | Dated indication | Rejection reason |
|---|---|---|---|
| GTLB | Stock | September 1, 2026 earnings indication | Primary-official date and reproducible threshold evidence were not both established |
| MDB | Stock | September 1, 2026 earnings indication | Primary-official date and reproducible threshold evidence were not both established |
| SNOW | Stock | September 2, 2026 earnings indication | Primary-official date and reproducible threshold evidence were not both established |

This is a repricing-risk screen, not a recommendation to buy or sell, and it does not state a price target.
