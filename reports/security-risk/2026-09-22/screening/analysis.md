# Three dated repricing cases for 22 September 2026

Qualitative repricing-risk screening: this screen states evidence-based repricing scenarios and carries no calibrated probability estimates. Micron Technology common stock faces a two-sided repricing scenario over 2026-09-22T22:24:00Z to 2026-10-02T00:00:00Z, with a strong move defined as an absolute change of at least 8% in the Nasdaq official closing price across the scheduled fiscal fourth quarter results call of 30 September 2026 and the session that follows it {{claim:screening:clm.thesis-mu}}.

The 4 7/8% Treasury Gilt 2036, ISIN GB00BWBR1N39, faces a two-sided repricing scenario over 2026-09-22T22:24:00Z to 2026-10-01T00:00:00Z, with a strong move defined as an absolute change of at least 1.5% in the clean price across the scheduled auction of 29 September 2026 and its settlement the following day {{claim:screening:clm.thesis-gilt}}.

Capricor Therapeutics common stock faces a two-sided repricing scenario over 2026-09-22T22:24:00Z to 2026-11-23T00:00:00Z, with a strong move defined as an absolute change of at least 25% in the Nasdaq official closing price around the extended regulatory action date of 22 November 2026 for its lead biologics licence application {{claim:screening:clm.thesis-capr}}.

## Screened population and selection systematics

This screen examined 5 candidate instruments drawn from three per-date publisher indices covering equities, government bonds and crypto assets, and it claims no global exhaustiveness {{claim:screening:clm.population}}.

The method applied here, idao-mip.qualitative-repricing-screen at version 1.0.0, admits a candidate only on a dated repricing driver retrieved from a primary-official publisher and states each case as a dated scenario rather than an estimate {{claim:screening:clm.method}}.

The population was assembled on 22 September 2026 from three per-date publisher indices: the United Kingdom Debt Management Office gilt operation notices, United States issuer disclosures reached through the registrant submissions index and the issuer newsroom, and the Ethereum Foundation protocol announcement index. Candidates were admitted under these rules:

- The candidate has an identifiable repricing driver that is dated and citable from a primary-official publisher retrieved in this run.
- The driver date falls at or after the selection instant and inside the stated event window.
- Counter-evidence for the candidate is available in an artifact retrieved in the same run.

Candidates were excluded under these rules:

- A candidate whose driver had already elapsed at the selection instant is excluded and recorded as a near miss.
- A candidate whose driver could be evidenced only from an aggregator or an undated page is excluded.
- A crypto candidate is excluded where the protocol publisher's own announcement index states no dated mainnet activation inside the horizon.

Admissible driver classes are a scheduled event with a known date, a structural condition, a disclosed idiosyncratic condition, and a documented dislocation against a stated fundamental anchor. A driver that cannot be cited from a retrieved artifact is not a driver here, and nothing in this report is a recommendation to buy or sell or a price target.

Table 1 lists the three selected instruments with their dated horizons, directions and strong-move thresholds.

Table 1: Selected instruments, dated horizons and strong-move thresholds
| Instrument | Asset class | Dated horizon in UTC | Direction | Strong-move threshold | Dated driver |
| --- | --- | --- | --- | --- | --- |
| Micron Technology, Inc. common stock | stock | 2026-09-22T22:24:00Z to 2026-10-02T00:00:00Z | two-sided | 8% | Fiscal fourth quarter results call of 30 September 2026 |
| 4 7/8% Treasury Gilt 2036 | bond | 2026-09-22T22:24:00Z to 2026-10-01T00:00:00Z | two-sided | 1.5% | Auction of 29 September 2026, settlement 30 September 2026 |
| Capricor Therapeutics, Inc. common stock | stock | 2026-09-22T22:24:00Z to 2026-11-23T00:00:00Z | two-sided | 25% | Extended regulatory action date of 22 November 2026 |

## Micron Technology, Inc.

Micron Technology announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026, which is the dated driver selected for this instrument {{claim:screening:clm.mu-event}}.

The same issuer release identifies Micron Technology, Inc. as trading under the ticker MU on Nasdaq {{claim:screening:clm.mu-identity}}.

At the issuer's previous quarterly results the completed daily bucket opening 2026-06-25T00:00:00Z and ending 2026-06-26T00:00:00Z closed 15.74% above the prior close of 1048.51 US dollars set in the bucket that opened the day before {{claim:screening:clm.mu-move-june}}.

Evidence against a move of that size:

The 30 September 2026 results date has been public since the issuer announced it on 26 August 2026, so the calendar event itself carries no surprise.

The last completed daily bucket for this instrument before the screen, opening 2026-09-21T00:00:00Z and ending 2026-09-22T00:00:00Z, closed 2.77% above the prior close of 1015.80 US dollars recorded for the preceding session {{claim:screening:clm.mu-move-recent}}.

The last completed daily bucket before this screen moved 2.77% against its prior close, well below the 8% strong-move threshold.

## 4 7/8% Treasury Gilt 2036

The United Kingdom Debt Management Office announced on 22 September 2026 an auction of the 4 7/8% Treasury Gilt 2036, ISIN GB00BWBR1N39, for Tuesday 29 September 2026 with issue and settlement on the following day {{claim:screening:clm.gilt-auction}}.

That notice puts the nominal amount offered at the auction at 4250 million pounds, fungible with previous issues of the same line {{claim:screening:clm.gilt-offered}}.

The same notice states the nominal outstanding of the line after the auction as 37156.8 million pounds of stock in issue {{claim:screening:clm.gilt-outstanding}}.

Evidence against a move of that size:

The auction of the 4 5/8% Treasury Gilt 2032 held on 22 September 2026 was covered 3.07 times by total bids received {{claim:screening:clm.gilt-cover}}.

The most recent completed conventional gilt auction, held on 22 September 2026, was covered 3.07 times by total bids, which is evidence of orderly demand rather than a failing operation.

Across that auction the highest accepted price of 98.969 pounds per 100 pounds nominal stood 0.04% above the lowest accepted price of 98.934 pounds per 100 pounds nominal {{claim:screening:clm.gilt-band}}.

The entire accepted price band of that auction spanned 0.04% of its lowest accepted price, far below the 1.5% strong-move threshold used here.

## Capricor Therapeutics, Inc.

The issuer current report cover page registers the security as common stock, par value 0.001 US dollars per share, trading as CAPR on the Nasdaq Global Select Market {{claim:screening:clm.capr-identity}}.

Capricor Therapeutics disclosed on 24 August 2026 that the regulator extended the target action date for its deramiocel biologics licence application from 22 August 2026 to 22 November 2026 and classified the submission as a major amendment {{claim:screening:clm.capr-pdufa}}.

Evidence against a move of that size:

The Cellular, Tissue and Gene Therapies Advisory Committee voted 3 for, 9 against and 0 abstaining on 29 July 2026, and that committee recommendation is non-binding {{claim:screening:clm.capr-adcom}}.

The advisory committee already voted 3 for, 9 against and 0 abstaining on 29 July 2026, so the adverse expert reading has been public for nearly two months.

The action date has already been extended once, from 22 August 2026 to 22 November 2026, so a decision inside the stated horizon is not assured.

## Observed values behind the cases

Table 2 collects every observed value this screen relies on, with the completed UTC bucket and the prior close where a daily move is stated.

Table 2: Observed values, completed buckets and prior closes
| Value | Unit or denomination | Bucket start in UTC | Bucket end in UTC | Prior close | Source |
| --- | --- | --- | --- | --- | --- |
| 1043.96 | US dollars | 2026-09-21T00:00:00Z | 2026-09-22T00:00:00Z | 1015.80 US dollars | Venue historical quote service |
| 2.77 | percent | 2026-09-21T00:00:00Z | 2026-09-22T00:00:00Z | 1015.80 US dollars | Derived from the two closes |
| 1213.56 | US dollars | 2026-06-25T00:00:00Z | 2026-06-26T00:00:00Z | 1048.51 US dollars | Venue historical quote service |
| 15.74 | percent | 2026-06-25T00:00:00Z | 2026-06-26T00:00:00Z | 1048.51 US dollars | Derived from the two closes |
| 4250 | million pounds nominal offered | not applicable | not applicable | not applicable | Auction press notice of 22 September 2026 |
| 37156.8 | million pounds nominal outstanding after the auction | not applicable | not applicable | not applicable | Auction press notice of 22 September 2026 |
| 3.07 | times covered | not applicable | not applicable | not applicable | Auction result notice of 22 September 2026 |
| 98.969 | pounds per 100 pounds nominal, highest accepted | not applicable | not applicable | not applicable | Auction result notice of 22 September 2026 |
| 98.934 | pounds per 100 pounds nominal, lowest accepted | not applicable | not applicable | not applicable | Auction result notice of 22 September 2026 |
| 0.04 | percent, width of the accepted band | not applicable | not applicable | not applicable | Derived from the two accepted prices |

## Rejected and near-miss candidates

Table 3 records what this screen examined and did not select, which is what lets a reader test it for selection bias.

Table 3: Rejected and near-miss candidates
| Candidate | Asset class | Reason for rejection |
| --- | --- | --- |
| 4 5/8% Treasury Gilt 2032, ISIN GB00BWGDRG14 | bond | Near miss: its auction was held on 22 September 2026 and had already elapsed at the selection instant, so its driver lies outside the event window |
| Ether | crypto | No dated mainnet activation inside the horizon is stated in the protocol publisher's own announcement index |

The retrieved protocol announcement index carries no dated mainnet activation inside this horizon, its most recent dated mainnet activation being the Fusaka upgrade dated 3 December 2025 in that index {{claim:screening:clm.eth-exclusion}}.

## Gaps

- No per-date official price artifact was retrieved for the selected gilt line or for Capricor Therapeutics common stock, so this screen states no current market level for them.
- The venue historical quote service had not published the running session of 22 September 2026 at retrieval, so no completed daily move is asserted over that session.
- The crypto class was examined only through the protocol publisher's own announcement index, so the population is weighted towards equities and one gilt line.

All values in this report are stated as of 2026-09-22T22:24:00Z, which is also the selection instant of this screen.
