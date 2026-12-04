---
id: 3
type: story
title: "Verify central dependency handoffs"
context: ["_bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/tickets/story-implement-sortable-unique-id-generation-plan.md", "AGENTS.md"]
after: []
refined: true
hitl: false
risk: medium

---

# Verify central dependency handoffs

## Description

Commons maintainers can show that a feature adding a centrally pinned package restores or builds from the revision that actually lands. The original UniqueIds landing lacked its central pin and was repaired, so this ticket addresses delivery evidence for future handoffs.

Source: UniqueIds retrospective (2026-12-04), action A1.

## Requirements

- **REQ-01 — Exact revisions:** WHEN a Commons feature introduces a centrally pinned dependency, the handoff procedure shall require verification from the exact landing revision with its committed Builds gitlink.
- **REQ-02 — Pin identity:** The handoff evidence shall identify the newly referenced package and resolved central version.
- **REQ-03 — Reproducible result:** The handoff evidence shall record the restore or build command, its outcome, the landing commit, and the Builds commit used.
- **REQ-04 — Mismatched evidence:** IF verification used a different Builds revision, THEN the procedure shall treat that result as insufficient evidence for the landing revision.

## Invariants & Boundaries

- Document a Commons maintainer practice using existing checks. No new CI gate and no change to workflows, the Builds gitlink, central pins, or other Hexalith.CiCd-owned files.
- The UniqueIds pin is already repaired. No dependency change or reopening of the delivery is needed.
- Risk is medium because a missing central pin can prevent a clean checkout from restoring.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01–03 | A feature adding a central dependency, or the repaired UniqueIds delivery as a worked example | A maintainer can locate both exact revisions, the package and version, and a successful restore or build command with its result in the delivery evidence. | Walk through the documented procedure against one matching revision pair |
| REQ-04 | Original UniqueIds landing, whose committed Builds revision did not contain the pin, contrasted with a locally newer Builds checkout | The newer checkout’s result does not qualify as evidence for the original landing. The documented `NU1010` result is attributed to the actual committed revision pair. | Use the documented first-landing failure to check the rejection case |

Historical example: the first landing (`b384031`, Builds `a8bd4b7`) failed restore with `NU1010`. The repaired landing (`30f23f0`, Builds `8314804`) restored successfully with ByteAether.Ulid 1.3.5.

Verify: Find a single evidence record that ties the successful restore or build, the package pin, and both revisions together without any uncommitted dependency changes.

## References

- [first landing](https://github.com/Hexalith/Hexalith.Commons/commit/b384031ea49635244d7b0c7af67537a4b1c35948)
- [pin repair](https://github.com/Hexalith/Hexalith.Commons/commit/30f23f090cfc373b1265866f0661976e534f592e)
- repository policy — AGENTS.md, Git and Submodules and Hexalith.CiCd ownership block
