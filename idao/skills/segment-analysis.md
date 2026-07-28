# MIP Worker Skill — Segment Analysis

Status: DRAFT 4

Owner skill for an MIP `segment` work item, stating only the business procedure. Tool usage, the correction loop, the acceptance freeze, and the coordinate-free input rule arrive with the instruction payload as the shared instruction contract — follow that contract alongside this skill; nothing in it is repeated here.

## Purpose
Produce one evidence-bound report for a market segment and reporting day. The submission is a directed business graph from canonical source references through provenances and claims into Markdown; the assembly later merges that graph. Business only: no branches, paths, issue numbers, or repositories.

## Inputs
From the instruction payload: the task (which segment, and its reporting window), the input data as JSON, and the submission schema with its identity. For MIP daily the segment is one of `macro`, `us`, `eu`, `asia`, `sentiment`; the task names which one. The segment is named by subject, never by a coordinate; everything the task needs travels in the payload.

## Procedure
1. Fix the current time in UTC first, then establish the reporting window from the task. Events outside the window are not counted as window values; a material out-of-window event is recorded only as context and marked as such. While the NYSE session is open (13:30–20:00 UTC on a trading day), no US value is framed as a close — an intraday print is mutable and is marked as such.
2. Gather from admissible sources, primary sources first. Source classes strongest to weakest: primary-official (exchange closes, settlements, official statistical and central-bank releases — values that reproduce to report time), structured (reliable aggregators for narrative, movers, and cross-checks), context (analysis and background), sentiment (sentiment and positioning gauges, admissible only for sentiment claims). Any value that must reproduce binds to a primary-official source; an aggregator print is a cross-check, not the anchor.
3. Consult the segment's preferred anchors first; the table names them per segment with their known traps. Deviating is allowed only when an anchor is unreachable — record the deviation and the fallback source used.

| Segment | Preferred anchors (strongest first) | Known traps |
|---|---|---|
| macro | U.S. Treasury daily par-yield curve CSV (treasury.gov); Cboe `VIX_History.csv` for the VIX close; the Reuters "Trading Day" column for the dollar; CME FedWatch for rate expectations | TradingEconomics' ICE DXY lags one day — never the same-day dollar anchor; FRED daily series lag one business day — an inference base, never the report-day value |
| us | Official exchange closes (NYSE/Nasdaq) as carried by the AP/Reuters close reports; live session wraps from Reuters or AP, with Investopedia/Yahoo as cross-check wraps | no "close" framing while the session is open; aggregator prints are cross-checks, not anchors |
| eu | TradingEconomics dated daily summary reconciled against the prior close; same-day STOXX 600 / EURO STOXX 50 from a TradingEconomics country page's cross-index table; the Reuters wrap is authoritative for the STOXX 600 | the TradingEconomics Euro-Area page lags at the day-roll |
| asia | Official exchange closes; the Reuters/AP Asia session wraps | — |
| sentiment | The named gauge's official publisher page (survey or index); sentiment sources support only sentiment claims | — |
| any (calendars) | NYSE and Nasdaq holiday calendars plus SIFMA for the bond market | a full US market holiday is a no-session day and is reported as such — never treated as missing data |

4. Fetch with the strongest available path first: prefer the Firecrawl-backed fetch and search where available — it renders JS-heavy and bot-walled pages — with plain fetch as the fallback; an anchor reachable only via fallback is recorded as such.
5. Resolve every source through the available reference-entry capability and submit its canonical CSL-JSON object. Generated APA text and Markdown reference pages are views, not additional source records. Omit unknown bibliographic values; never invent them.
6. Derive the graph-id namespace from the final segment of the assignment work key: `macro:`, `us:`, `eu:`, `asia:`, or `sentiment:`. Every reference, provenance, claim, and gap id begins with that exact namespace, and every internal reference and report claim marker uses the resulting complete id. This is a business identity boundary: it prevents two independently approved segments from assigning different meanings to the same assembly id. Build provenance records before claims. A direct provenance identifies the supporting source, its role, a typed locator (`page`, `section`, `table`, `figure`, `paragraph`, `timestamp`, or `web-fragment`) with its value, a short exact excerpt, or both, plus the evidence statement and extraction method. A calculation, inference, or synthesis may cite zero sources directly only when it names the upstream provenance records from which it derives; the graph must remain acyclic and must ultimately reach source evidence.
7. Bind every numeric, factual, interpretive, or forecast claim to one or more provenance records that genuinely support it. Every claim carries `authorConfidence` (`high`, `medium`, or `low`) as your ordinal judgment of submitted support and exactly one temporal scope: `as-of`, half-open `interval`, or a reasoned `not-applicable`; forecasts use an interval, and quantitative claims use `as-of` or `interval`. Quantities are plain decimal strings with no exponent or leading plus sign, controlled `ucum:` or `idao-mip:` unit ids, a basis, and optional direction. A calculated provenance names one installed versioned `operationId`, unique named inputs bound to upstream provenance and measured values, one rounding mode and scale, and the measured result; never submit an expression, script, template, class name, or executable body. The calculation inputs equal its `derivedFrom` set, and the declared operation must reproduce the result.
8. Write the report as CommonMark and place `{{claim:<claim-id>}}` immediately after each supported assertion in rendered inline prose. Do not place claim markers in code, HTML comments, link destinations, or metadata. Every submitted claim appears in the report, every marker resolves to exactly one submitted claim, and the immediately preceding assertion remains unambiguous under sentence parsing.
9. On contradictory, unreachable, or missing evidence, do not guess: reconcile against a primary source where one exists, otherwise present the contradiction transparently or mark the gap. Submit `gaps: []` when no gap remains; absence never means no gap.

## Acceptance
- Every mandatory section of the segment is either supported by the source → provenance → claim graph or carries an explicitly marked, rule-conform gap — this is the stop condition.
- Reference, provenance, claim, gap, and report-marker ids use the exact work-derived segment namespace and are internally consistent; the provenance graph is acyclic and every report claim reaches source evidence.
- No invented, simulated, or placeholder values; missing is better than wrong.
- No secrets or private local runtime detail appear in the submission.
- Flowing prose is not hard-wrapped; headings, lists, tables, and fences are exempt.
- The result validates against the submission schema before hand-in; the environment's validation at `idao_submit` is authoritative.
- Copy the exact `schemaIdentity` object from the commission into `idao_submit`. A request ID is immutable; after changing any part of the body, submit with a fresh request ID.

## Output Semantics
One JSON submission conforming to the segment submission schema carried in the payload (`idao-segment-submission`): the reporting window; canonical CSL-JSON `references`; typed evidence and declarative `provenances`; claims with `authorConfidence`, temporal scope, and any structured quantity; a report whose CommonMark cites claims with `{{claim:<claim-id>}}`; and an explicit `gaps` array. The schema owns the field shapes; this skill owns which values are admissible and how the evidence graph binds. Retrieval observations, assessment results, repository coordinates, and generated files are environment data and never enter this author submission.

---

## Authoring references

This closing section addresses skill authors and reviewers; the executing agent needs nothing from it — everything binding for the task stands above. The shared instruction contract is normed in [agent-bridge concept §4 Agent-facing bridge tools](../../concept/idao-concept_agent-bridge.md#4.%20Agent-facing%20bridge%20tools) and the coordinate-free rule in the [main concept §10 Source-of-Truth Boundaries](../../concept/idao-concept.md#10.%20Source-of-Truth%20Boundaries); the submission shape is [`idao-segment-submission.schema.json`](../../schemas/mip/idao-segment-submission.schema.json), whose canonical bibliographic leaf is [`idao-source-reference.schema.json`](../../schemas/mip/idao-source-reference.schema.json); the review-check fixture obligations are [test concept §4.6 MIP Skill-Check Fixtures](../../concept/idao-test-concept.md#4.6%20MIP%20Skill-Check%20Fixtures). The anchor table carries the proven source discipline of the legacy Market Pulse pipeline; runtime identity of this skill is its content digest ([versioning-rules §5 Configuration and product schemas](../../concept/versioning-rules.md#5.%20Configuration%20and%20product%20schemas)) — the DRAFT number above is authoring communication.
