# ScriptFlow Architecture

**Status:** Draft for approval  
**Source requirements:** [requirements.md](./requirements.md)  
**Product idea:** [idea.md](./idea.md)  
**Database design:** [database-design.md](./database-design.md)  
**API design:** [api-design.md](./api-design.md)  
**Security architecture:** [security-architecture.md](./security-architecture.md)  
**Deployment design:** [deployment-design.md](./deployment-design.md)

## 1. Architecture Goals

The architecture shall:

1. Use a modular monolith for the initial control plane.
2. Keep execution workers separately deployable and horizontally scalable.
3. Separate control-plane authorization from execution-plane work.
4. Use explicit interfaces for scripts, workflows, DSC, integrations and policy.
5. Preserve audit and execution state across worker and control-plane interruptions.
6. Support Windows PowerShell 5.1 and PowerShell 7.x.
7. Support Microsoft DSC 3.0 and a separately validated legacy PSDSC adapter.
8. Avoid microservices, Kubernetes or cloud dependencies for the initial deployment.
9. Keep infrastructure integrations modular and non-critical to core execution.

## 2. Requirements-to-Architecture Mapping

| Requirement Areas | Architectural Response |
|---|---|
| GP-001, GP-002, GP-003, GP-004 | Modular control-plane modules, versioned APIs and environment-aware domain records |
| DASH-001/002 | Dashboard read model over execution, workflow and governance records |
| SCRIPT-001 to SCRIPT-007 | Script module and immutable asset/version records |
| WORKFLOW-001 to WORKFLOW-005 | Workflow orchestration module, persisted workflow state and step outbox |
| EXEC-001 to EXEC-008 | Durable job queue, control-plane dispatcher and isolated worker runtime |
| MON-001 to MON-004, NFR-014 | Structured logs, metrics, tracing/correlation IDs and worker health |
| AUTH-001/002/003, SEC-004 | OIDC identity, policy authorization and resource/environment/target checks |
| SEC-001 to SEC-003 | Vault-backed secret resolution and functional identity abstractions |
| POLICY-001 to POLICY-005 | Policy evaluation service/module with versioned policy bindings |
| HITL-001 to HITL-004, SEC-008 | Persisted approval state machine and backend decision enforcement |
| DSC-001 to DSC-013 | DSC adapter modules and stateful assessment/assignment/remediation engines |
| SCHED-001/002 | Durable scheduler and duplicate request keys |
| NFR-002/003/004/010/013 | Stateless control-plane instances, distributed queue and backup/recovery design |

## 3. Architecture Style

### 3.1 Control plane

The control plane is a modular monolith containing:

- Web/API host.
- Authentication and session integration.
- Authorization and policy evaluation.
- Script/workflow/DSC domain modules.
- Scheduling and trigger ingestion.
- Approval state machine.
- Job submission and dispatch.
- Worker registry.
- Audit and monitoring read/write services.

The modules share a PostgreSQL database but communicate through in-process module interfaces and domain events. A module must not use SQL or domain objects owned by another module. Initial module boundaries are:

- Identity and access.
- Governance and policy.
- Script library.
- Workflow orchestration.
- Execution management.
- Worker management.
- Monitoring and audit.
- Scheduling.
- Integration.
- DSC management.
- Analytics (Phase 4).

### 3.2 Execution plane

The execution plane consists of independently deployable worker processes. Workers:

- Authenticate to the control plane.
- Advertise runtime, OS and resource capabilities.
- Pull or receive only assigned jobs.
- Resolve the approved functional identity and secrets.
- Execute PowerShell in an isolated process context.
- Stream or submit structured results.
- Report worker health and execution state.
- Cannot modify policies, approvals or governance records.

Workers are not inside the database trust boundary and cannot bypass control-plane authorization.

## 4. System Context

```mermaid
flowchart LR
  user[Developer / Operator / Approver / Auditor]
  git[GitHub / GitLab / Azure DevOps]
  idp[OIDC / Microsoft Entra ID]
  vault[HashiCorp Vault]
  teams[Microsoft Teams]
  email[Email]
  itsm[ITSM]

  sf[ScriptFlow Platform]
  node[Managed Infrastructure and Windows Servers]
  worker[ScriptFlow Execution Workers]

  user -->|HTTPS UI/API| sf
  sf -->|OIDC redirect/token validation| idp
  sf -->|asset synchronization| git
  sf -->|secret references| vault
  sf -->|approval and status notifications| teams
  sf -->|approval and status notifications| email
  sf -->|incidents/change integration| itsm
  sf -->|dispatch jobs| worker
  worker -->|run scripts/workflows/DSC| node
  node -->|assessment/remediation results| worker
  worker -->|status/output| sf
```

## 5. Container Diagram

```mermaid
flowchart TB
  subgraph Client
    web[React + TypeScript Web UI]
  end

  subgraph ControlPlane[ScriptFlow Control Plane]
    api[ASP.NET Core or FastAPI API Host]
    domain[Modular Domain Services]
    scheduler[Scheduler and Trigger Ingest]
    dispatcher[Job Dispatcher]
    audit[Audit and Observability Services]
  end

  db[(PostgreSQL)]
  broker[(PostgreSQL-backed Job Store / Queue)]
  cache[(Redis - optional cache and coordination)]

  subgraph ExecutionPlane[Execution Plane]
    worker5[PowerShell 5.1 Worker]
    worker7[PowerShell 7.x Worker]
  end

  vault[HashiCorp Vault]
  idp[OIDC / Entra]
  git[Git Providers]
  dsc[DSC 3.0 / PSDSC Runtime]

  web -->|HTTPS/JSON/SSE| api
  api --> domain
  api --> audit
  scheduler --> domain
  dispatcher --> broker
  domain --> db
  audit --> db
  domain -.-> cache
  broker <-->|claim/release/result| worker5
  broker <-->|claim/release/result| worker7
  worker5 --> vault
  worker7 --> vault
  worker5 --> dsc
  worker7 --> dsc
  api --> idp
  domain --> git
```

The backend technology choice remains an ADR subject. Initial UI and database choices follow the idea; ASP.NET Core is preferred only if the team selects it for Windows ecosystem fit. FastAPI remains an acceptable approved alternative.

## 6. Major Component Diagram

```mermaid
flowchart TB
  subgraph APIHost[API Host]
    authz[Authentication / Authorization Middleware]
    scriptAPI[Script API]
    workflowAPI[Workflow API]
    execAPI[Execution API]
    dscAPI[DSC API]
    adminAPI[Administration API]
  end

  subgraph Modules[Domain Modules]
    iam[IAM Module]
    governance[Policy / Governance Module]
    library[Script Library Module]
    wf[Workflow Engine Module]
    execution[Execution Management Module]
    worker[Worker Registry Module]
    monitor[Monitoring Module]
    scheduling[Scheduler Module]
    dsc[DSC Management Module]
  end

  subgraph Adapters
    policyAdapter[Policy Evaluation Adapter]
    vaultAdapter[Secret Provider Adapter]
    gitAdapter[Git Provider Adapter]
    notifyAdapter[Notification Adapter]
    dsc3Adapter[DSC 3.0 Adapter]
    legacyAdapter[Legacy PSDSC Adapter]
  end

  scriptAPI --> library
  workflowAPI --> wf
  execAPI --> execution
  dscAPI --> dsc
  adminAPI --> iam
  authz --> iam
  authz --> governance

  library --> governance
  wf --> governance
  execution --> governance
  dsc --> governance

  execution --> worker
  wf --> execution
  scheduling --> execution
  scheduling --> dsc
  worker --> policyAdapter
  governance --> policyAdapter
  library --> gitAdapter
  governance --> vaultAdapter
  monitor --> notifyAdapter
  dsc --> dsc3Adapter
  dsc --> legacyAdapter
```

## 7. Control-Plane Components

### 7.1 API host

The API host validates authentication, parses requests and enforces coarse authorization. It does not make policy or secret decisions from UI state. It is stateless and supports horizontal control-plane instances.

### 7.2 Identity and access module

Responsibilities:

- Resolve local/OIDC/Entra identities.
- Map authorized claims to platform users and permissions.
- Manage role and explicit deny definitions.
- Manage environment, resource and target authorization attributes.
- Revoke active users and sessions.

### 7.3 Governance and policy module

Responsibilities:

- Store versioned policies and governance profiles.
- Bind policy and functional identity to script/workflow versions.
- Evaluate requesting user, automation, functional identity, target, environment and operation.
- Determine approval requirements and risk category.
- Produce signed or integrity-protected policy decisions for audit linkage.
- Reject execution if mandatory policy validation fails.

The policy module remains backend-controlled and is not a script authority.

### 7.4 Script library

Responsibilities:

- Store asset source references and version metadata.
- Maintain lifecycle transitions.
- Integrate with Git providers.
- Record test/signature/dependency/test status.
- Publish only policy-approved versions.

### 7.5 Workflow engine

The workflow engine is a persistent state machine. MVP supports sequential definitions. Phase 2 adds visual editing and conditional/parallel execution.

Each workflow execution has:

- Immutable workflow version reference.
- Submission and governance context.
- Persisted step definitions and state.
- Variables and references.
- Retry state.
- Approval state.
- Correlation and execution IDs.

The engine creates jobs rather than executing PowerShell directly.

### 7.6 Execution management

Responsibilities:

- Submission validation.
- Effective authorization and policy validation.
- Approval gating.
- Environment/target resolution.
- Functional identity resolution.
- Job creation and queue lease management.
- Status and cancellation transitions.
- Worker eligibility matching.
- Result ingestion and output protection.

### 7.7 Worker registry

The worker registry stores:

- Worker identity and registration state.
- Supported runtime capabilities.
- OS and environment scope.
- Health and heartbeat.
- Maximum concurrency.
- Last seen and revoked status.
- Network or target authorization scope.

### 7.8 Scheduler

The scheduler supports timezone-aware schedules and trigger ingestion. It creates execution requests using the same submission pipeline as user/API requests. It uses:

- Persisted next-run state.
- Concurrency policy.
- Idempotency/duplicate keys.
- Dead-letter or operator review state for persistently blocked jobs.

### 7.9 Monitoring and audit

The platform creates structured audit events for:

- Authentication and authorization.
- Asset lifecycle.
- Policy/publishing changes.
- Execution submissions and state transitions.
- Approval decisions.
- Worker registration/revocation.
- DSC assignments, assessments and remediation.
- Administrative configuration.

Audit records are append-oriented and protected from normal modification.

## 8. Execution Sequence

### 8.1 Script execution

```mermaid
sequenceDiagram
  actor User
  participant API as Control Plane API
  participant IAM
  participant Gov as Governance
  participant Exec as Execution Module
  participant Queue
  participant Worker
  participant Vault
  participant Target

  User->>API: Submit script + parameters + environment + targets
  API->>IAM: Authenticate and resolve permissions
  API->>Gov: Resolve asset/policy/functional identity/risk
  Gov-->>API: Allow or deny, approval requirement
  alt Approval required
    API->>Exec: Create pending approval execution
    Exec-->>User: Pending approval
  else Approved/automatic
    API->>Exec: Create execution
  end
  Exec->>Exec: Revalidate request and approval
  Exec->>Queue: Create durable job
  Worker->>Queue: Claim compatible job
  Queue-->>Worker: Job envelope and signed references
  Worker->>Gov: Revalidate worker/request authorization
  Worker->>Vault: Resolve approved secret references
  Vault-->>Worker: Short-lived secret material
  Worker->>Target: Execute PowerShell as functional identity
  Target-->>Worker: Output/status
  Worker->>Queue: Submit structured result
  Exec->>API: Publish execution state/output
  API-->>User: Final status
```

The worker receives references and short-lived credentials, not ordinary plaintext user parameters unless the parameter is intentionally non-secret.

### 8.2 Approval sequence

```mermaid
sequenceDiagram
  actor Requester
  actor Approver
  participant API
  participant Approval as Approval State Machine
  participant Exec
  participant Queue

  Requester->>API: Request execution
  API->>Approval: Create approval with immutable scope snapshot
  Approval-->>Requester: Pending
  Approval-->>Approver: Notification
  Approver->>API: Approve or reject
  API->>Approval: Validate approver/SoD/expiry
  Approval-->>Exec: Approved decision
  Exec->>Exec: Revalidate material request scope
  alt Scope unchanged
    Exec->>Queue: Submit
  else Material change
    Exec->>Approval: Invalidate and require new approval
  end
```

## 9. Workflow Execution Architecture

```mermaid
sequenceDiagram
  actor User
  participant API
  participant WF as Workflow Engine
  participant Exec as Execution Module
  participant Queue
  participant Worker

  User->>API: Start workflow version
  API->>WF: Validate governance and create execution
  loop each ready step
    WF->>WF: Evaluate dependencies and branches
    WF->>Exec: Submit step execution
    Exec->>Queue: Create step job
    Worker->>Queue: Claim step
    Worker-->>Exec: Step result
    Exec-->>WF: Persist step state
  end
  WF->>WF: Determine success/failure/approval
  WF-->>API: Final workflow status
```

Workflow recovery uses persisted state and a step idempotency key. A worker result is applied only once. Retry, resume and timeout behavior is recorded at step and workflow level.

## 10. DSC Architecture

DSC is a modular control-plane capability plus runtime adapters in Phase 3.

### 10.1 DSC lifecycle

```mermaid
flowchart LR
  define[Define] --> validate[Validate]
  validate --> version[Version]
  version --> assign[Assign]
  assign --> assess[Assess]
  assess --> compare[Compare]
  compare -->|drift| policy{Remediation Policy}
  policy -->|report only| report[Report]
  policy -->|automatic| remediate[Remediate]
  policy -->|approval| approval[Approval Required]
  policy -->|maintenance window| wait[Wait for Window]
  policy -->|exception| suppress[Suppress/Exception]
  approval -->|approved| remediate
  wait -->|window open| remediate
  remediate --> reassess[Reassess]
  reassess --> report
  suppress --> report
```

### 10.2 Adapter boundaries

#### DSC 3.0 adapter

The adapter translates ScriptFlow's:

- Configuration assignment.
- Node assessment request.
- Compliance result.
- Remediation request.
- Runtime/resource metadata.

into DSC 3.0 commands and supported JSON/YAML documents. It must not assume Local Configuration Manager behavior.

#### Legacy PSDSC adapter

The legacy adapter encapsulates:

- MOF or compatible configuration behavior.
- Local Configuration Manager options.
- Legacy resource discovery.
- Assessment/remediation differences.
- Runtime-specific status and failure mapping.

Adapter capabilities are discovered and declared. Unsupported operations remain visible and denied.

## 11. Queue and State Model

The initial queue is recommended to use PostgreSQL durable rows rather than transient Redis jobs. Redis may be used for cache or coordination only unless a queue ADR changes the decision.

A job record has:

- Job ID and execution ID.
- Automation version reference.
- Governance/profile/policy snapshot.
- Worker eligibility.
- Status and lease state.
- Attempt count.
- Idempotency key.
- Target and environment references.
- Timestamps and worker result.

Job transitions:

Submitted → Queued → Claimed → Running → Succeeded/Failed/Timed Out/Cancelled.

Approval states are separate:

Pending Approval → Approved/Rejected/Expired/Changes Requested/Invalidated.

No queue message may execute without a revalidation call against the current approved governance state.

## 12. Worker Isolation

Workers execute in a dedicated service boundary:

- Separate Windows/local service identities.
- Dedicated runtime installation.
- Environment-specific network policy.
- Restricted file and process permissions.
- Minimal token lifetime.
- No direct database access for governance or policy mutation.
- No unrestricted PowerShell API.
- Process-level stdout/stderr capture.
- Secret values removed or redacted before persistence.
- Execution cancellation and process-tree timeout support.
- Worker capabilities and environment are cryptographically/operationally registered.

Remote execution can use approved Windows remoting or the chosen secure target mechanism after target-level authorization. Exact remote transport remains an ADR subject.

## 13. Database and Data Architecture

PostgreSQL is the initial system of record. The database design includes:

- Identity, roles and permissions.
- Scripts/workflows and immutable versions.
- Policies and governance profiles.
- Functional identities.
- Execution, workflow and step records.
- Job queue and worker registry.
- Approval state.
- Audit append records.
- DSC nodes, configurations, assignments, assessments and remediation.

See [database-design.md](./database-design.md).

## 14. API and Integration Architecture

All major operations use versioned HTTPS APIs. The UI and integrations use the same authorization and policy modules.

- REST/JSON for CRUD and execution submission.
- SSE for initial execution status streaming.
- Webhooks/API for triggers.
- Provider interfaces for Git, notifications, ITSM and secrets.
- Outbound provider calls are isolated, retried and auditable.

See [api-design.md](./api-design.md).

## 15. Observability Architecture

Logs:

- Structured JSON.
- Execution and correlation IDs.
- Actor and asset metadata.
- Secret-safe fields.
- Central control-plane and worker ingestion.

Metrics:

- Queue depth and lease age.
- Worker health, CPU, memory and throughput.
- Execution success/failure/timeouts.
- Workflow step duration and failure.
- DSC compliance/drift/remediation.
- Policy/approval failures.

Health:

- Control-plane readiness/liveness.
- Database availability.
- Queue availability.
- Worker heartbeat.
- External provider status as non-critical dependency health.

## 16. Data Protection and Backup

Secret values are not in PostgreSQL or workflow parameters. Database backups protect asset content, policy, approval and audit metadata but not plaintext provider credentials.

Recovery procedures:

- Restore database to a known point.
- Replay or reconcile outstanding jobs.
- Mark uncertain executions for operator review.
- Preserve approval and audit continuity.
- Re-register/revalidate workers after restore.
- Reconcile DSC assignments and assessments where runtime state cannot be recovered.

Recovery objectives and backup intervals require product approval.

## 17. Deployment Topology

```mermaid
flowchart TB
  lb[Load Balancer / Reverse Proxy]
  subgraph App[Control Plane Instances]
    app1[ScriptFlow Instance 1]
    app2[ScriptFlow Instance 2]
  end
  pg[(PostgreSQL)]
  redis[(Redis Optional)]
  subgraph Workers[Execution Workers]
    w1[Windows Worker Pool A]
    w2[Windows Worker Pool B]
  end
  vault[Vault]
  idp[OIDC / Entra]

  lb --> app1
  lb --> app2
  app1 --> pg
  app2 --> pg
  app1 -.-> redis
  app2 -.-> redis
  app1 --> vault
  app2 --> vault
  app1 --> idp
  app2 --> idp
  app1 --> w1
  app2 --> w2
```

See [deployment-design.md](./deployment-design.md).

## 18. Scalability and Availability

- Control-plane instances are stateless and horizontally scalable.
- PostgreSQL is the initial availability dependency.
- Workers scale independently by pool/runtime.
- Job leases and worker heartbeats prevent orphaned assignment.
- Worker loss produces retry or interrupted state rather than silent success.
- Scheduled work uses durable next-run state.
- No numerical availability or scaling target is assumed until open questions are resolved.

## 19. Failure Handling

| Failure | Response |
|---|---|
| Control-plane unavailable | UI/API unavailable; workers continue only if already authorized and use cached minimum execution metadata, otherwise stop safely |
| Database unavailable | API denies execution safely; no secret or job mutation without durable state |
| Worker lost | Lease expires; execution becomes interrupted/retryable according to policy |
| Worker output unavailable | Execution remains running/interrupted until timeout or reconciliation |
| Vault unavailable | Secret-requiring job denied or worker stops safely |
| IdP unavailable | Existing sessions remain according to policy; new authentication denied as configured |
| Provider unavailable | Core execution continues; provider sync/notifications retry and record failure |
| Duplicate trigger | Request key deduplication prevents unintended duplicate work |
| DSC runtime unavailable | Assessment/remediation reports unavailable/failed; no silent success |

## 20. Security Boundaries

1. Internet/user boundary: TLS, OIDC and API authorization.
2. Control-plane boundary: policy and approval enforcement.
3. Queue boundary: signed/request-specific job envelope and worker authentication.
4. Worker boundary: least-privilege OS identity and isolated process.
5. Target boundary: functional identity and target-level authorization.
6. Secrets boundary: Vault only; short-lived secret material.
7. Audit boundary: append-oriented records and protected storage.

See [security-architecture.md](./security-architecture.md).

## 21. Architecture Decisions Requiring Product-Owner Approval

| Decision | Recommendation | Approval Needed |
|---|---|---|
| Backend framework | ASP.NET Core for Windows ecosystem; FastAPI alternative | Yes |
| Durable queue | PostgreSQL-backed queue instead of a separate Redis queue | Yes |
| Real-time updates | SSE initially; WebSocket only if two-way UI updates are needed | Yes |
| Worker transport | Authenticated HTTPS control-plane polling/claim API; transport mTLS or equivalent after validation | Yes |
| Policy engine | Begin with a versioned declarative policy module; language/provider TBD | Yes |
| DSC release scope | No implementation commitment until DSC compatibility feasibility is approved | Yes |
| Recovery objectives | RPO/RTO and backup interval TBD | Yes |
| MVP approval behavior | Backend approval enforcement for sensitive/high-risk actions; UI mode as policy requires | Yes |

## 22. Architecture Traceability

- GP-001 to GP-004: sections 3-7.
- SCRIPT-001 to SCRIPT-007: Script library component and data/API designs.
- WORKFLOW-001 to WORKFLOW-005: workflow engine and sequence diagrams.
- EXEC-001 to EXEC-008: execution module, queue and worker architecture.
- MON-001 to MON-004: observability and audit sections.
- AUTH-001/002/003 and SEC-001 to SEC-008: security architecture.
- POLICY-001 to POLICY-005 and GOV-001 to GOV-003: governance module and execution sequence.
- HITL-001 to HITL-004: approval state machine.
- DSC-001 to DSC-013: adapter and lifecycle design.
- NFR-001 to NFR-014: scalability, availability, backup and observability sections.
