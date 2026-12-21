# ADR-0004: Worker Authentication and Communication

**Status:** Requires Product-Owner Approval

## Context

Workers are independently deployable and require authenticated job claiming, result reporting and revocation.

## Recommendation

Use authenticated HTTPS worker polling or claim APIs with:

- Unique worker identity.
- mTLS or an approved equivalent.
- Short-lived session/job lease tokens.
- Capability and environment scope.
- Replay and stale lease rejection.

WebSockets are not required for worker control traffic.

## Consequences

- Certificate or workload identity provisioning is required.
- Worker registration and revocation must be operationally managed.
- Job transport details require deployment-specific validation.

## Traceability

- SEC-007
- EXEC-001
- EXEC-002
- EXEC-008
- GOV-001
