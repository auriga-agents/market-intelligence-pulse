# Micron, NIKE and Capricor: three dated repricing scenarios

Qualitative repricing-risk screening: this report sets out evidence-based scenarios without calibrated probability estimates. Micron Technology (Nasdaq: MU) carries a two-sided repricing scenario in which its regular-session close moves by at least 8% in either direction from the 30 September 2026 close to the 1 October 2026 close, inside the window 2026-09-30T00:00:00Z to 2026-10-02T00:00:00Z, across the scheduled fiscal fourth quarter results call of 30 September 2026 and the session that follows it {{claim:screening:c-mu-thesis}}.

NIKE (NYSE: NKE) carries a two-sided repricing scenario in which its regular-session close moves by at least 7% in either direction from the 1 October 2026 close to the 2 October 2026 close, inside the window 2026-10-01T00:00:00Z to 2026-10-03T00:00:00Z, across the first quarter fiscal 2027 results release scheduled after the close of 1 October 2026 and the session that follows it {{claim:screening:c-nke-thesis}}.

Capricor Therapeutics (Nasdaq: CAPR) carries a two-sided repricing scenario in which its regular-session close moves by at least 30% in either direction from the last close before the FDA action on Deramiocel is disclosed to the close of the first full session after that disclosure, inside the window 2026-09-30T00:00:00Z to 2026-11-24T00:00:00Z, around the extended target action date of 22 November 2026 for its Deramiocel biologics license application {{claim:screening:c-capr-thesis}}.

## Micron Technology: fiscal fourth quarter results

Micron announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday 30 September 2026 at 2:30 in the afternoon Mountain time, identifying its shares as Nasdaq-listed under the symbol MU {{claim:screening:c-mu-date}}.

Micron's fiscal third quarter release of 24 June 2026 guided revenue for the fourth quarter of 2026 to 50.0 billion US dollars, plus or minus 1.0 billion, in its business outlook table {{claim:screening:c-mu-guidance}}.

Micron's release of 24 June 2026 reported fiscal third quarter revenue of 41.46 billion US dollars against 23.86 billion for the prior quarter, and its chief executive described the fourth-quarter outlook as even stronger than those record results {{claim:screening:c-mu-fq3}}.

### Evidence against the Micron scenario

The results date has been public since 26 August 2026, so the call itself carries no calendar surprise.

Micron guided fourth-quarter revenue to 50.0 billion US dollars, plus or minus 1.0 billion, on 24 June 2026, so a print inside that band would largely confirm an expectation the market has held for three months.

Because the call date was public from 26 August 2026 and the guidance band from 24 June 2026, a result inside the guided range would confirm an expectation rather than reveal new information, which argues against a move of the screened size {{claim:screening:c-mu-counter}}.

## NIKE: first quarter fiscal 2027 results

NIKE announced on 28 August 2026 that it plans to release first quarter fiscal 2027 results on Thursday 1 October 2026 at approximately 1:15 in the afternoon Pacific time, following the close of regular stock market trading hours, identifying its shares as NYSE-listed under the symbol NKE {{claim:screening:c-nke-date}}.

NIKE's fourth quarter fiscal 2026 release of 30 June 2026 reported revenues of 11.0 billion US dollars, down 1 percent on a reported basis and down 4 percent on a currency-neutral basis {{claim:screening:c-nke-fq4}}.

### Evidence against the NIKE scenario

The release date has been public since 28 August 2026, so the event carries no calendar surprise.

The prior quarter already showed a currency-neutral revenue decline of 4 percent, so a similar result would restate a known trend rather than reveal a new one.

With the release date public from 28 August 2026 and a currency-neutral revenue decline already disclosed for the prior quarter, a result that repeats the known trend would add little new information, which argues against a move of the screened size {{claim:screening:c-nke-counter}}.

## Capricor Therapeutics: FDA action on Deramiocel

Capricor announced on 24 August 2026 that the FDA extended the PDUFA target action date for its Deramiocel biologics license application from 22 August 2026 to 22 November 2026 after classifying the submission as a major amendment, identifying its shares as Nasdaq-listed under the symbol CAPR {{claim:screening:c-capr-pdufa}}.

Capricor reported on 30 July 2026 that the FDA advisory committee voted 3 for and 9 against on whether available evidence supported the effectiveness of Deramiocel for cardiomyopathy in Duchenne muscular dystrophy, a vote the company described as non-binding {{claim:screening:c-capr-adcomm}}.

### Evidence against the Capricor scenario

The advisory committee vote of 3 for and 9 against was public from 30 July 2026, so part of an adverse outcome may already be reflected in the share price.

The target action date has already been extended once, from 22 August 2026 to 22 November 2026, so a further change could move the decision outside the window.

The adverse committee vote and the earlier three-month extension were both public before the window opens, so part of a negative outcome may already be priced and the decision date could still move outside the window, which argues against the full size of the screened move {{claim:screening:c-capr-counter}}.

## Method and population

Table 1 records the method identity, the selection instant and the bounds of the population this screen examined.

Table 1: Screen method and population
| Field | Value |
|---|---|
| Method identifier | qualitative-dated-driver-screen |
| Method version | 1.0.0 |
| Selection instant | 2026-09-29T22:30:00Z |
| Candidates examined | 5 |
| Asset classes examined | Equities, government bonds, crypto assets |
| Driver classes admitted | Scheduled results releases, regulatory action dates, debt auctions, protocol upgrades |

The screen admits a candidate only when a retrieved primary document states a dated repricing driver after the selection instant, and it states each admitted case as a two-sided scenario over an explicit UTC window with a percentage move threshold rather than as an estimate {{claim:screening:c-method}}.

The examined population is a bounded watchlist of 5 candidates across three asset classes, namely Micron Technology, NIKE and Capricor Therapeutics among US-listed equities, the 4⅞% Treasury Gilt 2036 among UK government bonds and Ether among crypto assets, and it is not an exhaustive worldwide screen {{claim:screening:c-population}}.

## Rejected candidates and near misses

Table 2 lists every candidate the screen examined, the driver it checked and the outcome.

Table 2: Candidates examined and outcome
| Instrument | Asset class | Driver examined | Outcome |
|---|---|---|---|
| Micron Technology (Nasdaq: MU) | Equity | Fiscal fourth quarter results call on 30 September 2026 | Selected |
| NIKE (NYSE: NKE) | Equity | First quarter fiscal 2027 results release on 1 October 2026 | Selected |
| Capricor Therapeutics (Nasdaq: CAPR) | Equity | FDA target action date of 22 November 2026 for Deramiocel | Selected |
| 4⅞% Treasury Gilt 2036 (ISIN GB00BWBR1N39) | Government bond | Auction of 4,250 million pounds nominal on 29 September 2026 | Near miss: auction held before the selection instant |
| Ether | Crypto asset | Glamsterdam upgrade, Sepolia testnet activation on 6 October 2026 | Rejected: no mainnet activation date published |

A UK Debt Management Office press notice of 22 September 2026 set the auction of 4,250 million pounds nominal of 4⅞% Treasury Gilt 2036, ISIN GB00BWBR1N39, for Tuesday 29 September 2026, with issue and settlement on the following day {{claim:screening:c-gilt-auction}}.

Because that auction took place before the selection instant, the gilt has no dated driver inside a forward window and is recorded as a near miss rather than a selection {{claim:screening:c-gilt-reject}}.

An Ethereum Foundation announcement posted on 28 September 2026 schedules the Glamsterdam upgrade on the Sepolia testnet for 6 October 2026 and states that the Hoodi and mainnet activation dates have not yet been decided {{claim:screening:c-eth-schedule}}.

A testnet activation does not change the mainnet protocol, so Ether is rejected for lack of a dated mainnet driver inside the horizon rather than on any judgement about its price {{claim:screening:c-eth-reject}}.

## Evidence gaps

This screen asserts no current market level and no completed daily move for any selected instrument, because a qualitative screening rests on dated primary documents rather than on quotes; each scenario is a dated boundary, not a price forecast.

The UK Debt Management Office website answered with a bot-verification page, so the gilt candidate rests on the press notice document retrieved directly.

The Ethereum Foundation post is served under a URL path dated 17 September 2026 while the page states it was posted on 28 September 2026; this screen uses the stated posting date.

This screen is not a trading recommendation and states no price target.
