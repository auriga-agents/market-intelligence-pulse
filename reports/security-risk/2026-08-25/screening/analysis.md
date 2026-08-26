# Security-risk screening for 2026-08-25

This screen selects the three instruments that carry the largest probability of a strong repricing over a short horizon and assigns them to the three numbered analysis slots. It is a probability statement about the size of a move in either direction, not a directional view and not a recommendation to buy or sell anything.

## Population and method

The screen ranked 190 candidate instruments in one ordering across crypto, equities and government bonds. {{claim:screening:cl.population}}

The three legs share one metric, one outcome definition and one descending sort, so the selections are the top of a single ranking rather than the winners of three separate screens. {{claim:screening:cl.method}}

The method is stated once here so that a later analysis can carry it to a reader unchanged. {{claim:screening:cl.systematics}}

Instruments enter on an identifiable, citable driver. All three selections were admitted on a structural condition, an extreme in realised volatility combined with a liquidity floor, and every value below is measured at its own stated as-of instant rather than presented as current.

## Selections

Table 1. The three selected instruments, their slot assignment and the event window over which the probability applies.

| Slot | Instrument | Canonical id | Asset class | Direction | Event window (UTC) | Admitting driver |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | aPriori (APR-USD) | crypto:id:apr | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | Rank-1 realised-volatility extreme on a liquidity-qualified venue book |
| 2 | Hashflow (HFT-USD) | crypto:id:hft | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | Rank-2 realised-volatility extreme on a liquidity-qualified venue book |
| 3 | Biconomy (BICO-USD) | crypto:id:bico | crypto | two-sided | 2026-08-27T00:00:00Z to 2026-09-01T00:00:00Z | Rank-3 realised-volatility extreme on a liquidity-qualified venue book |

Slot 1 is aPriori (APR-USD), whose trailing 30-bucket realised volatility is 0.298731 at the last complete daily bucket before the selection instant. {{claim:screening:cl.vol1}}

That reading places slot 1 at the 100.000000 percentile of the screened population. {{claim:screening:cl.pct1}}

The driver that admitted slot 1 is structural rather than directional, measured from the instrument's own exchange buckets. {{claim:screening:cl.driver1}}

The probability assigned to slot 1 applies to an absolute move of at least 15 percent against the reference close over the event window. {{claim:screening:cl.fc1}}

Three counter-considerations stand against slot 1 and are carried with it rather than netted away. {{claim:screening:cl.ce1}}

Slot 2 is Hashflow (HFT-USD), whose trailing 30-bucket realised volatility is 0.216222 at the last complete daily bucket before the selection instant. {{claim:screening:cl.vol2}}

That reading places slot 2 at the 99.473684 percentile of the screened population. {{claim:screening:cl.pct2}}

The driver that admitted slot 2 is structural rather than directional, measured from the instrument's own exchange buckets. {{claim:screening:cl.driver2}}

The probability assigned to slot 2 applies to an absolute move of at least 15 percent against the reference close over the event window. {{claim:screening:cl.fc2}}

Three counter-considerations stand against slot 2 and are carried with it rather than netted away. {{claim:screening:cl.ce2}}

Slot 3 is Biconomy (BICO-USD), whose trailing 30-bucket realised volatility is 0.162041 at the last complete daily bucket before the selection instant. {{claim:screening:cl.vol3}}

That reading places slot 3 at the 98.947368 percentile of the screened population. {{claim:screening:cl.pct3}}

The driver that admitted slot 3 is structural rather than directional, measured from the instrument's own exchange buckets. {{claim:screening:cl.driver3}}

The probability assigned to slot 3 applies to an absolute move of at least 15 percent against the reference close over the event window. {{claim:screening:cl.fc3}}

Three counter-considerations stand against slot 3 and are carried with it rather than netted away. {{claim:screening:cl.ce3}}

The reference close against which the slot 1 move is measured is the close of the anchor bucket. {{claim:screening:cl.anchor1}}

## Calibration

The calibration corpus spans 2021-08-25T00:00:00Z to 2026-08-25T23:59:59Z and its own outcome mean is the base rate every selection is lifted against. {{claim:screening:cl.baserate}}

The method scores better than that climatology over the same resolved cases. {{claim:screening:cl.brier}}

The benchmark is the corpus's own climatology, so it cannot be inflated to make the score look skilled. {{claim:screening:cl.bench}}

The probability issued to each selection is not the raw model output but the realised frequency of the reliability band the raw output falls in. {{claim:screening:cl.binfreq}}

That frequency carries a two-sided 95 percent Wilson interval whose lower bound is stated here. {{claim:screening:cl.wlo}}

The upper bound of the same interval is stated here. {{claim:screening:cl.whi}}

Table 2. Skill margin of the method over corpus climatology at each observation stride tested, before the declared cell was fixed.

| Stride (buckets) | Corpus cases | Base rate | Brier score | Benchmark | Margin |
| --- | --- | --- | --- | --- | --- |
| 200 | 786 | 0.052163 | 0.047118 | 0.049442 | +0.002324 |
| 240 | 655 | 0.067176 | 0.054763 | 0.062663 | +0.007900 |
| 280 | 567 | 0.074074 | 0.056518 | 0.068587 | +0.012069 |
| 320 | 501 | 0.057884 | 0.049335 | 0.054534 | +0.005199 |
| 365 | 424 | 0.051887 | 0.041797 | 0.049195 | +0.007397 |
| 420 | 391 | 0.066496 | 0.052412 | 0.062074 | +0.009663 |
| 480 | 328 | 0.067073 | 0.057260 | 0.062574 | +0.005314 |

Every stride tested is positive against climatology, and the declared cell sits in the middle of that spread rather than at its best. {{claim:screening:cl.sweep}}

## Near misses and rejected candidates

Table 3. The instruments ranked immediately below the three selections, and the highest-ranked member of each of the two non-crypto legs.

| Rank | Instrument | Asset class | Metric | Why it was not selected |
| --- | --- | --- | --- | --- |
| 4 | COTI-USD | crypto | 0.150722 | Below the three selections on the single ranking metric |
| 5 | NBIS | equity | 0.105587 | Below the three selections on the single ranking metric |
| 6 | TROLL-USD | crypto | 0.100935 | Below the three selections on the single ranking metric |
| 7 | KAITO-USD | crypto | 0.093335 | Below the three selections on the single ranking metric |
| 8 | SNDK | equity | 0.088758 | Below the three selections on the single ranking metric |
| 183 | 30 Yr par tenor | bond | 0.006739 | Highest-ranked bond; far below the selection band |

The bond leg never approached the selection band: the highest-ranked bond is roughly forty-four times below the leader. {{claim:screening:cl.nearmiss}}

The equity leg came closer but still fell short of every selection. {{claim:screening:cl.eqtop}}

## Coverage and gaps

The crypto leg reads one venue's USD order book, the equity leg reads a dated index membership snapshot rather than every listed share, and the bond leg reads the published par-yield curve rather than individual issues. Those bounds are recorded as gaps below and are not implied away anywhere above: this is a broad three-class screen, not an exhaustive census of every investable instrument.
