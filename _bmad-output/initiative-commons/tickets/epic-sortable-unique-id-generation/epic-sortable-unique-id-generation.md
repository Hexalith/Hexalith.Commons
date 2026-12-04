---
type: epic
title: "Sortable Unique ID Generation"
parent: initiative-commons
status: done
covers: ["R1", "R4", "R5", "R14"]
sources: ["_bmad-output/initiative-commons/initiative-commons.md"]
companions: ["_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
risk: low
---

# Sortable Unique ID Generation

## Description

Developers can generate chronologically sortable, distributed-safe ULID identifiers — the core capability for event sourcing, aggregate snapshots, and any use case requiring natural ordering.

## Outcome

The recorded tests verify format, chronological ordering, concurrency, and monotonicity without legacy regressions.

## Requirements

- R1 (parent R1): Developer can generate a sortable unique string identifier that is chronologically ordered and distributed-safe
- R2 (parent R4): Developer can generate sortable IDs concurrently from multiple threads without duplicates
- R3 (parent R5): Developer can generate sortable IDs within the same millisecond that maintain monotonic ordering
- R4 (parent R14): Developer can adopt ULID for new code without affecting existing code that uses other ID methods

## Constraints

Keep the generation API string-only with monotonic options and thread-safe initialization (ADR-005, ADR-007, ADR-008). The story deferred performance benchmarking of NFR1–NFR3.

## Done when

- The recorded tests verify format, chronological ordering, concurrency, and monotonicity without legacy regressions.

## Boundaries

Timestamp extraction and Guid interoperability are covered by Epic 3.

## References

- parent — _bmad-output/initiative-commons/initiative-commons.md, Requirements
- architecture — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Core Architectural Decisions
- v6 breakdown — _bmad-output/initiative-commons/archive-v6/epics.md, Epic 2
