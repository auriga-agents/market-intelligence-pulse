# Qualitative repricing-risk screening: Micron, the 4 5/8% Treasury Gilt 2032 and Capricor

Qualitative repricing-risk screening: this screen states evidence-based, dated repricing scenarios and carries no calibrated probability estimates. Micron Technology common stock, quoted in USD on Nasdaq under MU, carries a two-sided repricing case over 2026-09-21T22:29:00Z to 2026-10-03T00:00:00Z, with a strong move set at an absolute 8% change in the Nasdaq official closing price, driven by the fiscal fourth quarter results call the issuer has scheduled for 30 September 2026 {{claim:screening:c-mu-thesis}}.

The United Kingdom 4 5/8% Treasury Gilt 2032, ISIN GB00BWGDRG14, quoted in GBP, carries a two-sided repricing case over 2026-09-21T22:29:00Z to 2026-10-07T00:00:00Z, with a strong move set at an absolute 1.5% change in clean price per 100 pounds nominal, driven by the dated Debt Management Office auction that settles inside that window {{claim:screening:c-gb-thesis}}.

Capricor Therapeutics common stock, quoted in USD on Nasdaq under CAPR, carries a two-sided repricing case over 2026-09-21T22:29:00Z to 2026-11-24T00:00:00Z, with a strong move set at an absolute 25% change in the Nasdaq official closing price, driven by the 22 November 2026 regulatory target action date for its lead Biologics License Application {{claim:screening:c-ca-thesis}}.

## Screened population and method

This screen was decided as of 2026-09-21T22:29:00Z. It examined 6 named candidates across listed equities, UK government bonds and crypto assets, and retrieved a per-date primary artifact for each before admitting or rejecting it {{claim:screening:c-population}}.

The method carried here is idao-mip.security-screening.qualitative-driver-screen, version 1.0.0. It admits a candidate only on an identifiable, citable driver carried by a per-date primary-official artifact, requires a dated two-sided scenario with an explicit percentage threshold, and requires counter-evidence drawn from a retrieved source {{claim:screening:c-method}}.

The three admitted instruments, their horizons and their thresholds are set out in Table 1.

Table 1: Admitted instruments, dated two-sided scenarios and strong-move thresholds.
| Instrument | Asset class | Identifier | Event window (UTC) | Threshold |
| --- | --- | --- | --- | --- |
| Micron Technology, Inc. common stock | stock | MU on XNAS | 2026-09-21T22:29:00Z to 2026-10-03T00:00:00Z | 8% |
| United Kingdom 4 5/8% Treasury Gilt 2032 | bond | GB00BWGDRG14 | 2026-09-21T22:29:00Z to 2026-10-07T00:00:00Z | 1.5% |
| Capricor Therapeutics, Inc. common stock | stock | CAPR on XNAS | 2026-09-21T22:29:00Z to 2026-11-24T00:00:00Z | 25% |

## Micron Technology

Micron Technology announced on 26 August 2026 that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026 {{claim:screening:c-mu-call-date}}.

Micron reported revenue of 41,456 million US dollars for the third quarter of fiscal 2026, in an Exhibit 99.1 filed on 24 June 2026 {{claim:screening:c-mu-rev-q3}}.

Micron reported revenue of 23,860 million US dollars for the second quarter of fiscal 2026, as carried in the prior-quarter column of that same Exhibit 99.1 filed on 24 June 2026 {{claim:screening:c-mu-rev-q2}}.

Micron's revenue rose 73.75 percent between the second and third quarters of fiscal 2026, derived from the two figures filed on 24 June 2026 {{claim:screening:c-mu-rev-pct}}.

Evidence against the size of this move runs through the issuer's own prior guidance. In its second quarter fiscal 2026 results release Micron guided fiscal third quarter revenue to 33.5 billion US dollars plus or minus 750 million US dollars {{claim:screening:c-mu-guidance}}.

The results date itself has been public since 26 August 2026, so the calendar carries no surprise and the event is fully anticipated by the window's start. That published lead time is the first argument against treating the scheduled call as an unpriced shock.

Micron's own fiscal third quarter revenue of 41,456 million US dollars already exceeded the 33.5 billion US dollars plus or minus 750 million US dollars it had guided to, so a further strong result is closer to the standing expectation than to new information. The screen therefore treats the scenario as two-sided rather than directional.

## United Kingdom 4 5/8% Treasury Gilt 2032

The UK Debt Management Office's press notice of 15 September 2026 sets an auction of 4 5/8% Treasury Gilt 2032, ISIN GB00BWGDRG14, for 22 September 2026 with issue and settlement on 23 September 2026 {{claim:screening:c-gb-auction}}.

The nominal amount offered at that auction is 4,750 million pounds, as stated in the debt office press notice of 15 September 2026 {{claim:screening:c-gb-size}}.

Nominal outstanding in that gilt after the auction is stated as 10,062.5 million pounds in the same press notice of 15 September 2026 {{claim:screening:c-gb-outstanding}}.

The debt office's tender of 0 1/2% Treasury Gilt 2029 on 15 September 2026 was covered 3.65 times {{claim:screening:c-gb-cover}}.

The average accepted price at that tender of 15 September 2026 was 90.427 pounds per 100 pounds nominal {{claim:screening:c-gb-price}}.

Demand at the debt office's most recently retrieved operation was firm rather than strained: the tender of 0 1/2% Treasury Gilt 2029 on 15 September 2026 was covered 3.65 times.

That same tender cleared at an average accepted price of 90.427 pounds per 100 pounds nominal within a narrow accepted range, which argues against a disorderly clearing at the 2032 auction.

A conventional short-dated gilt rarely moves by the stated threshold on supply alone, so the scenario depends on the auction coinciding with a wider rate repricing rather than on the auction by itself.

## Capricor Therapeutics

Capricor Therapeutics announced on 24 August 2026 that the US Food and Drug Administration extended the PDUFA target action date for the deramiocel Biologics License Application from 22 August 2026 to 22 November 2026 {{claim:screening:c-ca-pdufa}}.

The same release of 24 August 2026 states that the submission followed the July 2026 Advisory Committee meeting, that the agency classified it as a major amendment, and that the target action date was extended by three months to allow additional review time {{claim:screening:c-ca-amendment}}.

The action date has already been moved once by the agency, from 22 August 2026 to 22 November 2026, so a further deferral would postpone the repricing rather than deliver it.

The release states the submission followed the July 2026 Advisory Committee meeting and was classified as a major amendment, which is review friction rather than an approval signal.

No per-date official closing price was retrieved for this instrument in this run, so the screen states a threshold without anchoring it to a current level.

## Candidates examined and not admitted

The Ethereum Foundation's Protocol Announcements index carried, when this screen read it, the 17 August 2026 Plataberget testnet post as its most recent protocol announcement, and no mainnet activation announcement for the Glamsterdam upgrade {{claim:screening:c-eth-no-event}}.

The debt office's press notice of 3 September 2026 set the auction of 4 5/8% Treasury Gilt 2030, ISIN GB00BWBR1P52, for 10 September 2026 with settlement on 11 September 2026, so that operation was already complete before this screen's selection instant {{claim:screening:c-gb2030-past}}.

Every examined candidate and its disposition is recorded in Table 2.

Table 2: Examined candidates and their disposition.
| Candidate | Asset class | Disposition | Reason |
| --- | --- | --- | --- |
| Micron Technology, Inc. common stock | stock | admitted | Issuer-announced results call inside the window |
| United Kingdom 4 5/8% Treasury Gilt 2032 | bond | admitted | Dated debt office auction and settlement inside the window |
| Capricor Therapeutics, Inc. common stock | stock | admitted | Dated regulatory target action date inside the window |
| United Kingdom 4 5/8% Treasury Gilt 2030 | bond | near miss | Its auction settled before the selection instant |
| United Kingdom 0 1/2% Treasury Gilt 2029 | bond | near miss | Its tender completed before the selection instant; used as counter-evidence instead |
| Ether | crypto | rejected | The protocol publisher's own index carries no dated mainnet activation inside the window |

The values this screen cites, and the instants they are asserted at, are collected in Table 3.

Table 3: Cited values, units and as-of instants.
| Value | Unit | Subject | As-of instant (UTC) |
| --- | --- | --- | --- |
| 41456 | million US dollars | Micron revenue, fiscal Q3 2026 | 2026-09-21T22:29:00Z |
| 23860 | million US dollars | Micron revenue, fiscal Q2 2026 | 2026-09-21T22:29:00Z |
| 73.75 | percent | Micron sequential revenue change | 2026-09-21T22:29:00Z |
| 4750 | million pounds | Nominal offered, 4 5/8% Treasury Gilt 2032 auction | 2026-09-21T22:29:00Z |
| 10062.5 | million pounds | Nominal outstanding after that auction | 2026-09-21T22:29:00Z |
| 3.65 | times covered | 0 1/2% Treasury Gilt 2029 tender, 15 September 2026 | 2026-09-21T22:29:00Z |
| 90.427 | pounds per 100 pounds nominal | Average accepted price at that tender | 2026-09-21T22:29:00Z |

## Gaps

No per-date official price artifact was retrieved for any admitted instrument, so this screen asserts no current market level for Micron Technology, for the 4 5/8% Treasury Gilt 2032 or for Capricor Therapeutics; each threshold is stated against a measurement rule rather than against a quoted level.

No crypto asset was admitted, because the only protocol publisher index read in this run carries no dated mainnet activation announcement inside any candidate window.

This is a bounded examined set and not a global or ranked screen. It states dated repricing scenarios and their evidence only; it is not investment advice, and it states no target level for any instrument.
