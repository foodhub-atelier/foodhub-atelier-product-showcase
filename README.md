# FoodHub Atelier — Product Showcase

**A restaurant management SaaS I am building as an independent product builder, using AI coding agents
under a written engineering standard.** This repository shows how I define, prioritise,
specify, deliver and verify the product. It contains no source code.

> **How to read this repository.** All documents are my English synthesis of the private
> product repositories, which hold the code, the documentation in Polish, the decision
> log, the backlog and the Git history. Planned and partial items are labelled. All
> figures are as of **2026-12-14**; exact values and counting methods are in
> [quality/VERIFIED_PROJECT_METRICS.md](quality/VERIFIED_PROJECT_METRICS.md).

---

## In three minutes

| | |
|---|---|
| **Product** | FoodHub Atelier *(working name)*: one system for a restaurant's floor sales, menu and recipe costing, events and catering, staff scheduling and reporting |
| **Problem** | Restaurants run on separate tools (a POS, recipe notebooks, quote spreadsheets, an event calendar, schedules in a messenger), so staff re-enter the same data and nobody sees the whole operation |
| **Users** | Owner, manager, chef, event coordinator, waiter/cashier; on the provider side, the operator who sells and licenses the service |
| **Stage** | Pre-launch; next step: a pilot with a few venues. Core modules work end to end in development, and the launch plan is ordered in the [roadmap](product/ROADMAP_AND_BACKLOG.md) |
| **Pace** | Nearly 3,000 commits in about 10 weeks (2026-10-07 to 2026-12-14) across 7 repositories: 5 applications plus deployment and documentation · 54 accepted architecture decisions · a 2,200+-case acceptance checklist |
| **Quality evidence** | Backend: 8,000+ tests, all passing; PHPStan level 9 and architecture rules on every code push. Restaurant web app: 4,600+ unit tests, all passing |
| **My role** | Product owner, architect and the person accountable for delivery. With AI coding agents (Claude Code, OpenAI Codex) I build the reference patterns the application rests on; the agents then apply them across further modules. I own the product, the architecture decisions and acceptance |

## The product

```mermaid
flowchart LR
    waiter([Waiter / cashier]) --> pos[Android POS terminal<br/>offline queue, printing, fiscal printer]
    staff([Owner, manager,<br/>chef, event coordinator]) --> web[Restaurant web app<br/>Vue 3]
    client([Event client]) -. offer and deposit link .-> web
    pos --> api[Restaurant API<br/>modular monolith]
    web --> api
    api --> db[(Separate database<br/>per restaurant)]
    prospect([Restaurant trying<br/>the product]) --> site[Product website]
    site -- trial request --> panel[B2B operator panel<br/>clients, plans, licences, billing]
    operator([Provider operator]) --> panel
    panel -- provisions tenant,<br/>issues signed licence --> api
```

| Capability | What the restaurant gets | Status |
|---|---|---|
| Floor sales | Android terminal: tables, bills, payment recording, receipts from a fiscal printer, kitchen and bar tickets, keeps working offline | Built; hardware acceptance and production build are part of the launch plan |
| Menu and pricing | Products with variants, terminal menu, price lists, bulk price changes, discounts | Partial: size variants beyond pizza and discount granting on the terminal planned |
| Recipes | One recipe per product with yield and size lines, ingredients and quantities | Partial: recipes built; portion cost from purchase prices planned |
| Events and catering | Event calendar, menus, kitchen and purchasing reports, cost estimate, client offer, online deposit | Built, acceptance open |
| Staff | Employee records, schedule generator and templates, leave, hours report | Built |
| Reports | Sales, daily report, PDF/XLS exports, JPK_FA export (the Polish standard audit file for invoices) | Built, acceptance open |
| Access | User groups and permissions, password login on the web, PIN login on the terminal | Built |
| Subscription and licensing | B2B operator panel (the provider's back office), plans, trial intake, signed licences enforced by the API | Partial: self-service purchase in progress |
| E-invoicing (KSeF) | KSeF, the mandatory Polish national e-invoicing system | In progress; a launch condition |

Full inventory with dependencies and priorities: [product/FEATURE_STATUS.md](product/FEATURE_STATUS.md).

## Screens

Restaurant web app on demonstration data. The interface is in Polish, the product's first market.

| | |
|---|---|
| ![Dashboard with the operational readiness centre, upcoming events and today's staff](images/01-dashboard.png) | ![Event menu grouped by course, with portions per dish](images/02-event-menu.png) |
| **Dashboard:** venue readiness checks, upcoming events, who works today | **Event menu:** dishes by course with portions for 80 guests |
| ![Event cost estimate with ingredient quantities, purchase prices and costs](images/03-event-cost-estimate.png) | ![Kitchen report for the event, exportable to PDF and XLSX](images/05-event-kitchen-report.png) |
| **Cost estimate:** ingredient quantities from recipes, purchase prices, net and gross cost, margin | **Kitchen report:** portions per dish with recipe links; print, PDF and XLSX |
| ![Monthly staff schedule with shifts per employee](images/04-staff-schedule.png) | |
| **Staff schedule:** monthly plan of shifts, generated from templates and published to staff | |

## My role

FoodHub Atelier is my own product and I build it alone, without a team. The table
describes what I actually do. The agentic workflow is described in detail in the
[agentic engineering documents](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md).

| Area | What I do | Evidence |
|---|---|---|
| Product vision and scope | Define what the product is for, who it serves and what is out of scope (for example, guest QR ordering and delivery platforms were deferred out of the MVP) | [PRD](product/PRODUCT_REQUIREMENTS_DOCUMENT.md) |
| Requirements | State each requirement with a "Done when" condition before work starts | [Agent task specification](agentic-engineering/AGENT_TASK_SPECIFICATION.md) |
| Prioritisation | Own the single ordered backlog and decide what happens before the first sale | [Delivery and prioritisation](project-management/DELIVERY_AND_PRIORITIZATION.md) |
| Architecture | Accept or reject every architecture decision record (ADR) agents propose; 54 are in force | [Architectural decisions](architecture/ARCHITECTURAL_DECISIONS.md) |
| Reference patterns | Build, together with the agents, the patterns the application rests on: a predictable module layout, a reference module per kind of work and exemplar tests. Agents copy these patterns when they build further modules | [AI development workflow](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) · [Localisation case study](agentic-engineering/CASE_STUDY_LOCALIZATION.md) |
| AI agent coordination | Wrote the engineering standard every agent follows, the review and push rules, and the way large tasks are split between agents | [Agentic engineering](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) |
| Implementation | Delegated: by design, AI agents write the code, tests and technical documentation under my direction | [Human and agent responsibilities](agentic-engineering/HUMAN_AND_AGENT_RESPONSIBILITIES.md) |
| Testing and acceptance | Require reproducing tests and automated gates; run manual acceptance against a checklist | [Quality strategy](quality/QUALITY_STRATEGY.md) |
| Release preparation | Define launch criteria, environments and the contract compatibility policy | [Release strategy](project-management/DELIVERY_AND_PRIORITIZATION.md#release-strategy) |

## How I manage the product

- **One backlog, ordered by business consequence.** Open work sits in one list, grouped
  by priority: foundation first, then the conditions for the first sale, data
  correctness, error handling, layout and interface text, agent tooling, and acceptance
  automation with new features last. Work that depends on a business
  decision or a third party is tracked separately from engineering work.
- **Every task needs a stated need.** A task is accepted only when it rests on a user
  requirement, a legal requirement, or a confirmed risk. "Do nothing" and the smallest
  sufficient option are always considered. Requests that fail this test go back to me
  instead of being built.
- **Decisions are written down and changed in place.** Each topic has one ADR, with
  rejected alternatives and a revision trigger. A decision changes only after I approve
  the specific changed points.
- **Scope is cut deliberately.** Guest QR ordering and delivery-platform integrations are
  deferred out of the MVP by decision (ADR-0030). Inventory management and purchasing
  are on the roadmap for later releases.

## How I work with AI agents

```mermaid
flowchart LR
    A[Need or problem] --> B[Triage by agent:<br/>is it real, is it needed,<br/>how do mature projects solve it]
    B --> C{Owner decision}
    C -- architecture change --> D[ADR proposal] --> C2{Owner accepts?}
    C -- accepted task --> E
    C2 -- yes --> E[Implementation in an isolated<br/>worktree slot]
    C2 -- no --> A
    E --> F[Automated gates:<br/>types, static analysis,<br/>architecture rules, tests]
    F --> G[Independent AI review<br/>for risky changes]
    G --> H[Queued push to main]
    H --> I[Owner acceptance<br/>with manual checklist]
```

- **One written standard for all agents.** A 15-section quality standard is copied into
  every repository's agent instructions by a script. A hash check at commit rejects a
  hand-edited copy.
- **Patterns first, then scale.** I build the reference patterns with the agents: the
  module layout fixed by an ADR, a reference module for persistence, and an exemplar test
  for each test level. Agents then copy those patterns into the next modules, so new code
  looks like the code around it.
- **Oversight at decision points, plus sampled code review.** I approve scope,
  architecture and acceptance, and I spot-check diffs while agent sessions run. Every
  change goes through automated gates, and risky ones through an independent review
  agent ([responsibilities](agentic-engineering/HUMAN_AND_AGENT_RESPONSIBILITIES.md)).
- **Parallel agents without collisions.** Agent sessions (Claude Code and Codex) work in
  leased worktrees and push through a queue that rebases and runs the repository's push
  gate on the rebased result. Repository hooks reject an agent push that bypasses the queue.
- **Large work is split for agents on purpose.** Example: the localisation of the web
  apps. One agent built a reference module, and the copies were split by module for other
  agent sessions ([case study](agentic-engineering/CASE_STUDY_LOCALIZATION.md)).

FoodHub Atelier itself has **no AI features**. AI is used to build it. An in-app assistant
exists only as a low-priority idea on the roadmap.

## Selected verified results

| Result | Verified how |
|---|---|
| 8,000+ backend tests, all passing, run in parallel against isolated PostgreSQL and RabbitMQ | Executed on the main branch in a clean worktree ([metrics](quality/VERIFIED_PROJECT_METRICS.md)) |
| 4,600+ web-app unit tests, all passing | Executed on the main branch in a clean worktree |
| PHPStan level 9 in both PHP services; architecture boundaries enforced by Deptrac; suppression lists can only shrink | Configuration and hooks |
| 2,200+-case manual acceptance checklist; nearly 900 cases already point to an automated test | Checklist count |
| Tenant isolation: one database per restaurant, with credentials encrypted in a tenant catalogue | Tenant isolation tests (A/B on two databases); ADR-0004, ADR-0009 |
| Restaurants keep working when the provider panel is down: the API verifies an Ed25519-signed licence locally | Licence enforcement tests; ADR-0004 |

## Reading order

| Time | Read |
|---|---|
| **3 minutes** | This page |
| **30 minutes** | [Product Requirements Document](product/PRODUCT_REQUIREMENTS_DOCUMENT.md) → [AI development workflow](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) → [Case study: events and catering](case-studies/CASE_STUDY_01_EVENTS_AND_CATERING.md) → [Feature status](product/FEATURE_STATUS.md) → [Quality strategy](quality/QUALITY_STRATEGY.md) |
| **Deep dive** | Everything below |

### Document map

| Area | Documents |
|---|---|
| Product | [PRD](product/PRODUCT_REQUIREMENTS_DOCUMENT.md) · [Feature status](product/FEATURE_STATUS.md) · [Roadmap and backlog](product/ROADMAP_AND_BACKLOG.md) |
| Requirements | [Functional](requirements/FUNCTIONAL_REQUIREMENTS.md) · [Non-functional](requirements/NON_FUNCTIONAL_REQUIREMENTS.md) · [User stories and acceptance criteria](requirements/USER_STORIES_AND_ACCEPTANCE_CRITERIA.md) · [Business rules](requirements/BUSINESS_RULES.md) · [Traceability](requirements/REQUIREMENTS_TRACEABILITY.md) |
| Product design | [User flows and business workflows](product-design/USER_FLOWS_AND_WORKFLOWS.md) |
| Agentic engineering | [Workflow](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) · [Responsibilities](agentic-engineering/HUMAN_AND_AGENT_RESPONSIBILITIES.md) · [Task specification](agentic-engineering/AGENT_TASK_SPECIFICATION.md) · [AI quality control](agentic-engineering/AI_QUALITY_CONTROL.md) · [Case study: localisation](agentic-engineering/CASE_STUDY_LOCALIZATION.md) |
| Project management | [Delivery, prioritisation and release](project-management/DELIVERY_AND_PRIORITIZATION.md) · [Risk register](project-management/RISK_REGISTER.md) |
| Architecture | [Overview](architecture/ARCHITECTURE_OVERVIEW.md) · [Domain context map](architecture/DOMAIN_CONTEXT_MAP.md) · [Key decisions](architecture/ARCHITECTURAL_DECISIONS.md) |
| Quality | [Quality strategy and gates](quality/QUALITY_STRATEGY.md) · [Verified metrics](quality/VERIFIED_PROJECT_METRICS.md) |
| Case studies | [01 Events and catering](case-studies/CASE_STUDY_01_EVENTS_AND_CATERING.md) · [02 Offline-first POS](case-studies/CASE_STUDY_02_OFFLINE_POS.md) · [03 Subscription and licensing](case-studies/CASE_STUDY_03_SUBSCRIPTION_LICENSING.md) |

## Why this repository exists

I created it to show my product management practice to hiring managers and prospective
customers. The product's repositories are proprietary and private, so this showcase
explains how the product is managed, with evidence from those repositories, without
disclosing code, customer data or commercial terms.

## Copyright

Copyright (c) 2026 Kamil Kaczmarek. All rights reserved. See [LICENSE](LICENSE).
