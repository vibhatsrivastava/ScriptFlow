# ScriptFlow API Design

**Status:** Draft for approval  
**Architecture:** [architecture.md](./architecture.md)  
**Requirements:** [requirements.md](./requirements.md)

## 1. API Principles

- HTTPS-only.
- Versioned REST APIs.
- JSON request/response bodies.
- OIDC bearer authentication.
- Backend authorization on every operation.
- Correlation and idempotency identifiers.
- Structured, secret-safe errors.
- UI and integrations use the same API boundaries.
- API behavior is not a substitute for worker or database authorization.

## 2. API Boundaries

| API Area | Main Resources |
|---|---|
| Identity | users, roles, permissions, sessions |
| Scripts | scripts, versions, parameters, tests, publication |
| Workflows | workflows, versions, steps, executions |
| Execution | submissions, executions, jobs, targets, cancellations |
| Workers | registrations, capabilities, heartbeats, revocation |
| Governance | policies, versions, governance profiles, identities |
| Approvals | approval requests and decisions |
| Scheduling | schedules, triggers, execution calendar |
| DSC | configurations, nodes, assignments, assessments, drift, remediation |
| Monitoring | logs, metrics, health, dashboard |
| Integrations | Git, Vault, notifications, webhooks, ITSM |

## 3. Resource URLs

```text
/api/v1/users
/api/v1/roles
/api/v1/permissions

/api/v1/scripts
/api/v1/scripts/{scriptId}/versions
/api/v1/scripts/{scriptId}/versions/{versionId}
/api/v1/scripts/{scriptId}/versions/{versionId}/publish

/api/v1/workflows
/api/v1/workflows/{workflowId}/versions
/api/v1/workflows/{workflowId}/versions/{versionId}/validate
/api/v1/workflows/{workflowId}/versions/{versionId}/publish
/api/v1/workflows/{workflowId}/versions/{versionId}/execute

/api/v1/executions
/api/v1/executions/{executionId}
/api/v1/executions/{executionId}/cancel
/api/v1/executions/{executionId}/steps
/api/v1/executions/{executionId}/logs

/api/v1/workers
/api/v1/workers/{workerId}
/api/v1/workers/{workerId}/heartbeat

/api/v1/policies
/api/v1/policies/{policyId}/versions
/api/v1/policies/{policyId}/versions/{versionId}/publish
/api/v1/governance-profiles
/api/v1/functional-identities

/api/v1/approval-requests
/api/v1/approval-requests/{approvalId}/decisions

/api/v1/schedules
/api/v1/triggers

/api/v1/dsc/configurations
/api/v1/dsc/configurations/{configurationId}/versions
/api/v1/dsc/nodes
/api/v1/dsc/assignments
/api/v1/dsc/assessments
/api/v1/dsc/drift
/api/v1/dsc/remediation

/api/v1/dashboard
/api/v1/monitoring/health
/api/v1/audit-events
```

## 4. Execution API

### 4.1 Submit script execution

`POST /api/v1/executions`

Example request shape:

```json
{
  "automationType": "script",
  "automationId": "scr-...",
  "automationVersionId": "scrver-...",
  "environmentId": "env-prod",
  "targetScopeIds": ["target-..."],
  "parameters": {
    "ComputerName": "server01"
  },
  "idempotencyKey": "operator-request-...",
  "correlationId": "optional-caller-correlation"
}
```

Secret values must not be supplied as ordinary parameters. Callers use a parameter secret reference.

### 4.2 Submit workflow execution

`POST /api/v1/workflows/{workflowId}/versions/{versionId}/execute`

The request contains environment, targets and workflow parameter bindings. The workflow engine reuses the common execution authorization pipeline.

### 4.3 Execution response

The response includes:

- executionId
- status
- automation identity and version
- environment
- target count/reference scope
- worker reference when assigned
- approval request reference when pending
- submittedAt
- correlationId

Statuses:

- Submitted
- Queued
- Pending Approval
- Approved
- Running
- Succeeded
- Failed
- Cancelled
- Timed Out

### 4.4 Cancellation

`POST /api/v1/executions/{executionId}/cancel`

Only authorized operators may cancel eligible work. The API records a requested cancellation state and the execution module applies the worker- or queue-specific outcome.

## 5. Worker API

Workers use a separately scoped API or communication contract. Worker APIs are not available to ordinary users.

```text
POST /api/v1/worker-sessions/register
POST /api/v1/worker-sessions/{sessionId}/heartbeat
POST /api/v1/worker-sessions/{sessionId}/claim
POST /api/v1/worker-sessions/{sessionId}/jobs/{jobId}/start
POST /api/v1/worker-sessions/{sessionId}/jobs/{jobId}/progress
POST /api/v1/worker-sessions/{sessionId}/jobs/{jobId}/complete
```

A claim:

- Uses worker capability and environment constraints.
- Returns only an approved job envelope.
- Requires a lease token.
- Revalidates authorization before execution.

A result submission:

- Uses execution/job/attempt identity.
- Contains secret-safe output and structured result references.
- Is rejected for mismatched worker or lease.
- Is deduplicated by job/attempt identity.

## 6. Script API Lifecycle

| Operation | Permission | Behavior |
|---|---|---|
| Create/upload script | PERM-SCRIPT-CREATE | Creates draft/version |
| Modify draft | PERM-SCRIPT-MODIFY | Prevents modification of controlled published versions |
| View script | PERM-SCRIPT-VIEW | Resource and environment restricted |
| Approve script | PERM-SCRIPT-APPROVE | Records lifecycle decision |
| Publish script | PERM-SCRIPT-PUBLISH | Requires configured tests/signature/policy |
| Deprecate script | PERM-SCRIPT-PUBLISH or governed equivalent | Preserves history |

The script API does not expose source to unauthorized users.

## 7. Workflow API

Workflow operations:

- Save draft.
- Validate.
- Test in permitted environment.
- Publish.
- Execute.
- Read execution and step status.

Validation returns machine-readable errors for:

- Missing script.
- Unsupported runtime.
- Invalid parameter mapping.
- Circular dependency.
- Missing approval policy.
- Invalid branch/step target.
- Missing governance profile.

## 8. Policy and Approval API

### 8.1 Policy operations

Policy and policy versions are restricted to PERM-POLICY-MANAGE. Only published versions are eligible for execution decisions.

### 8.2 Approval request

An approval request response includes:

- requestId
- operation
- automation version
- policy version
- functional identity
- environment
- target scope
- required approvers
- status
- expiry
- materialChangeToken

### 8.3 Approval decision

`POST /api/v1/approval-requests/{approvalId}/decisions`

The API validates:

- Approver permission.
- Self-approval rule.
- Separation-of-duties.
- Delegation validity.
- Expiry.
- Request scope.
- Material change token.

Any material change creates an invalidated approval and requires a new request.

## 9. DSC API

The DSC API is introduced in Phase 3.

| Resource | Operations |
|---|---|
| DSC configurations | create/upload/edit/validate/version/publish |
| resource catalog | list/document/get compatibility |
| nodes | register/update/remove/list |
| assignments | create/update/history/list |
| assessments | start/schedule/read/history |
| drift | list/get/current/history |
| remediation | plan/submit/approve/cancel/read/history |
| reports | compliance/drift/remediation/deployment |

DSC APIs enforce policy and target/environment authorization. Sensitive values are never returned by ordinary report or drift responses.

## 10. Monitoring and Dashboard API

Dashboard requests support:

- dateFrom/dateTo
- environmentId
- status
- scriptId
- workflowId
- workerId

The response uses persisted execution records and is resource-filtered for the caller.

Execution SSE:

`GET /api/v1/executions/{executionId}/events`

SSE is used for one-way status updates. The API includes the execution and correlation IDs. WebSockets are not needed for MVP status.

## 11. Authentication and Authorization Headers

- `Authorization: Bearer <access-token>` for UI/API users.
- Worker-specific credentials are issued through a separate worker registration flow.
- CSRF protection applies to browser session flows.
- API tokens are not accepted from unauthenticated public endpoints.
- Provider/webhook requests use provider-specific signatures and replay controls.

## 12. Idempotency

Execution, approval and trigger operations require or recommend an idempotency key.

Idempotency records include:

- Scope
- Request hash
- Caller
- First result
- Timestamp
- Expiry

Replaying the same key with a different request payload is denied.

## 13. Error Model

```json
{
  "error": {
    "code": "POLICY_DENIED",
    "message": "The request is not permitted by policy.",
    "correlationId": "corr-...",
    "details": [
      {
        "code": "TARGET_OUT_OF_SCOPE",
        "resourceType": "target",
        "resourceId": "target-..."
      }
    ]
  }
}
```

Errors distinguish:

- 400 validation.
- 401 authentication.
- 403 authorization/policy denial.
- 404 not found or hidden resource.
- 409 state conflict.
- 422 approval or unprocessable automation state.
- 429 throttling.
- 500 internal failure.
- 503 dependency unavailable.

Protected resources should avoid observable existence leaks.

## 14. API Versioning

- Major version in URL.
- Breaking changes require migration and a new major version.
- Deprecation headers include replacement and retirement date.
- Approval, execution and audit response fields remain traceable across versions.

## 15. API Traceability

| Requirement | API Response |
|---|---|
| GP-002 | Versioned REST endpoints for all major modules |
| SCRIPT-001 to SCRIPT-007 | Script lifecycle and publication endpoints |
| WORKFLOW-001 to WORKFLOW-005 | Workflow validate/publish/execute and step status |
| EXEC-001 to EXEC-008 | Execution and worker job endpoints |
| MON-001 to MON-004 | Dashboard, logs and SSE endpoints |
| ADMIN-001 to ADMIN-004 | Identity, worker and system administration endpoints |
| AUTH-001/002/003 | Bearer/session and authorization enforcement |
| POLICY-001 to POLICY-005 | Policy/profile evaluation APIs |
| HITL-001 to HITL-004 | Approval request and decision APIs |
| DSC-001 to DSC-013 | Phase 3 DSC resources |
| API-001 to API-003 | Authentication, idempotency and error model |
