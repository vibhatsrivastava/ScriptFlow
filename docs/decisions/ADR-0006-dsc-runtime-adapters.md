# ADR-0006: Separate DSC 3.0 and Legacy PSDSC Adapters

**Status:** Requires Product-Owner Approval

## Context

DSC 3.0 and legacy PSDSC have different operational models. The idea explicitly prohibits assumptions of feature parity.

## Decision

Represent DSC 3.0 and legacy PSDSC as separate adapters behind a ScriptFlow DSC management module.

## Rationale

- Avoids pretending one runtime provides the other's features.
- Allows capability discovery and explicit unsupported operations.
- Keeps ScriptFlow assignment, policy and compliance orchestration independent of the runtime.

## Consequences

- Phase 3 begins only after compatibility proofs.
- Configuration formats and result models differ by adapter.
- Product behavior must identify unsupported runtime capabilities.

## Traceability

- DSC-001
- DSC-002
- DSC-005
- DSC-006
- DSC-007
- DSC-008
- DSC-013
