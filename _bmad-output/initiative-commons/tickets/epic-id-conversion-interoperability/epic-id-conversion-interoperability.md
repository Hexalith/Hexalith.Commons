---
type: epic
title: "ID Conversion & Interoperability"
parent: initiative-commons
status: done
covers: ["R6", "R7", "R8", "R9"]
sources: ["_bmad-output/initiative-commons/initiative-commons.md"]
companions: ["_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
risk: low
---

# ID Conversion & Interoperability

## Description

Developers can convert between ULID strings and Guids, extract timestamps from ULIDs, and bridge old/new ID systems with lossless round-trip conversion.

## Outcome

Extraction yields UTC timestamps. Guid conversion round-trips valid ULIDs without losing their identity, and invalid formats are rejected.

## Requirements

- R1 (parent R6): Developer can extract the creation timestamp from a ULID string as a `DateTimeOffset`
- R2 (parent R7): Developer can convert a ULID string to a `Guid`
- R3 (parent R8): Developer can convert a `Guid` to a ULID string
- R4 (parent R9): Developer can round-trip between ULID and Guid without data loss

## Constraints

Conversion preserves identity, not sort order (ADR-004). Do not expose ByteAether types (ADR-005). Follow the architecture’s exception-based validation (ADR-006).

## Done when

- Extraction yields UTC timestamps. Guid conversion round-trips valid ULIDs without losing their identity, and invalid formats are rejected.

## Boundaries

The conversion API does not guarantee that Guid comparisons preserve ULID sort order.

## References

- parent — _bmad-output/initiative-commons/initiative-commons.md, Requirements
- architecture — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Core Architectural Decisions
- v6 breakdown — _bmad-output/initiative-commons/archive-v6/epics.md, Epic 3
