# Case Study 03 — Subscription, Licensing and the Tenant Lifecycle

| | |
|---|---|
| **Competencies shown** | Monetisation design, business continuity, compliance-driven requirements (GDPR retention, legal acceptance), sequencing towards launch |
| **Status** | Licensing, provisioning, trial approval on a fixed Trial package, plans and retention are built; self-service purchase is in progress; strong operator authentication is planned; the open items are launch conditions |
| **Provenance** | Reconstructed from ADR-0004, 0012, 0014, 0018, 0019, 0031, 0039 and 0041, the architecture document's licensing section, the backlog and the panel's code structure |

## Business problem

A SaaS for restaurants has to sell, provision, bill and enforce entitlements for many
clients. Three tensions shape it:

1. **Enforcement vs. continuity.** The provider must enforce what was paid for, but a
   provider outage must never stop a restaurant mid-service.
2. **Automation vs. control.** Self-service lowers the cost of sales, but before launch,
   uncontrolled sign-ups bring bots, cost and repeated trials.
3. **Retention vs. privacy.** Clients need time to export and to come back, and GDPR
   requires that personal data does not stay indefinitely.

## Product objective

A commercial platform where the operator controls onboarding and offers, the restaurant
keeps working through provider outages, and the data lifecycle is defined from trial to
deletion.

## Requirements

| Type | Requirement |
|---|---|
| Functional | Trial request and approval; automatic provisioning; first-manager invitation (72 h); plans as versioned packages; licence publication; self-service purchase, renewal and plan change with reminders |
| Continuity | The API verifies the licence locally from a signed token; panel downtime has no effect while the licence is valid |
| Security | Only one process may create databases; a private operator panel; hardware-key confirmation for publishing legal documents; strong operator authentication |
| Compliance | Retention periods; acceptance evidence kept 5 years; 30-day notice of terms changes |

## Scope

| Included | Excluded or deferred |
|---|---|
| Billing per location | Recurring card charges: deferred to a later stage |
| Operator-controlled trial approval | Instant automatic provisioning (rejected for now) |
| Provider's own invoicing to KSeF (Poland's national e-invoicing system) | An invoicing intermediary (rejected) |

## Product and technical decisions

| Decision | Reasoning |
|---|---|
| **Signed licence verified locally** | The panel sends an Ed25519-signed snapshot through a durable queue after every change. The API stores the newest one and checks it on every request. An older revision can never overwrite a newer one |
| **Entitlements catalogue in code, packages versioned by the operator** (ADR-0041) | The operator can change offers without a deployment, and paid periods keep their terms. Hiding modules only in the UI was rejected because it is not a security boundary |
| **Renewal not dependent on the operator** (ADR-0041) | Operator unavailability must not interrupt a restaurant |
| **Trial: self-service request, operator approval** (ADR-0018) | The user starts without a sales call, and the provider controls resources. Instant provisioning was rejected until traffic is measured |
| **Graceful end of licence** | Full access to the end of the last day, then 30 days of read and export, then suspension. A renewal resumes only an instance suspended by the licence cycle |
| **Retention: 90 days after suspension with a warning 30 days before deletion; a client that only ever had a trial is kept 30 days and then deleted automatically; any other deletion is ordered by an administrator with the typed client ID and a hardware-key confirmation** (ADR-0039, ADR-0018) | Gives time to recover the account or collect the export. Keeping clients' 5-year sales archives was rejected, because the provider would take on the taxpayer's obligation |
| **Database per tenant, created by a single privileged provisioner through a private control plane** (ADR-0004, ADR-0012) | Isolation of financial data; the panel never holds database-creation rights |
| **Legal acceptance evidence in the panel, after e-mail confirmation** (ADR-0019) | The provider's own system is the source of truth for consents, not the CRM |

## Implementation approach

- **Panel:** four bounded contexts (Client, License, Order and Legal; "License" is the
  code name of the licence-plan context). Client accounts and
  entitlements are event-sourced, with personal data in events encrypted per person, so
  it can be erased.
- **API:** every endpoint passes a licence gate; each declares the licence module it
  belongs to or an explicit exemption, and a test checks the coverage. Limits for venues,
  stations and menus are enforced atomically. A daily maintenance process applies the
  licence lifecycle and the clean-ups to every tenant, including suspended ones.
- **Plan change preview:** the operator sees the effect of a plan change on the client's
  usage counters before applying it.

Flow diagram: [trial to paying tenant](../product-design/USER_FLOWS_AND_WORKFLOWS.md#5-from-trial-to-paying-tenant).

## Acceptance criteria (examples)

See [US-09 and US-10](../requirements/USER_STORIES_AND_ACCEPTANCE_CRITERIA.md#provider-side).
The licence section of the manual checklist is accepted for the panel, API and web app.
It covers panel failure, modules, concurrent limits, date boundaries, suspension, renewal
and rejection of invalid snapshots. The terminal cases and the trial-exclusion cases are
next in line.

## Quality verification

- API: licence declaration coverage, a database-level licence limit lock, licence and
  tenant isolation tests.
- Panel: PHPStan level 9, Deptrac, migrations and PHPUnit, ORM-to-database consistency,
  HTTP tests.
- Tenant-dependent features need A/B tests on two databases (a rule of the engineering
  standard).

## Current status

| Item | Status |
|---|---|
| Provisioning, plans, signed licences, lifecycle, retention | Built |
| Trial approval | Built, on a fixed Trial package: every functional module, without hardware, KSeF, JPK_FA (the invoice audit file) and the restaurant's own online payments. Abandoned trials are deleted automatically 30 days after suspension (ADR-0018, ADR-0039) |
| Self-service purchase, renewal, plan change | **In progress** |
| Strong operator authentication | **Planned** (launch condition) |
| PayU and the provider's KSeF invoicing | Built; sandbox and test-certificate acceptance open |
| Legal and compliance readiness | **Planned** (launch condition) |

## Lessons learned

*Supported by the documents:*

- **Continuity is a product requirement, not an infrastructure detail.** Local
  verification of a signed licence came from the business rule that a provider outage
  must not stop a restaurant. The panel's architecture was shaped to fit it.
- **Controlled onboarding first.** The first release has operator-approved trials and a
  fixed list of panel entry points. Automatic start of confirmed, non-duplicate trial
  requests is planned before the public trial.

*Retrospective recommendation:* add trial-to-paid conversion and time-to-first-sale to
the operator panel from day one. They are the first commercial KPIs the platform can
measure ([PRD §17](../product/PRODUCT_REQUIREMENTS_DOCUMENT.md#17-success-metrics)).
