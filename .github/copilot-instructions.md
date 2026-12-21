# ScriptFlow Copilot Instructions

## Repository State

- This repository currently contains product requirements, architecture documents, task planning and repository guidance. It does not contain an application source tree, package manifest or implemented test suite.
- Do not invent build, lint or test commands while the repository is still documentation-only. Before implementation, inspect the selected task and the approved design documents.

## Source Documents

- Start with [docs/requirements.md](../docs/requirements.md) for behavior and acceptance criteria.
- Use [docs/architecture.md](../docs/architecture.md) for system boundaries and component responsibilities.
- Use [docs/database-design.md](../docs/database-design.md), [docs/api-design.md](../docs/api-design.md), [docs/security-architecture.md](../docs/security-architecture.md), and [docs/deployment-design.md](../docs/deployment-design.md) for detailed implementation guidance.
- Use [docs/tasks.md](../docs/tasks.md) to implement one named task at a time. If no task ID is supplied, stop and ask which task to implement.
- Read [docs/open-questions.md](../docs/open-questions.md) and [docs/decisions/](../docs/decisions/) before work that could depend on a blocked product or architecture decision.
- Preserve requirement traceability to the existing requirement IDs, such as `SCRIPT-001`, `EXEC-003`, `DSC-007` and `SEC-001`.

## Build, Test, and Validation

No application build or test runner exists in the current repository state.

Repository-level validation available on Windows:

```powershell
git --no-pager diff --check
git --no-pager status --short
```

Do not assume a framework-specific test command until a solution manifest, project file or test package is added. When implementation is added, discover the project runner from its manifest and add a task-specific single-test command here.

## Architecture

The approved target is a modular monolith control plane with separately deployable execution workers:

- The control plane owns APIs, authentication, authorization, policy evaluation, script/workflow/DSC records, scheduling, approvals, worker registration and audit.
- Execution workers claim jobs, execute PowerShell and report results; they must not mutate governance, policy or audit state.
- The initial system of record is PostgreSQL. The approved design proposes a PostgreSQL-backed durable job store rather than a separate Redis queue.
- The UI direction is React and TypeScript. The backend framework is not yet approved: ASP.NET Core and FastAPI remain alternatives.
- PowerShell 5.1 and 7.x require separate worker/runtime capability handling.
- DSC 3.0 and legacy PSDSC require separate adapters; their capabilities must not be assumed to be equivalent.
- External systems such as Git, Vault, Entra ID/OIDC, Teams, email and ITSM are modular providers and must not become core execution dependencies.

## Repository Conventions

- [AGENTS.md](../AGENTS.md) is the repository-level execution policy. Follow its task-selection, scope, blocked-decision and reporting rules.
- MVP work is represented in the task backlog before Phase 2, Phase 3 and future capabilities.
- The control-plane API is REST/JSON and authenticated; all protected operations require backend authorization rather than UI-only checks.
- The execution plane must revalidate authorization and approval before dispatch and worker execution.
- Never store or log plaintext credentials, tokens or secret values. Use secret references and short-lived provider resolution.
- Approval, automation, policy, functional identity and execution records must retain exact version references.
- Database changes must use migrations and preserve audit and execution traceability.
- DSC remediation must capture proposed changes and targets and perform or schedule reassessment.
- Do not implement unresolved ADR choices or invent product behavior from open questions.

## Change Scope

- Modify only files named by the selected task or explicitly requested by the user.
- Do not amend requirements, architecture or ADR documents unless the task explicitly includes those documents.
- Add or update tests for every functional change once implementation exists.
- Use Windows-style PowerShell commands for Windows-specific verification.
- At completion, report modified files, commands/tests executed and any known limitations.
