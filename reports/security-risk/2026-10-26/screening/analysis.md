# INOVIO, Summit Therapeutics and Capricor each face a scheduled FDA decision inside four weeks

Qualitative repricing-risk screening: this report states evidence-based scenarios without calibrated probability estimates. INOVIO Pharmaceuticals (Nasdaq: INO) carries a two-sided scenario of a move of at least 30% in either direction in its Nasdaq closing price from 2026-10-26T10:00:00Z to 2026-11-03T22:00:00Z, measured against the last close before that window, across the FDA's PDUFA target action date of 30 October 2026 for its INO-3107 biologics license application {{claim:screening:clm.ino.thesis}}.

Summit Therapeutics (Nasdaq: SMMT) carries a two-sided scenario of a move of at least 15% in either direction in its Nasdaq closing price from 2026-10-26T10:00:00Z to 2026-11-17T22:00:00Z, measured against the last close before that window, across the FDA's PDUFA goal action date of 14 November 2026 for its ivonescimab biologics license application {{claim:screening:clm.smmt.thesis}}.

Capricor Therapeutics (Nasdaq: CAPR) carries a two-sided scenario of a move of at least 30% in either direction in its Nasdaq closing price from 2026-10-26T10:00:00Z to 2026-11-24T22:00:00Z, measured against the last close before that window, across the FDA's extended PDUFA target action date of 22 November 2026 for its deramiocel biologics license application {{claim:screening:clm.capr.thesis}}.

The screen is stated as of 2026-10-26T10:00:00Z. Each scenario describes a possible repricing in either direction around a dated regulatory event; none is a recommendation to buy or sell, and no price target is implied.

## How the population was screened

An SEC EDGAR full-text search for PDUFA in Form 8-K filings filed from 1 August 2026 to 25 October 2026 returned 71 documents from 49 distinct issuers, of which 9 issuers showed a date from 26 October to 30 November 2026 near action-date wording, 2 showed other dates in that span only and 38 showed no date in that span {{claim:screening:clm.population}}.

The screen applies method edgar-pdufa-action-date-screen version 1.0, whose only driver class is a scheduled FDA action date with a known date: it admits an issuer when its own filing states such a date inside the horizon for an application it sponsors and selects the three admitted issuers with the earliest such dates {{claim:screening:clm.method}}.

The selection rule reads: Admit an issuer from the screened population when its own filing states an FDA target action date from 26 October 2026 to 30 November 2026 for an application it sponsors; select the three admitted issuers with the earliest such dates, one case per issuer; frame each case as a two-sided move in its Nasdaq closing price from the selection instant to the close of the second Nasdaq session after its action date.

The screened population: Issuers named in Form 8-K filings or exhibits filed from 1 August 2026 to 25 October 2026 whose text contains PDUFA, as returned by the SEC EDGAR full-text search: 71 documents from 49 distinct issuers, each shown with an exchange ticker in the search results. Government and corporate bonds and crypto assets were eligible but were not examined in this run.

Inclusion rules:

- The issuer is named in at least one Form 8-K filing or exhibit filed from 1 August 2026 to 25 October 2026 whose text contains PDUFA.
- A candidate is admitted when its own filing states an FDA target action date from 26 October 2026 to 30 November 2026 for an application the issuer itself sponsors.

Exclusion rules:

- Issuers whose hit documents show no date from 26 October 2026 to 30 November 2026 are excluded.
- In-horizon dates that are not FDA action dates, such as an expected PDUFA date allocation or other milestones, do not admit a candidate.
- An action date confirmed in an issuer sentence to fall before 26 October 2026 excludes the candidate as past.
- Applications sponsored by another company, such as a partner or the developer behind a royalty, do not admit the issuer.
- Admitted candidates whose action date is later than the third-earliest admitted date are not selected and are listed as near misses.

Table 1 summarises the three selected cases with their drivers, event windows and two-sided thresholds.

Table 1: Selected cases
| Instrument | Driver | Event window (UTC) | Two-sided threshold |
|---|---|---|---|
| INOVIO Pharmaceuticals (Nasdaq: INO) | PDUFA target action date of 30 October 2026 for INO-3107 | 2026-10-26T10:00:00Z to 2026-11-03T22:00:00Z | 30% |
| Summit Therapeutics (Nasdaq: SMMT) | PDUFA goal action date of 14 November 2026 for ivonescimab | 2026-10-26T10:00:00Z to 2026-11-17T22:00:00Z | 15% |
| Capricor Therapeutics (Nasdaq: CAPR) | PDUFA target action date of 22 November 2026 for deramiocel, extended from 22 August 2026 | 2026-10-26T10:00:00Z to 2026-11-24T22:00:00Z | 30% |

Each metric is the percentage change in the Nasdaq official closing price from the last close before the window opens to the last close inside it, in either direction.

## INOVIO Pharmaceuticals

INOVIO Pharmaceuticals (Nasdaq: INO) stated on 12 August 2026 that the FDA review of its biologics license application for INO-3107 in recurrent respiratory papillomatosis is advancing under the accelerated approval program toward a PDUFA target action date of 30 October 2026, with commercial preparations under way for a potential launch {{claim:screening:clm.ino.driver}}.

INOVIO reported on 12 August 2026 that the FDA did not discuss, at an informal clinical meeting, its preliminary comment from the file acceptance letter on accelerated approval eligibility, and that the agency said feedback on the confirmatory trial design would be forthcoming {{claim:screening:clm.ino.meeting}}.

INOVIO is preparing to launch INO-3107 if approved, and the FDA decision on its biologics license application is scheduled inside the window, with a PDUFA target action date of 30 October 2026 under the accelerated approval program. The outcome remains open in both directions: the FDA did not discuss its preliminary comment on accelerated approval eligibility from the file acceptance letter at an informal meeting, and it said feedback on the confirmatory trial design would be forthcoming. The window opens at the selection instant so that it also covers an early FDA action.

The considerations below weigh against the threshold move in this case.

INOVIO reported on 12 August 2026 that the late-cycle review meeting and all scheduled pre-licensure inspections for the INO-3107 application had been completed {{claim:screening:clm.ino.cycle}}.

The late-cycle review meeting and all scheduled pre-licensure inspections were completed by 12 August 2026, so those steps are no longer pending and the sources of a move of 30% in either direction narrow to the decision itself.

INOVIO stated on 12 August 2026 that its cash, cash equivalents and short-term investments were anticipated to fund operations into late first quarter 2027, through a potential launch of INO-3107 if approved {{claim:screening:clm.ino.cash}}.

INOVIO expected its cash, cash equivalents and short-term investments to fund operations into late first quarter 2027, so an adverse decision would not force a financing inside the window, which narrows the room for a fall of 30% or more.

## Summit Therapeutics

Summit Therapeutics (Nasdaq: SMMT) stated on 15 September 2026 that its biologics license application for the investigational antibody ivonescimab, based on the HARMONi trial, has a PDUFA goal action date of 14 November 2026 for the FDA decision on that application {{claim:screening:clm.smmt.driver}}.

Summit reported that the HARMONi trial met statistical significance for progression-free survival but that its April 2025 primary overall survival analysis showed a positive trend without statistical significance at a hazard ratio of 0.79, while an updated June 2026 analysis showed a hazard ratio of 0.76 that the company called consistent and favorable {{claim:screening:clm.smmt.os}}.

Ivonescimab is the investigational antibody behind Summit's biologics license application, which has a PDUFA goal action date of 14 November 2026. The HARMONi trial behind the application showed a statistically significant progression-free survival benefit, while its primary overall survival analysis showed a positive trend without statistical significance, so the FDA decision can move the shares in either direction. The window opens at the selection instant so that it also covers an early FDA action.

The considerations below weigh against the threshold move in this case.

Summit announced on 28 September 2026 that AstraZeneca agreed to invest 2.0 billion US dollars in Summit convertible preferred shares at a common-equivalent price of 18.36 US dollars, a premium over that day's closing price {{claim:screening:clm.smmt.az}}.

AstraZeneca agreed on 28 September 2026 to invest 2.0 billion US dollars in Summit convertible preferred shares at a premium to that day's close, a commitment made before the decision that narrows the room for a fall of 15% or more.

Summit already stated in its release of 5 August 2026 that the FDA accepted its biologics license application for filing in January 2026 with a goal PDUFA date of 14 November 2026, months before the window opens {{claim:screening:clm.smmt.public}}.

Summit already stated the 14 November 2026 goal date on 5 August 2026, so the timing of the decision carries no calendar surprise.

## Capricor Therapeutics

Capricor Therapeutics (Nasdaq: CAPR) announced on 24 August 2026 that the FDA extended the PDUFA target action date for its biologics license application for deramiocel, its lead product candidate in Duchenne muscular dystrophy, from 22 August 2026 to 22 November 2026 while the review continues {{claim:screening:clm.capr.driver}}.

Capricor reported on 24 August 2026 that the FDA classified its amendment, which added 24-month open-label extension data from the Phase 3 HOPE-3 study for a refined indication focused on upper limb function, as a major amendment and extended the action date by three months {{claim:screening:clm.capr.amend}}.

Deramiocel is Capricor's lead product candidate, and the FDA moved its action date to 22 November 2026 after classifying an amendment with 24-month HOPE-3 extension data as a major amendment. The July 2026 Advisory Committee outcome was not the one the company hoped for, while the amendment supports a refined indication focused on upper limb function, so the decision can move the shares sharply in either direction. The window opens at the selection instant so that it also covers an early FDA action.

The considerations below weigh against the threshold move in this case.

The FDA has already extended the deramiocel action date once, by three months after a major amendment, so the decision could slip again beyond the window, which weighs against a move of 30% in either direction inside it.

Capricor's chief executive said in the second-quarter release of 13 August 2026 that the outcome of the July 2026 Advisory Committee meeting was not the one the company hoped for {{claim:screening:clm.capr.adcom}}.

The disappointing outcome of the July 2026 Advisory Committee meeting is already public, so a rejection would confirm a known risk rather than reveal a new one, which narrows the room for a fall of 30% or more.

## Rejected candidates and near misses

Table 2 lists the candidates whose filings carried an action-date reference in or near the horizon but which were not selected, with the reason for each.

Table 2: Rejected candidates and near misses
| Issuer | Date stated in its filing | Reason not selected |
|---|---|---|
| BridgeBio Pharma (BBIO) | 27 November 2026 (BBP-418) | Admitted, but later than the third-earliest admitted date |
| Cogent Biosciences (COGT) | 30 November 2026 (bezuclastinib in GIST) | Admitted, but later than the third-earliest admitted date |
| Vertex Pharmaceuticals (VRTX) | 30 November 2026 (povetacicept) | Admitted, but later than the third-earliest admitted date |
| Royalty Pharma (RPRX) | 27 November 2026 (neladalkib) | Application sponsored by Nuvalent, now part of GSK, and later than the third-earliest admitted date |
| Zai Lab (ZLAB) | 30 November 2026 (povetacicept) | Application sponsored by partner Vertex, and later than the third-earliest admitted date |
| Opus Genetics (IRD) | 17 October 2026 (partner sNDA) | Action date before the horizon opens |
| 60 Degrees Pharmaceuticals (SXTP) | Potential PDUFA date after a planned 2027 sNDA filing | No action date inside the horizon |
| MoonLake Immunotherapeutics (MLTX) | PDUFA date allocation expected by the end of November 2026 | An expected date allocation, not an FDA action date |

BridgeBio Pharma (BBIO) stated in its second-quarter release filed on 10 August 2026 that the FDA accepted its new drug application for BBP-418 with Priority Review and a PDUFA target action date of 27 November 2026 for that application {{claim:screening:clm.nm.bbio}}.

Cogent Biosciences (COGT) stated in its second-quarter release filed on 10 August 2026 that bezuclastinib has a PDUFA date of 30 November 2026 for GIST patients and of 30 December 2026 for NonAdvSM patients {{claim:screening:clm.nm.cogt}}.

Vertex Pharmaceuticals (VRTX) stated in its second-quarter release filed on 3 August 2026 that the FDA accepted its biologics license application for accelerated approval of povetacicept in IgA nephropathy with a PDUFA target action date of 30 November 2026 for that application {{claim:screening:clm.nm.vrtx}}.

Royalty Pharma (RPRX) reported in its second-quarter release filed on 5 August 2026 that Nuvalent, since acquired by GSK, had announced FDA acceptance of its new drug application for neladalkib with a PDUFA date of 27 November 2026, an application Royalty Pharma does not sponsor {{claim:screening:clm.nm.rprx}}.

Zai Lab (ZLAB) reported in a release filed on 6 August 2026 that its partner Vertex had announced FDA acceptance of the Vertex biologics license application for povetacicept with a PDUFA target action date of 30 November 2026, an application Zai Lab does not sponsor {{claim:screening:clm.nm.zlab}}.

Opus Genetics (IRD) stated in its quarterly report filed on 6 August 2026 that the FDA set a PDUFA action date of 17 October 2026 for the supplemental new drug application its partner Viatris filed in December 2025, a date before the horizon opens {{claim:screening:clm.nm.ird}}.

60 Degrees Pharmaceuticals (SXTP) furnished a presentation on 6 October 2026 whose milestone timeline places a potential PDUFA date for its babesiosis program after a planned 2027 sNDA filing, beyond the horizon {{claim:screening:clm.nm.sxtp}}.

MoonLake Immunotherapeutics (MLTX) stated in its second-quarter release filed on 10 August 2026 that it expected to submit a biologics license application by the end of September 2026 and to receive a PDUFA date allocation by the end of November 2026, which is not an FDA action date {{claim:screening:clm.nm.mltx}}.

The other 38 issuers of the population were excluded because none of their hit documents showed a date inside the horizon.

## Gaps and limits

No per-date official price artifact was retrieved for INOVIO, Summit Therapeutics or Capricor Therapeutics, so the screen asserts no current market level and states no reference close for the three scenarios.

Government and corporate bonds and crypto assets were eligible but were not examined in this run, so the screened population covers only the listed issuers named in one EDGAR full-text search.

The EDGAR full-text search is a regenerated result, so a rerun of the same query and dates can return a different count of documents or issuers, and filings indexed late are not covered.

Market expectations for the three FDA decisions, such as options-implied moves or short interest, were not retrieved, so the scenarios do not state how much of either outcome prices may already reflect.

The FDA's own records of the three applications were not retrieved; the action dates rest on the issuers' filings, and the FDA can act before or after a target date.

The event windows open at the selection instant and can also contain other company disclosures, such as quarterly results, that the screen did not date.
