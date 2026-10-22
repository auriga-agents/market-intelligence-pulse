# Qualitative repricing-risk screening, 22 October 2026: Intel, Amazon and the 4⅝% Treasury Gilt 2032

Qualitative repricing-risk screening: the three cases below are evidence-based scenarios with no calibrated probability estimates. For Intel Corporation (Nasdaq: INTC), the screen states a two-sided scenario of a move of at least 8% in either direction from the 29 October 2026 official close to the 30 October 2026 official close, inside the window 2026-10-29T20:00:00Z to 2026-10-31T00:00:00Z, across the third-quarter 2026 results Intel has scheduled for release after the close of market on 29 October and the session that follows them {{claim:screening:clm.thesis.intc}}.

For Amazon (Nasdaq: AMZN), the screen states a two-sided scenario of a move of at least 6% in either direction from the 29 October 2026 official close to the 30 October 2026 official close, inside the window 2026-10-29T20:00:00Z to 2026-10-31T00:00:00Z, across the third quarter 2026 results call Amazon has scheduled for 5:00 pm Eastern Time on 29 October and the session that follows it {{claim:screening:clm.thesis.amzn}}.

For the 4⅝% Treasury Gilt 2032 (ISIN GB00BWGDRG14), the screen states a two-sided scenario of a move of at least 1% in either direction in the clean price from the 26 October 2026 close to the 28 October 2026 close, inside the window 2026-10-27T00:00:00Z to 2026-10-29T00:00:00Z, across the 4,500 million pound auction the UK Debt Management Office has scheduled for 27 October and its settlement the following day {{claim:screening:clm.thesis.gilt}}.

## Method and population

The screen examined 9 candidates across stocks, bonds and crypto assets: the Nasdaq-listed shares of Intel, Amazon, Microsoft, Alphabet and Meta, the 0⅛% Index-linked Treasury Gilt 2031, the 4⅝% Treasury Gilt 2032 and the 4⅝% Green Gilt 2037 from the UK Debt Management Office auction calendar, and Ether from the Ethereum Foundation protocol announcements {{claim:screening:clm.population}}.

The screen admits a candidate only on a repricing driver published by its issuer, debt office or protocol and dated between the selection instant and 2026-11-01T00:00:00Z, drawing on scheduled results releases, gilt auctions and protocol upgrade activations, keeps one instrument per issuer with a fixed identity, prefers among equities the issuers whose previous filed results release states a numeric outlook for the quarter being reported, takes the next gilt auction not yet held, and states each case as a dated two-sided scenario on a closing-price metric rather than as an estimate {{claim:screening:clm.method}}.

Method idao-mip/security-screening/qualitative-dated-driver, version 1.0.0, was applied at the selection instant 2026-10-22T09:59:00Z. The population is a bounded watchlist from issuer, debt-office and protocol publishers rather than a global or exhaustive screen, and none of the scenarios is a recommendation to buy or sell.

Table 1 sets out the three selected scenarios with their identifiers, metrics, windows and thresholds.

Table 1: Selected two-sided scenarios
| Instrument | Identifier | Quote currency | Metric | Event window (UTC) | Threshold |
| --- | --- | --- | --- | --- | --- |
| Intel Corporation | INTC on XNAS | USD | Percentage change of the INTC official closing price on XNAS from the close of 29 October 2026 to the close of 30 October 2026 | 2026-10-29T20:00:00Z to 2026-10-31T00:00:00Z | 8% |
| Amazon.com, Inc. | AMZN on XNAS | USD | Percentage change of the AMZN official closing price on XNAS from the close of 29 October 2026 to the close of 30 October 2026 | 2026-10-29T20:00:00Z to 2026-10-31T00:00:00Z | 6% |
| 4⅝% Treasury Gilt 2032 | ISIN GB00BWGDRG14 | GBP | Percentage change of the gilt clean price in pounds per 100 pounds nominal from the close of 26 October 2026 to the close of 28 October 2026 | 2026-10-27T00:00:00Z to 2026-10-29T00:00:00Z | 1% |

## Intel Corporation

An Intel release of 6 October 2026 states that Intel will report third-quarter financial results on Thursday, 29 October 2026, promptly after the close of market {{claim:screening:clm.intc.date}}.

Intel's release identifies the company by the Nasdaq ticker INTC, and its SEC submissions record lists the ticker INTC on the Nasdaq exchange {{claim:screening:clm.intc.listing}}.

Intel's second-quarter 2026 results release, filed with the SEC on 23 July 2026, forecasts third-quarter 2026 revenue of 15.8 billion to 16.8 billion US dollars as its published outlook for the quarter {{claim:screening:clm.intc.outlook}}.

Intel announced the results date on 6 October 2026, so the timing of the release carries no calendar surprise, which weighs against a move of 8% in either direction.

Intel's filed outlook of 15.8 billion to 16.8 billion US dollars in revenue for the quarter gives the market a published anchor, which narrows the room for a move of 8% in either direction.

## Amazon.com, Inc.

An Amazon release of 15 October 2026 states that Amazon will hold a conference call to discuss its third quarter 2026 financial results on Thursday, 29 October 2026, at 2:00 pm Pacific Time, which is 5:00 pm Eastern Time {{claim:screening:clm.amzn.date}}.

Amazon's release identifies the company by the Nasdaq ticker AMZN, and its SEC submissions record lists the ticker AMZN on the Nasdaq exchange {{claim:screening:clm.amzn.listing}}.

Amazon's second-quarter 2026 results release, filed with the SEC on 30 July 2026, expects third-quarter 2026 net sales of between 197.0 billion and 202.0 billion US dollars, a growth range of 9% to 12% on the third quarter of 2025 as stated in that release {{claim:screening:clm.amzn.outlook}}.

Amazon announced the call date on 15 October 2026, so the timing carries no calendar surprise, which weighs against a move of 6% in either direction.

Amazon's filed outlook of 197.0 billion to 202.0 billion US dollars in net sales for the quarter gives the market a published anchor, which narrows the room for a move of 6% in either direction.

## 4⅝% Treasury Gilt 2032

A UK Debt Management Office press notice of 20 October 2026 schedules the auction of 4,500 million pounds nominal of 4⅝% Treasury Gilt 2032, fungible with previous issues, for Tuesday, 27 October 2026, with bidding closing at 10:00am London time and issue and settlement on the following day, Wednesday 28 October {{claim:screening:clm.gilt.auction}}.

The UK Debt Management Office notice of 20 October 2026 identifies the 4⅝% Treasury Gilt 2032 by ISIN code GB00BWGDRG14 and puts its nominal outstanding after the auction at 15,340.2 million pounds, with maturity at par on 7 March 2032 for this gilt line {{claim:screening:clm.gilt.identity}}.

The UK Debt Management Office calendar published on 28 August 2026 plans 12 gilt auctions for October to December 2026 and lists the 0⅛% Index-linked Treasury Gilt 2031 for Thursday 22 October, the 4⅝% Treasury Gilt 2032 for Tuesday 27 October and the 4⅝% Green Gilt 2037 for Tuesday 3 November {{claim:screening:clm.gilt.calendar}}.

The auction has stood in the debt office calendar published on 28 August 2026, so its date and the line chosen carry no calendar surprise, which weighs against a move of 1% in either direction.

The calendar spreads 12 gilt auctions across October to December 2026 and the notice offers the amount as fungible with previous issues, so this is one operation in a published series in an existing line, which narrows the room for a move of 1% in either direction.

## Rejected candidates and near misses

A Meta release of 12 October 2026 scheduled its third quarter 2026 results for release after market close on Wednesday, 21 October 2026, and its SEC submissions record lists an 8-K with a results-of-operations item filed that day, before the selection instant of this screen {{claim:screening:clm.meta}}.

A Microsoft release of 7 October 2026 states that Microsoft will publish fiscal year 2027 first-quarter financial results on Wednesday, 28 October 2026, after the close of the market {{claim:screening:clm.msft}}.

An Alphabet release of 6 October 2026 states that Alphabet will hold its conference call on third quarter 2026 financial results on Wednesday, 28 October 2026, at 4:30pm Eastern Time {{claim:screening:clm.googl}}.

A UK Debt Management Office press notice of 15 October 2026 set the auction of the 0⅛% Index-linked Treasury Gilt 2031, ISIN GB00BNNGP551, for Thursday, 22 October 2026, with bidding closing at 10:00am London time, which is earlier than the selection instant of this screen {{claim:screening:clm.gilt.ilg22}}.

The Ethereum Foundation protocol announcements index carries a Glamsterdam post of 16 October 2026 that schedules the upgrade on the Hoodi testnet for 26 October 2026 and states that the mainnet activation date has not yet been decided {{claim:screening:clm.eth}}.

Table 2 records each examined candidate that was not selected, with the reason for its disposition.

Table 2: Rejected candidates and near misses
| Candidate | Asset class | Driver examined | Disposition |
| --- | --- | --- | --- |
| Meta Platforms, Inc. (META on XNAS) | stock | Third quarter 2026 results released after market close on 21 October 2026 | Rejected: the driver had passed before the selection instant |
| Microsoft Corporation (MSFT on XNAS) | stock | Fiscal year 2027 first-quarter results after the close on 28 October 2026 | Near miss: date confirmed, but no filed revenue outlook for the quarter was retrieved, so the two equities with one take precedence |
| Alphabet Inc. (GOOGL on XNAS) | stock | Third quarter 2026 results call on 28 October 2026 | Near miss: date confirmed, but no filed revenue outlook for the quarter was retrieved, so the two equities with one take precedence |
| 0⅛% Index-linked Treasury Gilt 2031 (ISIN GB00BNNGP551) | bond | Auction on 22 October 2026, bidding closed at 10:00am London time | Near miss: the auction was held before the selection instant |
| 4⅝% Green Gilt 2037 | bond | Auction on 3 November 2026 | Rejected: the driver falls after the horizon end of 2026-11-01T00:00:00Z |
| Ether | crypto | Glamsterdam activation on the Hoodi testnet on 26 October 2026 | Rejected: a testnet event, with the mainnet activation date not yet decided |

## Gaps

No per-date official closing price or clean price was retrieved for the three selected instruments, so this screen states no current market level; each threshold is defined against closes at or immediately before its event window.

Microsoft and Alphabet stand as near misses because no filed revenue outlook for the reported quarter was retrieved for them, which is a retrieval limit of this screen rather than evidence that no outlook exists.
