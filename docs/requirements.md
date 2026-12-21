# ScriptFlow Software Requirements Specification

**Status:** Draft for review  
**Source:** [idea.md](./idea.md)  
**Version:** 0.1

## 1. Purpose and Scope

This document converts the ScriptFlow product idea into testable software requirements. It defines the MVP and future product scope, actors, permissions, workflows, business rules, data needs, acceptance criteria, constraints, dependencies, assumptions and open issues.

This document does not define implementation architecture or make final technology decisions. Architecture work must not begin until these requirements have been reviewed and approved.

## 2. Product Summary

ScriptFlow is an enterprise PowerShell automation, workflow orchestration and configuration assurance platform. It must centralize script and workflow management, controlled execution, governance, auditability, monitoring and Desired State Configuration (DSC) operations.

The platform's core goals are:

- Make PowerShell automation reusable and governed.
- Orchestrate sequential, conditional, parallel and approval-based workflows.
- Execute scripts through controlled, distributed workers.
- Manage infrastructure desired state with DSC and legacy compatibility.
- Enforce policy, least privilege, separation of duties and human approval.
- Produce traceable execution, compliance and governance records.

## 3. Actors and Personas

| Actor | Primary responsibilities |
|---|---|
| Platform Administrator | Platform configuration, users, environments, workers and application settings. |
| Automation Administrator | Operational administration of automation assets, execution policies and governance records. |
| Automation Developer | Creates, tests and maintains scripts, workflows and DSC configurations. |
| Automation Operator | Requests or runs authorized automation and monitors permitted executions. |
| Approver | Reviews and decides on sensitive executions, publications, policies and remediation requests. |
| Read-Only Auditor | Reviews audit, execution, compliance and governance records without changing operations. |
| Execution Worker | Runs assigned scripts, workflows or DSC operations under a functional identity. |
| External Integration | Submits supported API/webhook events or receives platform notifications. |
| Managed Node | Infrastructure target assessed or remediated by DSC. |

## 4. Permissions

Permissions must be configurable and evaluated independently of the UI. The permission model must support resource, environment, target and operation restrictions.

| Permission | Purpose |
|---|---|
| PERM-USER-ADMIN | Manage platform users and role assignments. |
| PERM-SCRIPT-VIEW | View permitted script metadata and permitted content. |
| PERM-SCRIPT-CREATE | Create draft scripts and script templates. |
| PERM-SCRIPT-MODIFY | Modify scripts where allowed by lifecycle state. |
| PERM-SCRIPT-APPROVE | Approve scripts for the next lifecycle state. |
| PERM-SCRIPT-PUBLISH | Publish an approved script version for controlled use. |
| PERM-SCRIPT-EXECUTE | Submit an authorized script execution. |
| PERM-PRODUCTION-EXECUTE | Execute approved automation against production targets. |
| PERM-WORKFLOW-MANAGE | Create, modify, test and manage workflows. |
| PERM-WORKFLOW-PUBLISH | Publish an approved workflow version. |
| PERM-WORKFLOW-EXECUTE | Submit an authorized workflow execution. |
| PERM-DSC-MANAGE | Create and manage DSC configurations and baselines. |
| PERM-DSC-ASSIGN | Assign configurations to nodes or groups. |
| PERM-DSC-ASSESS | Initiate or schedule configuration assessments. |
| PERM-REMEDIATE-APPROVE | Approve DSC remediation requests. |
| PERM-IDENTITY-MANAGE | Manage functional identities and identity permissions. |
| PERM-POLICY-MANAGE | Create, modify, test and publish policies. |
| PERM-APPROVAL-DECIDE | Act on an approval request. |
| PERM-ENVIRONMENT-MANAGE | Manage environments and environment restrictions. |
| PERM-WORKER-MANAGE | Register, configure and manage execution workers. |
| PERM-AUDIT-VIEW | View audit and governance records. |
| PERM-SYSTEM-CONFIGURE | Change platform application settings. |

Roles in section 3 are suggested personas, not a requirement for fixed or unmodifiable roles. Explicit deny rules, resource restrictions and separation of duties must override inherited grants.

## 5. General Product Requirements

### GP-001: Modular platform capabilities

**Requirement:** The platform SHALL separate the major capabilities for scripts, workflows, execution, governance, monitoring and DSC so that they remain independently maintainable.

**Acceptance criteria:**
- Each major capability has identifiable API and operational boundaries.
- A change to an integration or DSC capability does not require changes to core script execution authorization.
- External integrations can be added as providers without becoming core execution dependencies.

### GP-002: API-driven functionality

**Requirement:** All major platform functionality SHALL be exposed through documented, authenticated APIs.

**Acceptance criteria:**
- API operations exist for the requirements in the Script Library, Workflow, Execution, Governance and DSC modules.
- API authorization is equivalent to UI authorization.
- API requests and responses are auditable when they are security or execution relevant.

### GP-003: Environment awareness

**Requirement:** The platform SHALL support Development, Testing, UAT and Production environments.

**Acceptance criteria:**
- An asset can be associated with one or more permitted environments.
- Execution requests include an environment.
- An environment outside an asset's allowed scope is denied unless explicitly granted.
- Production-only operations require the corresponding authorization and policy.

### GP-004: Configuration as code

**Requirement:** Scripts, workflows and DSC configuration definitions SHALL support version-controlled source content and Git integration.

**Acceptance criteria:**
- A source-controlled asset can be associated with a platform version.
- Import, synchronization or publication failures are reported without silently overwriting an existing version.
- Git repository credentials are not stored as plaintext script or workflow parameters.

## 6. Dashboard Requirements

### DASH-001: Operational dashboard

**Requirement:** The dashboard SHALL summarize automation operations using persisted platform execution records.

**Acceptance criteria:**
- The dashboard presents total executions, succeeded, failed, running and queued counts.
- The dashboard presents workflow execution statistics and execution duration statistics.
- The dashboard presents most-executed scripts, most-failing scripts, worker availability and recent execution activity.
- The dashboard presents pending approvals.
- For DSC-enabled deployments, the dashboard presents compliance and drift statistics.

### DASH-002: Dashboard filtering

**Requirement:** Dashboard data SHALL be filterable by date range, environment, execution status, script, workflow and worker.

**Acceptance criteria:**
- Filters affect dashboard totals and displayed activity consistently.
- Applying no filters returns the platform data permitted for the current user.
- Unauthorized environment or asset data is not disclosed.

## 7. Script Library Requirements

### SCRIPT-001: Script repository operations

**Requirement:** Authorized users SHALL be able to create, upload, edit and delete scripts, organize scripts in folders/categories and maintain descriptions and documentation.

**Acceptance criteria:**
- A draft can be created with name and source content.
- Uploaded script content is associated with the uploading user and version.
- Folder/category changes do not alter script execution identity or approved version unexpectedly.
- Deleting a script requires appropriate permission and does not remove historical execution/audit records.

### SCRIPT-002: Script metadata

**Requirement:** Each script SHALL support the idea-defined metadata: name, description, category, author, version, tags, PowerShell compatibility, required modules, parameters, timeout, required permissions, target environments, approval requirement, signature status, test status and publication status.

**Acceptance criteria:**
- Metadata can be viewed and changed only by authorized roles.
- Parameter definitions include type and validation behavior.
- Missing required metadata blocks publication where the platform-defined policy requires it.

### SCRIPT-003: Script version lifecycle

**Requirement:** Script versions SHALL follow the lifecycle Draft, Development, Testing, Approved, Published and Deprecated.

**Acceptance criteria:**
- A script version cannot move backward through lifecycle states except through an explicitly authorized administrative action.
- Only Approved and Published versions are eligible for controlled production execution.
- A historical version remains traceable to execution records.
- Deprecation does not delete historical executions or audit records.

### SCRIPT-004: Script Git integration

**Requirement:** The Script Library SHALL support Git repository integration.

**Acceptance criteria:**
- A script can reference or synchronize a supported Git repository and revision.
- Repository/branch/revision data are visible with the script version.
- A failed synchronization reports the error and does not claim that an asset was published.

### SCRIPT-005: PowerShell runtime compatibility

**Requirement:** Script metadata SHALL identify compatibility with PowerShell 5.1 or PowerShell 7.x, and execution SHALL use the compatible runtime available in the target execution environment.

**Acceptance criteria:**
- A script with an incompatible runtime is rejected or not eligible for execution.
- Execution records identify the PowerShell runtime used.
- Compatibility is part of script validation and worker eligibility.

### SCRIPT-006: Script signing and validation

**Requirement:** The platform SHALL support script signing status, PSScriptAnalyzer integration, Pester testing and dependency validation.

**Acceptance criteria:**
- Signing status is recorded and available to policy evaluation.
- Test status and test evidence are associated with the script version.
- Publication can require successful validation when configured by policy.
- The platform identifies missing modules or unsupported dependencies where detectable.

### SCRIPT-007: Reusable templates and maintenance status

**Requirement:** The platform SHALL support reusable script templates and SHALL identify deprecated or unmaintained scripts.

**Acceptance criteria:**
- An authorized user can create a script from an approved template.
- Template provenance is retained.
- Unmaintained/deprecated status is visible and considered by publication/execution policy.

## 8. Workflow Requirements

### WORKFLOW-001: Workflow designer

**Requirement:** The platform SHALL provide a visual workflow designer supporting sequential execution, conditional branches, parallel execution, stages, step dependencies, parameter passing, variables, success/failure branches, retries, timeouts, approval steps, scheduling, event triggers, reusable components and error handling.

**Acceptance criteria:**
- A workflow can be saved as an unexecuted draft.
- The designer presents validation errors before publication.
- Each step has a unique workflow identifier and can consume prior step outputs or workflow variables.
- Conditional and failure branches are represented in persisted workflow state.

### WORKFLOW-002: Workflow validation and lifecycle

**Requirement:** Authorized users SHALL be able to validate, test, publish and execute workflows. Workflow versions SHALL remain traceable and governed.

**Acceptance criteria:**
- Publishing creates an immutable or explicitly versioned workflow definition.
- Validation identifies missing scripts, unresolved parameters, invalid dependencies and circular dependencies.
- Workflow test execution uses a permitted test environment and records a test state distinct from production.
- A production execution can only use an approved/published version when required by policy.

### WORKFLOW-003: Workflow execution state

**Requirement:** The workflow engine SHALL maintain workflow state, step state, dependencies and failure information.

**Acceptance criteria:**
- A workflow has a unique execution ID.
- Each step has status, timestamps, worker, script version and output/error records.
- The workflow state is consistent after worker or orchestration interruption.
- A failed workflow links to the exact failed step and associated automation version.

### WORKFLOW-004: Workflow retry and timeout

**Requirement:** A workflow or step SHALL support configurable retry and timeout policies.

**Acceptance criteria:**
- Timeout terminates or rejects continued execution according to configured behavior and records Timed Out.
- Retries execute from the configured step or recovery point and record each attempt.
- Retry limits and retry decisions are auditable.

### WORKFLOW-005: Workflow approval

**Requirement:** Human approval steps SHALL pause execution until all required decisions are recorded.

**Acceptance criteria:**
- Pending approval execution does not run protected steps.
- Approval decisions include the required approver data and exact target scope.
- Material changes invalidate approval.
- Backend authorization prevents approval bypass.

## 9. Execution Engine Requirements

### EXEC-001: Execution entry points

**Requirement:** The execution engine SHALL execute individual scripts and complete workflows in local or remote target environments.

**Acceptance criteria:**
- Script execution creates one execution record.
- Workflow execution creates a parent execution and linked step executions.
- Execution target and environment are captured before authorization.
- Unauthorized execution is denied.

### EXEC-002: Runtime and distributed workers

**Requirement:** The platform SHALL support PowerShell 5.1 and 7.x and distributed execution workers.

**Acceptance criteria:**
- A worker advertises supported runtimes and capabilities.
- A job is assigned only to a compatible, authorized worker.
- Worker identity and execution environment are recorded.

### EXEC-003: Execution queue

**Requirement:** The platform SHALL queue and manage submitted execution jobs and SHALL support concurrent execution subject to policy and worker capacity.

**Acceptance criteria:**
- A submitted request transitions through defined states.
- Queue position or waiting state is visible to authorized users.
- Concurrency controls prevent configured limits from being exceeded.

### EXEC-004: Execution status

**Requirement:** The platform SHALL represent execution status as Submitted, Queued, Pending Approval, Approved, Running, Succeeded, Failed, Cancelled or Timed Out.

**Acceptance criteria:**
- Every execution has exactly one current status.
- Status transitions are valid and recorded.
- Terminal status cannot be replaced except through a separately authorized record action.

### EXEC-005: Execution metadata

**Requirement:** Every execution SHALL capture execution ID, automation ID and version, initiating user, environment, targets, worker, timestamps, duration, status, approval details, output/error logs and correlation identifier.

**Acceptance criteria:**
- Required metadata is available after execution completion.
- Missing worker or target data is reported, not silently omitted.
- Correlation IDs link parent workflow and step records.

### EXEC-006: Cancellation

**Requirement:** Authorized users SHALL be able to cancel an eligible running or queued execution.

**Acceptance criteria:**
- A queued execution is removed from active work and recorded Cancelled.
- A running execution cancellation is attempted, and the observed outcome is recorded.
- Cancellation without permission is denied.

### EXEC-007: Output and isolation

**Requirement:** The platform SHALL capture standard output, error output and structured results while isolating executions according to worker and execution policy.

**Acceptance criteria:**
- Outputs are associated with the execution and step.
- Credentials, tokens and secrets do not appear in ordinary logs.
- An execution cannot access another execution's process or output without authorization.

### EXEC-008: Execution policy enforcement

**Requirement:** Policy and authorization SHALL be enforced before queueing and before the worker executes the asset.

**Acceptance criteria:**
- Backend policy evaluation is recorded.
- Policy changes after submission cause revalidation if the execution remains sensitive or materially unapproved.
- Worker execution is denied if authorization cannot be confirmed.

## 10. Monitoring and Observability Requirements

### MON-001: Execution monitoring

**Requirement:** The platform SHALL provide centralized execution logs, durations, success/failure rates, queue statistics and historical performance.

**Acceptance criteria:**
- A permitted user can view an execution's status and output.
- Failed workflow execution can navigate to the failed step, script/workflow version and worker.
- Historical records remain available according to retention policy.

### MON-002: Worker monitoring

**Requirement:** The platform SHALL monitor worker health, CPU and memory utilization, availability and throughput.

**Acceptance criteria:**
- Each worker has a health state and last heartbeat.
- Worker metrics are associated with execution records where available.
- An unhealthy or disconnected worker is not assigned new work.

### MON-003: Failure categorization and alerts

**Requirement:** The platform SHALL categorize failures and SHALL support alerts and notifications.

**Acceptance criteria:**
- A failure record identifies the failure category where determinable.
- Notification delivery failures are recorded and do not alter the execution outcome.
- Alerts respect authorized audiences and do not disclose secrets.

### MON-004: Sensitive log protection

**Requirement:** Credentials, tokens and secret values SHALL never be exposed in execution logs.

**Acceptance criteria:**
- Secret references are redacted or omitted from logs.
- Tests with representative credential patterns confirm redaction.
- Log access follows authorized audit/monitoring permissions.

## 11. Administration and Governance Requirements

### ADMIN-001: User and role management

**Requirement:** Platform administrators SHALL manage users, roles and permissions.

**Acceptance criteria:**
- A user or identity can be enabled or disabled.
- A role change takes effect for backend authorization decisions.
- Role and permission changes are audited.

### ADMIN-002: Environment and worker management

**Requirement:** Administrators SHALL manage environments and execution workers.

**Acceptance criteria:**
- Environment configuration includes permitted assets, targets and policy context.
- Worker registration is authenticated and authorized.
- Revoked workers cannot dequeue or report executions.

### ADMIN-003: Execution policy management

**Requirement:** Administrators SHALL manage execution policies, script-publishing policies and workflow approval policies.

**Acceptance criteria:**
- Policy changes are versioned and auditable.
- Unpublished policy versions do not affect live decisions.
- Policy evaluation failures deny execution.

### ADMIN-004: Audit retention

**Requirement:** The platform SHALL support configurable audit retention and SHALL preserve security and governance records from unauthorized modification.

**Acceptance criteria:**
- Retention settings are restricted to authorized administrators.
- Expired records are deleted or archived according to approved configuration.
- Appending audit records does not allow existing security records to be changed by normal platform users.

## 12. DSC Requirements

### DSC-001: DSC configuration repository

**Requirement:** Authorized users SHALL be able to create, upload, edit, validate and version DSC configurations and reusable templates, associate configurations with environments and integrate with Git.

**Acceptance criteria:**
- A configuration has name, description, version, source content and environment association.
- Validation reports syntax/resource issues according to the DSC implementation.
- A configuration template can create a new version with retained provenance.
- Git synchronization failures are visible and do not publish invalid content.

### DSC-002: Resource catalog

**Requirement:** The platform SHALL provide a catalog of available DSC resources, documentation, properties, versions, dependencies and compatibility.

**Acceptance criteria:**
- Catalog entries identify supported resource/runtime compatibility.
- Configuration validation can identify unavailable resources where runtime discovery is available.
- Catalog data is read-only with respect to managed node state.

### DSC-003: Managed node management

**Requirement:** The platform SHALL register managed nodes and organize them by groups, tags and environments.

**Acceptance criteria:**
- Node records include operating system, PowerShell/DSC version, connectivity, last assessment and compliance state where available.
- Authorized users can assign nodes to groups and environments.
- Node credentials or secrets are referenced securely, not displayed or stored in node records.

### DSC-004: Desired state assignment

**Requirement:** The platform SHALL assign DSC configurations to nodes or node groups, with versioned assignments, schedules, staged deployments and assignment history.

**Acceptance criteria:**
- Assignment records identify configuration version, target scope and effective schedule.
- An assignment change creates an auditable history entry.
- Group assignment authorization evaluates each resulting target.

### DSC-005: Compliance assessment

**Requirement:** The platform SHALL compare desired and actual state and SHALL report Compliant, Non-Compliant, Assessment Failed or Unknown.

**Acceptance criteria:**
- Assessments produce node-level and configuration-level status.
- A compliant/non-compliant percentage is available for permitted scope.
- Assessment history retains timestamps and configuration version.

### DSC-006: Drift detection

**Requirement:** The platform SHALL display drift details for node, configuration, resource, property, desired value, actual value, timestamps, configuration version and severity.

**Acceptance criteria:**
- Drift includes first-detected and last-detected timestamps.
- Sensitive configuration property values are not exposed in reports.
- A reassessment updates drift state without deleting previous history.

### DSC-007: Remediation policies

**Requirement:** The platform SHALL support Report Only, Automatic Remediation, Approval Required, Maintenance Window Remediation and Exception/Suppression policies.

**Acceptance criteria:**
- A node remains in a report-only state until a separate remediation action occurs.
- Automatic remediation executes only when approved policy allows it.
- Approval-required remediation remains Pending until authorized decisions are complete.
- Maintenance-window remediation is rejected outside the permitted window.
- Suppressed drift is recorded as an exception and remains auditable.

### DSC-008: Remediation planning and validation

**Requirement:** Before remediation, the platform SHALL capture proposed changes and target systems. After remediation, the platform SHALL perform or schedule reassessment.

**Acceptance criteria:**
- Remediation history identifies proposed change, functional identity, requesting user, approval, timestamps and outcome.
- Reassessment status is updated or marked as scheduled if it cannot run.
- DSC rollback is not represented as guaranteed transactional rollback.

### DSC-009: Configuration baselines

**Requirement:** The platform SHALL support reusable, customizable and versioned configuration baselines.

**Acceptance criteria:**
- Baselines can be derived from the idea examples or administrator-created content.
- Baseline versions can be assigned and assessed.
- Customizations are traceable to the base baseline.

### DSC-010: Deployment rings

**Requirement:** The platform SHALL support Development, Testing, Pilot and Production deployment rings and configurable progression rules.

**Acceptance criteria:**
- Each ring has an authorized target scope.
- Deployment progression can be paused or stopped when validation criteria fail.
- Ring deployments retain assignment and assessment history.

### DSC-011: DSC reporting

**Requirement:** The platform SHALL report node compliance, configuration compliance, drift, remediation activity, history, failed assessments/remediation and deployment status.

**Acceptance criteria:**
- Reports are filterable by permitted environment, node, group, configuration and date.
- Reports expose no sensitive property values.
- Export or API output is authorized consistently with UI output.

### DSC-012: DSC lifecycle

**Requirement:** The platform SHALL support the lifecycle Define, Validate, Version, Assign, Assess, Compare, Remediate, Reassess and Report.

**Acceptance criteria:**
- Lifecycle records identify the state and relevant automation/configuration version.
- An assessment cannot be initiated from an invalid or denied configuration.
- Remediation only follows an assessment or explicit approved exception under policy.

### DSC-013: DSC runtime compatibility investigation

**Requirement:** The requirements and architecture must treat Microsoft DSC 3.0 and legacy PSDSC as distinct runtimes; compatibility and operational differences SHALL be validated before DSC implementation commitment.

**Acceptance criteria:**
- A compatibility matrix records supported resource types, configuration formats, assessment behavior and remediation behavior.
- Unsupported legacy or DSC 3.0 behavior is explicit to users.
- ScriptFlow-owned assignment, scheduling and compliance behavior is not assumed to be provided by a runtime.

## 13. Scheduling and Event Requirements

### SCHED-001: Schedule types

**Requirement:** The platform SHALL support one-time, recurring, timezone-aware schedules, maintenance windows, webhook triggers, API triggers and event triggers.

**Acceptance criteria:**
- Schedule configuration includes timezone and recurrence/trigger details.
- Scheduled DSC assessments/remediation are supported.
- An execution calendar can expose permitted scheduled operations.

### SCHED-002: Concurrency and duplicate prevention

**Requirement:** Scheduling SHALL provide concurrency controls and prevent unintended duplicate execution.

**Acceptance criteria:**
- Overlapping runs follow a configured allow, reject or coalesce policy.
- Duplicate trigger deliveries are deduplicated according to an event or request identifier.
- Duplicate prevention behavior is visible and auditable.

## 14. Authentication and Access Requirements

### AUTH-001: Authentication methods

**Requirement:** The platform SHALL support local authentication for initial development and SHALL support OIDC and Microsoft Entra ID integration.

**Acceptance criteria:**
- Authentication failures do not disclose whether an account exists.
- Session creation and termination are auditable.
- OIDC/Entra integration maps authorized identity claims to platform users and roles.

### AUTH-002: Session security

**Requirement:** Authentication SHALL use secure session flows and SHALL revoke or expire sessions according to platform policy.

**Acceptance criteria:**
- Session expiry is enforced on UI and API requests.
- Logout terminates the applicable session.
- A revoked or disabled user cannot create or continue authorized operations.

### AUTH-003: Granular authorization

**Requirement:** Authorization SHALL consider user permissions, automation asset, functional identity, target, environment and requested operation.

**Acceptance criteria:**
- Every protected API and UI action performs backend authorization.
- Resource/environment/target restrictions are enforced.
- Explicit deny rules override grants.

## 15. Secrets and Functional Identity Requirements

### SEC-001: Secrets integration

**Requirement:** The platform SHALL integrate with HashiCorp Vault and SHALL support secure secret references without plaintext credential storage.

**Acceptance criteria:**
- Secret values are resolved only for authorized execution.
- Workflow parameters expose a secret reference rather than the resolved value.
- Credentials are not returned by ordinary APIs or embedded in logs.

### SEC-002: Functional identity

**Requirement:** The platform SHALL represent a functional identity with unique ID, name, description, business owner, technical owner, associated assets, execution permissions, target scope, environments, credential provider reference, lifecycle status and expiration/rotation information.

**Acceptance criteria:**
- A functional identity can be active, disabled or expired.
- A workflow/script cannot use a functional identity outside its allowed asset, environment or target scope.
- Identity changes are audited.

### SEC-003: Functional identity mechanism support

**Requirement:** The platform SHALL support suitable mechanisms including Windows gMSA, Entra managed identities where supported, service principals, certificate authentication, Vault-managed credentials and restricted service accounts.

**Acceptance criteria:**
- The platform records the credential provider reference and mechanism.
- Unsupported mechanisms cannot be silently mapped to unrestricted credentials.
- Functional identity permissions cannot exceed explicitly assigned infrastructure entitlements.

### SEC-004: Least privilege

**Requirement:** Functional identities and execution workers SHALL operate with least-privilege identities and restricted target scope.

**Acceptance criteria:**
- No execution is granted unrestricted target access merely by platform membership.
- Worker and automation permissions are separately validated.
- A permission elevation requires explicit policy/user authorization and is audited.

## 16. Script and Execution Security Requirements

### SEC-005: Script security validation

**Requirement:** Script publication SHALL support signature validation, PSScriptAnalyzer findings, Pester test status, content scanning and dependency validation.

**Acceptance criteria:**
- Security and test findings are associated with the script version.
- Restricted production publishing denies an asset that fails configured checks.
- A policy or execution may require a valid signature.

### SEC-006: Execution policy boundary

**Requirement:** PowerShell execution policy SHALL NOT be treated as a security boundary.

**Acceptance criteria:**
- Backend authorization and worker isolation are independent of PowerShell execution policy.
- A permissive execution-policy setting does not bypass platform policy.
- Worker, target and functional identity restrictions remain enforced.

### SEC-007: Worker security

**Requirement:** Execution workers SHALL use isolated execution environments and least-privilege service identities, SHALL separate environments, SHALL restrict network access and SHALL authenticate worker registration and communication.

**Acceptance criteria:**
- Worker communication requires authentication.
- Revoked or unregistered workers cannot execute jobs.
- Workers cannot cross environment or target boundaries without authorization.

### SEC-008: Approval records

**Requirement:** Approval records SHALL include requesting user, approver, operation, environment, targets, decision, timestamp and comments.

**Acceptance criteria:**
- An approval is bound to automation version, policy version, functional identity and parameter/target scope.
- Material modifications invalidate approval.
- Reused or expired approval is denied.

## 17. Policy as Code Requirements

### POLICY-001: Policy repository

**Requirement:** The platform SHALL provide declarative, version-controlled policies for scripts, workflows and DSC configurations.

**Acceptance criteria:**
- Policy content has version and publication status.
- Policies can be associated with one or more automation assets.
- Policy testing and validation produce results for the policy version.

### POLICY-002: Policy constraints

**Requirement:** Policies SHALL define allowed/denied operations, target restrictions, environment restrictions, functional identity requirements, execution times, risk classifications, approval requirements and permission requirements.

**Acceptance criteria:**
- A policy decision identifies allow or deny and the evaluated conditions.
- Policy evaluation failures deny execution.
- Policy evaluation history is retained for approved executions.

### POLICY-003: Policy-to-automation binding

**Requirement:** Every approved script/workflow version SHALL have a defined governance profile containing automation ID/version, policy ID/version, functional ID, required permissions, allowed environments/target scope, risk classification and HITL requirement.

**Acceptance criteria:**
- A missing or invalid governance profile blocks production execution.
- Changing automation version or governance requirements triggers validation and reapproval when policy requires.
- Governance bindings are versioned and auditable.

### POLICY-004: Effective authorization

**Requirement:** The effective authorization decision SHALL consider requesting user, automation asset, functional identity, target, environment and operation.

**Acceptance criteria:**
- Unauthorized combinations are denied consistently through UI and API.
- A denied decision includes a suitable audit reason without disclosing protected details.
- Policies are evaluated by backend services rather than UI controls or script logic.

### POLICY-005: Risk and approval policy

**Requirement:** The platform SHALL support low, medium and high risk categories and SHALL determine whether an operation is automatic or requires conditional/mandatory human approval.

**Acceptance criteria:**
- Low-risk authorized execution can proceed according to configured policy.
- Medium/high risk execution follows configured approval requirements.
- Risk classification is based on policy rather than script-defined behavior.

## 18. Human-in-the-Loop Requirements

### HITL-001: Approval modes

**Requirement:** The platform SHALL support single approver, multiple approvers, sequential/parallel approval, approval groups, delegation, expiry, escalation and rejection/request-for-changes.

**Acceptance criteria:**
- An approval request satisfies the configured mode before execution.
- Expired/delegated/escalated states are recorded.
- Rejection or requested changes prevents execution.

### HITL-002: Separation of duties

**Requirement:** The platform SHALL prevent self-approval and SHALL support separation-of-duties rules.

**Acceptance criteria:**
- An approving user cannot be the requester for the same approval if self-approval is prohibited.
- Conflicting roles or configured separation rules prevent approval.
- Backend validation enforces the restriction.

### HITL-003: Approval scope binding

**Requirement:** Approval SHALL bind to exact execution request, automation version, policy version, functional identity, parameters and target scope.

**Acceptance criteria:**
- Material parameter, target, asset or policy changes invalidate or require new approval.
- Notification links open the exact request and context permitted for the approver.
- Teams/email integration is not a substitute for backend approval enforcement.

### HITL-004: Approval notifications

**Requirement:** The platform SHALL support Microsoft Teams and email notifications for approval interactions.

**Acceptance criteria:**
- A notification identifies the approval action and permitted details.
- Delivery status is recorded.
- An external notification alone cannot approve or execute an operation.

## 19. Execution Governance Lifecycle

### GOV-001: Controlled execution lifecycle

**Requirement:** Every controlled execution SHALL follow the governed lifecycle: request, asset/version resolution, governance profile retrieval, functional identity resolution, user authorization, identity authorization, policy evaluation, target/environment validation, risk/HITL determination, approval, revalidation, execution and audit.

**Acceptance criteria:**
- A denied lifecycle step produces no execution.
- Records show policy, identity and approval decisions for production operations.
- Revalidation occurs after approval and before worker dispatch.

### GOV-002: Governance audit

**Requirement:** The platform SHALL trace requesting user, automation asset/version, policy version, functional identity, permissions, targets, approvers, worker and outcome.

**Acceptance criteria:**
- A user can trace an execution through linked governance records where authorized.
- Governance records cannot be modified by ordinary automation users.
- Audit export includes the approval and policy decision context.

### GOV-003: DSC governance

**Requirement:** DSC assignments and remediation SHALL use governance policy, functional identity binding, target/environment authorization, maintenance restrictions and approval for sensitive operations.

**Acceptance criteria:**
- A DSC assignment or remediation follows the same backend authorization model as script execution.
- An unauthorized remediation is denied.
- Assessment and post-remediation audit records are linked to the assignment and policy.

## 20. Self-Service, Marketplace and Analytics

### PORTAL-001: Approved self-service catalog

**Requirement:** The self-service portal SHALL expose only approved automation operations and SHALL not provide unrestricted PowerShell execution to ordinary users.

**Acceptance criteria:**
- Catalog entries present required parameters and authorized target options.
- Requests follow execution and approval governance.
- Results are limited to the requesting user's permitted scope.

### MARKET-001: Automation marketplace

**Requirement:** The platform SHALL provide an extensible marketplace for scripts, workflows, DSC configurations, baselines and templates.

**Acceptance criteria:**
- Assets support category, tags, version, documentation, dependencies, ratings and usage statistics.
- Import/export preserves approved version and provenance information.
- An unpublished or unapproved asset is not available for controlled production execution.

### ANALYTICS-001: Automation analytics

**Requirement:** The platform SHALL report execution totals, success rates, average execution time, time saved, frequently used assets, failure trends, workflow utilization, resource consumption and compliance/remediation trends.

**Acceptance criteria:**
- Metrics are based on actual execution records.
- Time-saving/ROI assumptions are configurable and visibly documented.
- The platform does not invent or present default ROI measurements as factual.

## 21. Integrations

### INT-001: Source control providers

**Requirement:** Integration with GitHub, GitLab and Azure DevOps SHALL be provider-modular.

**Acceptance criteria:**
- A supported provider can import or synchronize automation assets.
- Provider credentials are stored securely.
- Core execution can operate when a provider is unavailable.

### INT-002: Notification and ITSM integrations

**Requirement:** The platform SHALL support Microsoft Teams, email and ServiceNow or another ITSM provider as modular integrations.

**Acceptance criteria:**
- Notifications and approval interactions use provider configuration.
- Failed external delivery does not bypass platform approval state.
- ITSM actions are traceable and are not required for core execution.

### INT-003: Webhooks and REST integrations

**Requirement:** The platform SHALL support authenticated REST APIs and webhooks.

**Acceptance criteria:**
- Webhook delivery or API trigger is authorized and validated.
- Event and request IDs support duplicate prevention.
- External integrations cannot bypass backend execution governance.

### INT-004: Optional automation integrations

**Requirement:** Ansible AWX SHALL be considered a modular integration rather than a core dependency.

**Acceptance criteria:**
- Core script and workflow execution is unaffected if AWX is unavailable.
- AWX integration configuration and credentials are auditable.
- Any AWX result is linked to the triggering ScriptFlow execution.

## 22. Non-Functional Requirements

### NFR-001: Performance

**Requirement:** Performance targets SHALL be established for dashboard rendering, job submission, worker dispatch, workflow transitions, DSC assessment result ingestion and report generation.

**Acceptance criteria:**
- Approved targets and measurement methodology are documented before the MVP performance baseline.
- Test results report latency and throughput for the agreed workloads.
- No target is inferred from this idea document.

### NFR-002: Scalability

**Requirement:** Execution workers SHALL be independently scalable and SHALL support concurrent execution without central worker-state loss.

**Acceptance criteria:**
- Adding/removing workers does not require application redeployment.
- Queue back-pressure behavior is defined and testable.
- Scaling tests meet approved capacity targets.

### NFR-003: Availability

**Requirement:** Availability targets SHALL be documented for the platform and worker components.

**Acceptance criteria:**
- Recovery and failover behavior meet the approved target.
- Scheduled maintenance or worker loss does not silently alter execution records.

### NFR-004: Reliability

**Requirement:** Execution state SHALL remain recoverable after controlled service or worker interruption.

**Acceptance criteria:**
- Interruptions produce no duplicated terminal execution.
- Queued/running jobs reach a recoverable or explicit interrupted state.
- Retry and timeout state are consistent after restart.

### NFR-005: Security

**Requirement:** The platform SHALL protect credentials, secrets, execution logs and governance/audit records from unauthorized disclosure or modification.

**Acceptance criteria:**
- Security tests cover authentication, authorization, secret handling and audit integrity.
- Least privilege is verified for users and functional identities.
- Sensitive values are absent from logs and ordinary API responses.

### NFR-006: Maintainability

**Requirement:** Major capabilities SHALL use documented and established technologies and SHALL be independently maintainable.

**Acceptance criteria:**
- Build, test and deployment procedures are repeatable.
- Automated tests cover each major module's critical behavior.
- Dependencies and operational ownership are documented.

### NFR-007: Extensibility

**Requirement:** Integrations and execution runtime support SHALL use provider/adapter boundaries.

**Acceptance criteria:**
- A provider can be disabled without changing core execution behavior.
- Runtime support does not require workflow/DSC core changes for ordinary extensions.

### NFR-008: Usability

**Requirement:** Operators SHALL be able to submit approved automation, track executions and locate failures through a guided interface.

**Acceptance criteria:**
- A failed workflow exposes the exact failed step and permitted logs.
- A script or workflow can be selected and submitted without unrestricted PowerShell input.
- Status and error messages distinguish authorization, validation and runtime failures.

### NFR-009: Accessibility

**Requirement:** The user interface SHALL meet the approved enterprise accessibility standard.

**Acceptance criteria:**
- Target standard and compliance level are documented before UI acceptance.
- Keyboard navigation and accessible status indicators are verified for critical workflows.

### NFR-010: Backup and recovery

**Requirement:** Backup and recovery procedures SHALL protect platform data and configuration.

**Acceptance criteria:**
- Recovery objectives are approved.
- Backup/restore testing demonstrates asset, execution, approval and policy recovery.
- Restore processes preserve audit continuity.

### NFR-011: Auditability

**Requirement:** Important platform actions SHALL produce attributable audit records.

**Acceptance criteria:**
- Audit records include actor, action, time and relevant asset/target context where applicable.
- Audit records are protected from normal modification/deletion.
- Audit export and search respect authorized permissions.

### NFR-012: Data retention

**Requirement:** Script, workflow, execution, policy, approval and DSC records SHALL follow configurable retention requirements.

**Acceptance criteria:**
- A retention policy can be configured by record category.
- Expired records are removed or archived only through authorized jobs.
- The platform reports retention behavior to authorized administrators.

### NFR-013: Deployment

**Requirement:** On-premises deployment SHALL be repeatable and upgradeable, and the architecture SHALL permit future cloud/hybrid deployment.

**Acceptance criteria:**
- Upgrade preserves data and audit continuity.
- Deployment documentation includes rollback or recovery.
- Core components do not require cloud-only infrastructure for initial on-premises use.

### NFR-014: Observability

**Requirement:** The platform SHALL emit centralized execution, system and security operational telemetry.

**Acceptance criteria:**
- Logs and metrics correlate through execution/correlation IDs.
- Health endpoints identify component readiness and worker availability.
- Monitoring data excludes secrets.

## 23. Data Requirements

### DATA-001: Core entities

**Requirement:** The platform SHALL maintain identifiable records for users, roles, permissions, scripts, workflow definitions, workflow executions, execution jobs, workers, environments, approvals, policies, functional identities, integrations and DSC assets/nodes/remediation history.

**Acceptance criteria:**
- Entity relationships preserve immutable or versioned references.
- Deletion does not remove required historical audit traceability.
- Access is restricted according to permissions.

### DATA-002: Version references

**Requirement:** Execution and approval records SHALL reference exact automation, policy and functional identity versions.

**Acceptance criteria:**
- Updating a version does not change historical references.
- Historical records remain understandable after current definitions are deprecated.

### DATA-003: Sensitive data

**Requirement:** Secrets SHALL be externalized and secret values SHALL not be stored in ordinary platform databases.

**Acceptance criteria:**
- Database/API inspection reveals secret references but not plaintext values.
- Sensitive configuration property values are excluded from drift reports.

## 24. API Requirements

### API-001: Protected APIs

**Requirement:** APIs SHALL support authenticated Script Library, Workflow, Execution, Dashboard, Governance, DSC and Monitoring operations.

**Acceptance criteria:**
- API authorization matches configured UI permissions.
- API documentation identifies required roles/permissions.
- Invalid or unauthorized requests are rejected and audited where relevant.

### API-002: Idempotency

**Requirement:** Execution submission and trigger APIs SHALL support idempotency or duplicate-protection behavior.

**Acceptance criteria:**
- Replaying a duplicate submission with the same request identity does not create unintended duplicate work.
- Duplicate detection behavior is recorded.

### API-003: API error and status behavior

**Requirement:** APIs SHALL distinguish validation, authorization, policy denial, not-found, execution-state and server errors.

**Acceptance criteria:**
- Error responses do not disclose protected secrets or records.
- Execution status responses use the platform's defined status set.
- API errors are logged/correlated for authorized diagnosis.

## 25. Dependencies and Constraints

| Dependency/Constraint | Requirement Impact |
|---|---|
| PowerShell 5.1 and 7.x | Runtime compatibility and worker capability must be explicit. |
| Windows Server | Initial managed environment and DSC compatibility priority. |
| Microsoft DSC 3.0 | Primary modern DSC integration; behavior must be validated. |
| Legacy PSDSC | Compatibility adapter must be validated for feasibility and supported features. |
| HashiCorp Vault | Secret provider integration and secure secret references. |
| OIDC/Microsoft Entra ID | Supported enterprise authentication providers. |
| Git | Source control for scripts, workflows and configurations. |
| PSScriptAnalyzer/Pester | Script validation and testing. |
| PostgreSQL | Current initial preference, not an architecture decision. |
| Redis or suitable queue | Current execution queue preference, not an architecture decision. |
| Docker | Initial deployment preference, not a final architecture decision. |
| React/TypeScript | Initial frontend preference; architecture still to justify. |
| FastAPI or ASP.NET Core | Initial backend preference; architecture still to justify. |
| External integrations | Must remain modular and not become core dependencies. |
| On-premises primary | MVP and initial deployment must support controlled on-premises operation. |
| No microservices/Kubernetes assumption | Architecture must justify complexity from actual requirements. |

## 26. Assumptions

| ID | Assumption | Validation needed |
|---|---|---|
| ASM-001 | ScriptFlow is intended primarily for controlled infrastructure automation. | Stakeholder confirmation. |
| ASM-002 | Windows Server is an important initial target environment. | Confirm MVP target operating systems. |
| ASM-003 | PowerShell 5.1 and 7.x are both required for the supported execution scope. | Confirm supported 5.1/7.x versions and worker OS combinations. |
| ASM-004 | Scripts and configurations are version-controlled. | Confirm Git becomes mandatory or optional per asset type. |
| ASM-005 | Production execution requires appropriate authorization. | Confirm exact policy and approval defaults. |
| ASM-006 | External integrations are not hard dependencies. | Confirm core start/operation behavior. |
| ASM-007 | Initial deployment prioritizes on-premises. | Confirm hosting and network constraints. |
| ASM-008 | Local authentication is acceptable for initial development only. | Confirm whether it is supported outside development. |
| ASM-009 | The idea-defined roles are suggested personas rather than fixed role definitions. | Confirm governance role catalog. |
| ASM-010 | Approved/published versions are required for production unless an approved policy says otherwise. | Confirm policy default. |

## 27. MVP Scope

### 27.1 MVP – Phase 1

The MVP SHALL include:

- Authentication and RBAC.
- Dashboard.
- Script Library.
- Script metadata and versioning.
- PowerShell execution engine.
- Job submission, queueing, status and history.
- Centralized execution logs.
- Basic worker registration and management.
- Basic sequential workflow execution.
- Backend policy/permission enforcement for production execution.
- Basic audit records.

### 27.2 MVP acceptance boundary

The MVP is complete only when it can demonstrate:

- An administrator registers and manages an execution worker.
- A developer creates, versions and publishes a PowerShell script.
- An authorized operator executes an approved script.
- A user creates and executes a basic sequential workflow.
- Platform users can monitor status and retrieve permitted logs.
- Important platform actions are auditable.
- Deployment and upgrade are repeatable.
- Automated tests run through CI/CD.

### 27.3 Explicitly out of MVP scope unless later promoted

- Visual workflow designer (Phase 2).
- Conditional and parallel workflow branches (Phase 2).
- Scheduling and webhook triggers (Phase 2).
- Publication, workflow or remediation approval UI (some HITL requirements may require backend MVP support; the idea places approvals in Phase 2 and governance may require default production enforcement).
- Git integration (Phase 2).
- Pester/PSScriptAnalyzer publication integration (Phase 2).
- Distributed worker management beyond basic Phase 1 worker support.
- DSC 3.0 and legacy adapter (Phase 3).
- Managed nodes, drift and remediation (Phase 3).
- Self-service portal (Phase 4).
- Marketplace (Phase 4).
- Advanced external integrations (Phase 4).
- Advanced analytics (Phase 4).
- AI-assisted automation (Future).

## 28. Future Phases

### Phase 2 – Enterprise Workflow Automation

- Visual workflow designer.
- Conditional and parallel execution.
- Scheduling and webhook/API triggers.
- Approval workflows.
- Git integration.
- Pester integration.
- Script security checks.
- Distributed workers.

### Phase 3 – ScriptFlow DSC

- DSC 3.0 integration.
- Legacy PSDSC compatibility.
- DSC repository/resource catalog.
- Managed nodes and assignments.
- Compliance/drift/remediation.
- Deployment rings and reporting.

### Phase 4 – Advanced Capabilities

- Self-service portal.
- Automation marketplace.
- External integrations.
- Advanced analytics.
- High availability.
- Advanced security/governance.
- AI-assisted automation.

## 29. Out-of-Scope

The idea document does not support the following as core MVP commitments:

- Unrestricted PowerShell execution for ordinary users.
- AI scripts/configurations that execute without validation and approval.
- A guarantee of transactional DSC rollback.
- Microservices or Kubernetes as mandatory architecture.
- Guaranteed support for every external DSC resource or provider.
- Invented numerical performance, availability or retention targets.
- A claim that PowerShell execution policy is a security boundary.

## 30. Technical Feasibility Investigation Items

TF-001: Validate Microsoft DSC 3.0 configuration formats, resource discovery, assessment APIs and remediation behavior.  
TF-002: Validate legacy PSDSC compatibility and determine an appropriate adapter boundary.  
TF-003: Determine whether configuration resources can expose or retain sensitive values and define safe reporting behavior.  
TF-004: Evaluate remote execution and isolation approaches for Windows PowerShell 5.1 and PowerShell 7.x.  
TF-005: Evaluate secure worker registration and job dispatch.  
TF-006: Determine supported PSScriptAnalyzer/Pester versions and CI integration behavior.  
TF-007: Determine Git provider capabilities and synchronization conflict behavior.  
TF-008: Validate OIDC and Microsoft Entra claim/group mapping for role and permission provisioning.  
TF-009: Validate HashiCorp Vault integration patterns for workload identity and secret retrieval.  
TF-010: Evaluate Windows gMSA, managed identity and service-principal support in the target deployment models.  
TF-011: Determine how the workflow engine recovers interrupted execution and handles exactly-once/at-least-once behavior.  
TF-012: Determine webhook duplicate delivery and event identity formats.  
TF-013: Evaluate accessibility constraints for the proposed UI.  
TF-014: Establish deployment and upgrade behavior for on-premises Docker and database dependencies.  
TF-015: Establish measurable performance, scalability, availability and retention targets.  

## 31. Acceptance and Verification Approach

Major requirement acceptance is verified through a combination of:

- Automated unit and integration tests.
- API authorization tests.
- End-to-end workflow tests.
- Worker isolation and execution tests.
- Pester or applicable script validation tests.
- DSC runtime compatibility tests where the platform reaches Phase 3.
- Security testing for authentication, authorization, secret handling and audit integrity.
- UI accessibility tests for critical workflows.
- Repeatable deployment and upgrade tests.

The absence of a measurable target for a requirement is to be resolved through the open-questions register before implementation acceptance criteria are finalized.
