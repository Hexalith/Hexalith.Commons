---
type: epic
title: "Foundation & Backward Compatibility"
parent: initiative-commons
status: done
covers: ["R2", "R3", "R13"]
sources: ["_bmad-output/initiative-commons/initiative-commons.md"]
companions: ["_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
risk: low
---

# Foundation & Backward Compatibility

## Description

Developers can trust that existing ID methods (`GenerateDateTimeId()`, `GenerateUniqueStringId()`) continue to work identically after the ByteAether.Ulid dependency is added, the lock strategy is refactored, and Base64URL output is verified.

## Outcome

The centrally pinned dependency is available. DateTime and Base64URL outputs retain their existing contract, and the identifier strategies use isolated state.

## Requirements

- R1 (parent R2): Developer can generate a non-sortable unique string identifier encoded in Base64URL format
- R2 (parent R3): Developer can generate a datetime-based unique string identifier (existing, unchanged)
- R3 (parent R13): Developer can use all three ID strategies (DateTime, Base64URL, ULID) independently within the same application

## Constraints

Use centralized ByteAether.Ulid versioning (ADR-001, NFR7), isolate DateTime synchronization (ADR-002), and preserve Base64URL outputs without degrading the existing method (ADR-003, NFR4).

## Done when

- The centrally pinned dependency is available. DateTime and Base64URL outputs retain their existing contract, and the identifier strategies use isolated state.

## Boundaries

Sortable ULID generation and its API are covered by Epic 2.

## References

- parent — _bmad-output/initiative-commons/initiative-commons.md, Requirements
- architecture — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Core Architectural Decisions
- v6 breakdown — _bmad-output/initiative-commons/archive-v6/epics.md, Epic 1
