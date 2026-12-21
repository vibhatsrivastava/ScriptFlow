# ScriptFlow Database Design

**Status:** Draft for approval  
**Architecture:** [architecture.md](./architecture.md)

## 1. Database Principles

- PostgreSQL is the initial system of record.
- Scripts, workflows, policies and DSC configurations use immutable version records.
- Execution and approval records reference exact versions.
- Secret values are not stored in application tables.
- Audit records are append-oriented.
- Module tables use module-owned repositories.
- JSON/Binary JSON fields are used only for explicitly self-contained metadata; core authorization fields remain relational.

## 2. Logical Entity Relationship Diagram

```mermaid
erDiagram
  USER ||--o{ USER_ROLE : has
  ROLE ||--o{ USER_ROLE : assigned
  ROLE ||--o{ ROLE_PERMISSION : contains
  PERMISSION ||--o{ ROLE_PERMISSION : grants
  PERMISSION ||--o{ DENY_RULE : restricts

  SCRIPT ||--o{ SCRIPT_VERSION : has
  SCRIPT_VERSION ||--o{ SCRIPT_PARAMETER : defines
  SCRIPT_VERSION ||--o{ SCRIPT_TEST_RESULT : has
  SCRIPT_VERSION ||--o{ GOVERNANCE_PROFILE : governed_by
  SCRIPT_VERSION ||--o{ EXECUTION : executed_by

  WORKFLOW ||--o{ WORKFLOW_VERSION : has
  WORKFLOW_VERSION ||--o{ WORKFLOW_STEP : contains
  WORKFLOW_VERSION ||--o{ GOVERNANCE_PROFILE : governed_by
  WORKFLOW_VERSION ||--o{ WORKFLOW_EXECUTION : executed_by
  WORKFLOW_EXECUTION ||--o{ WORKFLOW_STEP_EXECUTION : contains

  POLICY ||--o{ POLICY_VERSION : has
  POLICY_VERSION ||--o{ GOVERNANCE_PROFILE : referenced_by
  GOVERNANCE_PROFILE ||--o{ FUNCTIONAL_IDENTITY : uses

  ENVIRONMENT ||--o{ EXECUTION : scoped_by
  TARGET_SCOPE ||--o{ EXECUTION_TARGET : applies
  EXECUTION ||--o{ EXECUTION_TARGET : targets
  EXECUTION ||--o{ APPROVAL_REQUEST : requires
  EXECUTION ||--o{ JOB : creates
  WORKER ||--o{ JOB : claims

  EXECUTION ||--o{ EXECUTION_LOG : produces
  WORKFLOW_EXECUTION ||--o{ EXECUTION : parent
  USER ||--o{ APPROVAL_REQUEST : requests
  USER ||--o{ APPROVAL_DECISION : decides
  APPROVAL_REQUEST ||--o{ APPROVAL_DECISION : receives

  AUDIT_EVENT }o--|| USER : attributed_to
  AUDIT_EVENT }o--o| EXECUTION : related_to
  AUDIT_EVENT }o--o| WORKFLOW_EXECUTION : related_to

  DSC_CONFIGURATION ||--o{ DSC_CONFIGURATION_VERSION : has
  DSC_CONFIGURATION_VERSION ||--o{ DSC_ASSIGNMENT : assigned
  DSC_NODE_GROUP ||--o{ DSC_NODE_GROUP_MEMBER : contains
  DSC_NODE ||--o{ DSC_NODE_GROUP_MEMBER : belongs
  DSC_NODE ||--o{ DSC_ASSIGNMENT : assigned
  DSC_ASSIGNMENT ||--o{ DSC_ASSESSMENT : assessed
  DSC_ASSESSMENT ||--o{ DSC_DRIFT : reports
  DSC_ASSESSMENT ||--o{ DSC_REMEDIATION : remediates
```

## 3. Core Entities

### 3.1 Identity and access

**User**

- id
- external_subject
- display_name
- email
- status
- last_login_at
- created_at

**Role**

- id
- name
- description
- status
- version

**Permission**

- id
- key
- description
- scope_type

**RolePermission**

- role_id
- permission_id
- effect (allow/deny)
- resource_scope

**UserRole**

- user_id
- role_id
- environment_scope
- target_scope
- expires_at

Explicit denies are evaluated before inherited grants.

### 3.2 Script library

**Script**

- id
- name
- category_id
- folder_id
- description
- current_status
- owner_id
- created_at

**ScriptVersion**

- id
- script_id
- version
- source_reference
- source_revision
- description
- powershell_compatibility
- signature_status
- test_status
- publication_status
- lifecycle_state
- approval_required
- timeout_seconds
- required_permissions
- target_environment_ids
- created_by
- published_at

**ScriptParameter**

- id
- script_version_id
- name
- parameter_type
- required
- default_reference
- validation_rule
- secret_reference

**ScriptTestResult**

- id
- script_version_id
- test_type
- status
- evidence_reference
- finding_summary
- completed_at

### 3.3 Workflow

**Workflow**

- id
- name
- description
- category
- owner_id
- status

**WorkflowVersion**

- id
- workflow_id
- version
- definition_document
- validation_status
- publication_status
- created_by
- created_at

**WorkflowStep**

- id
- workflow_version_id
- step_key
- step_type
- script_version_id
- depends_on_steps
- condition_expression
- retry_policy
- timeout_seconds
- approval_policy

**WorkflowExecution**

- id
- workflow_version_id
- requesting_user_id
- environment_id
- functional_identity_id
- policy_version_id
- status
- correlation_id
- started_at
- ended_at

**WorkflowStepExecution**

- id
- workflow_execution_id
- step_key
- script_version_id
- status
- attempt_count
- worker_id
- started_at
- ended_at
- output_reference

### 3.4 Governance

**Policy**

- id
- name
- description
- status
- owner_id

**PolicyVersion**

- id
- policy_id
- version
- declarative_document
- validation_status
- publication_status
- published_at

**GovernanceProfile**

- id
- automation_type
- automation_version_id
- policy_version_id
- functional_identity_id
- required_permissions
- allowed_environment_ids
- allowed_target_scope
- risk_level
- hitl_requirements
- status

**FunctionalIdentity**

- id
- name
- description
- business_owner
- technical_owner
- credential_provider_reference
- identity_mechanism
- lifecycle_status
- permitted_asset_ids
- permitted_environment_ids
- permitted_target_scope
- expires_at
- rotation_at

### 3.5 Execution

**Environment**

- id
- name
- environment_type
- network_scope
- status

**TargetScope**

- id
- environment_id
- scope_type
- scope_reference
- description

**Execution**

- id
- automation_type
- automation_version_id
- workflow_execution_id nullable
- requesting_user_id
- functional_identity_id
- policy_version_id
- environment_id
- status
- risk_level
- approval_required
- correlation_id
- idempotency_key
- submitted_at
- started_at
- ended_at
- duration_ms

**ExecutionTarget**

- execution_id
- target_scope_id
- target_reference
- authorization_status

**ExecutionLog**

- id
- execution_id
- step_execution_id nullable
- log_level
- stream_type
- log_reference
- secret_safe
- timestamp

**Job**

- id
- execution_id
- worker_id nullable
- job_type
- status
- eligibility_json
- lease_token
- lease_expires_at
- attempt_count
- idempotency_key
- payload_reference
- submitted_at
- claimed_at
- completed_at

Payload JSON is prohibited from containing plaintext secrets.

**Worker**

- id
- name
- identity_subject
- status
- runtime_capabilities
- environment_ids
- target_scope_ids
- max_concurrency
- last_heartbeat_at
- revoked_at

### 3.6 Approval

**ApprovalRequest**

- id
- execution_id
- automation_version_id
- policy_version_id
- functional_identity_id
- requester_id
- operation
- environment_id
- target_scope_snapshot
- parameter_snapshot_reference
- required_approval_mode
- status
- expires_at
- material_change_token
- created_at

**ApprovalDecision**

- id
- approval_request_id
- approver_id
- decision
- comments
- decided_at

Material parameter/target/automation/policy/functional identity changes alter the snapshot token and invalidate existing approval.

### 3.7 Audit

**AuditEvent**

- id
- actor_id nullable
- actor_type
- action
- resource_type
- resource_id
- execution_id nullable
- workflow_execution_id nullable
- result
- event_payload
- correlation_id
- occurred_at

The audit table is append-oriented and normal application identities have insert and read permissions but no update/delete permissions.

### 3.8 Scheduling

**Schedule**

- id
- schedule_type
- automation_type
- automation_version_id
- timezone
- recurrence_rule
- next_run_at
- maintenance_window
- concurrency_policy
- status

**TriggerReceipt**

- id
- provider
- event_id
- request_key
- automation_target
- first_received_at
- deduplicated

### 3.9 DSC

**DscConfiguration**

- id
- name
- description
- owner_id
- status

**DscConfigurationVersion**

- id
- dsc_configuration_id
- version
- source_format
- source_reference
- validation_status
- runtime_compatibility
- published_at

**DscNode**

- id
- name
- operating_system
- powershell_version
- dsc_version
- connectivity_status
- environment_id
- last_assessment_at
- compliance_status

**DscNodeGroup**

- id
- name
- environment_id
- description

**DscNodeGroupMember**

- node_group_id
- dsc_node_id

**DscAssignment**

- id
- dsc_configuration_version_id
- node_id nullable
- node_group_id nullable
- environment_id
- schedule_id nullable
- deployment_ring
- status
- assigned_at

**DscAssessment**

- id
- dsc_assignment_id
- dsc_node_id
- status
- compliance_percentage
- started_at
- ended_at
- runtime_reference

**DscDrift**

- id
- dsc_assessment_id
- dsc_node_id
- resource_name
- property_name
- desired_value_reference
- actual_value_reference
- first_detected_at
- last_detected_at
- severity
- sensitive

**DscRemediation**

- id
- dsc_assessment_id
- remediation_policy
- proposed_changes_reference
- approval_request_id nullable
- functional_identity_id
- status
- started_at
- ended_at
- result_status

## 4. Indexing and Retention

Required indexes include:

- Execution(status, submitted_at)
- Execution(correlation_id)
- Job(status, lease_expires_at)
- Job(execution_id)
- Worker(status, last_heartbeat_at)
- ApprovalRequest(status, expires_at)
- AuditEvent(correlation_id, occurred_at)
- AuditEvent(resource_type, resource_id)
- DscAssessment(dsc_node_id, ended_at)
- DscDrift(dsc_node_id, last_detected_at)

Retention is configured per record category. Deletion of audit or governance records is separated from normal application operations.

## 5. Database Boundaries

No module may mutate another module's tables. Cross-module queries use published read models or repositories. Execution and approval records are immutable after terminal state except for explicitly modeled reconciliation fields.
