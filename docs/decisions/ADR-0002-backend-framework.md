# ADR-0002: Backend Framework

**Status:** Requires Product-Owner Approval

## Context

The idea allows ASP.NET Core or Python FastAPI. A Windows enterprise context favors .NET integration and FastAPI favors Python runtime and ecosystem fit.

## Options

### ASP.NET Core

- Strong Windows ecosystem and Entra integration fit.
- Established enterprise support.
- Adds a separate backend runtime from worker script development.

### Python FastAPI

- Existing idea preference and Python ecosystem.
- Fits Pester/Pytest and automation tooling.
- Requires deliberate Windows worker and Entra integration patterns.

## Recommendation

Use ASP.NET Core for the control plane if the organization prefers a strong Windows/.NET deployment model. FastAPI remains acceptable if Python is the approved platform standard.

The recommendation is not a final decision until the product owner and platform owners approve the framework.

## Traceability

- GP-001
- GP-002
- NFR-006
- NFR-007
- NFR-013
