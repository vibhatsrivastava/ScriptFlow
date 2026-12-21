# ScriptFlow Requirements Traceability Matrix

**Status:** Draft for review  
**Source:** [idea.md](./idea.md)  
**Requirements:** [requirements.md](./requirements.md)

## 1. Traceability Key

- **Idea Reference**: section in [idea.md](./idea.md).
- **Requirement IDs**: requirements implementing or constraining the idea.
- **Phase**: MVP, Phase 2, Phase 3, Phase 4 or Future.
- **Verification**: intended verification category.
- **Status**: Implemented, Not Started or Requires Clarification.

| Idea Reference | Requirement IDs | MVP/Phase | Verification | Status |
|---|---|---|---|---|
| 1 Product Vision | GP-001, GP-002, GP-003, GP-004 | MVP | Architecture/test review | Requires Clarification |
| 2 Product Design Principles | GP-001 to GP-004, NFR-001 to NFR-014, SEC-001 to SEC-008 | MVP/Future | Design review, tests | Requires Clarification |
| 3.1 Dashboard | DASH-001, DASH-002 | MVP | UI/API integration tests | Not Started |
| 3.2 Script Library | SCRIPT-001 to SCRIPT-007 | MVP: core 001-005; later 004/006/007 | Unit/API/e2e tests | Requires Clarification |
| 3.3 Workflow Designer | WORKFLOW-001 to WORKFLOW-005 | MVP basic sequential; Phase 2 visual/advanced | E2E/orchestration tests | Requires Clarification |
| 3.4 Execution Engine | EXEC-001 to EXEC-008 | MVP | Worker/integration/security tests | Requires Clarification |
| 3.5 Monitoring and Observability | MON-001 to MON-004, NFR-014 | MVP | Log/monitoring tests | Requires Clarification |
| 3.6 Administration and Governance | ADMIN-001 to ADMIN-004, AUTH-001 to AUTH-003 | MVP | RBAC/API/security tests | Not Started |
| 4 DSC Vision/Technology | DSC-001 to DSC-013 | Phase 3 | Runtime/integration tests | Requires Clarification |
| 4.3A Configuration Designer | DSC-001 | Phase 3 | API/UI tests | Not Started |
| 4.3B Resource Catalog | DSC-002 | Phase 3 | Catalog/discovery tests | Requires Clarification |
| 4.3C Managed Nodes | DSC-003 | Phase 3 | Node/API tests | Requires Clarification |
| 4.3D Desired State Assignment | DSC-004, GOV-003 | Phase 3 | Assignment/authorization tests | Not Started |
| 4.3E Compliance | DSC-005 | Phase 3 | Runtime/compliance tests | Requires Clarification |
| 4.3F Drift | DSC-006 | Phase 3 | Drift integration tests | Requires Clarification |
| 4.3G Remediation | DSC-007, DSC-008, DSC-012, GOV-003 | Phase 3 | Remediation/security tests | Requires Clarification |
| 4.3H Configuration Baselines | DSC-009 | Phase 3 | Baseline/version tests | Not Started |
| 4.3I Deployment Rings | DSC-010 | Phase 3 | Ring/workflow tests | Requires Clarification |
| 4.3J DSC Reporting | DSC-011 | Phase 3 | Report/export tests | Not Started |
| 5 Scheduling and Event Management | SCHED-001, SCHED-002 | Phase 2 | Scheduling integration tests | Requires Clarification |
| 6.1 Authentication | AUTH-001, AUTH-002 | MVP | Authentication/security tests | Requires Clarification |
| 6.2 Authorization | AUTH-003, SEC-004, POLICY-004 | MVP | RBAC/API/security tests | Not Started |
| 6.3 Secrets | SEC-001, SEC-002, DATA-003 | MVP for secret references | Vault/security tests | Requires Clarification |
| 6.4 Script Security | SEC-005, SEC-006, SCRIPT-006 | Phase 2; backend policy in MVP | Security/tool tests | Requires Clarification |
| 6.5 Execution Security | SEC-007, SEC-004, EXEC-008 | MVP | Isolation/security tests | Requires Clarification |
| 6.6 Approval Management | SEC-008, HITL-001 to HITL-004, GOV-001 | Phase 2; production enforcement in MVP policy | Approval security/e2e tests | Requires Clarification |
| 7 Integrations | INT-001 to INT-004, GP-001 | Phase 2/4 | Provider contract tests | Requires Clarification |
| 8 Self-Service Automation Portal | PORTAL-001 | Phase 4 | Portal/authorization tests | Not Started |
| 9 Automation Marketplace | MARKET-001 | Phase 4 | Asset lifecycle tests | Not Started |
| 10 Automation Analytics | ANALYTICS-001 | Phase 4 | Analytics/data tests | Requires Clarification |
| 11 AI Capabilities | Out of core scope | Future | Validation/approval tests | Requires Clarification |
| 12 Non-Functional Requirements | NFR-001 to NFR-014 | MVP and later | Load/security/recovery tests | Requires Clarification |
| 13 Phase 1 MVP | GP-001 to GP-004, DASH-001/002, SCRIPT-001/003/005, EXEC-001 to EXEC-008, MON-001/004, AUTH-001/003, ADMIN-001/002 | MVP | MVP end-to-end suite | Requires Clarification |
| 13 Phase 2 | WORKFLOW-001/004/005, SCHED-001/002, SCRIPT-004/006/007, HITL-001 to HITL-004, INT-001/002/003 | Phase 2 | Feature integration suites | Requires Clarification |
| 13 Phase 3 | DSC-001 to DSC-013 | Phase 3 | DSC/runtime suites | Requires Clarification |
| 13 Phase 4 | PORTAL-001, MARKET-001, INT-001 to INT-004, ANALYTICS-001, NFR-003 | Phase 4 | Feature/e2e suites | Not Started |
| 14 Initial Technical Direction | No architecture commitment; GP-001, NFR-006/007/013 | Requirements; Architecture pending | Technology assessment | Requires Clarification |
| 15 Initial Constraints | GP-003/004, SCRIPT-005, DSC-013, SEC-001/007, INT-002/004, NFR-013 | MVP/Phase 3 | Constraint tests/review | Requires Clarification |
| 16 Success Criteria | Section 27.2 and EXEC/DASH/WORKFLOW/DSC/GOV requirements | MVP/Phase 3 | Demonstration/E2E suite | Requires Clarification |
| 18 Definition of Done | All requirements, NFR-006/011, SEC-005/007 | All | CI, tests, review, demo | Requires Clarification |
| 20.2 Policy as Code | POLICY-001, POLICY-002, POLICY-004 | MVP backend, full Phase 2 | Policy unit/security tests | Requires Clarification |
| 20.3 Policy-to-Automation Binding | POLICY-003, GOV-001 | MVP/Phase 2 | Governance tests | Requires Clarification |
| 20.4 Functional Identity | SEC-002 to SEC-004 | MVP for identity resolution | Identity/security tests | Requires Clarification |
| 20.5 Permission and Entitlement | AUTH-003, POLICY-004, SEC-003/004 | MVP | Authorization test matrix | Not Started |
| 20.6 HITL | HITL-001 to HITL-004, SEC-008, GOV-001 | Phase 2; production policy in MVP | Approval security/e2e tests | Requires Clarification |
| 20.7 Execution Governance Lifecycle | GOV-001, EXEC-008, POLICY-002/003/004 | MVP | Lifecycle/security tests | Requires Clarification |
| 20.8 DSC Governance | GOV-003, DSC-007/008 | Phase 3 | DSC governance tests | Requires Clarification |
| 20.9 Audit and Accountability | GOV-002, NFR-011, DATA-002 | MVP | Audit integrity tests | Requires Clarification |
| 20.10 Governance Success Criteria | GOV-001/002/003, POLICY-004, HITL-002/003, SEC-004 | MVP/Phase 3 | Governance negative tests | Requires Clarification |

## 2. Requirement-to-Verification Matrix

| Requirement ID | Primary Verification |
|---|---|
| GP-001 to GP-004 | Design review; API and integration tests |
| DASH-001, DASH-002 | UI/API integration tests with seeded execution data |
| SCRIPT-001 to SCRIPT-007 | Script lifecycle unit/API/E2E tests |
| WORKFLOW-001 to WORKFLOW-005 | Workflow orchestration unit and E2E tests |
| EXEC-001 to EXEC-008 | Worker execution and queue integration tests |
| MON-001 to MON-004 | Observability/logging tests |
| ADMIN-001 to ADMIN-004 | Administration and audit tests |
| DSC-001 to DSC-013 | DSC runtime compatibility and integration tests |
| SCHED-001, SCHED-002 | Schedule/integration tests and duplicate-trigger tests |
| AUTH-001 to AUTH-003 | Authentication and authorization tests |
| SEC-001 to SEC-008 | Security and penetration-oriented tests |
| POLICY-001 to POLICY-005 | Policy unit matrix and backend enforcement tests |
| HITL-001 to HITL-004 | Approval workflow and negative tests |
| GOV-001 to GOV-003 | End-to-end governance lifecycle tests |
| PORTAL-001 | Catalog and authorization E2E tests |
| MARKET-001 | Asset import/export and lifecycle tests |
| ANALYTICS-001 | Data accuracy and configurable-assumption tests |
| INT-001 to INT-004 | Provider contract and failure-mode tests |
| NFR-001 to NFR-014 | Load, scale, recovery, security and accessibility tests |
| DATA-001 to DATA-003 | Data integrity and sensitive-data tests |
| API-001 to API-003 | API contract, security and replay tests |

## 3. Coverage Gaps

The following gaps require open-question decisions before implementation:

- Numeric performance, availability and scalability targets.
- MVP support level for approvals, Git and script security validation.
- Exact OIDC/Entra claim and role mapping.
- Supported PowerShell and DSC runtimes.
- Vault, worker and functional identity integration patterns.
- Definition of "material change" for approval invalidation.
- Policy engine language and policy testing format.
- Retention periods and recovery objectives.
- Accessibility standard and level.
- Scheduled duplicate prevention semantics.
- Export, external ITSM and notification data scope.
