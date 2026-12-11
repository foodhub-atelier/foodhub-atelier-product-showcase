# Non-Functional Requirements

| | |
|---|---|
| **Status** | Reconstructed specification, 2026-12-10 |
| **Provenance** | Each requirement restates an accepted architecture decision (ADR) or a rule of the engineering standard. The "Enforced by" column names the mechanism that checks it today. Where no mechanism exists, it says so |

## Availability and continuity

| ID | Requirement | Rationale | Enforced by |
|---|---|---|---|
| NFR-AV-01 | The terminal keeps selling through connection outages of minutes to a few hours | A venue's revenue must not depend on its internet link | Offline write-ahead queue; sync tests. Longer outages are an accepted risk (documented service level) |
| NFR-AV-02 | An outage of the provider's back office does not stop restaurants with a valid licence | Separates the provider's operational risk from the client's business | The API verifies a signed licence locally |
| NFR-AV-03 | Deployments migrate all tenant databases as a separate step before services start; the first error stops the deployment | A half-migrated fleet is worse than a delayed release | Deployment step in the stack; migration is fail-fast |
| NFR-AV-04 | A background process continues with the next tenant when one tenant fails | One client's bad data must not stop others' exports | Multi-tenant rule of the standard; tenant A/B tests |

## Data integrity

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-DI-01 | A state change, its projections and its outgoing jobs commit in one transaction | Transaction middleware on the command bus; outbox |
| NFR-DI-02 | Concurrent modification of the same aggregate returns 409, not a silent overwrite | Optimistic version check |
| NFR-DI-03 | Repeating a terminal operation with the same ID creates no duplicate document or number | Idempotency tests for sales documents |
| NFR-DI-04 | Sales documents are event-sourced; projections are idempotent and safe to replay | Replay tests; projection bus without side effects |
| NFR-DI-05 | Nothing is hard-deleted; historical documents keep their original names | Soft-delete rule (ADR-0022) |
| NFR-DI-06 | Failed asynchronous jobs are retried, and their payload is kept after the last attempt | Outbox with leases and a dead-letter table |

## Security

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-SEC-01 | Every route declares a permission or an explicit public exemption | Route permission coverage test |
| NFR-SEC-02 | Prices and discounts are decided by the server | Price proof and discount authorisation tests |
| NFR-SEC-03 | Short-lived access token; rotating refresh session with an absolute lifetime; all sessions revoked on credential change | Authentication tests |
| NFR-SEC-04 | Passwords hashed with Argon2id; terminal PINs never stored in plain form | Security configuration |
| NFR-SEC-05 | Authentication endpoints are rate-limited | Rate limiter configuration |
| NFR-SEC-06 | Webhooks are authenticated in constant time before any effect; amounts and status are compared with the stored state; handling is idempotent | Engineering standard; PayU notification controller tests |
| NFR-SEC-07 | Clients receive safe error messages (code, message, field errors) without stack traces or SQL | Shared error contract (ADR-0046); HTTP server tests in CI |
| NFR-SEC-08 | No secrets in code or commits | Secret scan (gitleaks) before every commit in every repository |
| NFR-SEC-09 | PDF rendering is isolated: JavaScript off, no network fetches | Separate rendering container (ADR-0034) |

## Multi-tenancy and privacy

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-MT-01 | One database and one database role per tenant; credentials encrypted in the tenant catalogue | Provisioner; tenant isolation tests |
| NFR-MT-02 | Every tenant-specific resource (database, cache, files, real-time topics, outgoing links, limits) is selected from the current tenant, including in workers and console commands | Tenant A/B tests on two databases |
| NFR-MT-03 | Personal data follows retention periods and is deleted on schedule | Maintenance process; ADR-0039 |
| NFR-MT-04 | Logs contain no personal data, secrets, or request and response bodies; the actor is identified by user ID | Logging rule of the standard; log privacy tests |

## Compatibility

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-CMP-01 | Each client sends its API contract version; the API supports the current and the previous terminal and panel releases | Request listener; oldest-contract test (ADR-0038) |
| NFR-CMP-02 | The web app's types match a pinned OpenAPI snapshot of the API | Snapshot check in both repositories' gates |

## Maintainability

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-MNT-01 | Static analysis at PHPStan level 9 of 10 in both PHP services | Pre-push and CI |
| NFR-MNT-02 | Bounded-context boundaries and layer rules cannot be broken | Deptrac; the baseline of known exceptions can only shrink |
| NFR-MNT-03 | A context accesses only its own tables with SQL | Own-tables architecture test |
| NFR-MNT-04 | Files stay small: 400 lines for TypeScript and Vue, 500 for PHP and Kotlin; exceptions justified in a registry that can only shrink | File-size gate in every code repository |
| NFR-MNT-05 | Frontend features import only themselves and shared code | ESLint import boundaries |

## Observability

| ID | Requirement | Enforced by |
|---|---|---|
| NFR-OBS-01 | Logs, metrics and alerts are collected centrally in the EU, labelled by tenant | Grafana Cloud through an Alloy agent (ADR-0020); alerts verified on dev |
| NFR-OBS-02 | Every production alert is e-mailed; on dev only liveness alerts are muted | Alerting configuration (production not yet running) |

## Performance

No performance targets (latency, throughput) are recorded yet. A measurement of the cost
of processes that visit every tenant database is in the backlog, and it will set those
thresholds. **Gap:** latency targets should be defined before launch.
