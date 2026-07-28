# MIP Worker Skill — Report Assembly

Status: DRAFT 3

Merge the five exact approved segment inputs in the supplied macro, US, EU, Asia, and sentiment order. Bind their exact subject and assessment digests, and cover every accepted reference, provenance, claim, and gap through the closed origin ledgers.

Derive the assembly reporting window mechanically from those inputs: use the earliest `startInclusive`, the latest `endExclusive`, and the latest `asOf`. Copy the selected timestamp strings exactly; never narrow a segment window or invent a later observation time.

Deduplicate only equal nodes with the same id and retain every segment origin. Never rename, overwrite, or originate a graph node. The report, overview, and deep dive may compose prose, but each claim marker must follow its own unambiguous assertion in the same CommonMark block; adjacent markers may not share one assertion. Every marker resolves to a selected approved claim, and overview and deep dive bind the same ordered claims. Keep overview and deep dive concise: their deterministic numeric-full publication rendering, including complete visible references, must not exceed 8,191 post-JSON bytes per target and should target 7,600 bytes or less. Local assessment computes this exact downstream rendering before review.

Submit one coordinate-free JSON object conforming to the supplied assembly schema. Its manifest must exactly index the segment order, ledgers, and surface claim bindings. If accepted inputs conflict under the closed rules, stop instead of inventing a merge.
