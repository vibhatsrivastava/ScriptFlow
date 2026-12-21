# ADR-0005: HashiCorp Vault for Secret References

**Status:** Proposed

## Context

The idea requires HashiCorp Vault integration and prohibits plaintext credential storage.

## Decision

Use HashiCorp Vault as the initial secret provider abstraction. Store secret references, not secret values.

## Rationale

- Matches the approved initial priority.
- Supports short-lived credentials and workload identity patterns.
- Keeps provider details behind an adapter.

## Consequences

- Vault availability is required for secret-dependent execution.
- Worker workload identity patterns require validation.
- Vault provider failures must deny secret-dependent work safely.

## Traceability

- SEC-001
- SEC-002
- SEC-003
- EXEC-007
- DATA-003
