# Roadmap and Backlog Management

| | |
|---|---|
| **Status** | Snapshot as of 2026-12-10 |
| **Provenance** | Describes the real backlog (one Markdown file in the private documentation repository) and the real roadmap. Counts were taken on 2026-12-10. Item numbers are internal backlog IDs |

## Two lists with different jobs

| List | Holds | Rule |
|---|---|---|
| **Backlog** (the only task list) | Confirmed problems, technical debt and decided work | Each item has a current state, what to do, and a "Done when" condition. It is closed only when every condition is confirmed in code and tests, with the evidence in the commit message |
| **Roadmap** | Features not yet decided | A topic moves to the backlog only when I decide to build it. Larger ideas have a concept document first |

Keeping ideas out of the backlog keeps it honest: everything in it is either a real
problem or a commitment.

## Backlog at a glance (2026-12-10)

| Priority | Open items |
|---|---|
| High | 5 |
| Medium | 33 |
| Low | 9 |
| Deferred (with an explicit revisit trigger) | 35 |
| **Total** | **82** |

A deferred item always names the trigger that brings it back. For example, isolating
test fixtures per test class is deferred until shared fixtures actually stop the gate,
or until they show up among the main costs in the monthly agent review.

## How the queue is ordered

The order below is my decision of 2026-11-14. Agents always take the first item whose
precondition is met.

```mermaid
flowchart TB
    G1[1. Foundation: production architecture<br/>secrets management, pre-production environment,<br/>cost of cross-tenant processes]
    G2[2. Conditions for the first sale<br/>self-service subscription, trial changes,<br/>KSeF, invoice for receipt, operator authentication]
    G3[3. Correctness of restaurant data<br/>remaining JPK acceptance]
    G4[4. Error handling in the app]
    G5[5. Layout and interface text<br/>localisation of remaining modules]
    G6[6. Agent tooling and reviews<br/>monthly cost and effectiveness review]
    G7[7. Acceptance automation and new features]
    G1 --> G2 --> G3 --> G4 --> G5 --> G6 --> G7
```

Dependent items sit after the item they depend on. Items for the same screen sit next to
each other, so one agent session can handle them together.

### Waiting for the owner

A separate list holds work that depends on a business decision, a purchase or a
third-party account rather than on engineering. For example, the production readiness
criteria are an owner decision, and they gate the server purchase.

Separating these items makes clear whether the bottleneck is engineering or a business
decision.

## Roadmap (undecided features)

| Area | Topic | Recorded priority |
|---|---|---|
| Orders | Order completion → inventory update → notification | High |
| Events | Readiness dashboard: gaps, owners and deadlines | High |
| Events | Client changes: impact on the plan, approval, team confirmations | High |
| Events | Resource conflicts (rooms, staff, equipment); "event in progress" mode; organiser portal; seating plans | Medium |
| Events | Kitchen report on a printer | Medium |
| Staff, events | Real-time refresh of schedules and events | Medium |
| Mobile app | Schedule and calendar for staff and organisers | Medium |
| Purchasing | Supplier offer import, price comparison, purchase orders; goods receipt and complaints | Medium |
| Support | Help centre with issue reports | Medium |
| Online orders | Guest ordering integration | Deferred, no date |
| Reports | Accounting roles, comments, period close | Low |
| Authentication | MFA (TOTP) | Low |
| Assistant | AI wizards and automation | Low |

## What I would change (proposed, not a recorded decision)

- **Validation before features.** Everything on the event roadmap is a hypothesis. I would
  run pilots with two or three event-heavy venues before building any of the "High"
  event items, and use the proposed KPIs in the [PRD](PRODUCT_REQUIREMENTS_DOCUMENT.md#17-success-metrics)
  to choose between them.
- **An explicit scoring step for the roadmap.** Priorities today are qualitative
  (High/Medium/Low), set by my judgement against launch conditions. Once customer data
  exists, a lightweight reach × impact × confidence ÷ effort score would make trade-offs
  between event features and market-parity features (inventory, kitchen display)
  easier to explain.
