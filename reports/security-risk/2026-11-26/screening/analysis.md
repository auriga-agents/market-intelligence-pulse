# Security-risk screening for 26 November 2026: three FDA action dates on pre-revenue issuers

Qualitative repricing-risk screening: this report states evidence-based scenarios without calibrated probability estimates. Cogent Biosciences (Nasdaq: COGT) is screened for a two-sided scenario in which its official closing price moves by at least 15% in either direction between 2026-11-26T10:00:00Z and 2026-12-02T00:00:00Z, measured from the last close before the window, across the FDA action date for bezuclastinib in gastrointestinal stromal tumors and the sessions that follow it {{claim:screening:clm.thesis-cogt}}.

Mineralys Therapeutics (Nasdaq: MLYS) is screened for a two-sided scenario in which its official closing price moves by at least 20% in either direction between 2026-12-17T00:00:00Z and 2026-12-24T00:00:00Z, measured from the last close before the window, across the FDA target date for lorundrostat in hypertension and the session that follows it {{claim:screening:clm.thesis-mlys}}.

Praxis Precision Medicines (Nasdaq: PRAX) is screened for a two-sided scenario in which its official closing price moves by at least 20% in either direction between 2026-12-21T00:00:00Z and 2026-12-30T00:00:00Z, measured from the last close before the window, across the FDA target action date for relutrigine and the sessions that follow it {{claim:screening:clm.thesis-prax}}.

Each scenario is a screening statement about the size of a possible repricing in either direction, not a recommendation to buy or sell and not a price expectation. No current market level is asserted; every case rests on dated issuer filings retrieved for this screen. The selection instant is 2026-11-26T09:59:00Z, and each window opens at or after it.

## Method and screened population

The method is fda-action-date-screen, version 1.0.0. The screen admits only a dated FDA action on the issuer's own application that falls after the selection instant and before 31 December 2026, excludes issuers whose latest results release reports product or total revenue, and states each case as a dated two-sided scenario rather than an estimate {{claim:screening:clm.method}}.

The population comprises the 61 distinct issuers returned by an EDGAR full-text search of Form 8-K documents filed from 1 August 2026 to 25 November 2026 containing both PDUFA and December (90 documents), plus Ether, examined through the Ethereum Foundation protocol announcement index, for 62 candidates across US-listed equities and one crypto asset; bonds were not examined in this screen. The screened population is the 61 issuers returned by an EDGAR full-text search of Form 8-K documents filed from 1 August 2026 to 25 November 2026 containing both PDUFA and December, plus Ether as the one crypto asset examined, for 62 candidates in total {{claim:screening:clm.population}}.

The three selected issuers pass the revenue rule on their own filings. The statements of operations in the cited results releases of Cogent, Mineralys and Praxis open with operating expenses and carry no revenue line, so all three issuers are pre-revenue under the screen rule {{claim:screening:clm.prerev}}.

Inclusion and exclusion rules:

- An equity issuer enters when its latest hit document states a dated FDA action on its own application falling after the selection instant and before 31 December 2026.
- A crypto asset enters when its protocol publisher announces a dated mainnet activation inside the same horizon.
- Issuers whose latest results release reports product or total revenue are excluded as commercial-stage.
- Actions on a partner application, actions already taken before the selection instant, and milestones that are not FDA actions are excluded.
- Issuers whose latest hit document states no action date inside the horizon are excluded.

Selection rule: Admit an issuer whose own application carries a dated FDA action after the selection instant and before 31 December 2026 and whose latest results release reports no product or total revenue; among those, select the three with distinct action dates, each scenario stated as a two-sided close-to-close move across the action date.

Table 1 lists the three selected cases with their windows and thresholds, and Table 2 lists the near misses with the reason each was set aside.

Table 1: Selected cases
| Instrument | Venue and ticker | Stated FDA date | Event window (UTC) | Two-sided threshold |
|---|---|---|---|---|
| Cogent Biosciences, Inc. common stock | XNAS COGT | 30 Nov 2026 (GIST) | 2026-11-26T10:00:00Z to 2026-12-02T00:00:00Z | 15% |
| Mineralys Therapeutics, Inc. common stock | XNAS MLYS | 22 Dec 2026 | 2026-12-17T00:00:00Z to 2026-12-24T00:00:00Z | 20% |
| Praxis Precision Medicines, Inc. common stock | XNAS PRAX | 27 Dec 2026 | 2026-12-21T00:00:00Z to 2026-12-30T00:00:00Z | 20% |

## Cogent Biosciences

The issuer states a PDUFA action date of November 30, 2026 for bezuclastinib in GIST, its most advanced program and the subject of its launch preparation, so the FDA decision on the product its launch plans rest on falls inside the window. Cogent describes bezuclastinib as its most advanced clinical program, reports a third-quarter 2026 net loss of $111.4 million and says it is preparing for an anticipated launch in GIST {{claim:screening:clm.cogt-stage}}.

A cash balance of $791.1 million, which the issuer expects to fund operations into late 2028, means an adverse decision would not by itself force an immediate financing. Cogent reports $791.1 million in cash, cash equivalents and marketable securities as of September 30, 2026, a balance the issuer expects to fund operations into late 2028 by its own account {{claim:screening:clm.cogt-cash}}.

The same drug carries further target action dates of December 30, 2026 and June 29, 2027 after this window, so one decision leaves other regulatory outcomes open. The action date has been public at least since the results release filed on 5 November 2026, so the date itself carries no calendar surprise. Cogent Biosciences (Nasdaq: COGT) states in its results release filed on 5 November 2026 a PDUFA action date of November 30, 2026 for bezuclastinib in GIST, a NonAdvSM target action date of December 30, 2026 and an AdvSM target action date of June 29, 2027 for the same drug {{claim:screening:clm.cogt-dates}}.

## Mineralys Therapeutics

The issuer states a PDUFA target date of December 22, 2026 for lorundrostat in hypertension, the product its commercialization plans are built on, so the FDA decision on that product falls inside the window. Mineralys Therapeutics (Nasdaq: MLYS) states in its results release filed on 4 November 2026 that the FDA continues its review of the lorundrostat NDA for hypertension with a PDUFA target date of December 22, 2026 and that its commercialization plans are on track ahead of that date {{claim:screening:clm.mlys-dates}}.

A balance of $624.7 million, which the issuer expects to fund planned operations including the launch into 2028, means an adverse decision would not by itself force an immediate financing. Mineralys reports $624.7 million in cash, cash equivalents and investments as of September 30, 2026 and expects that balance to fund planned operations, including the lorundrostat launch, into 2028 by its own account {{claim:screening:clm.mlys-cash}}.

The issuer names possible delays in the FDA review among its risks, so the decision could fall outside the window and leave the scenario unresolved. Mineralys names delays in the FDA review of its NDA, including delays from a government shutdown or reduced agency funding or personnel, among the risks in its release {{claim:screening:clm.mlys-delay}}.

## Praxis Precision Medicines

The issuer states a PDUFA target action date of December 27, 2026 for relutrigine in SCN2A and SCN8A developmental and epileptic encephalopathies, a breakthrough-designated product, so the FDA decision falls inside the window, which opens early enough to cover an action before the weekend target date. Praxis states that relutrigine holds Breakthrough Therapy and Orphan Drug Designations and would, if approved, be the first therapy for SCN2A and SCN8A developmental and epileptic encephalopathies {{claim:screening:clm.prax-relu}}.

A reported $1.3 billion in cash, cash equivalents and marketable securities means an adverse decision would not by itself force an immediate financing. Praxis reports $1.3 billion in cash, cash equivalents and marketable securities as of September 30, 2026, up from $926.1 million at the end of 2025 by its own account {{claim:screening:clm.prax-cash}}.

A second application, for ulixacaltamide HCI, carries its own target action date of January 29, 2027 after this window, so the window settles only one of two pending reviews. Praxis Precision Medicines (Nasdaq: PRAX) states in its results release filed on 9 November 2026 that FDA reviews of relutrigine, with a PDUFA target action date of December 27, 2026, and of ulixacaltamide HCI, with a PDUFA target action date of January 29, 2027, are ongoing {{claim:screening:clm.prax-dates}}.

## Near misses and exclusions

The near misses below carried an in-horizon date or a dated milestone but failed a stated rule, as summarised in Table 2.

Corcept Therapeutics reports third-quarter 2026 revenue of $340.5 million alongside a resubmitted relacorilant NDA with a PDUFA date of December 17, 2026, so its in-horizon action date sits on a commercial-stage revenue base {{claim:screening:clm.cort}}.

Vertex reports third-quarter 2026 total revenue of $3.44 billion alongside a povetacicept PDUFA target action date of November 30, 2026, so its in-horizon action date sits on a commercial-stage revenue base {{claim:screening:clm.vrtx}}.

Zai Lab reports second-quarter 2026 total revenues of $106.3 million and cites a partner BLA for povetacicept with a PDUFA target action date of November 30, 2026, so the dated action is neither its own application nor on a pre-revenue base {{claim:screening:clm.zlab}}.

Viatris reports second-quarter 2026 total revenues of $3.8 billion alongside a PDUFA goal date of December 27, 2026 for fast-acting meloxicam, so its in-horizon action date sits on a commercial-stage revenue base {{claim:screening:clm.vtrs}}.

Vanda Pharmaceuticals reports product sales and a Quimilza BLA with a PDUFA target action date of December 12, 2026, so its in-horizon action date sits on a commercial-stage revenue base {{claim:screening:clm.vnda}}.

AnaptysBio holds Quimilza, with a PDUFA date of December 12, 2026, as a financial collaboration with Vanda and receives Jemperli royalties, so the dated action is not on its own application {{claim:screening:clm.anab}}.

BridgeBio announced the traditional FDA approval of Welgemda for LGMD2I/R9 in an exhibit filed on 23 November 2026, so that action was taken before the selection instant {{claim:screening:clm.bbio}}.

MoonLake expects only a PDUFA date allocation and a Priority Review decision by mid December 2026, so it carries no FDA action date inside the horizon {{claim:screening:clm.mltx}}.

The Ethereum Foundation protocol index lists Glamsterdam on Hoodi Postponed, dated 22 October 2026, as its newest post and no mainnet announcement after Fusaka, so Ether carries no dated protocol activation inside the horizon {{claim:screening:clm.ether}}.

Table 2: Near misses and exclusions
| Candidate | Stated date | Reason set aside |
|---|---|---|
| Corcept Therapeutics (CORT) | 17 Dec 2026 | Commercial-stage: third-quarter revenue $340.5 million |
| Vertex Pharmaceuticals (VRTX) | 30 Nov 2026 | Commercial-stage: third-quarter total revenue $3.44 billion |
| Zai Lab (ZLAB) | 30 Nov 2026 | Partner application; second-quarter total revenues $106.3 million |
| Viatris (VTRS) | 27 Dec 2026 | Commercial-stage: second-quarter total revenues $3.8 billion |
| Vanda Pharmaceuticals (VNDA) | 12 Dec 2026 | Commercial-stage: reports product sales |
| AnaptysBio (ANAB) | 12 Dec 2026 | Partner application held as a financial collaboration |
| BridgeBio Pharma (BBIO) | approval filed 23 Nov 2026 | Approval announced before the selection instant |
| MoonLake Immunotherapeutics (MLTX) | mid Dec 2026 | Date allocation expected, not an FDA action |
| Ether | none | No dated mainnet activation announced inside the horizon |

## Gaps

The remaining issuers in the search population were excluded by an automated scan of each issuer's latest hit document for action-date wording, so a date stated only in another document may have been missed. No current price level was retrieved for any selected issuer, and issuer newsrooms were not checked for announcements made without an SEC filing after the cited releases. Bonds were eligible but not examined in this screen.
