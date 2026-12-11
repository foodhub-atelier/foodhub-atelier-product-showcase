# FoodHub Atelier — Product Showcase

**A restaurant management SaaS I am building as an independent product builder, using AI coding agents
under a written engineering standard.** This repository shows how I define, prioritise,
specify, deliver and verify the product. It contains no source code.

> **How to read this repository.** All documents were written in December 2026 from the
> private product repositories, which hold the code, the documentation in Polish, the
> decision log, the backlog and the Git history. Where a document reconstructs a
> specification after implementation, it says so at the top. Planned, partial and
> unverified items are labelled. Figures carry a verification date and method in
> [quality/VERIFIED_PROJECT_METRICS.md](quality/VERIFIED_PROJECT_METRICS.md).

---

## In three minutes

| | |
|---|---|
| **Product** | FoodHub Atelier *(working name)*: one system for a restaurant's floor sales, menu and recipe costing, events and catering, staff scheduling and reporting |
| **Problem** | Restaurants run on separate tools (a POS, recipe notebooks, quote spreadsheets, an event calendar, schedules in a messenger), so staff re-enter the same data and nobody sees the whole operation |
| **Users** | Owner, manager, chef, event coordinator, waiter/cashier; on the provider side, the operator who sells and licenses the service |
| **Status** | **Pre-launch.** Core modules work end to end in the development environment. The launch conditions (production environment, e-invoicing, self-service subscription purchase, operator authentication, terminal release, compliance readiness) are recorded and ordered in the backlog; a pilot with a few venues is the intended first step |
| **Scale** | 5 applications plus deployment and documentation repositories (7 in total) · 54 accepted architecture decisions · 82 open backlog items · 2,839 commits from 2026-10-07 to 2026-12-10 |
| **Quality evidence** | Backend: PHPStan level 9 and architecture rules on every push. Restaurant web app: 4,369 unit tests executed and passing on 2026-12-10. Manual acceptance checklist: 2,162 cases |
| **My role** | Product owner, architect and the person accountable for delivery. Implementation is delegated to AI coding agents (Claude Code, OpenAI Codex); I own the product, the architecture decisions and acceptance |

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
| Menu and pricing | Products with variants, terminal menu, price lists, bulk price changes, discounts | Built; size variants beyond pizza and discounts on the terminal planned |
| Recipes | Ingredients, quantities and cost per portion | Partial: one recipe per product and costing from purchase prices planned |
| Events and catering | Event calendar, menus, kitchen and purchasing reports, cost estimate, client offer, online deposit | Built; manual acceptance pending |
| Staff | Employee records, schedule generator and templates, leave, hours report | Built |
| Reports | Sales, daily report, PDF/XLS exports, JPK_FA tax export | Built; JPK acceptance partly open |
| Access | User groups and permissions, password login on the web, PIN login on the terminal | Built |
| Subscription and licensing | Operator panel, plans, trial intake, signed licences enforced by the API | Built; self-service purchase in progress |
| E-invoicing (KSeF) | Mandatory Polish structured invoices | In progress; a launch condition |

Full inventory with dependencies and priorities: [product/FEATURE_STATUS.md](product/FEATURE_STATUS.md).

## My role

FoodHub Atelier is my own product and I build it alone, without a team. The table
describes what I actually do. The agentic workflow is described in detail in
[agentic-engineering/](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md).

| Area | What I do | Evidence |
|---|---|---|
| Product vision and scope | Define what the product is for, who it serves and what is out of scope (for example, guest QR ordering and delivery platforms were deferred out of the MVP) | [PRD](product/PRODUCT_REQUIREMENTS_DOCUMENT.md) |
| Requirements | State each requirement with a "Done when" condition before work starts | [Agent task specification](agentic-engineering/AGENT_TASK_SPECIFICATION.md) |
| Prioritisation | Own the single ordered backlog and decide what happens before the first sale | [Delivery and prioritisation](project-management/DELIVERY_AND_PRIORITIZATION.md) |
| Architecture | Accept or reject every architecture decision record (ADR) agents propose; 54 are in force | [Architectural decisions](architecture/ARCHITECTURAL_DECISIONS.md) |
| AI agent coordination | Wrote the engineering standard every agent follows, the review and push rules, and the way large tasks are split between agents | [Agentic engineering](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) |
| Implementation | Delegated: by design, AI agents write the code, tests and technical documentation under my direction | [Human and agent responsibilities](agentic-engineering/HUMAN_AND_AGENT_RESPONSIBILITIES.md) |
| Testing and acceptance | Require reproducing tests and automated gates; run manual acceptance against a checklist | [Quality strategy](quality/QUALITY_STRATEGY.md) |
| Release preparation | Define launch criteria, environments and the contract compatibility policy | [Release strategy](project-management/DELIVERY_AND_PRIORITIZATION.md#release-strategy) |

## How I manage the product

- **One backlog, ordered by business consequence.** Open work sits in one list, grouped
  by priority: foundation first, then the conditions for the first sale, data
  correctness, UX, tooling, and new features last. Work that depends on a business
  decision or a third party is tracked separately from engineering work.
- **Every task needs a stated need.** A task is accepted only when it rests on a user
  requirement, a legal requirement, or a confirmed risk. "Do nothing" and the smallest
  sufficient option are always considered. Requests that fail this test go back to me
  instead of being built.
- **Decisions are written down and changed in place.** Each topic has one ADR, with
  rejected alternatives and a revision trigger. A decision changes only after I approve
  the specific changed points.
- **Scope is cut deliberately.** Guest QR ordering and delivery-platform integrations are
  deferred out of the MVP by decision (ADR-0030). Inventory management and a kitchen
  display are listed as competitive gaps, not hidden.

## How I work with AI agents

```mermaid
flowchart LR
    A[Need or problem] --> B[Triage by agent:<br/>is it real, is it needed,<br/>how do mature projects solve it]
    B --> C{Owner decision}
    C -- architecture change --> D[ADR proposal] --> C2{Owner accepts?}
    C -- accepted task --> E
    C2 -- yes --> E[Implementation in an isolated<br/>worktree slot]
    E --> F[Automated gates:<br/>types, static analysis,<br/>architecture rules, tests]
    F --> G[Independent AI review<br/>for risky changes]
    G --> H[Queued push to main]
    H --> I[Owner acceptance<br/>with manual checklist]
```

- **One written standard for all agents.** A 15-section quality standard is copied into
  every repository's agent instructions by a script. A hash check stops anyone, human or
  agent, from editing a copy by hand.
- **Oversight at decision points, plus sampled code review.** I approve scope,
  architecture and acceptance, and I spot-check diffs while agent sessions run. Every
  change goes through automated gates, and risky ones through an independent review
  agent. Sampling instead of reviewing everything is a deliberate trade-off; its risks
  are explained in
  [HUMAN_AND_AGENT_RESPONSIBILITIES.md](agentic-engineering/HUMAN_AND_AGENT_RESPONSIBILITIES.md).
- **Parallel agents without collisions.** Agent sessions (Claude Code and Codex) work in
  leased worktrees and push through a queue that rebases and re-runs the full gate.
  Repository hooks reject an agent push that bypasses the queue.
- **Large work is split for agents on purpose.** Example: the localisation of the web
  apps. One agent built a reference module, and the copies were split by module for other
  agent sessions ([case study](agentic-engineering/CASE_STUDY_LOCALIZATION.md)).

FoodHub Atelier itself has **no AI features**. AI is used to build it. An in-app assistant
exists only as a low-priority idea on the roadmap.

## Selected verified results

| Result | Verified how |
|---|---|
| 4,369 web-app unit tests passing (528 files) | Executed 2026-12-10 on the main branch |
| 8,195 backend tests executed in parallel against isolated PostgreSQL and RabbitMQ | Executed 2026-12-10; results in [metrics](quality/VERIFIED_PROJECT_METRICS.md) |
| PHPStan level 9 in both PHP services; architecture boundaries enforced by Deptrac; suppression lists can only shrink | Configuration and hooks |
| 2,162-case manual acceptance checklist; 439 cases already point to an end-to-end test, 485 to a unit or integration test | Counted 2026-12-10 |
| Tenant isolation: one database per restaurant, with credentials encrypted in a tenant catalogue | ADR-0004, ADR-0009 |
| Licence keeps working when the provider panel is down: the API verifies an Ed25519-signed licence locally | ADR-0004, architecture |

## Reading order

| Time | Read |
|---|---|
| **3 minutes** | This page |
| **10 minutes** | [Product Requirements Document](product/PRODUCT_REQUIREMENTS_DOCUMENT.md) → [AI development workflow](agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md) → [Case study: events and catering](case-studies/CASE_STUDY_01_EVENTS_AND_CATERING.md) → [Feature status](product/FEATURE_STATUS.md) → [Quality strategy](quality/QUALITY_STRATEGY.md) |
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

I created it for a Product Manager application. The product's repositories are
proprietary and private, so this showcase explains how the product is managed, with
evidence from those repositories, without disclosing code, customer data or commercial
terms. Nothing here claims market traction: the product has not launched yet, and the
open launch conditions are listed in the [PRD](product/PRODUCT_REQUIREMENTS_DOCUMENT.md#18-release-considerations).

## Limitations of this showcase

- The current repositories were created on 2026-10-07. FoodHub's own earlier development
  history is not included in any figure here.
- No user interviews, product analytics or customer feedback exist yet. The KPIs in the
  PRD are proposals.
- The source documentation is in Polish. Everything here is my English synthesis of it.
- Screenshots are not included yet.
