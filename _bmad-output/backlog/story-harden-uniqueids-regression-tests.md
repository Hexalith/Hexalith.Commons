---
id: 1
type: story
title: "Harden UniqueIds regression tests"
context: ["_bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation-retrospective.md"]
after: []
refined: false
hitl: false
risk: medium
---

# Harden UniqueIds regression tests

## Description

The UniqueIds maintainer can catch regressions in same-millisecond ordering, concurrent uniqueness, canonical ULID format, and legacy coexistence in the committed tests. The retrospective observed no runtime defect, but some existing tests can pass without exercising the behavior they claim to verify.

## Requirements

- **REQ-01 — Same timestamp:** The monotonicity test shall require at least one adjacent pair from sequential generation with the same encoded millisecond.
- **REQ-02 — Ordinal order:** WHEN an adjacent pair shares a millisecond, the monotonicity test shall require the later ID to compare strictly greater using ordinal comparison.
- **REQ-03 — Concurrent batches:** The concurrency test shall release multiple ready workers through a shared start gate before each generates a batch of ULIDs.
- **REQ-04 — Concurrent uniqueness:** WHEN all worker batches complete, the concurrency test shall require every generated ULID in the combined sample to be distinct.
- **REQ-05 — Canonical output:** The format test shall require 26 uppercase Crockford Base32 characters with a leading digit from 0 through 7.
- **REQ-06 — Legacy DateTime format:** WHEN repeated DateTime calls are interleaved with ULID generation, the coexistence test shall require the existing `yyyyMMddHHmmssfff` format.
- **REQ-07 — Legacy DateTime order:** WHEN repeated DateTime calls are interleaved with ULID generation, the coexistence test shall require strictly increasing DateTime IDs under ordinal comparison.
- **REQ-08 — Legacy Base64URL format:** WHEN repeated Base64URL calls are interleaved with ULID generation, the coexistence test shall require 22 unpadded Base64URL characters.

## Invariants & Boundaries

- Exercise the public UniqueIds API. No change to generator behavior, signatures, or package dependencies.
- Keep performance, clock rollback, and forced timestamp overflow outside this follow-up.
- Risk is medium because a test that passes without exercising the promised scenario can miss a regression in a shared ID generator.

## Verification

| Case / ID | Input / Condition | Expected Observable Output | Check Method |
| --- | --- | --- | --- |
| REQ-01–02 | Sequential sample with a bounded attempt to find adjacent IDs sharing the 10-character timestamp prefix | At least one equal-prefix pair is observed. An absent pair, tie, or inversion fails the check. | Committed monotonicity test |
| REQ-03–04 | Multiple workers staged behind the same release gate | Each worker produces a multi-ID batch. Total and ordinal-distinct counts both equal workers × batch size. | Committed concurrency test |
| REQ-05 | Generated ULIDs and a format check challenged with an otherwise valid-looking value beginning with `8` | Generated IDs match the canonical pattern. The out-of-range value does not. | Committed format check |
| REQ-06–08 | Repeated calls to all three strategies in an interleaved sequence | DateTime IDs keep their format and strict order. Base64URL IDs keep their length and alphabet. | Committed coexistence test |

Verify: Run the Hexalith.Commons.Tests project and confirm the strengthened cases pass with the existing regressions.

## References

- retrospective — _bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation-retrospective.md, A2 — Strengthen the UniqueIds tests
- delivered requirements — _bmad-output/initiative-commons/tickets/epic-sortable-unique-id-generation/epic-sortable-unique-id-generation.md, R1–R4
- format specification — https://github.com/ulid/spec#overflow-errors-when-parsing-base32-strings
