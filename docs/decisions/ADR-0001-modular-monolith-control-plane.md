# ADR-0001: Modular Monolith for the Initial Control Plane

**Status:** Proposed  
**Date:** 2026-12-21

## Context

ScriptFlow has independent modules but no requirement for independently deployable control-plane services in the MVP.

## Decision

Use a modular monolith for the initial control plane. Execution workers remain independently deployable.

## Rationale

- Reduces initial operational complexity.
- Preserves clear module boundaries and in-process interfaces.
- Allows future extraction of modules if independent scaling or ownership is justified.
- Matches the requirement to avoid unnecessary microservices.

## Consequences

- Control-plane modules share an application runtime and deployment.
- Module boundaries require repository and interface discipline.
- Independent control-plane module scaling requires a later ADR.

## Traceability

- GP-001
- NFR-006
- NFR-007
- NFR-013
