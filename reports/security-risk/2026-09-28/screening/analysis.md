Qualitative repricing-risk screening: the three cases below are evidence-based scenarios without calibrated probability estimates, and none of them is a recommendation to buy or sell. Micron Technology shares (Nasdaq: MU) carry a two-sided scenario of a close-to-close move of at least 8% in either direction between 2026-09-30T00:00:00Z and 2026-10-02T00:00:00Z across the scheduled fiscal fourth quarter results call of 30 September 2026 and the session that follows it {{claim:screening:clm.thesis-mu}}.

NIKE shares (NYSE: NKE) carry a two-sided scenario of a close-to-close move of at least 7% in either direction between 2026-10-01T00:00:00Z and 2026-10-03T00:00:00Z across the scheduled first quarter fiscal 2027 results release of 1 October 2026 and the session that follows it {{claim:screening:clm.thesis-nke}}.

Capricor Therapeutics shares (Nasdaq: CAPR) carry a two-sided scenario of a move of at least 30% in either direction between 2026-11-16T00:00:00Z and 2026-11-25T00:00:00Z across the FDA target action date of 22 November 2026 for its Deramiocel biologics license application {{claim:screening:clm.thesis-capr}}.

## Scope and method

This screen is asserted as of 2026-09-28T22:30:00Z for the reporting window 2026-09-28T00:00:00Z to 2026-09-29T00:00:00Z, and it asserts no current market level for any instrument.

Method qualitative-dated-driver-screen, version 1.0.0, applies this selection rule: Admit a candidate only on a cited, dated repricing driver published by the issuer, a regulator, a central bank, a debt office or the protocol itself, with a canonical instrument identity; select up to three admitted candidates whose drivers fall inside the horizon, preferring the earliest dated drivers, and state each as a two-sided dated scenario with a threshold fixed in advance and its counter-evidence.

The screen admitted a candidate only on a cited, dated repricing driver from a primary publisher in one of four driver classes, namely a scheduled event, a structural market condition, a disclosed idiosyncratic condition or a documented price dislocation, measures each case as the percentage change between official closing prices across its event window, and states it as a two-sided dated scenario with its counter-evidence rather than as an estimate {{claim:screening:clm.method}}.

The screen examined 6 candidates: three US-listed equities with issuer-dated events, Ether against the Ethereum Foundation protocol announcement index, the 1⅛% Index-linked Treasury Gilt 2035 against the UK Debt Management Office auction calendar, and a US Treasury case against the Federal Reserve meeting calendar, as a bounded watchlist rather than an exhaustive screen of any asset class {{claim:screening:clm.population}}.

Inclusion rules:

- A candidate needs an identifiable repricing driver dated inside a horizon ending no later than 25 November 2026 and published by the issuer, a regulator, a central bank, a debt office or the protocol itself.
- A candidate needs a canonical identity: an exchange ticker and venue for an equity, an ISIN for a bond, or a protocol asset id for a crypto asset.
- Equities on any venue, government and corporate bonds and crypto assets are eligible.

Exclusion rules:

- Drivers that had already occurred or settled before the selection instant are excluded.
- Candidates whose identity or dated driver could not be retrieved from a primary source during the screen are excluded and recorded.
- Aggregator listings and news summaries alone do not admit a candidate.

Table 1 lists every candidate examined with its asset class, the dated driver checked and the outcome of the screen.

Table 1: Candidates examined for the 28 September 2026 screen
| Candidate | Asset class | Dated driver checked | Outcome |
| --- | --- | --- | --- |
| Micron Technology (Nasdaq: MU) | stock | Fiscal fourth quarter results call on 30 September 2026 | Selected |
| NIKE (NYSE: NKE) | stock | First quarter fiscal 2027 results on 1 October 2026 | Selected |
| Capricor Therapeutics (Nasdaq: CAPR) | stock | Deramiocel target action date of 22 November 2026 | Selected |
| Ether (ETH) | crypto | Glamsterdam upgrade on the protocol announcement index | Rejected: no mainnet activation date announced |
| 1⅛% Index-linked Treasury Gilt 2035 | bond | Auction on 6 October 2026, size announced 29 September 2026 | Rejected: size unannounced at selection and ISIN not retrieved |
| US Treasury case | bond | FOMC meeting of 27-28 October 2026 | Rejected: no ISIN-identified security retrieved |

Table 2 sets out the three selected scenarios with their windows, thresholds and metrics.

Table 2: Two-sided scenarios selected by the screen
| Instrument | Window start (UTC) | Window end (UTC) | Threshold | Metric |
| --- | --- | --- | --- | --- |
| Micron Technology (Nasdaq: MU) | 2026-09-30T00:00:00Z | 2026-10-02T00:00:00Z | 8% | Percentage change in the Nasdaq official closing price of MU in US dollars per share from the close of 30 September 2026 to the close of 1 October 2026. |
| NIKE (NYSE: NKE) | 2026-10-01T00:00:00Z | 2026-10-03T00:00:00Z | 7% | Percentage change in the NYSE official closing price of NKE in US dollars per share from the close of 1 October 2026 to the close of 2 October 2026. |
| Capricor Therapeutics (Nasdaq: CAPR) | 2026-11-16T00:00:00Z | 2026-11-25T00:00:00Z | 30% | Percentage change in the Nasdaq official closing price of CAPR in US dollars per share from the close of 13 November 2026 to the close of 24 November 2026. |

## Micron Technology

Scheduled driver: the fiscal fourth quarter call on 30 September 2026 is set for 2:30 p.m. Mountain time, after the regular Nasdaq session, so the session of 1 October 2026 is the first to price the results; the prior release guided revenue sharply higher, and a print on either side of that outlook can reprice the shares strongly in either direction.

Micron Technology announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday 30 September 2026 at 2:30 in the afternoon Mountain time {{claim:screening:clm.mu-date}}.

Micron's fiscal third quarter 2026 release of 24 June 2026 reported revenue of 41.46 billion US dollars against 23.86 billion in the prior quarter and guided fiscal fourth quarter revenue to 50.0 billion US dollars, plus or minus 1.0 billion, in the outlook table of that same release {{claim:screening:clm.mu-guidance}}.

Counter-evidence:

The results date has been public since the issuer announced it on 26 August 2026, so the event itself carries no calendar surprise.

The 24 June 2026 release already guided fiscal fourth quarter revenue to 50.0 billion US dollars, plus or minus 1.0 billion, so a strong print is the published expectation rather than new information.

## NIKE

Scheduled driver: the first quarter fiscal 2027 results are due on 1 October 2026 after the regular session, so the session of 2 October 2026 is the first to price them; the prior quarter showed revenue down on both a reported and a currency-neutral basis, and a result or outlook on either side of expectations can reprice the shares strongly in either direction.

NIKE announced on 28 August 2026 that it plans to release its first quarter fiscal 2027 financial results on Thursday 1 October 2026 following the close of regular stock market trading hours {{claim:screening:clm.nke-date}}.

NIKE's fiscal 2026 fourth quarter release of 30 June 2026 reported revenues of 11.0 billion US dollars, down 1 percent on a reported basis, and quoted its chief financial officer that the quarter was delivered in line with the company's expectations {{claim:screening:clm.nke-q4}}.

Counter-evidence:

The results date has been public since the issuer announced it on 28 August 2026, so the event itself carries no calendar surprise.

The 30 June 2026 release quoted the chief financial officer that fourth quarter results were in line with the company's expectations, which argues against a large surprise relative to management's own outlook.

## Capricor Therapeutics

Regulatory driver: the FDA target action date for the Deramiocel biologics license application is 22 November 2026, after one three-month extension; an approval or a complete response letter around that date can reprice the shares strongly in either direction, and the window covers the sessions before and after that date.

Capricor Therapeutics announced on 24 August 2026 that the FDA extended the target action date for its Deramiocel biologics license application from 22 August 2026 to 22 November 2026 after classifying its amendment as a major amendment {{claim:screening:clm.capr-pdufa}}.

Capricor reported on 30 July 2026 that an FDA advisory committee voted 3 for, 9 against and 0 abstaining that available evidence did not support Deramiocel for cardiomyopathy in Duchenne muscular dystrophy, in a non-binding vote on a narrower indication than the company had proposed {{claim:screening:clm.capr-adcomm}}.

Counter-evidence:

A non-binding advisory committee vote of 3 for and 9 against on the cardiomyopathy question, reported on 30 July 2026, already put an adverse regulatory signal before the market, which can blunt the reaction to a negative decision.

The target action date has already moved once, from 22 August 2026 to 22 November 2026, so the decision itself could fall outside the fixed window.

## Rejected candidates

Ether was rejected because the Ethereum Foundation protocol announcement index carries no Glamsterdam mainnet announcement, its entry of 17 August 2026 announcing only an early public testnet for that upgrade {{claim:screening:clm.reject-eth}}.

The 1⅛% Index-linked Treasury Gilt 2035 was rejected because its auction of 6 October 2026 had no announced size at the selection instant and no Debt Management Office artifact carrying its ISIN was retrieved for the bond identity {{claim:screening:clm.reject-gilt}}.

A US Treasury case keyed to the Federal Open Market Committee meeting of 27-28 October 2026 was rejected because no ISIN-identified Treasury security was retrieved to carry that market-wide decision {{claim:screening:clm.reject-ust}}.

## Evidence gaps

- No per-date official closing price was retrieved for Micron Technology, NIKE or Capricor Therapeutics, so the screen asserts no current market level and every scenario rests on dated issuer and regulator documents.
- No UK Debt Management Office artifact carrying the ISIN of the 1⅛% Index-linked Treasury Gilt 2035 was retrieved, and its auction size is announced only on 29 September 2026, so the gilt could not be admitted with a bond canonical identity.
- No ISIN-identified US Treasury security was retrieved for a case keyed to the FOMC meeting of 27-28 October 2026, so the bond case could not carry a canonical identity.
- The Ethereum Foundation protocol category index is a rolling page, so its reading on 28 September 2026 records the announcements listed at that time and may be superseded by later posts.
- The FDA's own advisory committee record was not retrieved, so the committee vote rests on Capricor's release of 30 July 2026.
