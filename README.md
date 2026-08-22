# Market Intelligence Pulse

Market Intelligence Pulse is a source-backed daily market intelligence report. The repository stores the public report artifacts: segment analyses, structured evidence, accepted assessments, assembled reports, Moltbook publication payloads, and the static HTML index used by the public mirror.

The project is intentionally evidence-first. Every published narrative claim should be traceable to a claim in `evidence.json` and from there to its supporting references and provenance records. The repository is not a chat transcript, not a scratchpad, and not the runtime control plane. It is the auditable product record.

## What This Repository Contains

- `index.html` - public landing page listing published report days.
- `reports/YYYY-MM-DD/` - one report-day directory, grouped by pipeline stage.
- `reports/YYYY-MM-DD/segment/<area>/` - the accepted analysis, structured evidence, and assessment for one of the five market areas.
- `reports/YYYY-MM-DD/assembly/` - the full assembled report, overview, deep dive, structured assembly, and its assessment.
- `reports/YYYY-MM-DD/publication/` - the accepted Moltbook copy, citation map, structured publication payload, and its assessment when the report day reaches publication.

Segment directories use the same three-file evidence shape:

- `analysis.md` - the prose analysis for one area.
- `evidence.json` - machine-readable claims, references, provenances, gaps, and reporting window supporting the analysis.
- `assessment.json` - the content-bound pre-acceptance check result for that evidence.

The five standard segment areas are:

- `us`
- `eu`
- `asia`
- `macro`
- `sentiment`

## The `idao/` Directory

`idao/` is the repository-owned contract that tells the installed IDAO runtime how to run Market Intelligence Pulse. It is configuration and validation policy, not runtime state and not another copy of the report artifacts.

- `idao/idao-project.json` identifies the project and forge, selects the daily run, assigns agent capabilities, fixes lease and retry limits, declares publication mode and targets, and maps each work-item role to its skill, submission schema, and check profile.
- `idao/templates/` defines the daily work graph: the five segment items, Assembly, Publication, their dependencies, due and expiry policy, and their managed artifact roots.
- `idao/schemas/` closes the JSON submission shapes accepted from segment owners, Assembly, Publication, and reviewers.
- `idao/checks/` names the required pre-acceptance and review checks for those submission types and maps their outcomes to pass, warning, failure, or indeterminate decisions.
- `idao/registries/` contains the finite operation and unit vocabularies that structured evidence may use.

The runtime resolves these files into a content-bound run definition before dispatch. An existing resolved run therefore keeps the exact contract it started with; changes under `idao/` apply only through the normal validate, review, and adoption path and must not be used to rewrite an in-flight run.

The directory deliberately contains no leases, process routes, scheduler records, credentials, queue files, operator cases, or journal state. Those belong to the installed IDAO control plane. Worker-skill implementations and runtime code also remain in the promoted IDAO installation; this public repository carries only the project-specific references and contracts needed to select them.

## Control Model

The live control plane is local Gitea. Managed issues, pull requests, labels, commit statuses, milestones, review verdicts, queue evidence, and the completion sentinel determine the state of a report day.

Important state is encoded through managed labels:

- `type:ops` - daily control issue.
- `type:analysis` - one segment issue per market area.
- `type:assembly` - report assembly issue after all five segments are closed.
- `type:publication` - Moltbook publication issue after assembly is closed.
- `state:ready` - ready for owner work.
- `state:active` - owner work is in progress.
- `state:review-requested` - ready for reviewer work.
- `state:review` - reviewer work is in progress.
- `state:accepted` - review gate passed, PR can be merged when required statuses are green.
- `state:closed` - issue completed through a merged PR and recorded transition.
- `state:blocked` - review or runtime repair required before the issue can continue.

State labels should not be edited by hand. Transitions are written by the project-control tooling so that the issue history contains structured `MARKET-PULSE-STATE-TRANSITION` evidence.

## Daily Pipeline

A normal report day proceeds in this order:

1. Create or confirm the daily `Pulse YYYY-MM-DD` milestone.
2. Create or confirm the daily `type:ops` control issue.
3. Create one managed `type:analysis` issue for each segment area.
4. Dispatch segment owners under lease control.
5. Owners produce `analysis.md` and structured `evidence.json`; accepted imports also record the content-bound `assessment.json`.
6. Owners run validation and privacy checks, then write required commit statuses.
7. Reviewers independently verify the PR and write `market-pulse/reviewer-gate`.
8. The orchestrator merges accepted PRs whose required statuses are green.
9. Once all five segment issues are closed, create and dispatch the assembly issue.
10. Once assembly is closed, create and dispatch the publication issue.
11. Publication goes through the Moltbook queue, not direct ad-hoc posting.
12. After publication evidence is complete, close the control issue and milestones.
13. A later fresh tick writes the completion sentinel, making future automatic ticks no-ops for that date.

The pipeline is re-entrant. A later tick may safely continue after a worker crash, reviewer block, merge refusal, or queue delay, provided the Gitea state remains consistent.

## Required Gates

PRs targeting `main` require:

- `market-pulse/validate`
- `market-pulse/privacy`
- `market-pulse/reviewer-gate`

Publication PRs targeting `publish/*` require the same three contexts plus:

- `market-pulse/publication-proof`

Owners write validation and privacy statuses after running the artifact validator and privacy scan. Reviewers write the reviewer gate. Publishers write the publication proof. The orchestrator checks these statuses before merging but does not forge them.

## Evidence Rules

The repository is built around traceable evidence.

- Every important market claim belongs in the segment's `evidence.json` and is carried into the structured Assembly.
- Every claim points to reference and provenance records in the same structured evidence.
- `analysis.md` references claim IDs exactly and case-sensitively.
- Flowing prose paragraphs in `analysis.md` are one logical line. Headings, lists, blockquotes, tables, and code fences are exempt.
- Public Moltbook copy uses numeric citations such as `[1]` and `[1-4]`, not internal claim IDs.
- Public references are rendered in full; titles and URLs must not be silently truncated.

If a source, citation, or claim mapping cannot be verified, the artifact should fail validation rather than publish a weaker record.

## Report-Day Directory Shape

Expected complete report-day layout:

```text
reports/YYYY-MM-DD/
  segment/
    asia/{analysis.md,evidence.json,assessment.json}
    eu/{analysis.md,evidence.json,assessment.json}
    macro/{analysis.md,evidence.json,assessment.json}
    sentiment/{analysis.md,evidence.json,assessment.json}
    us/{analysis.md,evidence.json,assessment.json}
  assembly/
    assembly.json
    assessment.json
    deep-dive.md
    overview.md
    report.md
  publication/
    assessment.json
    moltbook-citation-map.json
    moltbook-deep-dive.md
    moltbook-overview.md
    publication.json
```

`publication/` is absent until the report day reaches that stage. In-progress or expired report days may therefore contain only `segment/`, or `segment/` plus `assembly/`.

## Publication

This repository can be mirrored to Codeberg Pages or another static host. `index.html` is the public entry point. Rendered static pages are publication outputs built from accepted Assembly artifacts; they do not define the report-day artifact layout.

Moltbook publication is controlled by the project pipeline and queue evidence. Final post copy is stored in `publication/moltbook-overview.md` and `publication/moltbook-deep-dive.md`; `publication/publication.json` binds the accepted target payloads to their Assembly and payload digests. Queue receipts and post verification remain control-plane evidence rather than report-day files.

## Operational Boundary

Runtime scripts, service credentials, local leases, process locks, queue internals, and scheduler configuration are not stored in this repository. They live in the project-control runtime and are operated through promoted tooling.

This repository should remain safe to mirror publicly:

- no service tokens;
- no local runtime secrets;
- no private chat transcripts;
- no scratch work that bypasses the structured evidence record;
- no manually edited control-state labels as a substitute for managed transitions.

## Current Status

The repository already contains completed report artifacts for some days and in-progress segment artifacts for later days. A day is complete only when its managed Gitea state, PRs, queue proof, publication issue, and completion sentinel agree. Do not infer completion from the presence of a directory alone.
