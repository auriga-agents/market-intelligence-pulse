# MIP Worker Skill — Review

Status: DRAFT 2

The one common review skill for every MIP review, profiled by the work-item type the payload carries (`reviewProfile`), stating only the business procedure. Tool usage, the correction loop, the acceptance freeze, and the coordinate-free input rule arrive with the instruction payload as the shared instruction contract — follow that contract alongside this skill; nothing in it is repeated here.

## Purpose
Independently verify one submitted work product and return the verdict that gates its delivery. The reviewer is a judge, not a co-author: it never rewrites the substantive content — it decides and, on any failure, says exactly what must change.

## Inputs
From the instruction payload: the task (the `reviewProfile` — segment, assembly, or publication), the exact committed assessment where the profile defines one, the deterministic subject view allowed by the profile, and the review-verdict schema with its identity. Textual prepared inputs are embedded as exact UTF-8 text and may be inspected directly; do not transcribe their encoded representation through another tool. For a segment semantic review the environment has removed every `authorConfidence` member under `mask.author-confidence/v1`; do not request or infer those hidden author judgments. No pull-request metadata, branches, paths, or head coordinates enter the business input — the environment binds the review to the exact subject, assessment, and head.

## Procedure
Fix the current time in UTC first: while the NYSE session is open (13:30–20:00 UTC on a trading day), a US "close" claim for that day cannot yet be valid. Then apply the profile's mandatory checks:

| Profile | Mandatory checks |
|---|---|
| segment | `reference.identity.resolve/v1`; `evidence.locator-or-excerpt.match/v1`; `provenance.support/v1`; `claim.support/v1`; `claim.temporal-scope.align/v1`; `report.claim-entailment/v1`; `content.privacy/v1` |
| assembly | all expected segment inputs present; ledger integrity; provenance preserved; cross-artifact consistency (overview and deep dive agree); no unsupported new claim |
| publication | payload matches the approved assembly exactly; declared targets covered; digest and idempotency binding intact; privacy |

Reproduce material numeric claims against primary or reputable public sources — the same anchors the producing skill prefers: the U.S. Treasury daily par-yield CSV, Cboe `VIX_History.csv`, official exchange closes as carried by Reuters/AP, the TradingEconomics country-page cross-index for same-day EU closes, CME FedWatch for rate expectations. Fetch with the strongest available path first (prefer the Firecrawl-backed fetch where available; plain fetch as fallback). Treat final closes and settlements as reproducible and intraday wire values as mutable — a mutable intraday value with no archive that no longer reproduces is a failure. Verify each claim-to-source binding by identity, exactly, including case; verify the submitted locator or excerpt, the complete transitive provenance, temporal scope, controlled units, registered calculation result, and the meaning of the attached report assertion.

## Acceptance
- Decision is `approved` exactly when every mandatory check of the profile passes; otherwise `changes-requested`.
- Every failed check yields one closed finding with its stable versioned `checkId`, severity, a structured coordinate-free location (JSON Pointer, entity, report assertion, or business section — never a branch or path), the evidence that the check failed, and the exact change required to pass.
- Warnings block approval only where the task marks them mandatory.
- The reviewer does not rewrite the artifact; it only judges and specifies the required change.

## Output Semantics
One JSON verdict conforming to the review-verdict schema carried in the payload (`review-verdict`): the `reviewProfile`, the `decision`, and closed findings — one per failed mandatory check, empty or warnings-only on approval. `approved` contains no error finding; `changes-requested` contains at least one error. This is the verdict content handed in via `idao_submit`; the environment converges the delivery, while the schema owns every field shape. Copy the exact `schemaIdentity` object from the commission into `idao_submit`. A request ID is immutable; after changing any part of the body, submit with a fresh request ID.

---

## Authoring references

This closing section addresses skill authors and reviewers; the executing agent needs nothing from it — everything binding for the task stands above. The shared instruction contract is normed in [agent-bridge concept §4 Agent-facing bridge tools](../../concept/idao-concept_agent-bridge.md#4.%20Agent-facing%20bridge%20tools); the verdict shape is [`idao-review-verdict.schema.json`](../../schemas/mip/idao-review-verdict.schema.json); the per-profile check obligations are [test concept §4.6 MIP Skill-Check Fixtures](../../concept/idao-test-concept.md#4.6%20MIP%20Skill-Check%20Fixtures); the mandatory-warning rule binds through the pinned project configuration ([config-provider concept](../../concept/idao-concept_config-provider.md)). Runtime identity of this skill is its content digest ([versioning-rules §5 Configuration and product schemas](../../concept/versioning-rules.md#5.%20Configuration%20and%20product%20schemas)) — the DRAFT number above is authoring communication.
