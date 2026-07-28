# MIP Worker Skill — Publication Payload

Turn the exact approved Assembly into the ready-to-publish payload for every declared target. Compose and render only; originate nothing.

## Inputs

The instruction supplies the pinned publication mode and ordered target set, the exact approved `assembly.json` and its bound assessment, plus the machine-rendered `deterministic-publication.json`. The deterministic publication is the canonical submission subject computed from that same approved Assembly; those approved bytes remain the sole factual basis.

## Procedure

1. Verify that `deterministic-publication.json` binds the commissioned Assembly projection and assessment digests and contains exactly the declared targets in their declared order.
2. Submit the exact unchanged text of `deterministic-publication.json`. CommonMark attachment paths, UTF-8 byte ranges, numeric citation compression, reference punctuation, body byte counts, and payload digests are mechanical product rules; never reconstruct or normalize them.
3. Verify the rendered result preserves every attached Assembly assertion and claim binding. It may not add a claim, alter a figure, or drop a caveat.
4. Verify internal `{{claim:<id>}}` markers were replaced by compact numeric-full citations and claim ids do not appear in visible prose.
5. Verify each body ends with `## References` and full, untruncated publisher, title, publication date when available, and full HTTPS URL. Visible references deduplicate only by canonical URL plus publisher while retaining every original reference id in the citation map.
6. Verify the structured assertion ledger binds each source CommonMark AST/UTF-8 byte range and rendered-body byte range to its exact claim refs and visible citation numbers.
7. Verify the claim-to-reference-to-visible-number map, exact post-JSON byte count, and deterministic payload digest. The hard limit is 8191 bytes and the safe target is 7600 bytes.

## Acceptance

- Exact approved-Assembly derivation; no unsupported claim, changed number, lost caveat, secret, private path, session, or credential detail.
- Every assertion, claim, provenance path, source, visible number, digest, and byte count resolves exactly.
- The result validates against the supplied closed publication-submission schema before `idao_submit`.

## Output

Submit one JSON object containing the exact Assembly projection/assessment binding and the ordered target payloads. Queue kind and idempotency key are environment-owned and must not be invented.
