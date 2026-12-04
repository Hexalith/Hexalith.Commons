---
type: initiative
title: "Commons"
status: done
sources: ["_bmad-output/initiative-commons/prd-commons/prd-commons.md"]
companions: ["_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
risk: low
---

# Commons

## Description

This historical initiative records the extension of Hexalith.Commons.UniqueIds with sortable, distributed-safe ULIDs, Base64URL compatibility for the existing unique-string method, and timestamp and Guid interoperability.

## Outcome

Hexalith developers can choose between DateTime, Base64URL, and ULID identifiers in a single helper, with chronological ordering available for distributed systems.

## Requirements

- R1 (FR-1): Developer can generate a sortable unique string identifier that is chronologically ordered and distributed-safe
- R2 (FR-2): Developer can generate a non-sortable unique string identifier encoded in Base64URL format
- R3 (FR-3): Developer can generate a datetime-based unique string identifier (existing, unchanged)
- R4 (FR-4): Developer can generate sortable IDs concurrently from multiple threads without duplicates
- R5 (FR-5): Developer can generate sortable IDs within the same millisecond that maintain monotonic ordering
- R6 (FR-6): Developer can extract the creation timestamp from a ULID string as a `DateTimeOffset`
- R7 (FR-7): Developer can convert a ULID string to a `Guid`
- R8 (FR-8): Developer can convert a `Guid` to a ULID string
- R9 (FR-9): Developer can round-trip between ULID and Guid without data loss
- R10 (FR-10): Developer can discover all ID generation methods via IntelliSense with XML documentation
- R11 (FR-11): Developer can determine which ID method to use from a README comparison table
- R12 (FR-12): Developer can see code examples for each method in the README
- R13 (FR-13): Developer can use all three ID strategies (DateTime, Base64URL, ULID) independently within the same application
- R14 (FR-14): Developer can adopt ULID for new code without affecting existing code that uses other ID methods

## Constraints

Historical PRD and architecture constraints for this delivery:

- NFR1: `GenerateSortableUniqueStringId()` completes in < 1 microsecond per call (matching ByteAether.Ulid benchmarks)
- NFR2: Zero heap allocations on the generation hot path beyond the returned string
- NFR3: Lock contention under concurrent load must not degrade throughput by more than 10% vs single-threaded
- NFR4: `GenerateUniqueStringId()` Base64URL update must not degrade performance compared to current `Replace`-based implementation
- NFR5: .NET 10+ target framework
- NFR6: No platform-specific dependencies — runs on Windows, Linux, macOS
- NFR7: ByteAether.Ulid version pinned in centralized `Directory.Packages.props`
- NFR8: ULID output conforms to the ULID specification — interoperable with any ULID implementation in any language
- ADR-001: Use ByteAether.Ulid (not Cysharp/Ulid as PRD specified) — overflow safety, .NET 10/C# 14 alignment
- ADR-002: Separate locks per ID strategy — rename existing `_lock` to `_dateTimeLock`, no cross-strategy contention
- ADR-003: Characterization test required for Base64URL backward compatibility (assert character set `A-Za-z0-9-_` and length 22 chars across 10,000 IDs)
- ADR-004: `ToGuid()` preserves identity not sort order — must document caveat in XML docs
- ADR-005: No ByteAether types in public API — use `string`, `Guid`, `DateTimeOffset` only
- ADR-006: Exception-based error handling — `ThrowIfNullOrWhiteSpace` + `FormatException` for invalid ULID format
- ADR-007: Default monotonic ordering — ULID spec compliant
- ADR-008: Static readonly field for `GenerationOptions` — CLR thread-safe init
- Add `ByteAether.Ulid` to `Directory.Packages.props` in `Hexalith.Builds` submodule (requires submodule approval)
- Follow 12-step test-gated implementation sequence from Architecture
- No new files — all changes in 4 existing files only
- Use type aliases (`BaUlid`, `BaGenerationOptions`) to avoid namespace collision
- Match existing test naming style (sentence-style PascalCase)

## Done when

- Sortable ULIDs are monotonic within a millisecond and unique under concurrent generation.
- DateTime and Base64URL methods retain their existing observable behavior.
- UTC timestamp extraction and lossless ULID-to-Guid round-trips are covered by the recorded verification.
- XML documentation, usage examples, and a comparison table make the strategies discoverable.

## Boundaries

The v6 MVP covers the static identifier helper and its documentation. The PRD lists a sortable value object, DDD integration, tracing middleware, and telemetry as future work.

## References

- prd — _bmad-output/initiative-commons/prd-commons/prd-commons.md, Executive Summary, Functional Requirements and Success Criteria
- architecture — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Core Architectural Decisions and Implementation Patterns

## Notes

- Decision: Restored from the v6 historical artifacts. Completion is taken from the archived sprint tracker. This migration did not rerun product verification.
