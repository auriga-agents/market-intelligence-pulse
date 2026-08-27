# Security-risk screening for 2026-08-26: three securities with an unusually large near-term repricing probability

## Scope and result

Three securities are selected for the 2026-08-26 screening run, and all three carry the same directional verdict: two-sided. For each of them the issued probability that the security moves by at least 15 percent in absolute terms, close to close, at some point inside the event window running from 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z is 0.243243, with a 95 percent interval from 0.133614 to 0.401173 and a population base rate of 0.055804. The direction is two-sided in every slot: the screen measures how likely a large move is, not which way it goes. {{claim:screening:claim.f.band}}

Slot 1 is APR-USD, a crypto asset, admitted on a realised-volatility extreme: it closed the anchor bucket with a 30-bucket realised volatility of daily log returns of 0.299275, the highest reading in the ranked universe. {{claim:screening:claim.q.sigma.apr}}

Slot 2 is HFT-USD, a crypto asset, on the second highest reading of the same metric at 0.216214. {{claim:screening:claim.q.sigma.hft}}

Slot 3 is BICO-USD, a crypto asset, on the third highest reading at 0.162257. {{claim:screening:claim.q.sigma.bico}}

The three slots sit at the 99.470899th percentile of the ranked universe for slot 1. {{claim:screening:claim.q.pct.apr}}

Slot 2 sits at the 98.941799th percentile. {{claim:screening:claim.q.pct.hft}}

Slot 3 sits at the 98.412698th percentile, so all three clear the 95th-percentile bar. {{claim:screening:claim.q.pct.bico}}

Table 1 states the three slots in full, each with its identifier, asset class, direction, dated event window and the driver that admitted it.



Table 1. The three selected securities for 2026-08-26, with the metric reading that admitted each of them.



| Slot | Security | Asset class | Direction | Event window (UTC) | Metric reading | Percentile | Probability | Driver |

| --- | --- | --- | --- | --- | --- | --- | --- | --- |

| 1 | APR-USD | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.299275 | 99.470899 | 0.243243 | Structural condition: highest 30-bucket realised volatility in the ranked universe |

| 2 | HFT-USD | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.216214 | 98.941799 | 0.243243 | Structural condition: second highest 30-bucket realised volatility |

| 3 | BICO-USD | crypto | two-sided | 2026-08-28T00:00:00Z to 2026-09-02T00:00:00Z | 0.162257 | 98.412698 | 0.243243 | Structural condition: third highest 30-bucket realised volatility |



The forecast for slot 1 is stated as a probability over that exact interval. {{claim:screening:claim.fc.apr}}

The forecast for slot 2 is stated over the same interval. {{claim:screening:claim.fc.hft}}

The forecast for slot 3 is stated over the same interval. {{claim:screening:claim.fc.bico}}

## Population and anchor

The screened population is a worldwide multi-asset one: crypto products quoted in US dollars on a single official venue, the Nasdaq-100 equity constituents, and the eight nominal US Treasury coupon tenors. The crypto funnel ran 836 catalogue products to 392 US dollar quoted, online and unrestricted products, to 387 after five pegged or wrapped duplicates were removed, to 337 with 200 consecutive complete daily buckets ending at the anchor bucket, to 81 clearing a trailing 30-bucket median turnover floor of 250000 US dollars. {{claim:screening:claim.f.population}}

The equity leg contributes 100 of the 102 published Nasdaq-100 constituents; the two omissions, SPCX with 51 sessions and HONA with 50, fail the 200-session minimum and nothing else, and both series do run to the anchor session. {{claim:screening:claim.f.equity-leg}}

The bond leg contributes the eight nominal Treasury coupon tenors, repriced as rolling semiannual par bonds over 1413 published business days. {{claim:screening:claim.f.bond-leg}}

Summing the three legs, the ranked universe holds 189 instruments: 81 crypto, 100 equities and 8 bond tenors. {{claim:screening:claim.q.universe}}

The anchor is the last daily bucket complete in all three legs at the selection instant of 2026-08-26T23:59:59Z, which is the bucket closing 2026-08-26T00:00:00Z. Because the equity session table had not yet published 2026-08-26, the fresher Treasury release for that date is truncated away rather than used in one leg only. {{claim:screening:claim.f.anchor}}

APR-USD closed that anchor bucket at 0.2302 US dollars. {{claim:screening:claim.q.close.apr}}

HFT-USD closed it at 0.00593 US dollars. {{claim:screening:claim.q.close.hft}}

BICO-USD closed it at 0.019697 US dollars. {{claim:screening:claim.q.close.bico}}

The reference close from which the 15 percent threshold is measured is not either of those: it is the close of the daily bucket ending 2026-08-28T00:00:00Z, which was not observable at the selection instant. {{claim:screening:claim.f.method}}

## Method and selection systematics

The selection systematics, stated once and in full: rank a 189-instrument multi-asset population on a single metric, the sample standard deviation with Bessel correction of the 30 daily log returns ending at a common anchor bucket; take the three highest-ranked instruments, each of which must sit at or above the 95th percentile; issue for each the realised outcome frequency of the calibrated reliability band that contains it, which must exceed the population base rate by a factor of at least 1.25; and admit a candidate only on a citable driver from the admissible classes, which here is the structural condition of a realised-volatility extreme measured on official venue data. {{claim:screening:claim.i.systematics}}

The outcome that the probability refers to is a movement of at least 15 percent in absolute terms between the reference close and any of the five daily bucket closes inside the event window, in either direction. {{claim:screening:claim.q.bandfreq}}

The issued probability of 0.243243 is 4.36 times the base rate of 0.055804, well above the declared minimum lift of 1.25 times. {{claim:screening:claim.i.lift}}

That base rate is the outcome mean of the 448 resolved observations submitted with this screen and is the same number the benchmark is scored at. {{claim:screening:claim.q.baserate}}

## Calibration

The calibration corpus was built from a 119-instrument panel spanning all three asset classes on a staggered observation grid, so that the resolved cases spread across the calendar rather than clustering on shared dates. {{claim:screening:claim.f.corpus}}

It holds 448 resolved cases inside a five-year calibration window ending at the selection instant. {{claim:screening:claim.q.corpus}}

Over those cases the Brier score of the issued probabilities is 0.052106. {{claim:screening:claim.q.brier}}

The climatology benchmark, the same 448 outcomes scored at the corpus base rate of 0.055804, is 0.052690, so the method beats its own climatology by 0.000584. {{claim:screening:claim.q.bench}}

The probability issued for the three slots is not the model output. The logistic saturates at its upper clip of 0.60 for all three, so the number published is the realised frequency of the reliability band that contains them, chosen by the fixed rule that the band must still hold at least 30 resolved cases: the band at 0.20, holding 37 cases with 9 positives. {{claim:screening:claim.ce.clip}}

The lower bound of the 95 percent Wilson interval around that frequency is 0.133614. {{claim:screening:claim.q.wlo}}

The upper bound is 0.401173, and the issued probability sits inside its own interval by construction. {{claim:screening:claim.q.whi}}

The skill margin is thin and its sign is not robust to every sampling choice: the fixed stride sweep gives six positive cells and one negative one, and the declared stride 365 is the least favourable of the positive cells. {{claim:screening:claim.f.stride}}

Table 2 sets out the calibration figures the argument rests on. {{claim:screening:claim.ce.stride}}



Table 2. Calibration of the issued probability, 2021-08-26 to 2026-08-26.



| Quantity | Value |

| --- | --- |

| Resolved observations | 448 |

| Positive outcomes | 25 |

| Calibration base rate (corpus outcome mean) | 0.055804 |

| Brier score of issued probabilities | 0.052106 |

| Climatology benchmark Brier score | 0.052690 |

| Skill margin | 0.000584 |

| Reliability band | issued probability at or above 0.20 |

| Band cases / positives | 37 / 9 |

| Band realised frequency (issued probability) | 0.243243 |

| Wilson 95 percent lower bound | 0.133614 |

| Wilson 95 percent upper bound | 0.401173 |

| Lift over base rate | 4.36 times |

| Minimum required lift | 1.25 times |



## Rejected candidates

A screen that reports only its winners cannot be checked for selection bias, so the near misses are stated too. Places 4 through 10 of the ranked universe were rejected for one reason only: the screen admits exactly three slots and each of them ranks below the third-placed instrument on the single declared metric. {{claim:screening:claim.f.near-miss}}

Table 3 lists them with their metric readings.



Table 3. Places 4 through 10 of the ranked universe, all rejected on rank alone.



| Place | Instrument | Asset class | 30-bucket realised volatility |

| --- | --- | --- | --- |

| 4 | COTI-USD | crypto | 0.151468 |

| 5 | NBIS | stock | 0.105587 |

| 6 | SNDK | stock | 0.088758 |

| 7 | KAITO-USD | crypto | 0.085966 |

| 8 | USELESS-USD | crypto | 0.084656 |

| 9 | TROLL-USD | crypto | 0.081472 |

| 10 | EUL-USD | crypto | 0.081097 |



The best-placed equity in the whole universe is NBIS at 0.105587, which is place 5 and below every crypto selection. {{claim:screening:claim.q.nbis}}

On the bond leg the ordering is monotone in maturity, so the best-placed government bond is the 30-year rolling par bond at 0.006739 in place 182 of 189. {{claim:screening:claim.q.bond30}}

The 1-year rolling par bond at 0.000291 is at the other end of that ordering and is the lowest-ranked instrument of the entire universe, in place 189. {{claim:screening:claim.q.bond1}}

## Counter-evidence

APR-USD carries only 308 daily buckets of published history and a trailing 30-bucket median turnover of 260560.24 US dollars, barely above the 250000 US dollar floor. {{claim:screening:claim.q.turn.apr}}

That combination of a short series and thin depth is the strongest argument against the slot 1 selection. {{claim:screening:claim.ce.apr}}

HFT-USD trades at 0.00593 US dollars, where the minimum price increment is a material fraction of the price, so part of its measured volatility may be quantisation rather than repricing; its trailing 30-bucket median turnover is 463003.87 US dollars. {{claim:screening:claim.q.turn.hft}}

That price level is the strongest argument against the slot 2 selection. {{claim:screening:claim.ce.hft}}

BICO-USD is the deepest of the three, with a trailing 30-bucket median turnover of 1867149.48 US dollars. {{claim:screening:claim.q.turn.bico}}

It is also the least extreme of the three on the metric and therefore the selection most exposed to displacement by the fourth-placed candidate. {{claim:screening:claim.ce.bico}}

Nothing here is a recommendation to buy or sell any of these instruments, and no price target is stated or implied; the screen reports how likely a large move is, not which way it goes or what it would be worth. {{claim:screening:claim.f.method}}
