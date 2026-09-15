# Qualitative repricing-risk screening - 2026-09-15

This is a qualitative repricing-risk screening for the session of 15 September 2026, and it carries no calibrated probability estimates for its scenarios; the method admits an instrument only on an identifiable, citable repricing driver, states one two-sided scenario per instrument over an explicit half-open UTC window with a single absolute percentage-move threshold, records counter-evidence and rejections, and computes no numeric scoring statistic of any kind. {{claim:screening:c-method}}

Nothing below is a recommendation to buy or sell, no price target is presented as an expectation, and the ordering of the three instruments carries no meaning.

Micron Technology, Inc. (Nasdaq: MU) faces its fiscal fourth quarter results release on 30 September 2026, and the scenario carried here is two-sided over a short-term horizon: an absolute move of 8% or more in the Nasdaq official closing price between the last close before the release and the first close after it, measured from 30 September 2026 20:00 UTC to 2 October 2026 00:00 UTC. {{claim:screening:c-mu-thesis}}

The 4-7/8% Treasury Gilt 2036 (ISIN GB00BWBR1N39) faces the Bank of England's Bank Rate announcement on 17 September 2026, and the scenario carried here is two-sided over a short-term horizon: an absolute clean-price move of 3% or more between the London close of 16 September 2026 and the London close of 30 September 2026, so that the decision, the accompanying minutes and month-end all fall inside the window rather than across its edge. {{claim:screening:c-gilt-thesis}}

LayerZero (ZRO) faces a scheduled cliff unlock recorded for 19 September 2026 at 19:04 UTC, and the scenario carried here is two-sided over a short-term horizon: an absolute move of 20% or more in the USD price between the completed UTC daily close of 18 September 2026 and the completed UTC daily close of 26 September 2026, covering both the release instant and the week in which the supply is absorbed. {{claim:screening:c-zro-thesis}}

## Evidence for Micron Technology, Inc.

- An issuer notice dated 26 August 2026 states that Micron will hold its fiscal fourth quarter earnings conference call on Wednesday 30 September 2026 at 2:30 p.m. Mountain time. {{claim:screening:c-mu-earnings}}
- A report dated 23 April 2026 records MU rising 8.5% intraday on 22 April 2026 to a 52-week high of 491.98 US dollars, which places an 8% close-to-close threshold inside the demonstrated behaviour of this name. {{claim:screening:c-mu-move-apr}}
- Against the scenario, that issuer notice is procedural only and pre-announces nothing about the result itself. {{claim:screening:c-mu-notice-scope}}
- Against the scenario, the magnitude evidence is stale, because the one available move observation predates the event window by five months and no current volatility or positioning measure was obtained. {{claim:screening:c-mu-stale-evidence}}

## Evidence for 4-7/8% Treasury Gilt 2036

- A UK Debt Management Office press notice dated 11 August 2026 identifies the line as ISIN GB00BWBR1N39, maturing 31 July 2036 at par and auctioned on 18 August 2026. {{claim:screening:c-gilt-identity}}
- The Bank of England lists Thursday 17 September 2026 as a confirmed Monetary Policy Committee announcement date, with the decision published at midday London time. {{claim:screening:c-boe-date}}
- The decision is taken from a standing Bank Rate of 3.75%. {{claim:screening:c-boe-rate}}
- Against the scenario, the line had 32,833.0 million pounds nominal outstanding after that auction, with tranches fungible with previous issues. {{claim:screening:c-gilt-outstanding}}
- Against the scenario, depth of that order argues against a disorderly clean-price move inside a single fortnight. {{claim:screening:c-gilt-liquidity}}
- Against the scenario, the catalyst is fully anticipated, since the announcement date was published well in advance and the policy rate going in is already known. {{claim:screening:c-gilt-anticipated}}

## Evidence for LayerZero

- A cliff unlock is recorded for 19 September 2026 at 19:04 UTC, valued at about 24.43 million US dollars and released to core contributors and strategic partners. {{claim:screening:c-zro-unlock}}
- That release equals 6.69% of the asset's float on the tracker's own statement at retrieval. {{claim:screening:c-zro-float}}
- Against the scenario, the LayerZero Foundation repurchased 50 million tokens from early investors, leaving the strategic-partner overhang smaller than the raw vesting schedule implies. {{claim:screening:c-zro-buyback}}
- Against the scenario, independent trackers disagree on both the size and the date of the release, so the supply event is unsettled at its source. {{claim:screening:c-zro-conflict}}

## The three selections

Table 1 restates the three selections with their drivers, windows, metrics and thresholds, and every value in it is carried by the claims cited above.

Table 1: Selected instruments, two-sided scenarios and thresholds.

| Instrument | Asset class | Driver and date | Event window (UTC) | Metric | Absolute threshold |
| --- | --- | --- | --- | --- | --- |
| Micron Technology, Inc. (Nasdaq: MU) | Equity | Fiscal fourth quarter results call, 30 September 2026 | 2026-09-30 20:00 to 2026-10-02 00:00 | Close-to-close change in the Nasdaq official closing price across the release | 8% |
| 4-7/8% Treasury Gilt 2036 (GB00BWBR1N39) | Government bond | Bank of England Bank Rate announcement, 17 September 2026 | 2026-09-16 16:00 to 2026-10-01 00:00 | Change in clean price between the London closes of 16 and 30 September 2026 | 3% |
| LayerZero (ZRO) | Crypto asset | Cliff unlock recorded for 19 September 2026 19:04 UTC | 2026-09-19 00:00 to 2026-09-27 00:00 | Change in USD price between the completed UTC daily closes of 18 and 26 September 2026 | 20% |

## Population, method and macro backdrop

- The screened population is a bounded set of six named instruments across equities, government bonds and crypto assets, surfaced by this session's own retrieval of primary, official and protocol-level event documentation, of which three were selected and three excluded under the stated rules, with no global or exhaustive sweep claimed. {{claim:screening:c-population}}
- The Federal Reserve Board's calendar lists the FOMC meeting as a two-day meeting on 15-16 September 2026, with the press conference on 16 September. {{claim:screening:c-fomc}}

Those sources were the Federal Reserve calendar, the Bank of England MPC calendar, UK Debt Management Office auction press notices, an issuer investor-relations notice and published token-unlock trackers, so the population is provider-limited rather than a market-wide feed.

Instruments are admitted only on an identifiable, citable repricing driver of one of four classes: a scheduled event with a known date, a structural supply or positioning condition, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor.

The meeting date above is background rather than an anchor for any threshold or scenario, and no market-implied estimate for that meeting is reported anywhere in this product.

## What was rejected

A screen that reports only its winners cannot be reviewed for selection bias, so the near misses are named in Table 2 together with the rule each of them failed.

Table 2: Examined instruments not carried forward, with exclusion reasons.

| Instrument | Asset class | Why it was examined | Rule failed |
| --- | --- | --- | --- |
| 4-5/8% Treasury Gilt 2030 (GB00BWBR1P52) | Government bond | A debt-office press notice identifies the line and its 10 September 2026 auction, and it shares the 17 September Bank Rate catalyst | Duplicate exposure to an already-selected driver: the larger, fungible 2036 benchmark was retained instead |
| A 2055 conventional gilt line | Government bond | Surfaced in this session's retrieval as the longest-duration candidate on the same policy catalyst | No debt-office or official document establishing its identifier was retrieved within the lease |
| BR | Crypto asset | A weekly digest names its release for the same week as smaller in dollars than LayerZero's but far larger against float | Supported only by a single aggregator print, with no protocol-published schedule retrieved |

- A Debt Management Office press notice dated 3 September 2026 identifies 4-5/8% Treasury Gilt 2030 as ISIN GB00BWBR1P52, auctioned on 10 September 2026 with 5,000.0 million pounds nominal outstanding afterwards, which makes it a genuine near miss on the same Bank Rate catalyst rather than a weak candidate. {{claim:screening:c-gilt2030-nearmiss}}
- A weekly unlock digest dated 14 September 2026 names BR, whose scheduled release for the same week is smaller in dollar terms than LayerZero's but far larger relative to its float, and it was excluded on source quality rather than on plausibility. {{claim:screening:c-br-nearmiss}}

## Limits of this screen

No current price level is asserted anywhere in this product, because no official closing price for MU, no clean price for the gilt and no exchange reference rate for ZRO was retrieved with its own as-of instant within the lease, so every threshold is expressed purely as a percentage move.

The LayerZero unlock rests on third-party trackers rather than on a protocol-published document, and their disagreement is reported rather than resolved. These limits are recorded as explicit gaps alongside this report.
