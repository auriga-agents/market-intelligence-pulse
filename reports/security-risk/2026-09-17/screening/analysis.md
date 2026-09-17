# Three dated repricing risks into early November 2026: Micron, a 2032 gilt and ether

Qualitative repricing-risk screening: this screen states evidence-based, dated scenarios and contains no calibrated probability estimates. Micron Technology's ordinary shares (Nasdaq: MU, quoted in USD) carry a two-sided repricing risk of at least 8% over 2026-09-18T00:00:00Z to 2026-10-03T00:00:00Z, because the issuer has fixed its fiscal fourth quarter earnings conference call for Wednesday, 30 September 2026 at 2:30 p.m. Mountain time, concentrating the quarter's undisclosed company-specific information into a single dated session inside that horizon. {{claim:screening:c-thesis-mu}}

The 4⅝% Treasury Gilt 2032 (ISIN GB00BWGDRG14, quoted in GBP) carries a two-sided repricing risk of at least 2% in clean price per £100 nominal over 2026-09-18T00:00:00Z to 2026-11-06T00:00:00Z, because a dated auction on 22 September 2026 adds £4,750 million nominal to an issue that will stand at £10,062.5 million nominal outstanding afterwards, and the Bank of England's next Bank Rate announcement falls on 5 November 2026, inside the same horizon. {{claim:screening:c-thesis-gilt}}

Ether (quoted in USD) carries a two-sided repricing risk of at least 12% over 2026-09-18T00:00:00Z to 2026-10-30T00:00:00Z, because the Glamsterdam upgrade is in public pre-testnet testing with disclosed breaking changes for wallets, indexers and gas estimators, and the Federal Open Market Committee's regularly scheduled meeting of 27-28 October 2026 falls inside the same horizon. {{claim:screening:c-thesis-eth}}

## Screened population and method

The screen examined 5 candidates, each reached from a primary-official publisher artifact retrieved on 2026-09-17: two issuer investor-relations newsrooms, two UK Debt Management Office auction notices and one Ethereum Foundation protocol announcement, with the Bank of England and Federal Reserve calendars supplying the dated policy events. That is the actual population; no provider universe, index or watchlist was screened behind it, and no claim of global or exhaustive coverage is made. {{claim:screening:c-population}}

The selection systematics are method mip.security-screening.qualitative-driver-screen, version 1.0.0: admit a candidate only where a primary-official artifact with its own publication date states a repricing driver dated inside the candidate's window or disclosed before it; pin identity to a canonical identifier taken from that artifact; read the same artifact for opposing evidence; and keep at most one instrument per eligible asset class, so that the three results span one equity, one government bond and one crypto asset, with every further qualifying candidate recorded as a near miss. Admissible driver classes are a scheduled event with a known date, a structural condition, a disclosed idiosyncratic condition, and a documented dislocation against a stated fundamental anchor. Eligible asset classes are equities on any venue, government and corporate bonds, and crypto assets. None of this is a recommendation to buy or sell, and no price target is stated. {{claim:screening:c-method}}

The three selections, their metrics and their strong-move thresholds are set out in Table 1.

Table 1: Selected instruments, dated horizons and strong-move thresholds.
| Instrument | Asset class | Quote currency | Event window (UTC) | Direction | Repricing metric | Strong move |
| --- | --- | --- | --- | --- | --- | --- |
| Micron Technology, Inc. ordinary shares (NASDAQ: MU) | stock | USD | 2026-09-18T00:00:00Z to 2026-10-03T00:00:00Z | two-sided | Official Nasdaq closing price | 8% |
| 4⅝% Treasury Gilt 2032 (ISIN GB00BWGDRG14) | bond | GBP | 2026-09-18T00:00:00Z to 2026-11-06T00:00:00Z | two-sided | Clean price per £100 nominal | 2% |
| Ether (asset id ethereum) | crypto | USD | 2026-09-18T00:00:00Z to 2026-10-30T00:00:00Z | two-sided | US dollar spot price | 12% |

## The dated drivers

Micron Technology, Inc. announced that it will hold its fiscal fourth quarter earnings conference call on Wednesday, 30 September 2026, at 2:30 p.m. Mountain time; the announcement is an issuer press release of 26 August 2026. {{claim:screening:c-mu-event}}

The UK Debt Management Office will auction the 4⅝% Treasury Gilt 2032, ISIN GB00BWGDRG14, on Tuesday 22 September 2026, with issue and settlement on Wednesday 23 September 2026, and the auction is eligible for a post auction option facility of a further 25% of the nominal amount allocated. {{claim:screening:c-gilt-auction}}

The nominal amount offered at that auction is 4750, in millions of pounds nominal, as printed in the debt office's press notice of 15 September 2026. {{claim:screening:c-gilt-auction-size}}

Nominal outstanding of the gilt after the auction is 10062.5, in millions of pounds nominal, from the same notice. {{claim:screening:c-gilt-outstanding}}

The Bank of England lists Thursday 5 November 2026 among its confirmed 2026 Monetary Policy Committee announcement dates and names it as the next due Bank Rate decision. {{claim:screening:c-boe-next-decision}}

Bank Rate currently stands at 3.75%, as stated on the same Bank of England page, retrieved on 2026-09-17. {{claim:screening:c-boe-bank-rate}}

In a protocol announcement of 17 August 2026 the Ethereum Foundation introduced the Platåberget testnet as Glamsterdam's early testing ground and stated that the upgrade comes with breaking changes for application developers, with any tool relying on a hardcapped maximum gas limit, such as wallets, indexers and gas estimators, needing to be updated. {{claim:screening:c-eth-upgrade}}

The Federal Reserve lists October 27-28 as a regularly scheduled 2026 Federal Open Market Committee meeting. {{claim:screening:c-fomc-october}}

The retrieved primary-official values behind these drivers, each with the artifact date it was printed on, are listed in Table 2.

Table 2: Retrieved primary-official values, as printed.
| Value | Denomination | Artifact date | What it measures |
| --- | --- | --- | --- |
| 4750 | millions of pounds nominal | 15 September 2026 | Nominal offered at the 4⅝% Treasury Gilt 2032 auction of 22 September 2026 |
| 10062.5 | millions of pounds nominal | 15 September 2026 | Nominal outstanding of that gilt after the auction |
| 99.466 | pounds per £100 nominal | 10 September 2026 | Rounded average accepted price at the Treasury Gilt 2030 auction |
| 3.24 | times covered | 10 September 2026 | Cover at that same auction |
| 0.3 | basis points | 10 September 2026 | Tail at that same auction |
| 3.75 | per cent | retrieved 2026-09-17 | Bank Rate stated as current by the Bank of England |

## Opposing evidence

The Micron announcement carries only the date, time and webcast arrangements of the call; it states no financial results, no guidance and no preliminary figures, so nothing in it supports any expectation about the direction or the size of the reaction. {{claim:screening:c-mu-announcement-scope}}

The comparable gilt auction of the preceding week settled at a rounded average accepted price of 99.466, in pounds per £100 nominal, on 10 September 2026. {{claim:screening:c-gilt2030-price}}

Cover at that auction was 3.24 times. {{claim:screening:c-gilt2030-cover}}

The tail at that auction was 0.3 basis points, which together with the cover indicates orderly demand and argues against assuming a disorderly supply outcome for the 2032 issue. {{claim:screening:c-gilt2030-tail}}

The Ethereum Foundation announcement itself scopes Platåberget as running for a few months before Glamsterdam goes live on the longer-lived testnets Sepolia and Hoodi, and announces no mainnet activation slot, so no protocol activation event lands inside the stated horizon. {{claim:screening:c-eth-no-mainnet-date}}

The October meeting stands on the Federal Reserve's published 2026 calendar alongside the other regularly scheduled meetings of the year, so its date is known well in advance and is not itself new information. {{claim:screening:c-fomc-known-in-advance}}

## Near misses and exclusions

NIKE, Inc. cleared the driver bar and was not selected: it plans to release its first quarter fiscal 2027 financial results on Thursday, 1 October 2026 at approximately 1:15 p.m. Pacific time, with a management conference call at 2:00 p.m. Pacific time, which is the same scheduled-earnings driver class in the same asset class as the equity selection, and the one-instrument-per-asset-class rule admits only one of the two. {{claim:screening:c-nike-near-miss}}

The Treasury Gilt 2030 auctioned on 10 September 2026, ISIN GB00BWBR1P52, was examined and excluded on the same rule and because its own dated auction event had already completed before the selection instant; its result notice is used here as opposing evidence rather than as a selection.

## Gaps

No per-date official price level was retrieved for any selected instrument, so this screen publishes no current market level and no reference close; the thresholds are stated against reference levels the screen does not itself assert. In the 10 September 2026 result notice the coupon fraction of the Treasury Gilt 2030 did not survive text extraction as a fraction glyph, so that gilt is identified here by its ISIN alone. For the Glamsterdam upgrade no mainnet activation date was found in the protocol announcement index as retrieved, and none is implied here.

## As of

This screening was asserted as of 2026-09-17T22:08:00Z, over the reporting window 2026-09-17T00:00:00Z to 2026-09-18T00:00:00Z. Every value above carries the artifact date it was printed on.
