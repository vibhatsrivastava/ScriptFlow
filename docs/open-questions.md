# ScriptFlow Open Questions and Assumptions

**Status:** Open  
**Source:** [idea.md](./idea.md)  
**Requirements:** [requirements.md](./requirements.md)

Questions marked **Blocking** must be resolved before detailed implementation or architecture decisions for the affected area. Questions marked **Deferred** may remain open until the indicated future phase.

## 1. Product Scope

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-001 | Which user personas are mandatory for the MVP and what names/roles are canonical? | ADMIN-001, AUTH-003 | MVP | Blocking | Use the six idea-defined personas but keep permissions configurable. | Open |
| OQ-002 | Should script/workflow approval be mandatory in the MVP, or only backend policy enforcement with approval added in Phase 2? | SCRIPT-003, WORKFLOW-002, SEC-008, GOV-001 | MVP | Blocking | MVP requires policy/profile enforcement and governed production execution; full approval UI is Phase 2. | Open |
| OQ-003 | Are scripts and workflows required to be Git-backed, or is Git optional at initial release? | GP-004, SCRIPT-004, WORKFLOW-001 | MVP/2 | Blocking | Git import/synchronization is required for supported assets, but exact phase is TBD. | Open |
| OQ-004 | Which assets must be immutable after publication? | SCRIPT-003, WORKFLOW-002, POLICY-003 | MVP/2 | Blocking | Publishing creates a new version and historical versions remain traceable. | Open |
| OQ-005 | Is local authentication allowed outside initial development? | AUTH-001 | MVP | Blocking | Local authentication is for initial development only. | Open |

## 2. Script and Execution

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-006 | What exact PowerShell 5.1 and 7.x versions are supported? | SCRIPT-005, EXEC-002 | MVP | Blocking | Support the stable enterprise versions of 5.1 and 7.x after runtime matrix validation. | Open |
| OQ-007 | Which operating systems and architectures may execute workers and targets? | EXEC-001/002, SEC-007 | MVP | Blocking | Windows Server is the initial priority; others require investigation. | Open |
| OQ-008 | How must script dependencies and required modules be declared and validated? | SCRIPT-002/006 | MVP/2 | Blocking | Metadata is mandatory; detailed validation behavior depends on implementation feasibility. | Open |
| OQ-009 | Is script signing mandatory for production and which signing authority/format is accepted? | SCRIPT-006, SEC-005 | MVP/2 | Blocking | Policy determines production signing requirements. | Open |
| OQ-010 | Is PSScriptAnalyzer/Pester mandatory for script publication or only when configured? | SCRIPT-006, SEC-005 | MVP/2 | Blocking | Publication policy may require configured checks. | Open |
| OQ-011 | What cancellation semantics apply to running PowerShell processes and child processes? | EXEC-006 | MVP | Blocking | Attempt cancellation and record observed outcome; no transactional cancellation guarantee. | Open |
| OQ-012 | What should happen to an execution if its worker disappears or fails? | EXEC-003/004, NFR-004 | MVP | Blocking | Move to a recoverable interrupted state and require operator action or approved retry. | Open |
| OQ-013 | Are execution retries automatic, manually approved or policy-controlled? | EXEC-008, WORKFLOW-004 | MVP/2 | Blocking | Retry policy is configurable; policy and approval are revalidated. | Open |
| OQ-014 | What structured output format will scripts/workflows return? | EXEC-007 | MVP/2 | Deferred | No format assumed beyond text and structured result capture. | Open |

## 3. Workflow Orchestration

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-015 | Are basic workflows backend/sequential definitions only in MVP, or must MVP include a visual designer? | WORKFLOW-001 | MVP | Blocking | MVP supports basic sequential workflows; visual designer is Phase 2. | Open |
| OQ-016 | What parameter mapping syntax is required between workflow steps? | WORKFLOW-001 | MVP/2 | Blocking | TBD in workflow designer implementation. | Open |
| OQ-017 | How are workflow variables and sensitive values serialized and stored? | WORKFLOW-001, SEC-001 | MVP/2 | Blocking | Secret values must use secret references and must not be ordinary variables. | Open |
| OQ-018 | What is the interruption/recovery/re-execution model for workflow steps? | WORKFLOW-003, NFR-004 | MVP/2 | Blocking | Persist state and require explicit resume/retry semantics. | Open |
| OQ-019 | Is at-most-once, at-least-once or exactly-once execution required for workflow jobs? | SCHED-002, WORKFLOW-003 | MVP/2 | Blocking | Unspecified until queue and scheduling feasibility is resolved. | Open |
| OQ-020 | What duplicate-trigger/duplicate-submission identifier must integrations provide? | SCHED-002, API-002 | MVP/2 | Blocking | Require a caller/request identifier and record deduplication decisions. | Open |

## 4. DSC

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-021 | Which DSC 3.0 features and resource formats are operationally supported? | DSC-001/013 | Phase 3 | Blocking | Separate from legacy PSDSC; no parity assumed. | Open |
| OQ-022 | Which legacy PSDSC features are mandatory and where is a compatibility adapter feasible? | DSC-013 | Phase 3 | Blocking | Adapter scope is TBD through a technical proof of concept. | Open |
| OQ-023 | What configuration formats are accepted: JSON, YAML, MOF or combination? | DSC-001 | Phase 3 | Blocking | Follow formats supported by the chosen runtime; do not assume equal support. | Open |
| OQ-024 | How are DSC resources discovered and catalogued across nodes? | DSC-002 | Phase 3 | Blocking | Catalog and validation depend on runtime support. | Open |
| OQ-025 | How are managed nodes registered and authenticated? | DSC-003/004 | Phase 3 | Blocking | Secure node registration and identity details are TBD. | Open |
| OQ-026 | Does remediation always require reassessment or can it be configured otherwise? | DSC-008 | Phase 3 | Blocking | Reassessment is required or explicitly scheduled. | Open |
| OQ-027 | What compensating recovery procedure is required for failed remediation? | DSC-008 | Phase 3 | Blocking | No transactional rollback assumed; recovery procedures require phase 3 design. | Open |
| OQ-028 | Which drift properties are considered sensitive and how are values masked? | DSC-006 | Phase 3 | Blocking | Sensitive values must not be exposed; exact masking rules are TBD. | Open |
| OQ-029 | What deployment validation criteria are required to progress DSC rings? | DSC-010 | Phase 3 | Blocking | Administrators configure criteria; no defaults are stated by the idea. | Open |
| OQ-030 | What scheduling cadence is supported for assessments/remediation? | DSC-004/005, SCHED-001 | Phase 3 | Deferred | Configurable schedules, exact limits TBD. | Open |

## 5. Security and Governance

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-031 | What policy language and evaluation engine should be used? | POLICY-001/002 | MVP/2 | Blocking | Declarative, versioned and testable; implementation language TBD. | Open |
| OQ-032 | What is a "material change" that invalidates approval? | HITL-003, SEC-008 | MVP/2 | Blocking | Any change to automation, policy, functional identity, parameters or target scope should require reapproval until a stricter rule is approved. | Open |
| OQ-033 | What are the canonical platform roles and role-to-permission mappings? | AUTH-003, ADMIN-001 | MVP | Blocking | Personas exist, but permissions are independently configurable. | Open |
| OQ-034 | How is attribute-based access control represented for target and resource restrictions? | POLICY-004, SEC-004 | MVP/2 | Blocking | Support explicit resource/environment/target restrictions; implementation model TBD. | Open |
| OQ-035 | Which approval counts, approver groups and escalation rules are standard defaults? | HITL-001/002 | MVP/2 | Blocking | No fixed defaults; risk policy defines requirements. | Open |
| OQ-036 | How are approvals delegated and how is delegation prevented from violating separation of duties? | HITL-001/002 | Phase 2 | Blocking | Delegation and conflicts require policy design. | Open |
| OQ-037 | Which functional identity mechanisms are mandatory for MVP? | SEC-002/003 | MVP/2 | Blocking | HashiCorp Vault at least for secret references; mechanism support TBD. | Open |
| OQ-038 | How are Vault credentials resolved and refreshed for worker/execution use? | SEC-001/004 | MVP/2 | Blocking | Use secure references and provider refresh; exact patterns TBD. | Open |
| OQ-039 | Which Windows gMSA/Entra managed identity/service-principal models are feasible in the target deployment? | SEC-003 | MVP/2 | Blocking | Feasibility testing required. | Open |
| OQ-040 | What audit log retention and immutability controls are required? | ADMIN-004, GOV-002 | MVP | Blocking | Configurable retention, protected from normal modification; exact periods TBD. | Open |
| OQ-041 | Are audit logs required to integrate with an external SIEM? | MON-001, INT-002 | Phase 2/4 | Deferred | Not defined in the idea. | Open |

## 6. Scheduling and Integrations

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-042 | What scheduling precision and timezone behavior are required? | SCHED-001 | Phase 2 | Blocking | Timezone-aware configuration is required; exact precision TBD. | Open |
| OQ-043 | What overlap policy should be default: allow, reject or coalesce? | SCHED-002 | Phase 2 | Blocking | Policy-configurable; no default stated. | Open |
| OQ-044 | Which Git providers and repository operations are mandatory? | INT-001, SCRIPT-004 | MVP/2 | Blocking | GitHub/GitLab/Azure DevOps are priorities, exact MVP provider TBD. | Open |
| OQ-045 | Which ITSM operations are required beyond notification and approval? | INT-002 | Phase 4 | Deferred | No implementation scope defined. | Open |
| OQ-046 | Is Ansible AWX a placeholder integration or a mandatory Phase 4 capability? | INT-004 | Phase 4 | Deferred | Modular optional integration. | Open |
| OQ-047 | What webhook authentication and replay protection are required? | INT-003 | Phase 2 | Blocking | Authenticated and idempotent delivery; exact mechanisms TBD. | Open |

## 7. NFR and Operations

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-048 | What dashboard/dispatch/API latency targets are required? | NFR-001 | MVP | Blocking | TBD after baseline workload definition. | Open |
| OQ-049 | What concurrent job and worker capacity targets are required? | NFR-002 | MVP | Blocking | TBD after MVP load profile validation. | Open |
| OQ-050 | What platform availability and recovery objectives are required? | NFR-003/010 | MVP/2 | Blocking | RPO/RTO and availability percentage TBD. | Open |
| OQ-051 | What record retention periods apply to execution, approval, policy and DSC records? | NFR-012, ADMIN-004 | MVP | Blocking | Configurable categories; no period invented. | Open |
| OQ-052 | What accessibility standard and conformance level are required? | NFR-009 | MVP/2 | Blocking | TBD before UI acceptance testing. | Open |
| OQ-053 | What initial deployment topology and network boundaries are required? | NFR-013, SEC-007 | MVP | Blocking | On-premises Docker is a preference, not an approved architecture. | Open |
| OQ-054 | What backup schedule and restore test cadence are required? | NFR-010 | MVP | Blocking | TBD with RPO/RTO. | Open |
| OQ-055 | What support, upgrade and rollback guarantees are required? | NFR-013 | MVP | Blocking | Repeatable upgrade and recovery are required; exact guarantees TBD. | Open |

## 8. Analytics and Future AI

| ID | Question | Affected Requirement(s) | Phase | Priority | Proposed Default/Assumption | Decision |
|---|---|---|---|---|---|---|
| OQ-056 | What baseline data and assumptions are valid for time-saved/ROI calculations? | ANALYTICS-001 | Phase 4 | Deferred | No metrics are invented; assumptions must be configurable and visible. | Open |
| OQ-057 | Which AI capabilities are approved and what security/validation constraints are mandatory? | Future scope | Future | Deferred | AI has no execution authority; each proposed feature requires new requirements. | Open |
| OQ-058 | Which AI provider and data residency constraints apply? | Future scope | Future | Deferred | No provider or external sharing decision in the idea. | Open |

## 9. Technical Feasibility Items

The following technical questions require proof or validation before architecture approval:

1. DSC 3.0 and legacy PSDSC capabilities and differences.
2. PowerShell 5.1/7.x remote execution and isolation.
3. Secure worker registration and communication.
4. OIDC/Entra claim-to-role mapping.
5. Vault integration and functional identity support.
6. Workflow interruption/resume semantics.
7. Queue duplicate prevention and capacity behavior.
8. Git synchronization/conflict behavior.
9. Pester/PSScriptAnalyzer integration versions.
10. On-premises deployment and database/queue topology.
11. External notification and ITSM integration patterns.
12. DSC node discovery and authentication.

## 10. Decision Log

All open questions remain unresolved until a named approver records a decision in this section.

| ID | Decision | Decided By | Date | Follow-up |
|---|---|---|---|---|
| - | - | - | - | - |
