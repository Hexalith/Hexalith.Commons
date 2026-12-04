---
type: epic
title: "API Documentation & Discoverability"
parent: initiative-commons
status: done
covers: ["R10", "R11", "R12"]
sources: ["_bmad-output/initiative-commons/initiative-commons.md"]
companions: ["_bmad-output/initiative-commons/architecture-commons/architecture-commons.md"]
risk: low
---

# API Documentation & Discoverability

## Description

Developers can discover all ID strategies via IntelliSense XML docs and a README comparison table with code examples, enabling 30-second decision-making.

## Outcome

Public methods have XML documentation. The package README compares the strategies and shows usage and installation.

## Requirements

- R1 (parent R10): Developer can discover all ID generation methods via IntelliSense with XML documentation
- R2 (parent R11): Developer can determine which ID method to use from a README comparison table
- R3 (parent R12): Developer can see code examples for each method in the README

## Constraints

Explain identity versus sort order and timestamp semantics for non-ULID Guids (ADR-004). Document the public library types, not ByteAether internals (ADR-005).

## Done when

- Public methods have XML documentation. The package README compares the strategies and shows usage and installation.

## Boundaries

This epic documents the public methods rather than introducing another ID strategy.

## References

- parent — _bmad-output/initiative-commons/initiative-commons.md, Requirements
- architecture — _bmad-output/initiative-commons/architecture-commons/architecture-commons.md, Core Architectural Decisions
- v6 breakdown — _bmad-output/initiative-commons/archive-v6/epics.md, Epic 4
