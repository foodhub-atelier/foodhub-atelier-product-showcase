# Risk Register

| | |
|---|---|
| **Status** | As of 2026-12-14 |
| **Provenance** | The risks and mitigations come from the project's business documents, the backlog and the architecture decisions. Likelihood and impact ratings are my current assessment. Commercial details are omitted |

**Rating:** L = likelihood, I = impact (H/M/L). **Owner:** PO = product owner (me), Eng = engineering via agents.

## Market and business

| ID | Risk | L | I | Mitigation | Owner | State |
|---|---|---|---|---|---|---|
| R-01 | Demand not yet validated; adoption slower than planned | H | H | Validate with pilot venues before scaling; start with the events-and-catering niche; record the reason for every cancellation from the first customer | PO | Pilot with a few venues planned |
| R-02 | Market already served by cheaper POS vendors | H | M | Sell scope rather than price: events, catering and sales in one system | PO | Positioning set; to be validated in the pilot |
| R-03 | Feature development outpaces sales readiness | M | H | Launch conditions sit at the top of the queue (KSeF, production, terminal); the backlog order is binding | PO | Managed through the backlog |
| R-04 | Delivery platforms refuse partner access | M | M | Integrate through an intermediary instead of each platform; delivery platforms are outside the MVP scope (ADR-0030) | PO | Deferred by decision |

## Legal and compliance

| ID | Risk | L | I | Mitigation | Owner | State |
|---|---|---|---|---|---|---|
| R-10 | KSeF (Poland's national e-invoicing system) not ready before 1 January 2027; no invoices possible from then on | M | H | KSeF is a launch condition and sits in the sales-readiness group | PO/Eng | In progress |
| R-11 | Legal texts and consents not approved in time for launch | M | H | Legal and compliance readiness is a launch condition; no text is presented as in force before it is approved | PO | Part of the launch plan |
| R-12 | IP protection of AI-assisted code | M | M | Document the human creative contribution (ADRs, specifications, reviews); legal opinion | PO | Contribution documented; legal opinion planned |
| R-13 | Personal data retained too long or deleted too early | L | H | Retention rules in ADR-0039 and ADR-0018, executed by a daily maintenance process; automatic deletion only for clients that only ever had a trial; any other deletion is ordered by an administrator with a reason and the typed client ID | Eng | Built; administrator-ordered deletion arrives with strong operator sign-in |

## Technical and operational

| ID | Risk | L | I | Mitigation | Owner | State |
|---|---|---|---|---|---|---|
| R-20 | Terminal and fiscal printers behave differently on real devices | H | M | Acceptance on the reference terminal and fiscal printers is a launch condition (before the first terminal deployment); an external code review of the terminal before its first deployment is planned | PO | Part of the launch plan |
| R-21 | Long connection outages at a venue | M | M | Offline queue for minutes to hours (documented service level); longer outages accepted and revisited if they occur often | Eng | Accepted |
| R-22 | Leak of one client's sales data to another | L | H | Separate database and role per tenant; authenticated control plane; private operator panel with strong authentication; security review before launch | Eng/PO | Isolation built; strong operator authentication planned |
| R-23 | Server provider raises prices | M | L | Infrastructure as code, designed so that moving providers takes days rather than weeks | Eng | Planned with production |
| R-24 | Provider back office outage stops restaurants | L | H | Licence verified locally from a signed token | Eng | Mitigated |
| R-25 | A process that visits every tenant database becomes too slow as tenants grow | M | M | Duration metrics and alert thresholds for these processes; the scaling work starts when an alert fires | Eng | Mitigated: measured, alerts in place |

## Delivery and AI-specific

| ID | Risk | L | I | Mitigation | Owner | State |
|---|---|---|---|---|---|---|
| R-30 | Only one person knows the system | H | H | Written decisions, standard and docs; extensive tests; a second developer as the team grows | PO | Partly mitigated |
| R-31 | AI agents erode quality over time | M | H | Shrink-only baselines, strict gates, independent review, root-cause rule | Eng | Mitigated; reviewed monthly |
| R-32 | AI agents change requirements implicitly | M | M | Triage and ADR approval before work; scope rule; manual acceptance | PO | Mitigated |
| R-33 | Agent cost grows with context size | M | L | One task per session; cheaper read-only subagents; token measurement per task; monthly review | PO | Monitored |
| R-34 | Manual acceptance lags implementation | H | M | Automate critical paths first; checklist cases point to e2e tests where they exist | PO/Eng | In progress |
