# ADR-0007: Policy Engine Location and Format

**Status:** Requires Product-Owner Approval

## Context

The requirements require declarative, versioned and auditable policies, but do not prescribe a policy language or provider.

## Decision

Keep policy evaluation inside the control plane initially, using versioned declarative policy documents and a replaceable policy evaluator adapter.

## Rationale

- Enforces policy before queueing and before worker dispatch.
- Avoids UI- or script-defined authorization.
- Allows policy testing and versioned audit records.
- Does not require a separate policy service for MVP.

## Consequences

- Policy language and test format require approval.
- Policy evaluation throughput must be measured.
- A separately deployed policy engine is reconsidered if independent scaling is justified.

## Traceability

- POLICY-001
- POLICY-002
- POLICY-003
- POLICY-004
- POLICY-005
- GOV-001
