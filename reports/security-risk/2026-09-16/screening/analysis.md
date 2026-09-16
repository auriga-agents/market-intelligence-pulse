# Qualitative repricing-risk screening — 2026-09-16

This is a qualitative repricing-risk screening: it states evidence-based, two-sided scenarios and carries no calibrated probability estimates. Micron Technology's ordinary shares, ticker MU on Nasdaq, carry a two-sided repricing scenario over 2026-09-16T22:30:00Z to 2026-10-02T00:00:00Z, measured as an absolute close-to-close move of 8% or more against the last completed regular session before that window, with the issuer's own confirmed fiscal fourth quarter earnings call on 30 September 2026 as the dated driver {{claim:screening:clm.thesis-mu}}.

The 4⅛% Treasury Gilt 2033, ISIN GB00BVP99780, carries a two-sided repricing scenario over 2026-09-16T22:30:00Z to 2026-11-13T00:00:00Z, measured as an absolute clean-price move of 3% or more per 100 pounds nominal, driven by the Bank of England's confirmed Bank Rate announcements of 17 September 2026 and 5 November 2026 together with the Debt Management Office's scheduled auction of this same gilt on 12 November 2026 {{claim:screening:clm.thesis-gilt}}.

Ether carries a two-sided repricing scenario over 2026-09-16T22:30:00Z to 2026-10-30T00:00:00Z, measured as an absolute move of 15% or more in its US dollar reference level, with the Federal Reserve's scheduled 27-28 October 2026 committee meeting and an openly documented pre-activation protocol upgrade as the cited drivers {{claim:screening:clm.thesis-eth}}.

## Population and method

The screen examined a bounded population of 12 instruments across three asset classes, namely nine distinct gilts from the published debt-office auction calendar for October to December 2026, two US-listed issuers whose own newsrooms confirmed a results date inside the horizon, and one crypto asset whose upgrade path its own foundation documents; this is a publisher-limited population and no claim of global coverage is made {{claim:screening:clm.population}}.

The method is recorded as idao-mip.security-screening.qualitative-evidence-scan at version 1.0.0, and its rule admits a candidate only on a dated, citable repricing driver from a primary-official publisher, requires the instrument identity to be bound to a primary source, requires at least one piece of cited counter-evidence, and produces two-sided qualitative scenarios rather than calibrated estimates {{claim:screening:clm.method}}. The screening decision instant is 2026-09-16T22:30:00Z, and the selections are summarised in Table 1.

Table 1: Selected instruments, horizons and strong-move thresholds.
| Instrument | Asset class | Quote currency | Horizon (UTC) | Direction | Strong move |
| --- | --- | --- | --- | --- | --- |
| Micron Technology, Inc. ordinary shares (MU, Nasdaq) | stock | USD | 2026-09-16T22:30:00Z to 2026-10-02T00:00:00Z | two-sided | 8% |
| 4⅛% Treasury Gilt 2033 (GB00BVP99780) | bond | GBP | 2026-09-16T22:30:00Z to 2026-11-13T00:00:00Z | two-sided | 3% |
| Ether | crypto | USD | 2026-09-16T22:30:00Z to 2026-10-30T00:00:00Z | two-sided | 15% |

## Cited drivers and counter-evidence

Micron Technology has announced that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026 at 2:30 p.m. Mountain time, which places a scheduled issuer event inside the first horizon {{claim:screening:clm.mu-date}}. That announcement is itself dated 26 August 2026, so the calendar has been public for weeks and is not new information; it is recorded here as counter-evidence to reading the event as a surprise.

The issuer's last published quarter, released on 24 June 2026, carries revenue for the fiscal third quarter of 2026 against the immediately preceding quarter, a sequential change of 73.75 percent on the issuer's own revenue lines {{claim:screening:clm.mu-revenue-change}}.

The same release reports a GAAP gross margin of 84.6 percent of revenue for that quarter, a figure that cuts both ways: it evidences how fast the reported operating result is moving, and it also shows a published trend that is neither deteriorating nor unexplained {{claim:screening:clm.mu-margin}}.

The UK Debt Management Office has scheduled twelve gilt auctions covering nine distinct gilts for October to December 2026, among them an auction of the 4⅛% Treasury Gilt 2033 on Thursday 12 November 2026 whose size and further details are announced on Thursday 5 November 2026 {{claim:screening:clm.dmo-calendar}}. Because that programme is published and pre-announced, the supply leg of the gilt case is largely known in advance, and it is carried here as counter-evidence as well as driver.

The gilt itself is identified by the debt office prospectus as the 4⅛% Treasury Gilt 2033 under ISIN GB00BVP99780, repayable at par on 7 March 2033, with interest payable half-yearly on 7 March and 7 September {{claim:screening:clm.gilt-identity}}.

The Bank of England lists confirmed Bank Rate announcement dates for 2026 on Thursday 17 September, Thursday 5 November and Thursday 17 December, so two policy decisions fall inside the gilt horizon {{claim:screening:clm.boe-dates}}.

Against those decisions the Bank of England states a current Bank Rate of 3.75 percent on its own monetary policy pages {{claim:screening:clm.boe-rate}}.

When this gilt was last sold at auction, on 25 August 2026, the rounded average accepted price was 96.464 pounds per 100 pounds nominal {{claim:screening:clm.gilt-price}}.

The yield struck at that non-competitive allotment price was 4.761 percent on the debt office's own published measure {{claim:screening:clm.gilt-yield}}.

That auction was covered 3.39 times with a tail of 0.2 basis points, which evidences orderly rather than strained demand and is the principal counter-evidence against the supply leg of this case {{claim:screening:clm.gilt-cover}}.

For the crypto case, the Federal Reserve Board's own committee calendar shows the remaining regularly scheduled meetings of 2026 on 27-28 October and 8-9 December, so one dated macro event falls inside the third horizon and its timing is public well in advance {{claim:screening:clm.fomc-dates}}.

The Ethereum Foundation has announced the Platåberget testnet as the early testing ground for Glamsterdam, has stated that the upgrade carries breaking changes for tooling relying on a hardcapped maximum gas limit, and has described that testnet as running for a few months before the upgrade reaches the longer-lived Sepolia and Hoodi testnets, which is both the structural condition cited here and the counter-evidence that no activation falls inside this horizon {{claim:screening:clm.eth-upgrade}}.

## Rejected candidates

NIKE has announced that it plans to release its first quarter fiscal 2027 financial results on Thursday, 1 October 2026, a confirmed date inside the first horizon {{claim:screening:clm.nike-date}}.

NIKE and the 4⅞% Treasury Gilt 2036 were nevertheless rejected, the first because its case rested on a single dated document with no second retrieved condition, the second because the re-opening prospectus retrieved in this run carries no ISIN, so the instrument identity could not be bound to a primary source {{claim:screening:clm.near-misses}}. Table 2 records both rejections with their reasons.

Table 2: Examined candidates that were rejected, with the rule each failed.
| Candidate | Asset class | Dated driver examined | Reason for rejection |
| --- | --- | --- | --- |
| NIKE, Inc. ordinary shares | stock | Results release on 1 October 2026, announced 28 August 2026 | Single dated document, no second retrieved condition |
| 4⅞% Treasury Gilt 2036 | bond | Auction scheduled 20 October 2026 | Prospectus retrieved in this run carries no ISIN |
| Remaining gilts in the published calendar | bond | Auctions scheduled between 6 October and 10 December 2026 | Instrument identity not bound to a retrieved primary source |

## Gaps

- No current market level is asserted for any selected instrument; the screen carries only published values with their own publication dates.
- ISINs for the other eight gilts in the published auction calendar were not retrieved in this run.
- No mainnet activation date for the Glamsterdam upgrade is published, so the protocol leg rests on a documented pre-activation state rather than a dated protocol event.

This screening is not a recommendation to buy or sell any instrument, and it states no price target.
