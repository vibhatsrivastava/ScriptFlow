# ScriptFlow Implementation Task Backlog

**Status:** Draft for implementation planning  
**Sources:** [idea.md](./idea.md), [requirements.md](./requirements.md), [architecture.md](./architecture.md), [database-design.md](./database-design.md), [api-design.md](./api-design.md), [security-architecture.md](./security-architecture.md), [deployment-design.md](./deployment-design.md)

## 1. Purpose

This document decomposes the approved architecture and requirements into epics, user stories and implementation tasks. A coding agent should be able to select one task, follow its dependencies and implement it without changing architectural boundaries or redesigning unrelated functionality.

Application code is not part of this document.

## 2. Backlog Conventions

### 2.1 Priority

- **P0**: MVP blocker.
- **P1**: MVP required or high-value enterprise dependency.
- **P2**: Phase 2 or later.
- **P3**: Phase 3/4/future.

### 2.2 Type

- **DB**: Database/schema/migration.
- **BE**: Backend/control-plane.
- **FE**: Frontend.
- **WK**: Execution worker.
- **SEC**: Security.
- **TEST**: Automated test.
- **OPS**: CI/CD/deployment/operations.
- **DOC**: Documentation.
- **DSC**: Desired State Configuration.

### 2.3 Task Format

Every task includes:

- User story or implementation objective.
- Requirement mapping.
- Dependencies.
- Implementation scope.
- Acceptance criteria.
- Verification.

Dependencies use task IDs. Tasks marked P0 must be sequenced before later MVP tasks.

## 3. Milestones

| Milestone | Goal | Exit Evidence |
|---|---|---|
| M0 Architecture decisions | Resolve implementation choices that block delivery | Approved ADRs and open-question decisions |
| M1 Platform foundation | Build, database, authentication, authorization and audit baseline | Secure API and UI skeleton pass CI |
| M2 Script MVP | Create, version and publish approved scripts | Script lifecycle E2E passes |
| M3 Execution MVP | Execute scripts through controlled workers | Script execution E2E passes in test environment |
| M4 Workflow MVP | Create and execute sequential workflows | Workflow E2E passes |
| M5 Operational MVP | Dashboard, logs, worker management and deployment | MVP acceptance demonstration |
| M6 Enterprise workflows | Branches, scheduling, approvals and integrations | Phase 2 acceptance suite |
| M7 DSC | Assign, assess, detect drift and remediate | Phase 3 runtime compatibility suite |
| M8 Advanced capabilities | Portal, marketplace, analytics and AI later | Approved phase backlog |

## 4. Epic E0 – Engineering Foundation

### Story E0-US1 – Establish approved implementation baseline

**TASK-E0-001 – Resolve blocking architecture decisions**

- **Priority:** P0
- **Type:** DOC
- **Requirements:** GP-001, GP-002, NFR-006, NFR-013
- **Dependencies:** None
- **Scope:** Record final backend framework, queue implementation, worker transport and policy-engine decisions.
- **Acceptance criteria:**
  - ADR-0002, ADR-0003, ADR-0004 and ADR-0007 have approved dispositions.
  - Any unresolved question identifies an owner and required decision date.
- **Verification:** Architecture review and ADR approval record.

**TASK-E0-002 – Create application solution/module structure**

- **Priority:** P0
- **Type:** BE
- **Requirements:** GP-001, NFR-006, NFR-007
- **Dependencies:** E0-001
- **Scope:** Create the modular monolith boundaries for IAM, governance, script, workflow, execution, worker, monitoring, scheduling and integration modules.
- **Acceptance criteria:**
  - Module folders/projects reflect architecture boundaries.
  - No module references another module's database entities or repositories.
  - Shared contracts are defined in explicit interfaces.
- **Verification:** Unit build and architecture boundary test.

**TASK-E0-003 – Add database migration and test project foundation**

- **Priority:** P0
- **Type:** DB/TEST
- **Requirements:** DATA-001, DATA-002, NFR-006
- **Dependencies:** E0-001
- **Scope:** Add migration tooling, test database setup and migration smoke test.
- **Acceptance criteria:**
  - A clean migration creates the approved baseline.
  - Re-running migrations is safe.
  - A test database can be isolated per test run.
- **Verification:** Migration test and clean-database build.

**TASK-E0-004 – Create React/TypeScript UI foundation**

- **Priority:** P0
- **Type:** FE
- **Requirements:** GP-001, NFR-008, NFR-009
- **Dependencies:** E0-001
- **Scope:** Create application shell, routing, authenticated layout, design system foundation and API client.
- **Acceptance criteria:**
  - Public routes are separated from authenticated routes.
  - API client supplies correlation ID and handles standard error responses.
  - Shell meets the approved accessibility baseline.
- **Verification:** Component tests and accessibility smoke test.

**TASK-E0-005 – Add CI/CD baseline**

- **Priority:** P0
- **Type:** OPS
- **Requirements:** NFR-006, NFR-013
- **Dependencies:** E0-002, E0-003, E0-004
- **Scope:** Build control plane, UI and database migrations; run unit tests and dependency scanning.
- **Acceptance criteria:**
  - A PR produces build, test and scan results.
  - Database migrations run against a clean test database.
  - Docker/package artifacts have immutable build versions.
- **Verification:** CI pipeline run.

**TASK-E0-006 – Establish structured logging and correlation**

- **Priority:** P0
- **Type:** BE/SEC/TEST
- **Requirements:** MON-003, MON-004, NFR-014, API-003
- **Dependencies:** E0-002
- **Scope:** Add structured logging, correlation IDs, log levels and secret-safe log fields.
- **Acceptance criteria:**
  - Every API and execution record has a correlation ID.
  - Representative credential values are redacted in test logs.
  - Health endpoints expose liveness/readiness.
- **Verification:** Unit and integration logging tests.

**TASK-E0-007 – Create environment configuration model**

- **Priority:** P0
- **Type:** BE/OPS
- **Requirements:** GP-003
- **Dependencies:** E0-003
- **Scope:** Define development, testing, UAT and production configuration, including environment status and secrets references.
- **Acceptance criteria:**
  - Environment is required by controlled API operations.
  - Production configuration cannot use development authentication settings.
  - Environment values are validated at startup.
- **Verification:** Configuration unit tests and startup tests.

**TASK-E0-008 – Implement database audit append foundation**

- **Priority:** P0
- **Type:** DB/BE/SEC
- **Requirements:** GOV-002, NFR-011, DATA-001
- **Dependencies:** E0-003
- **Scope:** Add audit event entity, repository insert/read interface and database permissions preventing normal update/delete.
- **Acceptance criteria:**
  - Audit insert is attributable to actor and correlation ID.
  - Normal application role cannot update or delete an audit event.
  - Audit record types have stable names.
- **Verification:** Database permission test and unit repository test.

## 5. Epic E1 – Identity, Authorization and Governance

### Story E1-US1 – Authenticate human users

**TASK-E1-001 – Implement local development authentication**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** AUTH-001, AUTH-002
- **Dependencies:** E0-002
- **Scope:** Implement secure local login/session for development only.
- **Acceptance criteria:**
  - Development configuration enables local authentication.
  - Production configuration rejects local authentication.
  - Logout and session expiry revoke access.
- **Verification:** Authentication unit/integration tests.

**TASK-E1-002 – Implement OIDC and Entra integration**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** AUTH-001, AUTH-002
- **Dependencies:** E0-002, E0-007
- **Scope:** Implement OIDC token validation and approved claim-to-user mapping.
- **Acceptance criteria:**
  - Issuer, audience and signature are validated.
  - Unapproved claims do not grant roles.
  - Disabled and expired users cannot authenticate.
- **Verification:** Identity-provider integration tests and negative token tests.

**TASK-E1-003 – Implement user, role and permission tables**

- **Priority:** P0
- **Type:** DB
- **Requirements:** AUTH-003, ADMIN-001
- **Dependencies:** E0-003
- **Scope:** Create migrations and repositories for users, roles, permissions, user-role and explicit deny records.
- **Acceptance criteria:**
  - Permission records include scope type.
  - Explicit deny has a persisted precedence value.
  - Role assignments can have environment/target scope.
- **Verification:** Migration and repository tests.

**TASK-E1-004 – Implement backend authorization service**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** AUTH-003, POLICY-004, SEC-004
- **Dependencies:** E1-002, E1-003
- **Scope:** Implement permission evaluation for user, operation, resource, environment and target.
- **Acceptance criteria:**
  - Allow/deny decisions are deterministic.
  - Explicit deny overrides inherited allow.
  - UI and API use the same service.
- **Verification:** Authorization matrix unit tests.

**TASK-E1-005 – Add permission-protected API middleware**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** GP-002, AUTH-003, API-001
- **Dependencies:** E1-004
- **Scope:** Add standard authentication/permission middleware and secret-safe errors.
- **Acceptance criteria:**
  - Unauthenticated requests return 401.
  - Unauthorized requests return 403.
  - Resource/target restriction failures do not expose hidden records.
- **Verification:** API security tests.

### Story E1-US2 – Manage functional identities and policy

**TASK-E1-006 – Create functional identity entities and API**

- **Priority:** P0
- **Type:** DB/BE
- **Requirements:** SEC-002, SEC-003, SEC-004
- **Dependencies:** E1-003
- **Scope:** Implement functional identity CRUD, lifecycle, owners, permitted assets, environments and targets.
- **Acceptance criteria:**
  - Credential values are never accepted or returned.
  - Expired/disabled identities cannot be resolved.
  - Identity changes create audit events.
- **Verification:** Unit/API/audit tests.

**TASK-E1-007 – Implement policy version entities**

- **Priority:** P0
- **Type:** DB/BE
- **Requirements:** POLICY-001, POLICY-002
- **Dependencies:** E1-003
- **Scope:** Store policy and policy versions with validation and publication state.
- **Acceptance criteria:**
  - Only published policy versions affect execution.
  - Draft policy changes do not alter historical evaluations.
  - Policy validation result is persisted.
- **Verification:** Migration/repository/API tests.

**TASK-E1-008 – Implement declarative policy evaluator**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** POLICY-002, POLICY-003, POLICY-004, POLICY-005
- **Dependencies:** E1-004, E1-007
- **Scope:** Implement backend policy evaluation for user, asset, identity, target, environment and operation.
- **Acceptance criteria:**
  - Denied operations produce structured denial reasons.
  - Missing profile/policy/identity denies execution.
  - Policy evaluation is not callable from UI/script logic.
- **Verification:** Policy decision matrix and negative tests.

**TASK-E1-009 – Implement governance profile binding**

- **Priority:** P0
- **Type:** DB/BE
- **Requirements:** POLICY-003, GOV-001
- **Dependencies:** E1-006, E1-007, E1-008
- **Scope:** Bind script/workflow versions to policy, functional identity, permissions, environment/target scope and HITL requirements.
- **Acceptance criteria:**
  - Production execution fails if binding is missing or invalid.
  - Binding references exact automation and policy versions.
  - Binding changes create audit history.
- **Verification:** Unit/API integration tests.

**TASK-E1-010 – Implement user and role administration UI**

- **Priority:** P1
- **Type:** FE
- **Requirements:** ADMIN-001
- **Dependencies:** E1-003, E1-005
- **Scope:** Build role/permission management screens and user status controls.
- **Acceptance criteria:**
  - Available permissions reflect backend catalog.
  - Explicit deny is visible and cannot be hidden by inherited grants.
  - Changes require authorized permission and are audited.
- **Verification:** FE component/E2E tests.

**TASK-E1-011 – Implement Vault secret reference adapter**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** SEC-001, DATA-003
- **Dependencies:** E1-006
- **Scope:** Implement Vault reference validation and short-lived secret resolution interface.
- **Acceptance criteria:**
  - No secret value is persisted.
  - A secret reference cannot resolve outside the identity/target scope.
  - Resolution failures deny secret-dependent execution.
- **Verification:** Adapter unit tests and Vault integration tests.

**TASK-E1-012 – Implement audit event emission for governance actions**

- **Priority:** P0
- **Type:** BE/SEC
- **Requirements:** GOV-002, NFR-011
- **Dependencies:** E0-008, E1-004, E1-008
- **Scope:** Emit audit events for identity, role, policy, profile and functional identity changes.
- **Acceptance criteria:**
  - Actor, action, time, resource and correlation fields are present.
  - Security records cannot be changed through normal APIs.
  - Failed authorization decisions are auditable where permitted.
- **Verification:** Audit integration tests.

## 6. Epic E2 – Script Library

### Story E2-US1 – Manage script assets and versions

**TASK-E2-001 – Add script and script-version database entities**

- **Priority:** P0
- **Type:** DB
- **Requirements:** SCRIPT-001, SCRIPT-002, DATA-001
- **Dependencies:** E0-003
- **Scope:** Implement script, category/folder, version, parameter and test-result entities.
- **Acceptance criteria:**
  - Script versions are immutable after publication.
  - Parameters include type, required, validation and secret reference.
  - Historical data remains when scripts are deprecated/deleted.
- **Verification:** Migration and repository tests.

**TASK-E2-002 – Implement script CRUD API**

- **Priority:** P0
- **Type:** BE/API
- **Requirements:** SCRIPT-001, SCRIPT-002, API-001
- **Dependencies:** E1-005, E2-001
- **Scope:** Implement create, view, edit, delete and folder/category operations.
- **Acceptance criteria:**
  - Permission checks are enforced.
  - Source content is not exposed to unauthorized users.
  - Deleting a script does not remove execution history.
- **Verification:** API unit/integration tests.

**TASK-E2-003 – Implement script lifecycle state machine**

- **Priority:** P0
- **Type:** BE
- **Requirements:** SCRIPT-003, POLICY-003
- **Dependencies:** E2-001
- **Scope:** Implement Draft, Development, Testing, Approved, Published and Deprecated transitions.
- **Acceptance criteria:**
  - Invalid transitions are rejected.
  - Only approved/published versions can be production eligible.
  - Lifecycle changes are audited.
- **Verification:** State transition unit tests.

**TASK-E2-004 – Implement script metadata UI**

- **Priority:** P0
- **Type:** FE
- **Requirements:** SCRIPT-001, SCRIPT-002
- **Dependencies:** E0-004, E2-002
- **Scope:** Build script list/detail/editor, metadata and parameter forms.
- **Acceptance criteria:**
  - Validation errors identify missing required fields.
  - Lifecycle and publication status are visible.
  - UI hides controls when permissions are absent.
- **Verification:** Component/E2E tests.

**TASK-E2-005 – Implement script upload and source storage**

- **Priority:** P0
- **Type:** BE
- **Requirements:** SCRIPT-001, GP-004
- **Dependencies:** E2-001
- **Scope:** Accept uploaded script content and persist content by immutable version/reference.
- **Acceptance criteria:**
  - Upload creates a new version.
  - Upload/revision data is attributable.
  - File size and format limits are enforced.
- **Verification:** Upload API tests.

**TASK-E2-006 – Implement script publication validation**

- **Priority:** P1
- **Type:** BE/SEC
- **Requirements:** SCRIPT-006, SEC-005
- **Dependencies:** E1-008, E2-003
- **Scope:** Validate signature status, PSScriptAnalyzer, Pester, dependency and policy requirements before publication.
- **Acceptance criteria:**
  - Publication is denied when configured checks fail.
  - Findings and evidence are attached to the version.
  - An authorized override is auditable.
- **Verification:** Publication unit/integration tests.

**TASK-E2-007 – Integrate PSScriptAnalyzer/Pester provider**

- **Priority:** P1
- **Type:** BE/TEST
- **Requirements:** SCRIPT-006, SEC-005
- **Dependencies:** E2-006
- **Scope:** Create adapters that execute or import PSScriptAnalyzer/Pester results.
- **Acceptance criteria:**
  - Tool status is stored with script version.
  - Missing tool/dependency is reported, not marked successful.
  - Provider implementation is replaceable.
- **Verification:** Provider integration tests.

**TASK-E2-008 – Implement Git provider adapter**

- **Priority:** P1
- **Type:** BE
- **Requirements:** GP-004, SCRIPT-004, INT-001
- **Dependencies:** E2-001
- **Scope:** Implement GitHub/GitLab/Azure DevOps provider abstraction and one approved initial provider.
- **Acceptance criteria:**
  - Repository, branch and revision are associated with script version.
  - Sync failure is reported without publishing.
  - Credentials are not stored as script parameters.
- **Verification:** Adapter integration tests.

**TASK-E2-009 – Implement script template support**

- **Priority:** P2
- **Type:** BE/FE
- **Requirements:** SCRIPT-007
- **Dependencies:** E2-002
- **Scope:** Create and list reusable templates and create a script from template.
- **Acceptance criteria:**
  - Template provenance is preserved.
  - Template content creates a draft, not a published version.
- **Verification:** Template API/E2E tests.

**TASK-E2-010 – Implement deprecation and maintenance indicators**

- **Priority:** P2
- **Type:** BE/FE
- **Requirements:** SCRIPT-007
- **Dependencies:** E2-003
- **Scope:** Display deprecated/unmaintained status and policy warnings.
- **Acceptance criteria:**
  - Status is visible in script detail/list.
  - Policy may deny execution of deprecated assets.
- **Verification:** UI/API test.

## 7. Epic E3 – Execution Worker and Job Management

### Story E3-US1 – Create durable execution jobs

**TASK-E3-001 – Add execution, job and worker database entities**

- **Priority:** P0
- **Type:** DB
- **Requirements:** EXEC-003, EXEC-004, EXEC-005, DATA-001
- **Dependencies:** E0-003
- **Scope:** Add execution, target, job, worker and execution-log entities from the database design.
- **Acceptance criteria:**
  - Every job references an execution and automation version.
  - Job lease fields and attempt count exist.
  - Execution status constraint matches approved statuses.
- **Verification:** Migration/repository tests.

**TASK-E3-002 – Implement execution submission service**

- **Priority:** P0
- **Type:** BE
- **Requirements:** EXEC-001, EXEC-005, GOV-001
- **Dependencies:** E1-004, E1-008, E1-009, E3-001
- **Scope:** Validate script/environment/targets, evaluate policy and create execution/job records.
- **Acceptance criteria:**
  - Missing governance profile denies submission.
  - Unauthorized environment/target denies submission.
  - Idempotency key prevents duplicate execution.
- **Verification:** Unit/API integration tests.

**TASK-E3-003 – Implement durable queue claim and lease**

- **Priority:** P0
- **Type:** BE/WK
- **Requirements:** EXEC-003, EXEC-004, API-002
- **Dependencies:** E3-001
- **Scope:** Implement queue row creation, worker claim, lease expiry and duplicate claim protection.
- **Acceptance criteria:**
  - Only compatible authorized workers may claim jobs.
  - Lease expiry allows safe re-queue or interrupted state.
  - Duplicate claim returns the existing lease or denial.
- **Verification:** Queue concurrency tests.

**TASK-E3-004 – Implement execution status state machine**

- **Priority:** P0
- **Type:** BE
- **Requirements:** EXEC-004
- **Dependencies:** E3-001
- **Scope:** Implement submitted, queued, running, succeeded, failed, cancelled and timed-out transitions.
- **Acceptance criteria:**
  - Invalid transitions are rejected.
  - Terminal states are reconciled from worker results.
  - State changes are correlated/audited.
- **Verification:** State machine unit tests.

**TASK-E3-005 – Implement execution API**

- **Priority:** P0
- **Type:** BE/API
- **Requirements:** EXEC-001, EXEC-005, API-001
- **Dependencies:** E3-002, E3-004
- **Scope:** Implement submit, get, list, cancel and execution log endpoints.
- **Acceptance criteria:**
  - API responses include exact automation/version/target scope.
  - Unauthorized execution data is hidden.
  - Cancellation follows permission and state rules.
- **Verification:** API tests and E2E submission.

**TASK-E3-006 – Implement worker registration and heartbeat**

- **Priority:** P0
- **Type:** BE/WK
- **Requirements:** EXEC-002, SEC-007
- **Dependencies:** E3-001
- **Scope:** Implement worker identity, capabilities, environment/target scope and health.
- **Acceptance criteria:**
  - Revoked workers cannot register or claim jobs.
  - Worker is not assigned incompatible runtime jobs.
  - Heartbeat updates last-seen and availability.
- **Verification:** Worker registry integration tests.

**TASK-E3-007 – Implement worker control-plane communication**

- **Priority:** P0
- **Type:** WK/SEC
- **Requirements:** EXEC-001, EXEC-002, SEC-007
- **Dependencies:** E3-003, E3-006
- **Scope:** Implement worker claim/start/progress/complete API/communication behavior.
- **Acceptance criteria:**
  - Worker lease and identity are validated.
  - Stale/duplicate result submissions are rejected.
  - Worker can only receive approved job envelope fields.
- **Verification:** Worker integration and replay tests.

**TASK-E3-008 – Implement PowerShell 7 worker process launcher**

- **Priority:** P0
- **Type:** WK/SEC
- **Requirements:** EXEC-001, EXEC-002, EXEC-007
- **Dependencies:** E3-007
- **Scope:** Launch PowerShell 7 in an isolated process with timeout and stdout/stderr capture.
- **Acceptance criteria:**
  - Runtime, exit code, duration and output are reported.
  - Child process is terminated on timeout/cancellation.
  - Secret values are not in ordinary command-line parameters.
- **Verification:** Worker unit/integration test on Windows.

**TASK-E3-009 – Implement Windows PowerShell 5.1 worker launcher**

- **Priority:** P0
- **Type:** WK/SEC
- **Requirements:** SCRIPT-005, EXEC-002
- **Dependencies:** E3-007
- **Scope:** Launch Windows PowerShell 5.1 for compatible scripts.
- **Acceptance criteria:**
  - 5.1-only scripts are assigned to 5.1 workers.
  - Runtime and OS details are in execution records.
  - Incompatible jobs are not executed.
- **Verification:** Runtime compatibility integration tests.

**TASK-E3-010 – Implement secret-safe output and redaction**

- **Priority:** P0
- **Type:** WK/SEC
- **Requirements:** EXEC-007, MON-004, SEC-001
- **Dependencies:** E3-008, E3-009, E1-011
- **Scope:** Redact known secret values and provider metadata before persistence.
- **Acceptance criteria:**
  - Representative secret values do not appear in execution logs.
  - Secret references are retained or omitted, never resolved values.
  - Redaction failures are test-covered.
- **Verification:** Redaction unit tests and log scan.

**TASK-E3-011 – Implement worker isolation boundaries**

- **Priority:** P0
- **Type:** WK/SEC
- **Requirements:** SEC-007, EXEC-007
- **Dependencies:** E3-008
- **Scope:** Separate runtime directories, service identities and network/target restrictions.
- **Acceptance criteria:**
  - Worker service identity has only approved access.
  - Worker cannot access control-plane database or policy mutation APIs.
  - Cross-environment target access is denied.
- **Verification:** Security and isolation tests.

**TASK-E3-012 – Implement retry and timeout behavior**

- **Priority:** P1
- **Type:** BE/WK
- **Requirements:** EXEC-008, WORKFLOW-004
- **Dependencies:** E3-002, E3-008
- **Scope:** Add attempt limits, timeout handling and recorded retry decisions.
- **Acceptance criteria:**
  - Timed-out jobs produce Timed Out status.
  - Retry count and outcome are retained.
  - Retry does not bypass policy revalidation.
- **Verification:** Timeout/retry integration tests.

**TASK-E3-013 – Implement execution cancellation**

- **Priority:** P1
- **Type:** BE/WK
- **Requirements:** EXEC-006
- **Dependencies:** E3-005, E3-008
- **Scope:** Cancel queue jobs and running worker process trees.
- **Acceptance criteria:**
  - Queued cancellation produces Cancelled.
  - Running cancellation records requested and observed result.
  - Unauthorized cancellation is denied.
- **Verification:** Cancellation API and worker tests.

**TASK-E3-014 – Implement worker management UI**

- **Priority:** P1
- **Type:** FE
- **Requirements:** ADMIN-002, MON-002
- **Dependencies:** E3-006
- **Scope:** Worker list, health, capabilities, revoke and environment scope.
- **Acceptance criteria:**
  - Revoked/unhealthy workers are not assignable.
  - Worker health and last heartbeat are visible.
- **Verification:** FE component/E2E tests.

**TASK-E3-015 – Implement execution log/history UI**

- **Priority:** P0
- **Type:** FE
- **Requirements:** MON-001, EXEC-005
- **Dependencies:** E3-005
- **Scope:** Execution list/detail, status, duration, worker and secret-safe logs.
- **Acceptance criteria:**
  - Correlation and automation version are visible.
  - Users see only permitted execution records.
  - Failed workflow/step links work.
- **Verification:** UI E2E tests.

## 8. Epic E4 – Sequential Workflow and Orchestration

### Story E4-US1 – Execute persisted sequential workflows

**TASK-E4-001 – Add workflow database entities**

- **Priority:** P0
- **Type:** DB
- **Requirements:** WORKFLOW-001, WORKFLOW-003
- **Dependencies:** E0-003
- **Scope:** Add workflow, version, step, execution and step-execution entities.
- **Acceptance criteria:**
  - Workflow version references exact scripts.
  - Step dependencies are relational or validated.
  - Parent/step execution relationship is persisted.
- **Verification:** Migration/repository tests.

**TASK-E4-002 – Implement workflow definition API**

- **Priority:** P0
- **Type:** BE/API
- **Requirements:** WORKFLOW-001, WORKFLOW-002
- **Dependencies:** E1-005, E4-001
- **Scope:** Create/save/list workflow definitions and versions.
- **Acceptance criteria:**
  - Draft and published versions are distinct.
  - Changes create versions.
  - Permissions are enforced.
- **Verification:** API unit/integration tests.

**TASK-E4-003 – Implement workflow validation**

- **Priority:** P0
- **Type:** BE
- **Requirements:** WORKFLOW-002
- **Dependencies:** E4-002
- **Scope:** Validate scripts, parameters, dependencies, cycles and governance profile.
- **Acceptance criteria:**
  - Circular dependencies are detected.
  - Missing scripts/parameters produce machine-readable errors.
  - Invalid workflow cannot be published.
- **Verification:** Validation unit matrix.

**TASK-E4-004 – Implement sequential workflow engine**

- **Priority:** P0
- **Type:** BE
- **Requirements:** WORKFLOW-003
- **Dependencies:** E3-002, E4-001, E4-003
- **Scope:** Create workflow execution, invoke step jobs in sequence and persist state.
- **Acceptance criteria:**
  - Step N starts only after step N-1 success.
  - Failure branch stops or follows configured failure behavior.
  - Workflow state survives control-plane restart.
- **Verification:** State engine unit and integration tests.

**TASK-E4-005 – Implement workflow execution API**

- **Priority:** P0
- **Type:** BE/API
- **Requirements:** WORKFLOW-002, WORKFLOW-003
- **Dependencies:** E4-004
- **Scope:** Start, get and cancel workflows; expose step statuses.
- **Acceptance criteria:**
  - Workflow execution uses exact published version.
  - Policy/approval failures prevent steps.
  - Step output references are correlated.
- **Verification:** API/E2E tests.

**TASK-E4-006 – Implement workflow parameter passing**

- **Priority:** P1
- **Type:** BE
- **Requirements:** WORKFLOW-001
- **Dependencies:** E4-004
- **Scope:** Pass workflow variables and prior step outputs to later steps.
- **Acceptance criteria:**
  - Missing required input blocks validation.
  - Secret references remain secret references.
  - Parameter mapping is persisted/audited.
- **Verification:** Parameter unit tests.

**TASK-E4-007 – Implement workflow retry and timeout**

- **Priority:** P1
- **Type:** BE
- **Requirements:** WORKFLOW-004
- **Dependencies:** E4-004
- **Scope:** Add workflow/step retry and timeout state.
- **Acceptance criteria:**
  - Retry limit is enforced.
  - Timeout becomes workflow/step timed-out state.
  - Retry/recovery is auditable.
- **Verification:** State and integration tests.

**TASK-E4-008 – Implement basic workflow UI**

- **Priority:** P1
- **Type:** FE
- **Requirements:** WORKFLOW-001
- **Dependencies:** E4-002
- **Scope:** Add workflow list/detail and sequential step definition MVP.
- **Acceptance criteria:**
  - Users can save and validate a sequential workflow.
  - Failed validation is visible.
  - Step and execution status are readable.
- **Verification:** FE component/E2E tests.

**TASK-E4-009 – Implement workflow restart/reconciliation**

- **Priority:** P1
- **Type:** BE
- **Requirements:** WORKFLOW-003, NFR-004
- **Dependencies:** E4-004
- **Scope:** Reconcile interrupted workflows and duplicate step results after restart.
- **Acceptance criteria:**
  - Terminal workflow is not duplicated.
  - Interrupted step gets explicit retry/reconcile state.
  - Idempotency key prevents duplicate step job.
- **Verification:** Restart/integration tests.

## 9. Epic E5 – Dashboard and Observability

**TASK-E5-001 – Implement execution aggregation read model**

- **Priority:** P0
- **Type:** BE
- **Requirements:** DASH-001, MON-001
- **Dependencies:** E3-001
- **Scope:** Aggregate total, success, failure, running and queued counts.
- **Acceptance criteria:**
  - Dashboard values derive from execution records.
  - Filtered counts match execution query.
  - Unauthorized records are excluded.
- **Verification:** Data query unit/integration tests.

**TASK-E5-002 – Implement dashboard filters**

- **Priority:** P0
- **Type:** BE/FE
- **Requirements:** DASH-002
- **Dependencies:** E5-001
- **Scope:** Filter date, environment, status, script, workflow and worker.
- **Acceptance criteria:**
  - Every filter changes counts consistently.
  - API and UI use the same filter contract.
- **Verification:** API/UI tests.

**TASK-E5-003 – Implement dashboard UI**

- **Priority:** P1
- **Type:** FE
- **Requirements:** DASH-001
- **Dependencies:** E5-002
- **Scope:** Create dashboard cards, trends and recent activities.
- **Acceptance criteria:**
  - Pending approvals and worker availability are visible where permitted.
  - Loading/error states are accessible.
- **Verification:** FE component/E2E tests.

**TASK-E5-004 – Implement metrics and health endpoints**

- **Priority:** P0
- **Type:** BE/OPS
- **Requirements:** MON-002, NFR-014
- **Dependencies:** E0-006, E3-006
- **Scope:** Expose control-plane, database, queue and worker health plus execution metrics.
- **Acceptance criteria:**
  - Readiness fails unavailable dependencies.
  - Worker heartbeat and queue depth are reported.
  - Metrics contain no secret values.
- **Verification:** Health/metrics tests.

**TASK-E5-005 – Implement failure categorization**

- **Priority:** P1
- **Type:** BE
- **Requirements:** MON-003
- **Dependencies:** E3-004
- **Scope:** Record category and message for validation, authorization, policy, runtime and timeout failures.
- **Acceptance criteria:**
  - Category is persisted and filterable.
  - Raw secret-bearing text is redacted.
- **Verification:** Failure unit tests.

**TASK-E5-006 – Implement notification provider abstraction**

- **Priority:** P2
- **Type:** BE
- **Requirements:** INT-002, MON-003
- **Dependencies:** E0-002
- **Scope:** Define Teams/email/ITSM provider interfaces and delivery records.
- **Acceptance criteria:**
  - Provider failure does not change execution outcome.
  - Delivery status is audited.
  - Core execution has no provider hard dependency.
- **Verification:** Provider contract/failure tests.

## 10. Epic E6 – Approvals, Scheduling and Governance UI

### Story E6-US1 – Enforce human approval

**TASK-E6-001 – Add approval entity state machine**

- **Priority:** P0
- **Type:** DB/BE
- **Requirements:** HITL-001, SEC-008
- **Dependencies:** E0-003
- **Scope:** Implement approval request and decision states, expiry and snapshot token.
- **Acceptance criteria:**
  - Request contains exact automation, policy, identity, parameters and target scope.
  - Material changes invalidate approval.
  - Expired/rejected requests cannot execute.
- **Verification:** State machine/unit tests.

**TASK-E6-002 – Implement approval API**

- **Priority:** P0
- **Type:** BE/API
- **Requirements:** HITL-001, HITL-002, HITL-003
- **Dependencies:** E6-001, E1-004
- **Scope:** Request, list, decide and invalidate approvals.
- **Acceptance criteria:**
  - Self-approval and separation rules are enforced.
  - Approver permission is enforced.
  - Decision is bound to exact snapshot.
- **Verification:** Approval API security tests.

**TASK-E6-003 – Integrate approval gate into execution submission**

- **Priority:** P0
- **Type:** BE
- **Requirements:** GOV-001, EXEC-008
- **Dependencies:** E3-002, E6-001
- **Scope:** Pause execution Pending Approval and revalidate before dispatch.
- **Acceptance criteria:**
  - No protected step/job is created before approval.
  - Approval revalidation occurs immediately before queue/worker dispatch.
- **Verification:** End-to-end approval test.

**TASK-E6-004 – Implement approval UI and notifications**

- **Priority:** P1
- **Type:** FE/BE
- **Requirements:** HITL-001, HITL-004
- **Dependencies:** E6-002
- **Scope:** Request detail, decision, comments, pending queue and Teams/email notifications.
- **Acceptance criteria:**
  - Approver cannot approve outside scope.
  - Notification cannot itself authorize execution.
  - Status and expiry are visible.
- **Verification:** UI/E2E and provider failure tests.

### Story E6-US2 – Schedule and trigger automation

**TASK-E6-005 – Add schedule and trigger receipt entities**

- **Priority:** P1
- **Type:** DB
- **Requirements:** SCHED-001, SCHED-002
- **Dependencies:** E0-003
- **Scope:** Implement timezone, recurrence, next-run, concurrency and trigger deduplication records.
- **Acceptance criteria:**
  - Schedule stores timezone and next run.
  - Trigger request key is unique/deduplicated.
- **Verification:** Migration/repository tests.

**TASK-E6-006 – Implement scheduler service**

- **Priority:** P1
- **Type:** BE
- **Requirements:** SCHED-001
- **Dependencies:** E6-005, E3-002
- **Scope:** Create and reconcile due executions in controlled timezone-aware windows.
- **Acceptance criteria:**
  - Overdue jobs reconcile safely after restart.
  - Concurrency policy is applied.
- **Verification:** Scheduler unit/integration tests.

**TASK-E6-007 – Implement API and webhook triggers**

- **Priority:** P1
- **Type:** BE/SEC
- **Requirements:** SCHED-001, INT-003
- **Dependencies:** E6-005, E3-002
- **Scope:** Implement authenticated trigger endpoints and provider signature validation.
- **Acceptance criteria:**
  - Trigger is authorized by backend policy.
  - Replayed event/request key does not duplicate execution.
- **Verification:** Trigger replay/security tests.

**TASK-E6-008 – Implement execution calendar UI**

- **Priority:** P2
- **Type:** FE
- **Requirements:** SCHED-001
- **Dependencies:** E6-006
- **Scope:** Show permitted schedules and maintenance windows.
- **Acceptance criteria:**
  - Unauthorized environments/schedules are hidden.
  - Timezone is clearly displayed.
- **Verification:** FE/E2E tests.

## 11. Epic E7 – Integrations and Future Core Features

**TASK-E7-001 – Implement Git provider framework**

- **Priority:** P1
- **Type:** BE
- **Requirements:** GP-004, INT-001
- **Dependencies:** E2-008
- **Scope:** Complete provider interface and configuration for GitHub/GitLab/Azure DevOps where approved.
- **Acceptance criteria:**
  - Core execution works when Git provider is unavailable.
  - Synchronization state and failures are recorded.
- **Verification:** Provider contract/failure tests.

**TASK-E7-002 – Implement ITSM provider abstraction**

- **Priority:** P2
- **Type:** BE
- **Requirements:** INT-002
- **Dependencies:** E5-006
- **Scope:** Support one approved ITSM provider or integration contract.
- **Acceptance criteria:**
  - External integration is optional.
  - Provider result and correlation are recorded.
- **Verification:** Provider contract tests.

**TASK-E7-003 – Implement self-service catalog**

- **Priority:** P3
- **Type:** FE/BE
- **Requirements:** PORTAL-001
- **Dependencies:** E2-002, E3-005, E1-004
- **Scope:** Expose approved automation, parameters and authorized target selection.
- **Acceptance criteria:**
  - Ordinary users cannot enter unrestricted PowerShell.
  - Requests follow governance/approval.
- **Verification:** Portal authorization/E2E tests.

**TASK-E7-004 – Implement automation marketplace**

- **Priority:** P3
- **Type:** FE/BE
- **Requirements:** MARKET-001
- **Dependencies:** E2-002, E4-002
- **Scope:** Browse/import/export approved scripts, workflows, DSC assets and templates.
- **Acceptance criteria:**
  - Versions and provenance are preserved.
  - Unapproved assets remain unavailable for production.
- **Verification:** Marketplace lifecycle tests.

**TASK-E7-005 – Implement automation analytics**

- **Priority:** P3
- **Type:** BE/FE
- **Requirements:** ANALYTICS-001
- **Dependencies:** E5-001
- **Scope:** Calculate success, utilization, compliance and configurable time-saving assumptions.
- **Acceptance criteria:**
  - Metrics are based on actual records.
  - ROI assumptions are visible/configurable.
- **Verification:** Analytics data accuracy tests.

**TASK-E7-006 – Add AI capability feature flag**

- **Priority:** P3
- **Type:** BE/SEC
- **Requirements:** Idea Section 11/Future
- **Dependencies:** All core MVP governance tasks
- **Scope:** Add no autonomous AI execution; create only an optional disabled integration boundary when approved.
- **Acceptance criteria:**
  - AI output cannot execute infrastructure directly.
  - AI assets require validation and approval.
- **Verification:** Security negative tests.

## 12. Epic E8 – Desired State Configuration

**TASK-E8-001 – Resolve DSC runtime feasibility**

- **Priority:** P2
- **Type:** DSC/DOC
- **Requirements:** DSC-013
- **Dependencies:** E0-001
- **Scope:** Validate DSC 3.0 and legacy PSDSC formats, resources, assessment and remediation behavior.
- **Acceptance criteria:**
  - Compatibility matrix is approved.
  - Unsupported features are explicitly recorded.
- **Verification:** Proof-of-concept runtime tests.

**TASK-E8-002 – Add DSC database entities**

- **Priority:** P2
- **Type:** DB
- **Requirements:** DSC-001 to DSC-011
- **Dependencies:** E8-001
- **Scope:** Implement configuration, node, assignment, assessment, drift and remediation entities.
- **Acceptance criteria:**
  - Configuration versions and assignment history are retained.
  - Sensitive drift property flags are supported.
- **Verification:** Migration/repository tests.

**TASK-E8-003 – Implement DSC configuration repository API**

- **Priority:** P2
- **Type:** BE/FE
- **Requirements:** DSC-001
- **Dependencies:** E8-002
- **Scope:** Create, upload, edit, validate and version DSC configurations.
- **Acceptance criteria:**
  - Runtime compatibility is checked.
  - Invalid content cannot be published.
- **Verification:** API/UI tests.

**TASK-E8-004 – Implement DSC 3.0 adapter**

- **Priority:** P2
- **Type:** DSC/WK
- **Requirements:** DSC-005, DSC-006, DSC-013
- **Dependencies:** E8-001, E8-002
- **Scope:** Implement supported DSC 3.0 discovery, assessment and remediation operations.
- **Acceptance criteria:**
  - Compliance status maps to four approved states.
  - Runtime errors are reported, not assumed compliant.
- **Verification:** Runtime integration tests.

**TASK-E8-005 – Implement legacy PSDSC adapter**

- **Priority:** P3
- **Type:** DSC/WK
- **Requirements:** DSC-013
- **Dependencies:** E8-001, E8-002
- **Scope:** Add compatibility adapter for the approved legacy subset.
- **Acceptance criteria:**
  - Unsupported behavior is visible.
  - Runtime-specific differences do not leak into core state model.
- **Verification:** Legacy runtime integration tests.

**TASK-E8-006 – Implement managed node and group management**

- **Priority:** P2
- **Type:** BE/FE
- **Requirements:** DSC-003
- **Dependencies:** E8-002
- **Scope:** Register nodes/groups, tags, environment and runtime metadata.
- **Acceptance criteria:**
  - Node secrets are never stored/displayed.
  - Connectivity and last-assessment status are maintained.
- **Verification:** API/UI integration tests.

**TASK-E8-007 – Implement desired-state assignment**

- **Priority:** P2
- **Type:** BE
- **Requirements:** DSC-004, GOV-003
- **Dependencies:** E8-003, E8-006, E1-009
- **Scope:** Assign configuration versions to nodes/groups with schedule/ring and history.
- **Acceptance criteria:**
  - Assignment authorization evaluates resulting targets.
  - Assignment changes are auditable.
- **Verification:** Assignment policy tests.

**TASK-E8-008 – Implement compliance and drift assessment**

- **Priority:** P2
- **Type:** DSC/BE
- **Requirements:** DSC-005, DSC-006
- **Dependencies:** E8-004, E8-007
- **Scope:** Store node/config compliance and drift details.
- **Acceptance criteria:**
  - Sensitive values are masked/omitted.
  - First/last detected timestamps are retained.
- **Verification:** Runtime and report tests.

**TASK-E8-009 – Implement remediation policy engine**

- **Priority:** P2
- **Type:** DSC/BE/SEC
- **Requirements:** DSC-007, DSC-008, GOV-003
- **Dependencies:** E8-008, E6-001
- **Scope:** Support report-only, automatic, approval, maintenance-window and exception policies.
- **Acceptance criteria:**
  - No remediation bypasses governance.
  - Proposed changes/targets are captured.
  - Reassessment is scheduled or marked missing.
- **Verification:** Policy and remediation negative tests.

**TASK-E8-010 – Implement deployment rings and baselines**

- **Priority:** P3
- **Type:** DSC/BE/FE
- **Requirements:** DSC-009, DSC-010
- **Dependencies:** E8-007
- **Scope:** Add baselines and ring progression validation.
- **Acceptance criteria:**
  - Ring progression stops on configured validation failure.
  - Baseline customization retains base provenance.
- **Verification:** Ring state and baseline tests.

**TASK-E8-011 – Implement DSC reporting UI**

- **Priority:** P2
- **Type:** FE/BE
- **Requirements:** DSC-011
- **Dependencies:** E8-008, E8-009
- **Scope:** Report node/config compliance, drift, remediation and deployment status.
- **Acceptance criteria:**
  - Filtered by authorized environment/node/config.
  - Sensitive property values are never rendered.
- **Verification:** Report/export tests.

## 13. Epic E9 – Security, CI/CD and Deployment

**TASK-E9-001 – Implement security headers and API hardening**

- **Priority:** P0
- **Type:** SEC
- **Requirements:** NFR-005
- **Dependencies:** E0-005
- **Scope:** Apply HTTPS, CSRF, secure cookies, CORS, content security and standard headers.
- **Acceptance criteria:**
  - Security headers are validated in integration tests.
  - Unapproved origins are denied.
- **Verification:** Security scan/test.

**TASK-E9-002 – Implement secret and environment validation startup**

- **Priority:** P0
- **Type:** SEC/OPS
- **Requirements:** SEC-001, NFR-005
- **Dependencies:** E0-007, E1-011
- **Scope:** Reject missing or insecure production secret configuration.
- **Acceptance criteria:**
  - Production starts only with approved secret provider.
  - Plaintext credentials are rejected or outside approved injection mechanism.
- **Verification:** Startup negative tests.

**TASK-E9-003 – Add dependency and container vulnerability scanning**

- **Priority:** P0
- **Type:** OPS/SEC
- **Requirements:** NFR-005, NFR-006
- **Dependencies:** E0-005
- **Scope:** Scan packages, containers and infrastructure artifacts.
- **Acceptance criteria:**
  - High-severity findings block promotion according to policy.
  - Scan evidence is retained per build.
- **Verification:** CI pipeline test.

**TASK-E9-004 – Implement environment promotion pipeline**

- **Priority:** P0
- **Type:** OPS
- **Requirements:** NFR-013
- **Dependencies:** E0-005
- **Scope:** Promote immutable artifacts through development, testing, UAT and production.
- **Acceptance criteria:**
  - No source build occurs between environments.
  - Production promotion requires approval.
- **Verification:** CI/CD dry run.

**TASK-E9-005 – Implement database backup and restore procedure**

- **Priority:** P1
- **Type:** OPS/DB
- **Requirements:** NFR-010
- **Dependencies:** E0-003
- **Scope:** Create backup, restore and reconciliation runbooks/scripts.
- **Acceptance criteria:**
  - Restore test recovers assets, policy, approval and audit data.
  - Outstanding jobs are reconciled.
- **Verification:** Restore drill.

**TASK-E9-006 – Implement worker deployment packages**

- **Priority:** P0
- **Type:** OPS/WK
- **Requirements:** EXEC-002, NFR-013
- **Dependencies:** E3-008, E3-009
- **Scope:** Package and install PS 5.1/7.x worker pools with runtime capability metadata.
- **Acceptance criteria:**
  - Worker package is independently deployable.
  - Runtime compatibility is visible.
- **Verification:** Deployment/integration test.

**TASK-E9-007 – Implement upgrade and rollback rehearsal**

- **Priority:** P1
- **Type:** OPS/DB
- **Requirements:** NFR-013
- **Dependencies:** E9-004, E9-005
- **Scope:** Test control-plane and database upgrade with in-flight job reconciliation.
- **Acceptance criteria:**
  - Upgrade preserves audit and execution continuity.
  - Rollback or forward-fix procedure is documented and exercised.
- **Verification:** UAT rehearsal.

**TASK-E9-008 – Implement security test suite**

- **Priority:** P0
- **Type:** TEST/SEC
- **Requirements:** NFR-005
- **Dependencies:** E1-004, E1-008, E3-007
- **Scope:** Authorization matrix, policy denial, approval, worker replay, secret and audit tests.
- **Acceptance criteria:**
  - Security suite runs in CI.
  - A single unauthorized combination fails the suite.
- **Verification:** Automated security suite.

**TASK-E9-009 – Implement end-to-end smoke suite**

- **Priority:** P0
- **Type:** TEST
- **Requirements:** 27.2 success criteria
- **Dependencies:** E2-004, E3-015, E4-008
- **Scope:** Demonstrate script publication and execution plus sequential workflow in test environment.
- **Acceptance criteria:**
  - One script and one sequential workflow complete successfully.
  - Dashboard, history and audit records are visible.
- **Verification:** E2E pipeline run.

**TASK-E9-010 – Create operations and user documentation**

- **Priority:** P1
- **Type:** DOC
- **Requirements:** NFR-006, NFR-008
- **Dependencies:** E9-009
- **Scope:** Document user workflows, worker operations, backup, recovery and troubleshooting.
- **Acceptance criteria:**
  - Operator can complete MVP workflows from documentation.
  - Known limitations and open decisions are linked.
- **Verification:** Documentation review and UAT walkthrough.

## 14. Epic E10 – Cross-Cutting Test and Acceptance

**TASK-E10-001 – Create API contract test suite**

- **Priority:** P0
- **Type:** TEST
- **Requirements:** API-001, API-002, API-003
- **Dependencies:** E0-005
- **Scope:** Verify status, error, idempotency and authorization behavior for public APIs.
- **Acceptance criteria:**
  - Standard response/error behavior is consistent.
  - Replayed idempotency keys do not duplicate work.
- **Verification:** CI contract suite.

**TASK-E10-002 – Create worker isolation test suite**

- **Priority:** P0
- **Type:** TEST/WK
- **Requirements:** SEC-007, EXEC-007
- **Dependencies:** E3-011
- **Scope:** Test worker process, network, database and target isolation.
- **Acceptance criteria:**
  - Cross-environment access fails.
  - Worker cannot mutate policy or audit records.
- **Verification:** Automated/Windows integration suite.

**TASK-E10-003 – Create governance negative test matrix**

- **Priority:** P0
- **Type:** TEST/SEC
- **Requirements:** GOV-001, GOV-002
- **Dependencies:** E1-009, E6-003
- **Scope:** Verify no script/workflow can execute with missing profile, denied policy or missing approval.
- **Acceptance criteria:**
  - Every denial produces no job or terminal execution.
  - Audit and policy decision context are retained.
- **Verification:** Security matrix suite.

**TASK-E10-004 – Create accessibility test suite**

- **Priority:** P1
- **Type:** TEST/FE
- **Requirements:** NFR-008, NFR-009
- **Dependencies:** E0-004
- **Scope:** Test critical pages for keyboard, labels, status and color contrast once the accessibility standard is approved.
- **Acceptance criteria:**
  - Critical workflows meet approved conformance level.
  - Status is not conveyed by color alone.
- **Verification:** Automated accessibility and manual keyboard review.

**TASK-E10-005 – Create performance baseline**

- **Priority:** P1
- **Type:** TEST
- **Requirements:** NFR-001
- **Dependencies:** E3-005, E4-005
- **Scope:** Establish approved workloads and measure API, queue, workflow and dashboard latency.
- **Acceptance criteria:**
  - Target is based on product-approved thresholds.
  - Report includes throughput and percentile latency.
- **Verification:** Load test report.

**TASK-E10-006 – Create backup and recovery test**

- **Priority:** P1
- **Type:** TEST/OPS
- **Requirements:** NFR-010
- **Dependencies:** E9-005
- **Scope:** Restore a test backup and reconcile active executions/workers.
- **Acceptance criteria:**
  - RPO/RTO assumptions are measured.
  - No execution or audit data is silently lost.
- **Verification:** Restore drill report.

## 15. Recommended MVP Sequence

1. E0 architecture decisions and foundation.
2. E1 identity, authorization and policy baseline.
3. E2 script lifecycle.
4. E3 execution and worker baseline.
5. E4 sequential workflow.
6. E5 dashboard/logging/health.
7. E6 approval backend for sensitive production operations.
8. E9 CI/CD and environment deployment.
9. E10 end-to-end, security and acceptance tests.

Phase 2 begins after the MVP exit demonstration:

- Visual workflow and advanced branches.
- Scheduling/webhooks.
- Git/Pester/ScriptSecurity UI.
- Full approval notification flows.
- Distributed worker administration.

Phase 3 begins only after DSC feasibility approval:

- DSC adapters.
- Nodes/assignments.
- Compliance/drift/remediation/rings.

## 16. MVP Task Dependency Backbone

```mermaid
flowchart LR
  A0[TASK-E0-001 Decisions]
  A1[TASK-E0-002 Module Structure]
  DB[TASK-E0-003 DB Foundation]
  IAM[TASK-E1-003 Identity/Permission DB]
  AUTH[TASK-E1-004 Authorization]
  SCRIPTDB[TASK-E2-001 Script DB]
  SCRIPTAPI[TASK-E2-002 Script API]
  EXECDB[TASK-E3-001 Execution DB]
  SUBMIT[TASK-E3-002 Submission]
  QUEUE[TASK-E3-003 Queue]
  WORKER[TASK-E3-007 Worker Communication]
  POWERSHELL[TASK-E3-008 PS7 Worker]
  WF[TASK-E4-001 to E4-005 Workflow]
  DASH[TASK-E5-001 to E5-003 Dashboard]
  APPROVAL[TASK-E6-001 to E6-003 Approval]
  DEPLOY[TASK-E9-001 to E9-007 Security/Deploy]
  TEST[TASK-E9-009/E10-001-E10-003 MVP Tests]

  A0 --> A1
  A0 --> DB
  DB --> IAM
  IAM --> AUTH
  A1 --> AUTH
  DB --> SCRIPTDB --> SCRIPTAPI
  AUTH --> SCRIPTAPI
  DB --> EXECDB
  IAM --> SUBMIT
  AUTH --> SUBMIT
  EXECDB --> SUBMIT --> QUEUE
  QUEUE --> WORKER --> POWERSHELL
  SUBMIT --> WF
  EXECDB --> DASH
  SUBMIT --> APPROVAL
  POWERSHELL --> WF
  WF --> TEST
  DASH --> TEST
  APPROVAL --> TEST
  DEPLOY --> TEST
```

## 17. Definition of Done

A task is complete only when:

1. Implementation matches the task scope and architecture boundaries.
2. Relevant requirement IDs are implemented and traceable.
3. Unit tests pass.
4. Relevant integration tests pass.
5. Security checks pass for the task's trust boundary.
6. API/UI input validation is implemented.
7. Error handling is implemented without secret disclosure.
8. Logging, correlation and audit events are implemented where applicable.
9. Database migrations are reversible or forward-safe and documented.
10. Documentation/API/OpenAPI or UI help is updated.
11. Tests run in CI.
12. Acceptance criteria are demonstrated in an isolated environment.
13. No unrelated files or architecture boundaries are changed.

## 18. MVP Exit Criteria

The MVP backlog is complete only when:

- An administrator can register/manage a worker.
- A developer can create, version and publish an approved script.
- An authorized operator can execute an approved script.
- A user can create and execute a basic sequential workflow.
- High-risk/sensitive execution cannot proceed without backend approval where policy requires it.
- Status, logs, worker health and dashboard data are visible to authorized users.
- Functional identities and secrets are not exposed in logs or ordinary data.
- All important operations are audited.
- Deployment and upgrade are repeatable.
- Automated unit, integration, E2E and security tests run in CI.

## 19. Open Implementation Decisions

Before implementation, the team must resolve or explicitly defer:

- Backend framework.
- Durable queue implementation.
- Worker transport and authentication.
- MVP approval UI scope.
- Policy language and evaluator.
- Exact Pester/PSScriptAnalyzer acceptance rules.
- Exact PowerShell runtime versions.
- Git provider MVP scope.
- Numeric performance, availability and retention targets.
- DSC runtime compatibility and legacy subset.
- Accessibility conformance level.

## 20. Traceability Summary

- Dashboard: E5.
- Script library: E2.
- Workflow: E4.
- Execution: E3.
- Monitoring: E5.
- Administration: E1.
- Security/governance: E1, E6, E9, E10.
- DSC: E8.
- Scheduling: E6.
- Integrations: E7.
- Analytics/self-service/marketplace: E7.
