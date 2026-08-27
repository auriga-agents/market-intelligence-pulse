# Security-risk screening, 2026-08-26

## Scope and result

This screen ranks one dated, multi-class universe on a single measure of recent price turbulence and assigns the three highest-ranked instruments to slots 1, 2 and 3. It is not a recommendation and it carries no price target; the direction of the risk is two-sided in every slot.

The screened population is fixed before any ranking is computed. {{claim:screening:claim.f.population}}

The equity leg is bounded to a dated index membership snapshot rather than to the whole listed universe. {{claim:screening:claim.f.equity-leg}}

The government bond leg is built from the official par yield curve and ranks far below the top of the list. {{claim:screening:claim.f.bond-leg}}

One metric is applied identically to all three asset classes, which is what makes this one screen rather than three. {{claim:screening:claim.f.method}}

## Slot assignment

Table 1 lists the three selections with their identifiers, asset class, direction, event interval and admitting driver; every one of them was admitted on a structural driver, an extreme in recent realised volatility.

| Slot | Canonical identifier | Asset class | Direction | Event interval (UTC) | Metric at anchor | Percentile | Driver |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | crypto:id:apr | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.299275 | 100.000000 | Structural: 30-bucket realised volatility at the top of the ranked universe |
| 2 | crypto:id:hft | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.216214 | 99.459459 | Structural: second-highest 30-bucket realised volatility |
| 3 | crypto:id:bico | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.162257 | 98.918919 | Structural: third-highest 30-bucket realised volatility |

Table 1. The three assigned slots, their instruments and the driver that admitted each, as of the selection instant 2026-08-26T23:59:59Z.

The first slot sits at the very top of the ranked universe. {{claim:screening:claim.q.percentile.apr}}

The second slot follows immediately behind it. {{claim:screening:claim.q.percentile.hft}}

The third slot completes the assignment and is still inside the top five percent. {{claim:screening:claim.q.percentile.bico}}

Each selection is a probability statement about an interval that has not started at the selection instant, and slot 1 is stated here in full. {{claim:screening:claim.fc.apr}}

Slot 2 carries the same probability and the same interval. {{claim:screening:claim.fc.hft}}

Slot 3 carries the same probability and the same interval. {{claim:screening:claim.fc.bico}}

The level that anchors the volatility feature is stated with its own as-of instant and is not the reference close. {{claim:screening:claim.q.close.apr}}

The reference close belongs to the future and is named as such. {{claim:screening:claim.f.reference-close}}

## Calibration

The issued probability is not the model's raw output. It is the frequency with which comparably ranked cases actually resolved positive in a five-year resolved history, and that history is scored against its own climatology.

The corpus scores better than the climatology it is measured against. {{claim:screening:claim.q.brier}}

The climatology it must beat is computed over the same outcomes. {{claim:screening:claim.q.bench}}

The unconditional frequency of a strong move in that corpus is low. {{claim:screening:claim.q.baserate}}

The reliability band supplies the issued probability. {{claim:screening:claim.q.binfreq}}

The band's frequency is stated with an interval, and its lower bound is the conservative reading. {{claim:screening:claim.q.wlo}}

Its upper bound closes the interval. {{claim:screening:claim.q.whi}}

The ratio of the issued probability to the unconditional frequency is what the minimum lift constrains. {{claim:screening:claim.i.lift}}

Table 2 records the observation-stride sweep that was run before the reported cell was fixed, so that the choice of grid can be inspected rather than trusted.

| Stride (buckets) | Resolved cases | Brier score | Climatology benchmark | Margin |
| --- | --- | --- | --- | --- |
| 200 | 790 | 0.052663 | 0.059285 | +0.006622 |
| 240 | 653 | 0.046553 | 0.050726 | +0.004172 |
| 280 | 574 | 0.039163 | 0.041657 | +0.002494 |
| 320 | 492 | 0.032580 | 0.031463 | -0.001117 |
| 365 | 439 | 0.039711 | 0.043483 | +0.003772 |
| 420 | 369 | 0.038243 | 0.038998 | +0.000755 |
| 480 | 334 | 0.050245 | 0.050988 | +0.000743 |

Table 2. Benchmark-minus-score margin by observation stride over the same panel and calibration window, with the 480-bucket cell the one declared.

The sweep is disclosed in full because a favourable cell chosen after the fact would not be evidence of skill. {{claim:screening:claim.f.sweep}}

## Rejections

Table 3 records the nearest rejections, which is the part of a screen that can be reviewed for selection bias.

| Place | Instrument | Asset class | Metric at anchor | Ground for rejection |
| --- | --- | --- | --- | --- |
| 4 | COTI-USD | crypto | 0.151468 | Below the third selection on the single sort; only three slots exist |
| 5 | NBIS | stock | 0.105587 | Below the third selection on the single sort |
| 6 | SNDK | stock | 0.088758 | Below the third selection on the single sort |
| 7 | KAITO-USD | crypto | 0.085966 | Below the third selection on the single sort |
| 8 | USELESS-USD | crypto | 0.084656 | Below the third selection on the single sort |
| 9 | TROLL-USD | crypto | 0.081472 | Below the third selection on the single sort |

Table 3. The six nearest rejections and the ground on which each was rejected, as of the selection instant.

No near miss was rejected on any ground outside the single descending sort. {{claim:screening:claim.f.nearmiss}}

## Counter-evidence

The first slot rests on the shortest history and the thinnest book of the three. {{claim:screening:claim.ce.apr}}

The model does not separate the first two places and is over-confident at the top of its range. {{claim:screening:claim.ce.hft}}

The third slot is close to the first rejection. {{claim:screening:claim.ce.bico}}

## Selection systematics

The systematics are stated once, in method-only terms, so that a downstream analysis can carry them to a public reader unchanged in substance. {{claim:screening:claim.i.systematics}}
