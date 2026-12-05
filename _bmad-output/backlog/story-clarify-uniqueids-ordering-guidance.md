---
id: 2
type: story
title: "Clarify UniqueIds ordering guidance"
context: ["_bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation-retrospective.md", "src/libraries/Hexalith.Commons.UniqueIds/README.md", "_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
after: []
refined: false
hitl: false
risk: medium
---

# Clarify UniqueIds ordering guidance

## Description

Consumers can sort ULID strings correctly regardless of culture and know what concurrent generation guarantees. Maintainers can distinguish today’s ByteAether options-instance behavior from the historical implementation without rewriting delivery evidence.

## Requirements

- **REQ-01 — Ordering contract:** The active UniqueIds requirements guidance shall name ordinal string comparison as the contract for sorting generated ULIDs.
- **REQ-02 — Sorting example:** The package README shall demonstrate ordering a set of ULID strings with `StringComparer.Ordinal`.
- **REQ-03 — Consumer entry points:** Consumer-facing ordering guidance shall distinguish ordinal comparison from culture-sensitive defaults.
- **REQ-04 — Concurrent uniqueness:** The parallel generation example shall demonstrate uniqueness without claiming enumeration order from the unordered collection.
- **REQ-05 — Monotonic scope:** The ordering guidance shall limit same-millisecond monotonicity to generation order within a shared generator state.
- **REQ-06 — Architectural example:** The architecture guidance shall show the explicit monotonic options supported by the pinned ByteAether API.
- **REQ-07 — Version boundary:** The architecture guidance shall distinguish globally shared monotonic state in ByteAether 1.3.5 from per-options-instance state introduced in 1.4.1.

## Invariants & Boundaries

- The public generator still returns a string. No runtime, signature, or dependency change.
- Record the current interpretation of the delivered ordering requirement in UniqueIds guidance. Keep the completed epic, archived plan, and historical PRD intact.
- Keep ByteAether implementation details in maintainer guidance. Do not promise order of concurrent call completion, collection enumeration, or generation across independent processes.
- Risk is medium because culture-sensitive comparison can silently reorder events for consumers.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01–03 | Current ordering requirement and consumer guidance, including the package README, root Unique IDs summary, and public API docs | Ordinal comparison is named consistently. The package example produces ordinal order for unsorted input under `lt-LT`. | Read the guidance and run the example on the retrospective’s fixed pair |
| REQ-04–05 | Parallel example returns an unordered bag | Example checks distinct count. Guidance explains generation order without implying bag or completion order. | Read the example and its explanation |
| REQ-06–07 | Maintainer sample and version note checked against the pinned API and the upstream 1.4.1 release note | Sample uses the implemented options and monotonic mode. Note correctly places the 1.3.5 and 1.4.1 state models. | Check the sample against the pinned API and the upstream release note |

Verify: Use the package example to order the retrospective’s fixed pair under a non-default culture, then check the parallel example makes only its stated uniqueness assertion.

## References

- retrospective — _bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation-retrospective.md, A3 — Reconcile ordering and dependency guidance
- delivered requirements — _bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation.md, R1 and R3
- consumer guidance — src/libraries/Hexalith.Commons.UniqueIds/README.md, Method Reference and Thread Safety
- maintainer guidance — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Enforcement Rules (Tiered)
- sorting specification — https://github.com/ulid/spec#sorting
- versioned dependency contract — https://github.com/ByteAether/Ulid/releases/tag/v1.4.1, Breaking Changes / Migration Warnings
