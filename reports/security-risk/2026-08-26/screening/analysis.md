# Security-risk screening - 2026-08-26

## Verdict

The screen selects three crypto assets - APR-USD in slot 1, HFT-USD in slot 2 and BICO-USD in slot 3 - and issues each a two-sided repricing probability of 0.186047 over the event window 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z, where a strong repricing means an absolute move of at least 15 percent of the reference close at any of the five daily closes in that window. That probability carries a 95 percent Wilson interval of 0.097418 to 0.326170 against a calibration base rate of 0.055851, a lift of 3.3311. {{claim:screening:claim.summary}}

Table 1 sets out the three slot assignments with their metric, percentile and issued probability.

| Slot | Instrument | Asset class | Direction | Event window | sigma30 | Percentile | Probability |
| ---: | --- | --- | --- | --- | ---: | ---: | ---: |
| 1 | APR (APR-USD) on Coinbase Exchange | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.299275 | 99.470899 | 0.186047 |
| 2 | Hashflow (HFT-USD) on Coinbase Exchange | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.216214 | 98.941799 | 0.186047 |
| 3 | Biconomy (BICO-USD) on Coinbase Exchange | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.162257 | 98.412698 | 0.186047 |

Table 1. Slot assignments at the selection instant 2026-08-26T23:59:59Z. The event window is identical for all three slots and the issued probability is the same reliability-band frequency in each case.

Slot 1 is APR-USD at sigma30 0.299275 and percentile 99.470899, slot 2 is HFT-USD at sigma30 0.216214 and percentile 98.941799, and slot 3 is BICO-USD at sigma30 0.162257 and percentile 98.412698; all three are crypto assets quoted in USD and all three carry a two-sided direction over the event window 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z. {{claim:screening:claim.f.slots}}

## Population and universe

The screened population is 189 ranked instruments across three asset classes. The crypto leg starts from 836 Coinbase Exchange products, of which 392 are USD-quoted, online and unrestricted, 387 remain after removing five USD-pegged, wrapped or liquid-staked ids, 339 hold all 200 consecutive daily buckets ending at the anchor bucket and 81 also clear a trailing 30-bucket median turnover of 250000 USD. The equity leg is the 102-member Nasdaq-100 listing effective Aug 26, 2026, of which 100 hold at least 200 daily sessions ending at the anchor session. The bond leg is the eight nominal tenors of the Daily Treasury Par Yield Curve Rates. {{claim:screening:claim.population}}

The anchor bucket is 2026-08-25, the last daily bucket complete in all three legs at the selection instant 2026-08-26T23:59:59Z; the crypto leg binds it because its 2026-08-26 bucket does not complete until 2026-08-27T00:00:00Z. The reference close is the close of the 2026-08-27 bucket, which completes at 2026-08-28T00:00:00Z and is therefore not observable at the selection instant. {{claim:screening:claim.anchor}}

## Method

Every instrument is ranked by sigma30, the Bessel-corrected sample standard deviation of its 30 most recent daily logarithmic closing returns ending at the anchor bucket 2026-08-25, in one descending sort across all three asset classes; ranks 1, 2 and 3 take slots 1, 2 and 3. A repricing counts as realised when the absolute percentage move of a daily close against the reference close - the close of the bucket completing at 2026-08-28T00:00:00Z - reaches 15 percent at any of the five daily closes in the event window. {{claim:screening:claim.method}}

The declared calibration corpus holds 376 resolved cases drawn from a 118-instrument panel of 19 crypto pairs, 91 Nasdaq-100 equities and 8 Treasury tenors, each with a history starting on or before 2021-07-15 and at least 1200 observations. Every case resolves inside the calibration window 2021-08-26T00:00:00Z to 2026-08-26T00:00:00Z, the earliest on 2021-08-30 and the latest on 2026-08-21, and 21 of the 376 realised the outcome. {{claim:screening:claim.corpus}}

The Brier score of the declared 376-case corpus is 0.050017. {{claim:screening:claim.q.brier}}

The benchmark Brier score, the climatology of the declared base rate over the same 376 outcomes, is 0.052732. The method is therefore admitted: 0.050017 beats 0.052732 by 0.002715 on the same 376 outcomes. {{claim:screening:claim.q.bench}}

The calibration base rate, the outcome mean of the declared 376-case corpus, is 0.055851. {{claim:screening:claim.q.baserate}}

The stride sweep behind that corpus is set out in Table 4, and the reliability-band grid that fixes the issued probability is set out in Table 2.

The observation-grid stride was swept over the pre-registered set 200, 240, 280, 320, 365, 420 and 480 buckets, giving benchmark-minus-Brier margins of +0.010599, +0.010186, +0.007719, +0.003095, +0.002717, +0.002715 and +0.003656. All seven cells are positive, and the pre-registered declaration rule takes the positive cell with the smallest margin, which is stride 420 at 376 cases and a margin of +0.002715. {{claim:screening:claim.f.sweep}}

| Stride (buckets) | Cases | Brier | Benchmark Brier | Margin |
| ---: | ---: | ---: | ---: | ---: |
| 200 | 796 | 0.053722 | 0.064321 | +0.010599 |
| 240 | 666 | 0.060527 | 0.070713 | +0.010186 |
| 280 | 577 | 0.055303 | 0.063022 | +0.007719 |
| 320 | 490 | 0.059716 | 0.062811 | +0.003095 |
| 365 | 442 | 0.056619 | 0.059335 | +0.002717 |
| 420 | 376 | 0.050017 | 0.052732 | +0.002715 |
| 480 | 342 | 0.053977 | 0.057633 | +0.003656 |

Table 4. Observation-grid stride sweep over the pre-registered stride set. The declared cell is stride 420, the positive cell with the smallest margin.

## The issued probability

The issued probability is the realised frequency of a reliability band, and the band threshold is taken from a grid of 0.05-spaced values 0.05, 0.10, 0.15, 0.20, 0.25, 0.30, 0.35, 0.40, 0.45, 0.50, 0.55 and 0.60 that was fixed before any score was read: the governing threshold is the highest grid value whose band still holds at least 30 resolved cases. Over the declared 376-case corpus those twelve grid bands hold 126, 68, 43, 28, 18, 14, 11, 6, 2, 1, 1 and 1 cases, so the grid value 0.20 already fails the 30-case floor with 28 cases and every higher grid value fails it as well. The highest eligible grid value is therefore 0.15, whose band holds 43 cases of which 8 realised the outcome. {{claim:screening:claim.f.band}}

| Grid threshold | Cases in band | Realised outcomes | Band frequency | Eligible at the 30-case floor |
| ---: | ---: | ---: | ---: | --- |
| 0.05 | 126 | 15 | 0.119048 | yes |
| 0.10 | 68 | 11 | 0.161765 | yes |
| 0.15 | 43 | 8 | 0.186047 | yes (governing) |
| 0.20 | 28 | 7 | 0.250000 | no |
| 0.25 | 18 | 5 | 0.277778 | no |
| 0.30 | 14 | 4 | 0.285714 | no |
| 0.35 | 11 | 3 | 0.272727 | no |
| 0.40 | 6 | 1 | 0.166667 | no |
| 0.45 | 2 | 0 | 0.000000 | no |
| 0.50 | 1 | 0 | 0.000000 | no |
| 0.55 | 1 | 0 | 0.000000 | no |
| 0.60 | 1 | 0 | 0.000000 | no |

Table 2. The pre-registered 0.05-spaced reliability-band grid over the declared 376-case corpus. Eligibility is the 30-case floor; the governing threshold is the highest eligible grid value, 0.15.

The realised frequency of the governing reliability band, 8 outcomes in 43 cases, is 0.186047. {{claim:screening:claim.q.bandfreq}}

The lower bound of the two-sided 95 percent Wilson interval on the band frequency is 0.097418. {{claim:screening:claim.q.wlo}}

The upper bound of the two-sided 95 percent Wilson interval on the band frequency is 0.326170. {{claim:screening:claim.q.whi}}

Dividing the issued band frequency 0.186047 by the calibration base rate 0.055851 gives a lift of 3.3311 over the base rate, above the declared minimum lift of 2.00. {{claim:screening:claim.f.lift}}

## Slot 1: APR-USD

Slot 1: APR-USD carries a probability of 0.186047 of an absolute move of at least 15 percent against the reference close at some daily close in the window 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z, two-sided, with a 95 percent Wilson interval of 0.097418 to 0.326170 against a base rate of 0.055851. {{claim:screening:claim.fc.apr}}

sigma30 of APR-USD at the anchor bucket 2026-08-25 is 0.299275. {{claim:screening:claim.q.sigma.apr}}

APR-USD stands at percentile 99.470899 of the 189-instrument ranked universe. {{claim:screening:claim.q.pct.apr}}

The anchor-bucket close of APR-USD on 2026-08-25 is 0.2302 USD. That close is the last observation of the 30 daily logarithmic returns behind the metric; it is not the reference close against which the outcome is measured. {{claim:screening:claim.q.close.apr}}

The trailing 30-bucket median turnover of APR-USD at the anchor bucket 2026-08-25 is 260560.24 USD. {{claim:screening:claim.q.turn.apr}}

APR-USD holds only 308 daily buckets from its first bucket on 2025-10-23, so it is outside the 118-instrument calibration panel, which requires a history starting on or before 2021-07-15 and at least 1200 observations. Its rank therefore rests on a metric measured over a short listing history, and its trailing 30-bucket median turnover of 260560.24 USD clears the 250000 USD liquidity floor by only 4.2 percent, the thinnest margin of the three selections. {{claim:screening:claim.ce.apr}}

## Slot 2: HFT-USD

Slot 2: HFT-USD carries a probability of 0.186047 of an absolute move of at least 15 percent against the reference close at some daily close in the window 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z, two-sided, with a 95 percent Wilson interval of 0.097418 to 0.326170 against a base rate of 0.055851. {{claim:screening:claim.fc.hft}}

sigma30 of HFT-USD at the anchor bucket 2026-08-25 is 0.216214. {{claim:screening:claim.q.sigma.hft}}

HFT-USD stands at percentile 98.941799 of the 189-instrument ranked universe. {{claim:screening:claim.q.pct.hft}}

The anchor-bucket close of HFT-USD on 2026-08-25 is 0.00593 USD. That close is the last observation of the 30 daily logarithmic returns behind the metric; it is not the reference close against which the outcome is measured. {{claim:screening:claim.q.close.hft}}

The trailing 30-bucket median turnover of HFT-USD at the anchor bucket 2026-08-25 is 463003.87 USD. {{claim:screening:claim.q.turn.hft}}

HFT-USD is a direction-free volatility selection: an elevated sigma30 of 0.216214 can decay without any repricing at all, and 35 of the 43 cases in the governing reliability band did not realise the outcome. Its trailing 30-bucket median turnover of 463003.87 USD is the second thinnest of the three and roughly a quarter of the third selection's. {{claim:screening:claim.ce.hft}}

## Slot 3: BICO-USD

Slot 3: BICO-USD carries a probability of 0.186047 of an absolute move of at least 15 percent against the reference close at some daily close in the window 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z, two-sided, with a 95 percent Wilson interval of 0.097418 to 0.326170 against a base rate of 0.055851. {{claim:screening:claim.fc.bico}}

sigma30 of BICO-USD at the anchor bucket 2026-08-25 is 0.162257. {{claim:screening:claim.q.sigma.bico}}

BICO-USD stands at percentile 98.412698 of the 189-instrument ranked universe. {{claim:screening:claim.q.pct.bico}}

The anchor-bucket close of BICO-USD on 2026-08-25 is 0.019697 USD. That close is the last observation of the 30 daily logarithmic returns behind the metric; it is not the reference close against which the outcome is measured. {{claim:screening:claim.q.close.bico}}

The trailing 30-bucket median turnover of BICO-USD at the anchor bucket 2026-08-25 is 1867149.48 USD. {{claim:screening:claim.q.turn.bico}}

BICO-USD carries the lowest sigma30 of the three selections at 0.162257 and the highest turnover at 1867149.48 USD, and it sits only 0.010789 of sigma30 above the first rejected candidate COTI-USD at 0.151468. Because all three slots are issued the same band frequency of 0.186047, the issued probability does not discriminate between the slots and in particular does not assert that BICO-USD is as likely to reprice as APR-USD. {{claim:screening:claim.ce.bico}}

## What was rejected

Table 3 records places 4 to 9 of the same descending sort, the near misses that the three-slot cap excluded.

The instruments immediately below the three selections in the single descending sigma30 sort are COTI-USD at 0.151468 in place 4, NBIS at 0.105587 in place 5, SNDK at 0.088758 in place 6, KAITO-USD at 0.085966 in place 7, USELESS-USD at 0.084656 in place 8 and TROLL-USD at 0.081472 in place 9. Places 4 to 9 are rejected purely on rank: the screen admits exactly three slots and these carry a strictly lower metric than BICO-USD at 0.162257. {{claim:screening:claim.f.nearmiss}}

| Place | Instrument | Asset class | sigma30 |
| ---: | --- | --- | ---: |
| 4 | COTI-USD | crypto | 0.151468 |
| 5 | NBIS | stock | 0.105587 |
| 6 | SNDK | stock | 0.088758 |
| 7 | KAITO-USD | crypto | 0.085966 |
| 8 | USELESS-USD | crypto | 0.084656 |
| 9 | TROLL-USD | crypto | 0.081472 |

Table 3. Near misses: places 4 to 9 of the single descending sigma30 sort at the anchor bucket 2026-08-25.

The best-placed equity is NBIS at 0.105587 in place 5 of 189, followed by SNDK at 0.088758 in place 6; no Nasdaq-100 member reaches the top three, and the highest-ranked equity sits 0.056670 of sigma30 below the third selection BICO-USD at 0.162257. {{claim:screening:claim.f.equity}}

Table 5 gives the whole bond leg, which is monotone in maturity and finishes last in the universe.

Par-bond volatility is monotone increasing in maturity across the eight nominal tenors, from 0.000291 at 1 year to 0.006739 at 30 years. The best-placed bond is therefore the 30-year par bond at 0.006739 in place 182 of 189, and the 1-year par bond at 0.000291 is the lowest-ranked instrument in the whole universe at place 189. No government bond comes close to the 95th-percentile cut. {{claim:screening:claim.f.bond}}

| Tenor | sigma30 | Place of 189 |
| --- | ---: | ---: |
| 30 years | 0.006739 | 182 |
| 20 years | 0.005545 | 183 |
| 10 years | 0.003550 | 184 |
| 7 years | 0.002649 | 185 |
| 5 years | 0.001900 | 186 |
| 3 years | 0.001136 | 187 |
| 2 years | 0.000787 | 188 |
| 1 year | 0.000291 | 189 |

Table 5. The eight nominal Treasury par-bond tenors, their sigma30 at the anchor session 2026-08-25 and their place in the 189-instrument sort.

## Uncertainty and counter-evidence

The governing reliability band holds 43 of the 376 corpus cases with 8 realised outcomes, so the two-sided 95 percent Wilson interval runs from 0.097418 to 0.326170, a factor of 3.35 from end to end. At the lower bound the lift over the calibration base rate of 0.055851 is 1.7443, which is below the declared minimum lift of 2.00: the point estimate clears the bar but the interval does not exclude a probability that would fail it. The declared Brier score of 0.050017 beats its benchmark of 0.052732 by only 0.002715, so the calibrated skill of this method is real but small. {{claim:screening:claim.ce.shared}}

## Selection systematics

The screen ranks a 189-instrument universe spanning crypto pairs quoted in USD on one exchange, the members of a large-cap equity index, and the nominal tenors of a sovereign par yield curve, by one metric: the standard deviation of the last thirty daily logarithmic closing returns before a common anchor date. One descending sort decides all three slots, and only instruments at or above the 95th percentile of that sort are eligible. Each selection must also clear a minimum lift of 2.00 over the base rate at which the universe reprices. The probability attached to a selection is not a model output but the frequency with which comparable past cases actually repriced: past cases are grouped into a reliability band whose threshold is the highest value of a grid fixed in advance that still holds at least thirty resolved cases, and the band's realised frequency is issued with its 95 percent confidence interval. The method is admitted only where it beats its own climatology on a five-year record of resolved cases. Admissible drivers are a scheduled event with a known date, a structural condition such as an extreme in volatility, positioning or liquidity, a disclosed idiosyncratic condition, or a documented dislocation from a stated fundamental anchor; the driver behind all three of these selections is a structural one, an extreme in realised volatility combined with a minimum traded turnover. {{claim:screening:claim.f.systematics}}

This screen is a measurement of repricing probability, not advice. Nothing here is a recommendation to buy or sell any instrument, and no price target is stated or implied.
