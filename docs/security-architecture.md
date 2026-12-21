# ScriptFlow Security Architecture

**Status:** Draft for approval  
**Architecture:** [architecture.md](./architecture.md)  
**Requirements:** [requirements.md](./requirements.md)

## 1. Security Objectives

The security architecture shall enforce:

- Authenticated control-plane access.
- Granular backend authorization.
- Approved production governance profiles.
- Functional identities with least privilege.
- Secret-safe execution and logs.
- Worker isolation and target-level restrictions.
- Human approval for configured sensitive operations.
- Append-oriented, attributable audit records.
- Protected DSC assignment and remediation operations.

## 2. Trust Boundaries

```mermaid
flowchart LR
  browser[User / Browser]
  idp[Identity Provider]
  lb[Reverse Proxy]
  cp[Control Plane]
  db[(Database)]
  queue[(Durable Job Store)]
  worker[Execution Worker]
  vault[Vault]
  target[Infrastructure Target]

  browser -->|TLS + OIDC| lb --> cp
  browser -.->|OIDC login| idp
  cp -->|authorized data| db
  cp -->|authorized jobs| queue
  worker -->|authenticated claim/result| queue
  worker -->|approved short-lived secret| vault
  worker -->|functional identity| target
```

| Boundary | Required Controls |
|---|---|
| User to control plane | TLS, OIDC, secure sessions, CSRF, authorization |
| Control plane to database | Dedicated DB identity, least privilege, TLS |
| Control plane to queue | Durable authorization state and signed leases |
| Worker to control plane | Worker identity, mutual authentication or equivalent, lease scope |
| Worker to Vault | Workload identity and short-lived secret retrieval |
| Worker to target | Functional identity, network restriction and target authorization |
| Provider integrations | Provider credentials and webhook signatures |

## 3. Authentication

### 3.1 Human authentication

Initial development may use local authentication. Enterprise mode uses OIDC and Microsoft Entra ID. Authentication:

- Validates issuer, audience and signing keys.
- Rejects expired or unverifiable tokens.
- Maps only approved claims to platform users.
- Uses secure sessions and revocation.
- Applies disabled-user checks on every protected request.

Claim-to-role mapping is not arbitrary and requires product-owner approval.

### 3.2 Worker authentication

Workers are registered as separate identities. Registration requires:

- Authenticated control-plane administrator action.
- Unique worker identity.
- Capability and environment declaration.
- Optional attestation or certificate.
- Explicit activation.

A revoked or unregistered worker cannot claim or complete jobs.

### 3.3 Integration authentication

Git, ITSM and notification integrations use provider credentials or workload identities. Provider credentials are stored in Vault or the approved credential provider, not source control or ordinary database fields.

## 4. Authorization

The effective authorization decision evaluates:

1. Requesting user.
2. Platform permissions.
3. Automation asset and exact version.
4. Governance profile.
5. Functional identity.
6. Requested operation.
7. Target scope.
8. Environment.
9. Risk level.
10. Required approval.

Authorization is enforced again by the execution module and before worker dispatch. The API/UI never makes the final authorization decision.

Explicit deny rules override inherited grants. Resource, environment and target restrictions are not optional UI filters.

## 5. Policy as Code

```mermaid
flowchart LR
  asset[Script / Workflow / DSC Version]
  profile[Governance Profile]
  policy[Published Policy Version]
  identity[Functional Identity]
  request[Execution Request]
  eval[Backend Policy Evaluator]
  allow[Allow + Approval State]
  deny[Deny + Audit]

  asset --> profile
  profile --> policy
  profile --> identity
  request --> eval
  profile --> eval
  policy --> eval
  identity --> eval
  eval -->|allow| allow
  eval -->|deny| deny
```

A production execution shall be denied when:

- There is no approved governance profile.
- The profile is for the wrong automation version.
- The policy is missing or invalid.
- The policy denies the operation.
- The user lacks effective permission.
- The functional identity is not authorized.
- The target or environment is outside scope.
- Mandatory approval is missing.
- An approval snapshot no longer matches the request.

## 6. Functional Identity Management

Functional identities are non-human identities used to execute automation.

Supported mechanisms:

- Windows gMSA.
- Microsoft Entra managed identity where supported.
- Service principal.
- Certificate.
- Vault-managed credential.
- Restricted service account.

Requirements:

- Unique ID and lifecycle state.
- Business and technical owners.
- No unrestricted infrastructure access.
- Asset, environment and target restrictions.
- Credential provider reference.
- Rotation/expiration metadata.
- Audit history.
- Separate permission model from platform users.

Plaintext credentials are never stored in the database or passed as ordinary workflow parameters.

## 7. Secret Management

HashiCorp Vault is the initial secret-provider priority.

Recommended flow:

1. Script/workflow parameter stores a secret reference.
2. The control plane validates the reference and functional identity scope.
3. The worker requests the referenced secret through workload authorization.
4. Vault returns a short-lived secret.
5. The worker uses the secret in-process.
6. Secret values are excluded from logs and API responses.

Worker memory and process dumps are protected through OS controls, but exact secret-zeroing behavior is runtime-dependent.

## 8. Execution Security

```mermaid
flowchart TB
  submit[Authorized Execution Request]
  envelope[Immutable Job Envelope]
  queue[Durable Queue]
  claim[Authenticated Worker Claim]
  revalidate[Backend Revalidation]
  resolve[Secret Reference Resolution]
  process[Isolated PowerShell Process]
  target[Authorized Infrastructure Target]
  output[Secret-Safe Result]

  submit --> envelope --> queue
  queue --> claim --> revalidate
  revalidate -->|allowed| resolve --> process --> target
  process --> output
  revalidate -->|denied| output
```

Worker controls:

- Least-privilege OS service identity.
- Dedicated execution account per trust zone where required.
- Separate runtime directories and temporary storage.
- Process timeout and cancellation.
- Restricted network access.
- App execution allowlists if feasible.
- Script signing policy as a publication or runtime control, not a security boundary.
- Execution-policy settings are not the platform authorization boundary.

## 9. PowerShell Execution Hardening

The worker shall:

- Start the requested compatible runtime.
- Apply process isolation.
- Set a controlled working directory.
- Capture stdout and stderr through safe redirection.
- Avoid embedding secrets in command lines.
- Resolve secret references only through approved provider APIs.
- Apply environment-specific execution timeout.
- Stop child processes safely when cancellation or timeout occurs.
- Record runtime, exit status and execution duration.
- Redact known secret values and provider references before persistence.

PowerShell execution policy is one validation control and may not substitute for backend approval or RBAC.

## 10. Worker Trust

Worker registration and job communication shall use:

- Mutual TLS, signed registration, or an approved equivalent.
- Unique worker identity.
- Lease and job-specific nonce/token.
- Capability and environment binding.
- Replay and stale-job rejection.
- Revocation propagation.

The exact certificate or workload identity mechanism requires validation by the target deployment model.

## 11. Human-in-the-Loop Security

Approval records are immutable after decision except for reconciliations. Approval decision enforcement includes:

- Requester identity.
- Approver identity.
- Automation and policy versions.
- Functional identity.
- Parameter snapshot and target scope.
- Decision and timestamp.
- Comments.
- Expiry.
- Delegation and escalation.
- Self-approval and separation-of-duties checks.

Approval through Teams or email is an interaction mechanism only. Final approval and execution authorization are backend operations.

## 12. DSC Security

DSC operations use the same governance model:

- Configuration assignment requires policy and target authorization.
- Functional identity is used for node operations.
- Automatic remediation requires explicit policy permission.
- Approval-required remediation pauses execution.
- Maintenance windows are backend-enforced.
- Sensitive drift property values are masked or omitted.
- Remediation proposal and target scope are captured before execution.
- Post-remediation assessment is linked to the original operation.

## 13. Audit and Integrity

Audited events include:

- Authentication and session changes.
- Permission/role/policy changes.
- Script/workflow lifecycle.
- Execution submission and terminal state.
- Approval decisions.
- Worker registration/revocation.
- Secret-provider reference resolution.
- Functional identity changes.
- DSC assignment, assessment and remediation.

Audit records shall contain actor, action, time, resource and correlation context where applicable.

The application database role for ordinary operations shall not update or delete security/audit records. Long-term integrity may use external SIEM or immutability controls in a later phase.

## 14. Log Security

The following are prohibited from ordinary logs:

- Plaintext credentials.
- Vault tokens.
- OIDC access/refresh tokens.
- Functional identity passwords or private keys.
- DSC secret property values.
- Hidden target sensitive values.

The logging pipeline applies:

- Structured allowlists.
- Secret reference redaction.
- Pattern-based redaction for representative credential formats.
- Correlation and execution identifiers.
- Access controls for execution and audit logs.

## 15. Threat Scenarios

| Threat | Mitigation |
|---|---|
| User bypasses UI authorization | Backend policy and permission checks on every API/execution call |
| Script executes in production without approval | Governance profile and approval revalidation before queue and dispatch |
| Functional identity is reused outside scope | Asset/environment/target binding and backend identity resolution |
| Workflow parameter contains secret | Reject ordinary secret parameters; require secret reference |
| Worker executes malicious or stale job | Worker identity, capability/lease, token expiry, replay protection |
| Worker accesses database/audit controls | Worker has no database credentials and cannot mutate governance |
| Compromised script executes hidden credentials | Least-privilege identity and script security checks |
| Approval is reused after target/parameter change | Material-change token and snapshot revalidation |
| Duplicate scheduler trigger | Idempotency/deduplication key and persisted receipt |
| DSC drift exposes property values | Sensitive property classification/masking |
| Audit record modified | Append-only DB permissions and audit integrity monitoring |
| Secrets leak in logs | Secret-safe output model and redaction pipeline |
| Dependency outage disables core execution | External integrations are non-critical and provider-failure isolation |

## 16. Security Testing

Required test coverage includes:

- Authentication failure and token validation.
- Role/permission/resource/environment/target denial matrix.
- Explicit deny precedence.
- Policy deny and missing-profile tests.
- Self-approval and separation-of-duties negative tests.
- Material approval change invalidation.
- Worker identity and lease replay tests.
- Secret reference/log redaction tests.
- Script signing and validation policy tests.
- Worker process isolation tests.
- DSC target and remediation authorization tests.
- Audit append integrity tests.
- API information disclosure tests.

## 17. Security Traceability

| Requirement | Security Architecture Response |
|---|---|
| AUTH-001/002/003 | Identity, session and effective authorization |
| SEC-001 to SEC-008 | Secrets, identities, least privilege, script and worker controls |
| POLICY-001 to POLICY-005 | Backend policy evaluation and governance profile |
| HITL-001 to HITL-004 | Approval state machine and Teams/email separation |
| GOV-001 to GOV-003 | Revalidation and DSC governance |
| EXEC-007/008 | Worker isolation and secret-safe execution |
| MON-004 | Secret-safe logs |
| NFR-005/011 | Security testing and audit integrity |
