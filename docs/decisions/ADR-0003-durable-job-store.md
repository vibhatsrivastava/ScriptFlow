# ADR-0003: Durable PostgreSQL Job Store

**Status:** Requires Product-Owner Approval

## Context

The idea lists Redis or a suitable queue. Redis is not durable without additional configuration and does not replace the system of record.

## Decision

Use PostgreSQL as the initial durable job store and queue. Redis is not introduced as a queue dependency.

## Rationale

- Fewer infrastructure components.
- Durable submission and result reconciliation.
- Simpler backup and recovery.
- Explicit leases support worker loss handling.

## Consequences

- Queue polling or notification strategy requires implementation.
- PostgreSQL is part of the execution-plane availability dependency.
- Redis or a broker is reconsidered if measured throughput or scale exceeds PostgreSQL capacity.

## Traceability

- EXEC-003
- EXEC-004
- EXEC-006
- NFR-002
- NFR-004
- NFR-010
