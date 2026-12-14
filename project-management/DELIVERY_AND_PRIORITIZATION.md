# Delivery, Prioritisation and Release

| | |
|---|---|
| **Status** | Practice in force as of 2026-12-14 |
| **Provenance** | Describes the real practice recorded in the backlog, the decision log, the engineering standard and the versioning documentation. Recommendations are labelled as such |

## Delivery approach

Delivery is **continuous and trunk-based**, with very small increments:

- every change is a short-lived branch in a leased worktree, integrated straight into `main`
  through the push queue, which rebases it and runs the repository's push gate on the
  rebased result. There are no long-lived feature branches and no pull-request queue;
- a backlog item is split until each part fits one agent session; items with at least
  three independent parts that follow a shared pattern carry a "Split" field;
- each application is released independently (semantic versioning, automated release
  notes);
- documentation, the manual checklist and the backlog change in the same task as the code.

Cadence: nearly 3,000 commits across seven repositories in about ten weeks (2026-10-07 to
2026-12-14): over 1,300 in October, over 1,100 in November and over 450 in the first two
weeks of December.

## How priorities are set

1. **Need first.** A task enters the backlog only with a stated need: a user requirement,
   a legal requirement, or a confirmed risk with an effect on users, the operator, data or
   security. Requests without a need are returned to me, with "do nothing" and the smallest
   sufficient variant spelled out.
2. **Ordered groups by business consequence** (my decision): foundation → conditions for
   the first sale → correctness of restaurant data → error handling → layout and interface
   text → agent tooling → acceptance automation and new features.
3. **Dependencies before dependants**; items for the same screen are kept together.
4. **Deferred items carry a revisit trigger**, not a vague "later". Examples: TypeScript 7
   waits for stable Vue tooling; per-class test fixtures wait until shared fixtures stop
   the gate or show up as a main cost in the monthly review.
5. **Legal deadlines override features.** KSeF (Poland's national e-invoicing system) is a
   launch condition because the exemptions expire on 1 January 2027.
6. **Foundation quality is not traded for speed.** For the production architecture I chose
   the highest-quality variant, not the cheapest. Paid managed services are adopted only
   when a named trigger occurs.

**Priority scale:** qualitative (High, Medium, Low, Deferred), set by me against launch
conditions and risk. The ordered groups above do the work of a numeric scoring framework
such as RICE or WSJF.

### Examples of priority trade-offs I made

| Decision | Trade-off |
|---|---|
| Guest ordering and delivery platforms deferred out of the MVP (ADR-0030) | Market parity vs. focus: the core restaurant flows and legal compliance come first; the code stays dormant rather than deleted |
| Acceptance automation: critical paths now, other sections when they change | Full coverage vs. cost: money-handling and access paths carry the most risk |
| CI on demand and weekly, not on every push | Remote verification frequency vs. the CI budget (about 55 minutes for one run of both weekly workflows, 2,000 free minutes a month); the local push gate carries the load |
| Production servers bought only after readiness criteria are met | Gaining production operating experience early vs. paying for idle servers |
| Kubernetes (k3s) with GitOps chosen over Docker Compose with Kamal (ADR-0036) | Both give zero-downtime releases, and Compose would be simpler to maintain. I chose Kubernetes for its built-in jobs, cron jobs and rolling updates; operating experience with it was a stated secondary goal. The ADR records the extra maintenance cost and the revision trigger |

## Dependency management

| Dependency type | How it is managed |
|---|---|
| Between backlog items | Order in the queue; "after #X" stated in the item |
| Between bounded contexts | Context map (ADR-0008) with acyclic contract directions, enforced by Deptrac |
| Between applications | Contract version header; compatibility window of current and previous client releases; OpenAPI snapshot checked in client repositories |
| On third parties (accounts, certificates, hardware) | A separate "waiting for the owner" list, so blocked engineering is visible |
| On libraries | Latest stable versions across repositories (ADR-0006); dependency audit in the gates, with expiring exceptions for single advisories; monthly review of dependency freshness |

## Change management

- **Architecture changes** go through the ADR that owns the topic. The agent presents the
  changed points (current and proposed text) with reasoning. After I accept, the ADR, the
  decision index, the affected backlog items and the agent instructions change in one
  commit. There are no superseding ADRs; the history is in Git.
- **A decision is reopened** only when its revision condition is met: a measurement, a
  change in requirements, or a change in the organisation.
- **Public contract changes** must state a migration and backward-compatibility strategy.
- **Changes to the agent standard** are themselves backlog items that need my acceptance.

## Definition of Done

A change is done when:

1. the cause is identified and removed in the layer where it arises;
2. for a fix, a test reproduced the problem before the change and confirms the fix after
   it; for a feature, tests cover the new behaviour;
3. formatter, linter, static analysis, architecture rules and tests pass in `pre-commit`
   and in the full `pre-push` gate, on the result rebased onto `main`;
4. risky changes have passed an independent review, with confirmed findings fixed and
   rejected ones justified;
5. documentation describes the current behaviour, and the old description is gone from
   every repository;
6. user-visible changes have cases in the manual checklist (or the case points to an e2e
   test);
7. side problems found on the way are in the backlog;
8. the worktree slot is released and temporary resources are removed;
9. for a backlog item: every "Done when" condition is proven in code and tests, with the
   evidence in the commit message.

## Release strategy

| Aspect | Current state |
|---|---|
| Environments | Development and one production (ADR-0037). The first clients get separate databases on a shared stack. Production is provisioned once the launch gate below is met |
| Versioning | Semantic versioning per application with automated release notes |
| Client compatibility | Clients send a contract version header. The API supports the current and the previous terminal and panel releases (ADR-0038); outdated clients get a "client outdated" response |
| Migrations | A separate deployment step migrates the tenant catalogue and then all tenant databases; the first error stops the deployment |
| Production runtime | **Planned (ADR-0036):** immutable images built, scanned and signed in CI; Kubernetes (k3s) with GitOps (Flux), policy enforcement (Kyverno) and an operator-managed PostgreSQL (CloudNativePG); infrastructure as code (OpenTofu); zero-downtime replacement after migrations |
| Terminal distribution | APK served by the API, with device management to be revisited as the fleet grows |
| Launch gate | Production readiness criteria, decided by me, are a precondition for buying servers |

### Recommended next step (proposal)

Define the first release as a **pilot release** with a short, explicit scope: the sales
launch conditions plus the event module. Then measure the proposed KPIs from the
[PRD](../product/PRODUCT_REQUIREMENTS_DOCUMENT.md#17-success-metrics) with two or three
pilot venues before opening the public trial.
