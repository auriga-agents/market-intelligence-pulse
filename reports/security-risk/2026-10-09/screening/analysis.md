# Three FDA action dates between 30 October and 22 November 2026 frame the repricing scenarios

Qualitative repricing-risk screening: the three cases below are evidence-based scenarios without calibrated probability estimates. INOVIO Pharmaceuticals common stock (Nasdaq: INO) carries a two-sided scenario of an absolute move of at least 30% in its official closing price from the 8 October 2026 close within 2026-10-09T10:00:00Z to 2026-11-04T00:00:00Z, spanning the FDA decision on its INO-3107 biologics license application and the sessions that follow it {{claim:screening:clm.thesis-ino}}.

Summit Therapeutics common stock (Nasdaq: SMMT) carries a two-sided scenario of an absolute move of at least 20% in its official closing price from the 8 October 2026 close within 2026-10-09T10:00:00Z to 2026-11-18T00:00:00Z, spanning the FDA decision on its HARMONi-based biologics license application and the sessions that follow it {{claim:screening:clm.thesis-smmt}}.

Capricor Therapeutics common stock (Nasdaq: CAPR) carries a two-sided scenario of an absolute move of at least 30% in its official closing price from the 8 October 2026 close within 2026-10-09T10:00:00Z to 2026-11-25T00:00:00Z, spanning the FDA decision on its deramiocel biologics license application and the sessions that follow it {{claim:screening:clm.thesis-capr}}.

## Screened population and method

This screen is asserted as of 2026-10-09T10:00:00Z, and each source document is cited with its own date. The scenarios are not trading recommendations and carry no price targets.

The screened population is 48 candidates across three asset classes, the common stocks of 44 US-listed issuers found by the EDGAR search, three US Treasury bills from the TreasuryDirect listing and Ether, examined on 9 October 2026 and bounded by those two queries and one announcement index {{claim:screening:clm.population}}.

An EDGAR full-text search for PDUFA in Form 8-K documents filed from 1 August 2026 to 9 October 2026 returned 61 documents from 44 distinct issuers, which form the equity part of the screened population {{claim:screening:clm.edgar-hits}}.

The TreasuryDirect upcoming-auction listing read on 9 October 2026 carried three announced bill auctions, a 6-week, a 13-week and a 26-week bill each due to be auctioned on 13 October 2026, which form the bond part of the screened population {{claim:screening:clm.td-upcoming}}.

The Ethereum Foundation protocol index carries the Glamsterdam Testnet Announcement dated 28 September 2026, which states that Hoodi and mainnet activation dates have not yet been decided, so the examined announcements give Ether no dated mainnet activation inside the horizon {{claim:screening:clm.eth-no-date}}.

The selection rule admits only candidates with an exact-dated discrete regulatory or protocol decision on or after 2026-10-09T10:00:00Z and before 2027-01-08T00:00:00Z and takes the three earliest decision dates, one security per issuer, stating each as a two-sided scenario rather than an estimate {{claim:screening:clm.method}}.

Method mip.security-screening.dated-decision, version 1.0, uses this selection rule: Admit a candidate only when a primary filing or official publisher states an exact-dated discrete regulatory or protocol decision for it, a PDUFA target action date for the issuer's own application or a mainnet activation date for a crypto asset, falling on or after 2026-10-09T10:00:00Z and before 2027-01-08T00:00:00Z. Select the three admitted candidates with the earliest stated decision dates, one security per issuer, and state each as a two-sided scenario on the absolute change in the official closing price over a window that opens at the selection instant and closes after the sessions following the decision date.

Inclusion rules:

- Common stock of a US-listed issuer with a Form 8-K document filed from 2026-08-01 to 2026-10-09 that contains PDUFA in EDGAR full-text search.
- A US Treasury security listed as an announced upcoming auction on TreasuryDirect when read on 2026-10-09.
- Ether, examined through the Ethereum Foundation protocol announcements index for a dated mainnet activation.

Exclusion rules:

- No exact decision date stated in the examined filing or announcement.
- Stated decision date or decision before 2026-10-09T10:00:00Z, or on or after 2027-01-08T00:00:00Z.
- Pending application belongs to a partner or licensor rather than the issuer.
- Scheduled auction, a supply operation without a discrete decision outcome.
- Later stated decision date than the three earliest admitted candidates.

## INOVIO Pharmaceuticals (INO)

INOVIO's 12 August 2026 release puts the FDA action on its INO-3107 biologics license application at October 30, 2026, and its quarterly report states substantial doubt about its ability to continue as a going concern, so the decision bears on both the product and the financing path.

INOVIO's results release of 12 August 2026, which identifies the company as INOVIO (NASDAQ: INO), states a target PDUFA date of October 30, 2026 for the INO-3107 biologics license application under the accelerated approval program {{claim:screening:clm.ino-driver}}.

INOVIO's quarterly report for the period ended 30 June 2026 states that it lacks sufficient working capital for its planned operations over the next twelve months and that substantial doubt exists about its ability to continue as a going concern {{claim:screening:clm.ino-going-concern}}.

INOVIO's release of 12 August 2026 reports that regulatory progress on the application includes completion of the late-cycle review meeting and all scheduled pre-licensure inspections {{claim:screening:clm.ino-late-cycle}}.

INOVIO's quarterly report expects its cash runway, including the July 2026 offering proceeds, to extend into late first quarter 2027, beyond the close of this event window {{claim:screening:clm.ino-runway}}.

Evidence against the size of the move:

INOVIO's release reports completion of the late-cycle review meeting and all scheduled pre-licensure inspections, which narrows the room for a procedural surprise at the action date.

INOVIO's quarterly report expects the cash runway to extend into late first quarter 2027, so no financing is forced inside the window whatever the decision.

## Summit Therapeutics (SMMT)

Summit's 15 September 2026 release puts the PDUFA goal action date for its HARMONi-based biologics license application at November 14, 2026, which places one discrete regulatory decision inside the window.

Summit's release of 15 September 2026, issued under its Nasdaq ticker SMMT, states a PDUFA goal action date of November 14, 2026 for its biologics license application based on the HARMONi trial {{claim:screening:clm.smmt-driver}}.

Summit's release of 15 September 2026 states that the FDA accepted the application for filing in January 2026, so the goal date had been public for months before this screen {{claim:screening:clm.smmt-accepted}}.

Summit's 8-K of 29 September 2026 reports a $2 billion strategic equity investment by AstraZeneca through a private placement expected to close within five business days of the purchase agreement {{claim:screening:clm.smmt-placement}}.

Evidence against the size of the move:

The FDA accepted Summit's application for filing in January 2026 with the November 14, 2026 goal date, so the date itself carries no calendar surprise.

AstraZeneca's $2 billion equity investment reported on 29 September 2026 reduces Summit's financing pressure if the decision is adverse.

## Capricor Therapeutics (CAPR)

Capricor's 24 August 2026 release moved the deramiocel action date from August 22, 2026 to November 22, 2026, and its quarterly report records a 3 in favor and 9 against advisory committee vote on effectiveness, so the decision follows an adverse panel and one extension.

Capricor's release of 24 August 2026, issued under its Nasdaq ticker CAPR, reports that the FDA extended the PDUFA target action date for the deramiocel biologics license application from August 22, 2026 to November 22, 2026 after additional HOPE-3 data and analyses were submitted {{claim:screening:clm.capr-driver}}.

Capricor's quarterly report for the period ended 30 June 2026 states that on July 29, 2026 the Cellular, Tissue and Gene Therapies Advisory Committee voted 3 in favor and 9 against on whether available evidence provides substantial evidence of effectiveness of deramiocel {{claim:screening:clm.capr-adcom}}.

Capricor's quarterly report for the period ended 30 June 2026 states that its cash, cash equivalents and marketable securities are sufficient to fund its operating capital requirements for at least the next twelve months {{claim:screening:clm.capr-liquidity}}.

Evidence against the size of the move:

The advisory committee's 3 in favor and 9 against vote of July 29, 2026 is already public, so an adverse decision would confirm known information rather than surprise.

Capricor's quarterly report states that its cash, cash equivalents and marketable securities fund operating requirements for at least the next twelve months, so an adverse decision forces no immediate financing.

## Scenario parameters

Table 1 sets out the event window, strong-move threshold and metric of each scenario.

Table 1: Two-sided scenarios screened on 9 October 2026
| Instrument | Ticker and venue | Event window (UTC) | Threshold | Metric |
|---|---|---|---|---|
| INOVIO Pharmaceuticals common stock | INO, XNAS | 2026-10-09T10:00:00Z to 2026-11-04T00:00:00Z | 30% | Absolute percentage change in the Nasdaq official closing price of INOVIO common stock from the 8 October 2026 close to the last official close inside the event window |
| Summit Therapeutics common stock | SMMT, XNAS | 2026-10-09T10:00:00Z to 2026-11-18T00:00:00Z | 20% | Absolute percentage change in the Nasdaq official closing price of Summit Therapeutics common stock from the 8 October 2026 close to the last official close inside the event window |
| Capricor Therapeutics common stock | CAPR, XNAS | 2026-10-09T10:00:00Z to 2026-11-25T00:00:00Z | 30% | Absolute percentage change in the Nasdaq official closing price of Capricor Therapeutics common stock from the 8 October 2026 close to the last official close inside the event window |

## Near misses and exclusions

Table 2 lists the in-horizon action dates that were not selected and the reason for each.

Table 2: Near misses with in-horizon action dates
| Issuer (ticker) | Application | Stated action date | Reason not selected |
|---|---|---|---|
| BridgeBio Pharma (BBIO) | BBP-418 for LGMD2I/R9 | November 27, 2026 | Later date than the three selected |
| Royalty Pharma (RPRX) | Nuvalent neladalkib, reported in its results | November 27, 2026 | Not the issuer's own application; later date |
| Vertex Pharmaceuticals (VRTX) | povetacicept in IgAN | November 30, 2026 | Later date than the three selected |
| Zai Lab (ZLAB) | Vertex povetacicept, partner | November 30, 2026 | Not the issuer's own application; later date |
| Cogent Biosciences (COGT) | bezuclastinib in GIST and NonAdvSM | November 30, 2026 and December 30, 2026 | Later date than the three selected |
| Exelixis (EXEL) | pending application | December 3, 2026 | Later date than the three selected |
| Vanda Pharmaceuticals (VNDA) | imsidolimab in GPP | December 12, 2026 | Later date than the three selected |
| Mineralys Therapeutics (MLYS) | lorundrostat | December 22, 2026 | Later date than the three selected |
| Praxis Precision Medicines (PRAX) | relutrigine | December 27, 2026 | Later date than the three selected |
| Viatris (VTRS) | MR-107A-02 | December 27, 2026 | Later date than the three selected |
| ImmunityBio (IBRX) | ANKTIVA supplement | January 6, 2027 | Later date than the three selected |
| Pfizer (PFE) | TALAPRO-3 application | last quarter of 2026, no day stated | No exact decision date |

The near-miss filings state later in-horizon action dates for BridgeBio's BBP-418 on November 27, 2026, Nuvalent's neladalkib on November 27, 2026 as reported by Royalty Pharma, Vertex's povetacicept on November 30, 2026 as also reported by partner Zai Lab, Cogent's bezuclastinib in GIST on November 30, 2026, Exelixis's pending application on December 3, 2026, Vanda's imsidolimab on December 12, 2026, Mineralys's lorundrostat on December 22, 2026, Praxis's relutrigine on December 27, 2026, Viatris's MR-107A-02 on December 27, 2026 and ImmunityBio's ANKTIVA supplement on January 6, 2027, while Pfizer gives no exact day for its TALAPRO-3 application in the last quarter of 2026, which leaves it outside the exact-date rule {{claim:screening:clm.near-misses}}.

Table 3 groups the remaining screened candidates by the exclusion rule that removed them.

Table 3: Other screened candidates by exclusion rule
| Exclusion rule | Candidates |
|---|---|
| Stated action date or decision before the selection instant | CING, JAZZ, ZYME, RARE, MIRM, SRRK, REPL, VRDN |
| Exact action date on or after 2027-01-08T00:00:00Z | APMD, ARQT, BMRN, CGEM, NTLA, HRMY, INBX, IMNM, AXSM, ZBIO |
| No exact action date stated | ANAB, PTGX, BFRI, IRD, SXTP, ALDX, LRMR, MLTX, OBX, PCSA, UNCY |
| Scheduled auction without a discrete decision | 6-week, 13-week and 26-week US Treasury bills auctioned on 13 October 2026 |
| No dated mainnet activation | Ether |

The other 29 screened issuers fail the date rule, 8 because their stated action dates or decisions precede the selection instant, 10 because their exact action dates fall after the horizon in 2027 and 11 because their filings state no exact action date {{claim:screening:clm.exclusions}}.

## Evidence gaps

- No official closing price was retrieved for the three selected stocks, so the screen asserts no current level and no value for the 8 October 2026 reference closes named in the metrics.
- The EDGAR full-text search result is regenerated per query, so a later query over the same dates can add filings made after the read on 9 October 2026.
- The TreasuryDirect upcoming-auction listing is regenerated as auctions are announced and held, so the three bill records leave it after the 13 October 2026 auction.
- The Ethereum Foundation protocol index published no dated mainnet activation for the next network upgrade, so the crypto class yields no candidate with a dated driver in this screen.
- The classification of the 29 issuers in Table 3 rests on reading each hit document whole; the submission carries no per-document excerpt for them, only the search result that addresses each document.
- The ImmunityBio exhibit prints its January 6, 2027 action date with no-break spaces, so its excerpt ends at the month and the day and year are carried in the provenance statement.
