# Security-risk screening for 13 October 2026: three dated FDA decisions

Qualitative repricing-risk screening: this report states evidence-based dated scenarios and contains no calibrated probability estimates. INOVIO Pharmaceuticals common stock (Nasdaq: INO) faces a two-sided scenario of a close-to-close move of at least 30% in either direction between 2026-10-14T00:00:00Z and 2026-11-03T00:00:00Z across the FDA action on the INO-3107 biologics license application, which has a target action date of 30 October 2026, and the first full session that follows it {{claim:screening:clm.thesis.ino}}.

Agios Pharmaceuticals common stock (Nasdaq: AGIO) faces a two-sided scenario of a close-to-close move of at least 15% in either direction between 2026-10-14T00:00:00Z and 2026-11-04T00:00:00Z across the FDA action on the mitapivat supplemental application in sickle cell disease, which has a goal date of 1 November 2026, and the first full session that follows it {{claim:screening:clm.thesis.agio}}.

Summit Therapeutics common stock (Nasdaq: SMMT) faces a two-sided scenario of a close-to-close move of at least 20% in either direction between 2026-10-14T00:00:00Z and 2026-11-18T00:00:00Z across the FDA action on the ivonescimab biologics license application, which has a goal date of 14 November 2026, and the first full session that follows it {{claim:screening:clm.thesis.smmt}}.

Table 1 summarises the three selected scenarios with their decision dates, event windows and thresholds; none of them is a recommendation to buy or sell or a price target.

Table 1: Selected two-sided scenarios
| Instrument | Dated driver | Decision date | Event window (UTC) | Threshold |
|---|---|---|---|---|
| INOVIO Pharmaceuticals common stock (Nasdaq: INO) | FDA action on the INO-3107 biologics license application | 30 October 2026 | 2026-10-14T00:00:00Z to 2026-11-03T00:00:00Z | 30% |
| Agios Pharmaceuticals common stock (Nasdaq: AGIO) | FDA action on the mitapivat supplemental application in sickle cell disease | 1 November 2026 | 2026-10-14T00:00:00Z to 2026-11-04T00:00:00Z | 15% |
| Summit Therapeutics common stock (Nasdaq: SMMT) | FDA action on the ivonescimab biologics license application | 14 November 2026 | 2026-10-14T00:00:00Z to 2026-11-18T00:00:00Z | 20% |

## Population and method

59 candidates were examined on 13 October 2026: the common stocks of the 51 issuers whose Form 8-K filings dated 1 July to 12 October 2026 contain the term PDUFA in SEC EDGAR full-text search, the seven gilt lines with auctions dated 14 October to 12 November 2026 in the UK Debt Management Office calendar for October to December 2026, and ether, checked against the Ethereum Foundation protocol announcement index, as a bounded examined set rather than a global or exhaustive screen {{claim:screening:clm.population}}.

Dating the 77 hit documents found full FDA action dates between 14 October and 15 November 2026 for Ionis, INOVIO, Agios and Summit, an in-horizon month without a day for Opus Genetics, and in-horizon court dates at AnaptysBio and Harmony Biosciences among the 51 issuers examined {{claim:screening:clm.dating}}.

Method idao-mip/qualitative-dated-decision-screen, version 1, admits a candidate when a primary document retrieved for this screen states a dated decision between 14 October and 15 November 2026 inclusive, applies the listed exclusion rules, and keeps the three admitted candidates with the earliest stated decision dates as two-sided close-to-close scenarios {{claim:screening:clm.method}}.

Admit a candidate when a primary document retrieved for this screen states a dated decision between 14 October and 15 November 2026 inclusive: for a stock, a US FDA action date on an application the issuer itself submitted; for a bond or a crypto asset, a dated decision on the instrument or its protocol. Exclude a decision on an application filed by a licensee, an issuer reporting royalty revenue from several marketed medicines, a hearing or argument date without a dated decision, a scheduled auction that adds supply to an existing gilt line, and a protocol upgrade without a decided mainnet activation date. Among the admitted candidates, keep the three with the earliest stated decision dates, one instrument per issuer, and state each as a two-sided close-to-close scenario across the decision with a threshold set by the screen.

Metric for each selected case: Absolute percentage change in the official Nasdaq closing price from the last close before the first public announcement of the FDA action on the named application to the close of the first full trading session after that announcement, counted when the announcement falls inside the event window.

Driver classes examined: scheduled FDA action dates, scheduled court hearing and argument dates, scheduled gilt auctions and scheduled protocol mainnet activations.

Inclusion rules:

- Stocks: the common stock of an issuer with at least one Form 8-K filed from 1 July to 12 October 2026 that contains the term PDUFA in SEC EDGAR full-text search.
- Bonds: a gilt line with an auction dated from 14 October to 15 November 2026 in the UK Debt Management Office auction calendar for October to December 2026.
- Crypto assets: ether, checked against the Ethereum Foundation protocol announcement index for a dated mainnet activation.
- Admission: a primary document retrieved for this screen states a dated decision falling from 14 October to 15 November 2026 inclusive.

Exclusion rules:

- An FDA decision on an application that a licensee filed rather than the issuer itself.
- An issuer that reports royalty revenue from several marketed medicines, because one decision then bears on a smaller part of the business.
- A court hearing or argument date without a dated decision.
- A dated decision after 15 November 2026.
- A gilt auction, which adds supply to an existing line without a binary decision.
- A protocol upgrade without a decided mainnet activation date.
- An issuer whose hit documents and filings read for this screen state no in-horizon decision date.

## INOVIO Pharmaceuticals (Nasdaq: INO)

INOVIO's results release of 12 August 2026 states that the FDA review of its biologics license application for INO-3107 is advancing toward a target action date of 30 October 2026 under the accelerated approval program for recurrent respiratory papillomatosis {{claim:screening:clm.ino.action-date}}.

The same release says that the FDA did not discuss, during an informal meeting, its preliminary comment in the file acceptance letter regarding the accelerated approval eligibility of the INO-3107 application {{claim:screening:clm.ino.aa-comment}}.

In the same release INOVIO estimates that its cash, cash equivalents and short-term investments will support operations into late first quarter 2027, through a potential launch of INO-3107 if it is approved {{claim:screening:clm.ino.runway}}.

INOVIO's Form 8-K of 12 August 2026 registers its common stock on The Nasdaq Stock Market LLC, and its results release identifies the company as INOVIO under the Nasdaq symbol INO {{claim:screening:clm.ino.identity}}.

The SEC submissions index read for this screen lists one later INOVIO Form 8-K, filed 6 October 2026, and that filing reports a bylaws amendment rather than an FDA action on the application {{claim:screening:clm.ino.latest-filing}}.

### Evidence against the threshold move

The target action date of 30 October 2026 has been public at least since the results release of 12 August 2026, so the calendar date itself is not new information.

INOVIO estimates that its cash supports operations into late first quarter 2027, which weighs against a financing being forced inside the window whatever the decision.

## Agios Pharmaceuticals (Nasdaq: AGIO)

The Agios results release of 30 July 2026 states that the FDA granted Priority Review to its supplemental application for mitapivat in sickle cell disease, submitted under the accelerated approval pathway, with a goal date of 1 November 2026 for the decision {{claim:screening:clm.agio.goal-date}}.

The same release reports that Agios launched AQVESME, its brand of mitapivat, commercially in the US for thalassemia in late January 2026, with 442 cumulative prescriptions written by 30 June 2026 under that launch {{claim:screening:clm.agio.launch}}.

As of 30 June 2026, the same release reports $964.8 million in cash, cash equivalents and marketable securities on the Agios balance sheet {{claim:screening:clm.agio.cash}}.

The Agios Form 8-K of 30 July 2026 registers its common stock on the Nasdaq Global Select Market, and its results release identifies the company under the Nasdaq symbol AGIO {{claim:screening:clm.agio.identity}}.

The SEC submissions index read for this screen lists no Agios Form 8-K after the results filing of 30 July 2026, so no later company disclosure of an FDA action on the application was found {{claim:screening:clm.agio.latest-filing}}.

### Evidence against the threshold move

Agios already sells mitapivat as AQVESME in thalassemia, so the decision bears on a further indication rather than on whether the company has a marketed product.

Cash, cash equivalents and marketable securities of $964.8 million as of 30 June 2026 weigh against a financing-driven fall after an adverse decision.

The goal date of 1 November 2026 has been public at least since the results release of 30 July 2026.

## Summit Therapeutics (Nasdaq: SMMT)

Summit's release of 15 September 2026 states that its biologics license application for ivonescimab, based on the HARMONi trial, was accepted for filing by the FDA in January 2026 with a goal date of 14 November 2026 for the decision {{claim:screening:clm.smmt.goal-date}}.

The same release reports a statistically significant progression-free survival benefit in the primary HARMONi analysis, while the primary overall survival analysis of April 2025 showed a positive trend without a statistically significant benefit {{claim:screening:clm.smmt.os}}.

The release of 15 September 2026 presents updated HARMONi overall survival results from WCLC 2026 as consistent between Western and Asian patients in the trial {{claim:screening:clm.smmt.update}}.

Summit's Form 8-K of 29 September 2026 registers its common stock on The Nasdaq Stock Market LLC, and its release of 15 September 2026 identifies the company under the Nasdaq symbol SMMT {{claim:screening:clm.smmt.identity}}.

Summit's latest Form 8-K in the SEC submissions index read for this screen, filed 29 September 2026, still describes the HARMONi-based application as accepted for filing in January 2026 with a goal date in November of that year {{claim:screening:clm.smmt.latest-filing}}.

### Evidence against the threshold move

The HARMONi survival data that the review weighs have been public since the primary analysis of April 2025 and the update of September 2026, which narrows the information the decision itself can add.

The goal date of 14 November 2026 has been public since the application was accepted for filing in January 2026.

## Rejected candidates and near misses

Table 2 lists the near misses and the exclusion rule that kept each of them out of the selection.

Table 2: Near misses and exclusions
| Candidate | Dated item found | Reason for exclusion |
|---|---|---|
| Opus Genetics | FDA action date of 17 October 2026 on a supplemental application | Application filed by the licensee Viatris |
| Ionis Pharmaceuticals | FDA target action date of 26 October 2026 for bepirovirsen | Issuer reports royalty revenue from several marketed medicines |
| AnaptysBio | Post-trial hearing on 20 October 2026 | Hearing date without a dated decision |
| Harmony Biosciences | Closing arguments on 22 October 2026 | Argument date without a dated decision |
| Capricor Therapeutics | FDA target action date of 22 November 2026 | Decision date after the horizon |
| 4 5/8% Treasury Gilt 2030 (ISIN GB00BWBR1P52) | Auction on 14 October 2026 | Auction adds supply to an existing line |
| Six further gilt lines in the calendar | Auctions from 20 October to 12 November 2026 | Auctions add supply to existing lines |
| Ether | Glamsterdam upgrade | Mainnet activation date not yet decided |

The Opus Genetics annual report filed on 12 March 2026 states that Viatris, its global commercialization partner for PS, filed the supplemental application in December 2025, for which the FDA set an action date of 17 October 2026 after accepting it in February {{claim:screening:clm.nm.ird}}.

The Ionis results release of 29 July 2026 gives bepirovirsen a target action date of 26 October 2026 and reports second-quarter royalty revenue of $54 million from SPINRAZA and $16 million from WAINUA in the same period {{claim:screening:clm.nm.ions}}.

The AnaptysBio release furnished on 21 September 2026 schedules a post-trial hearing for 20 October 2026 in its litigation with GSK and Tesaro, with a judgement anticipated in the fourth quarter rather than on a stated day {{claim:screening:clm.nm.anab}}.

The Harmony Biosciences release furnished on 4 August 2026 reports that the judge in its ANDA litigation has called for closing arguments from both sides on 22 October 2026 in that case {{claim:screening:clm.nm.hrmy}}.

The Capricor release of 24 August 2026 extends the target action date for its deramiocel application to 22 November 2026, after the end of the driver horizon of this screen {{claim:screening:clm.nm.capr}}.

The Debt Management Office notice of 7 October 2026 schedules an auction of 4 5/8% Treasury Gilt 2030, ISIN GB00BWBR1P52, for Wednesday 14 October 2026, with bidding closing at 10:00am London time {{claim:screening:clm.nm.gilt}}.

The Debt Management Office calendar of 28 August 2026 plans 12 gilt auctions for October to December 2026, seven of them on different gilt lines between 14 October and 12 November 2026 inside the driver horizon {{claim:screening:clm.gilt-calendar}}.

The Ethereum Foundation protocol index carries the Glamsterdam testnet announcement, which states that Hoodi and mainnet activation dates have not yet been decided for that upgrade {{claim:screening:clm.nm.eth}}.

## Gaps and limits

- No per-date official closing price was retrieved for INO, AGIO or SMMT, so the screen asserts no current market level; each threshold applies to the closes around the FDA announcement inside its window.
- EDGAR full-text search results are generated per query; the 77-document, 51-issuer result is the reading of 13 October 2026 and is cited by section locator without an excerpt.
- Dates were read from the hit documents by month-day-year and month-year patterns near action-date wording; a date written in another form, or disclosed only outside the hit set, may have been missed, which is why the Opus Genetics day was taken from its annual report.
- The SEC submissions indexes for INOVIO, Agios and Summit change as filings arrive; they were read on 13 October 2026 and are cited by section locator without an excerpt.
- The Ethereum Foundation protocol index states no decided mainnet activation date for the Glamsterdam upgrade, so ether carries no dated driver in this horizon; the index page itself is regenerated as posts are added.
- Only the 4 5/8% Treasury Gilt 2030 auction notice, with its ISIN, was retrieved; the six other gilt lines in the horizon were examined at calendar level, without their ISINs.
- The two Debt Management Office notices were read through a text extraction of their PDFs, and their excerpts are checked against that extraction.
- An FDA action can come before a goal date and a goal date can be extended, as the Capricor extension shows; an extension announced inside a window would move the decision outside it.
- The reporting day runs to 2026-10-14T00:00:00Z while the screen is asserted at 2026-10-13T09:58:00Z; filings, FDA actions and announcements after that instant are not reflected.

## Scope

This screening states dated scenarios for review and later analysis; it is not a recommendation to buy or sell any security and sets no price target.
