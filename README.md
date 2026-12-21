# ScriptFlow

ScriptFlow is a planned platform for governed PowerShell automation, workflow orchestration and infrastructure configuration assurance.

## Status

ScriptFlow is in the planning and design stage. This repository currently contains product and engineering documentation; application code, installation instructions and runnable tests are not yet available. The requirements and architecture documents are labeled as drafts, and several architecture decisions require approval.

## Planned capabilities

- Manage and version reusable PowerShell scripts.
- Execute and monitor scripts and workflows through controlled workers.
- Apply authorization, policy, approvals and audit controls.
- Assess configuration compliance and remediate drift using Desired State Configuration (DSC).

The proposed architecture separates a modular control plane from independently deployable execution workers. See the [architecture](docs/architecture.md) for details.

## Documentation

| Document | Purpose |
|---|---|
| [Product idea](docs/idea.md) | Vision and product scope |
| [Requirements](docs/requirements.md) | Functional, security and non-functional requirements |
| [Requirements traceability](docs/requirements-traceability-matrix.md) | Links between the idea and requirements |
| [Open questions](docs/open-questions.md) | Unresolved product and technical decisions |
| [Architecture](docs/architecture.md) | System boundaries and design |
| [Database design](docs/database-design.md) | Data entities and relationships |
| [API design](docs/api-design.md) | API boundaries and operations |
| [Security architecture](docs/security-architecture.md) | Trust boundaries and security controls |
| [Deployment design](docs/deployment-design.md) | Environments, deployment and recovery |
| [Architecture decisions](docs/decisions/README.md) | Proposed decisions and approval status |
| [Implementation backlog](docs/tasks.md) | Phased epics, tasks and dependencies |

## Before implementation

Review the requirements and architecture, resolve the relevant [open questions](docs/open-questions.md), and approve the decisions that block the selected task. The [implementation backlog](docs/tasks.md) identifies the initial decision and foundation work.

## License

Licensed under the [Apache License 2.0](LICENSE).
