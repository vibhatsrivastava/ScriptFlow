# ScriptFlow Deployment Design

**Status:** Draft for approval  
**Architecture:** [architecture.md](./architecture.md)

## 1. Deployment Principles

- Initial deployment is on-premises-first.
- Docker is an initial packaging preference, not a mandatory final topology.
- The control plane is horizontally scalable but initially deployed as a modular monolith.
- Execution workers are independently deployed and scalable.
- Development, test and production environments are separated.
- External integrations are optional to core operation.

## 2. Environment Model

| Environment | Purpose | Controls |
|---|---|---|
| Development | Developer iteration and local authentication testing | Non-production identities, synthetic targets, isolated secrets |
| Testing | Automated integration and worker testing | Test workers/targets, no production secret access |
| UAT | Business/operations acceptance | Production-like policy and approval, restricted targets |
| Production | Controlled infrastructure automation | Entra/OIDC, approved policies, Vault, functional identities, audit |

Each environment has separate database, secret scope, worker pool and target scope unless an approved shared deployment model is validated.

## 3. Initial Container/Process Topology

```mermaid
flowchart TB
  client[Users / Integrations]
  proxy[Reverse Proxy / Load Balancer]

  subgraph CP[Control Plane]
    app1[ScriptFlow App Instance]
    app2[ScriptFlow App Instance]
  end

  pg[(PostgreSQL)]
  redis[(Optional Redis)]
  vault[Vault]
  idp[OIDC / Entra]

  subgraph W1[Worker Pool 1]
    w1[PS 5.1 or 7.x Worker]
  end

  subgraph W2[Worker Pool 2]
    w2[PS 5.1 or 7.x Worker]
  end

  client --> proxy
  proxy --> app1
  proxy --> app2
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

## 4. Deployment Units

### 4.1 Control plane

One deployable modular monolith:

- API.
- UI assets.
- Domain modules.
- Scheduler.
- Dispatcher.
- Audit and monitoring.

The control plane should be stateless with PostgreSQL as persisted state.

### 4.2 Execution worker

Separate Windows deployable process/container:

- Runtime 5.1/7.x capability.
- Target/environment scope.
- Worker identity.
- Optional DSC runtime.
- Vault workload authentication.
- No database write credentials.

Workers scale independently and do not share application state.

### 4.3 Supporting services

Initial:

- PostgreSQL.
- Reverse proxy/load balancer.
- Secret provider.
- Identity provider.
- Log/metric collection.

Optional:

- Redis for cache/coordination.
- External monitoring/SIEM.
- Git/provider integrations.

Kubernetes is not an initial requirement.

## 5. Network Zones

```mermaid
flowchart LR
  subgraph Enterprise
    users[Users]
  end
  subgraph AppZone
    proxy[Reverse Proxy]
    app[Control Plane]
  end
  subgraph DataZone
    db[(PostgreSQL)]
    vault[Vault]
  end
  subgraph WorkerZone
    worker5[PS 5.1 Workers]
    worker7[PS 7.x Workers]
  end
  subgraph TargetZone
    servers[Windows Servers]
  end

  users -->|443| proxy -->|443| app
  app -->|5432/TLS| db
  app -->|8200/TLS| vault
  app -->|worker API| worker5
  app -->|worker API| worker7
  worker5 -->|authorized remoting/DSC| servers
  worker7 -->|authorized remoting/DSC| servers
```

Firewall rules must deny worker access to control-plane database and policy mutation endpoints.

## 6. Build and Release

CI/CD shall:

1. Build/test the control plane.
2. Build/test worker packages.
3. Run Pester and applicable script validation tests.
4. Run API, authorization and worker integration tests.
5. Produce signed/deployable artifacts.
6. Scan dependencies and containers.
7. Deploy to development/test.
8. Require approved promotion to UAT/production.
9. Deploy control plane and worker compatibility versions together or maintain explicit compatibility ranges.

## 7. Configuration

Configuration categories:

- Public application settings.
- Identity provider endpoints.
- Database connection references.
- Vault address/reference.
- Worker registration settings.
- Environment definitions.
- Retention settings.
- Provider endpoints.
- Feature and DSC runtime capability settings.

Secrets are injected or referenced from Vault. Environment variables must not contain plaintext credentials.

## 8. Database Deployment

PostgreSQL recommendations:

- Dedicated database per environment.
- TLS connections.
- Least-privilege migration and application identities.
- Automated backups.
- Transaction-safe migrations.
- Migration/upgrade rollback or forward-fix procedure.
- Separate append/audit table permissions.

Database migrations are reviewed and tested on a production-like copy before production deployment.

## 9. Worker Deployment

Each worker pool declares:

- Runtime capabilities.
- Environment scope.
- Target scope.
- Maximum concurrency.
- Isolation and network policy.
- Heartbeat interval.
- Lease timeout.
- Cancellation behavior.

Worker upgrades must not remove runtime compatibility from active jobs.

## 10. Upgrade Strategy

1. Back up database.
2. Migrate schema during a maintenance window.
3. Deploy control-plane instances with rolling restart.
4. Verify health and auth/policy behavior.
5. Deploy workers by pool.
6. Verify old and new worker compatibility.
7. Quiesce or reconcile outstanding jobs.
8. Validate UAT and production smoke tests.
9. Roll back only with a tested database compatibility procedure.

Execution in flight must not be silently marked as failed or succeeded by deployment.

## 11. Backup and Recovery

Backup scope:

- PostgreSQL data.
- Source-controlled automation references.
- Policy and approval records.
- Audit records.
- Configuration and deployment state.
- Vault metadata as required, but not plaintext secret values.

Recovery actions:

- Restore database.
- Verify audit and policy continuity.
- Reconcile queues and leases.
- Mark interrupted jobs for operator review.
- Revalidate worker registrations.
- Reconcile DSC assignments/assessments.
- Restore external provider configuration from approved configuration.

RPO, RTO and backup cadence are product-owner decisions.

## 12. Disaster Scenarios

| Scenario | Response |
|---|---|
| Control-plane instance loss | Traffic moves to remaining instance; stateless state is in database |
| Database loss | Restore backup; deny new jobs until integrity/queue reconciliation |
| Worker loss | Lease expiration and reconciliation/retry |
| Vault loss | Deny secret-dependent jobs; continue non-secret operations only where policy allows |
| Identity provider loss | Existing sessions follow configured policy; new authentication denied as configured |
| Queue interruption | Jobs remain durable in PostgreSQL or enter a safe unavailable state |
| DSC runtime loss | Assessments/remediation marked unavailable/failed; no false compliant status |

## 13. Health and Observability Deployment

Each control-plane instance exposes:

- Liveness.
- Readiness.
- Database status.
- Queue status.
- External provider status.

Metrics and logs are exported to the approved platform. Worker logs do not contain secret values.

## 14. Deployment Traceability

| Requirement | Deployment Response |
|---|---|
| NFR-002 | Independently scalable worker pools |
| NFR-003/004 | Stateless control plane, durable queue and reconciliations |
| NFR-010 | Database backup and restore/reconciliation |
| NFR-013 | Repeatable on-premises deployment and upgrades |
| SEC-007 | Environment/network-separated workers |
| EXEC-002 | Runtime-specific worker pools |
| DSC-003/004 | Network/restricted target deployment zones |
