# Quality Strategy, Testing and Quality Gates

| | |
|---|---|
| **Status** | Controls in force on 2026-12-14 |
| **Provenance** | From the project's architecture document (tests and quality gates), the repository hooks, the CI workflow definitions and the manual testing checklist. Figures are in [VERIFIED_PROJECT_METRICS.md](VERIFIED_PROJECT_METRICS.md) |

## Principles

1. **Remove the cause, not the symptom.** A fix starts by establishing the mechanism of
   the defect and why existing checks did not stop it.
2. **Tests prove the fix.** A test reproduces the problem before the change and confirms
   that it is gone afterwards.
3. **Gates, not goodwill.** Quality rules are executable. Exceptions are listed in
   baselines that can only shrink.
4. **Shift left, then accept.** Most defects are stopped at commit and push. A person
   accepts behaviour against a checklist.
5. **Spend test effort where risk is highest.** Money, access and legal flows are automated
   first.

## Test pyramid

| Level | Backend (API, panel) | Web apps | Terminal |
|---|---|---|---|
| Unit | PHPUnit unit tests (domain rules, value objects, architecture rules) | Vitest (components, composables, API mapping, catalogues) | JUnit (sync queue, fiscal coordination, ticket printing) |
| Integration | PHPUnit against real PostgreSQL and RabbitMQ (repositories, outbox, tenancy, migrations) | — | Instrumented tests (compiled in the gate) |
| Functional / API | PHPUnit HTTP tests per endpoint, including permission coverage for every route | — | — |
| End-to-end | Panel: HTTP and browser specs | Playwright: intercepted API with strict fixtures (every push); full stack with dev data (release check) | — |
| Architecture | Deptrac (layers, context directions, HTTP only through buses); own-tables test; code-layout test | ESLint import boundaries; CSS contract | detekt |
| Manual | Acceptance checklist: 2,200+ cases in 12 area files, covering every product | Restaurant app, operator panel and website areas of the checklist | Terminal area: device and printer cases |

Backend tests run in four parallel processes, each with its own database. A PHP warning or
notice fails the run.

## Quality gates per repository

| Repository | `pre-commit` (staged content) | `pre-push` (full gate) | CI |
|---|---|---|---|
| API | Secret scan, agent-standard hash, code style, static analysis of staged files, file size | OpenAPI snapshot, Composer audit, PHPStan level 9, Psalm (unused code), SQL analysis on an isolated database, Deptrac (shrink-only baselines), file-size gate, full PHPUnit | Weekly and on demand: the same, plus an image build (no keys in layers, console starts in prod and dev, HTTP server hides error details and versions) |
| Restaurant web app | Secret scan, agent-standard hash, ESLint on staged files, type check, file size | OpenAPI type check, npm audit (expiring exceptions, with tests of the rules), type checks, ESLint (shrink-only suppressions), CSS contract with negative samples, Vitest, Playwright with intercepted API, build | Weekly and on demand; release check runs e2e on a disposable full stack |
| B2B panel | Secret scan, agent-standard hash | Composer audit, PHPStan level 9, Deptrac, layout test, file-size gate, code style, migrations, PHPUnit (fail on risky), ORM-to-database consistency, HTTP tests, immutable image test, npm audit | On demand |
| Android terminal | Secret scan, agent-standard hash, ktlint, file size | ktlint, detekt, unit tests, debug build, instrumented test compilation | On demand |
| Product website | Secret scan, agent-standard hash, ESLint on staged files, type check, file size | npm audit, type check, ESLint (no cookies or browser storage in the app), Vitest, static generation with a check for third-party assets, Playwright on desktop and mobile | On demand |
| Stack | Secret scan, agent-standard hash | Stack tests (Compose start-up and scripts) | — |
| Documentation | Secret scan, docs checker, script tests, agent-standard copy check | Same | Docs quality |

**Cross-cutting rules**

- Every application repository (API, web app, panel, terminal, website) enforces
  file-size limits: 400 lines for TypeScript and Vue, 500 for PHP and Kotlin. Exceptions sit in a justified registry that can only shrink.
- Every commit is scanned for secrets with gitleaks, from an image pinned by digest,
  without network access and with a read-only checkout. The scan itself is tested on a
  copy of the hook.
- Pre-commit checks the content being committed, not the working tree, so unstaged edits
  cannot hide or cause failures.
- In the API, web app and panel, a push that changes only documentation runs only the
  dependency audits. A change to any file a check reads, or a range that cannot be
  resolved, runs the full gate.

## Continuous integration: a deliberate budget decision

CI runs **on demand and weekly** (backend and web app quality, every Monday at about 01:30 UTC), not on
every push. One run of both workflows takes about 55 minutes, and the free plan has 2,000
minutes a month. The full local gate on every push is the primary control. The weekly run
catches runner image changes and newly published vulnerabilities within a week. Every
job of the two weekly workflows has a time limit.

## Security checks

Dependency audits in every gate; secret scanning on every commit; route permission
coverage test; HTTP server hardening tests in CI; image checks for embedded keys; an
independent review for risky changes; isolated PDF rendering.

## Observability

Logs with rotation and central collection in Grafana Cloud (EU), metrics and e-mail alerts,
labelled by tenant. Alerts are verified on the development environment, and production
alerting is configured. Processes that visit every tenant database are measured and
alerted: a background-job relay pass over 2 s, a scheduled run over 15 minutes, or
maintenance without success for 2 days.

## Manual acceptance

- 2,200+ cases in 12 area files (restaurant app areas, terminal, B2B client lifecycle,
  operator panel and messages, licences, stack and infrastructure, product website, environment).
- A case covered by automation carries a tag with the test file: 400+ point to an
  end-to-end test and 550+ to a unit or integration test (as of 2026-12-14).
- The checklist is also published as a private interactive page, where each case is
  marked "not tested", "works" or "needs fixing".

## Managed quality risks

| Risk | How it is managed |
|---|---|
| Manual acceptance trails fast implementation | Critical paths (sign-in and access, sales with invoices, reports, payments, companies, fiscal printers, and the operator panel's client set-up and subscription billing) are planned for automation in two backlog items; other sections get tests when their behaviour changes |
| Terminal cases need real devices | Acceptance on reference devices is part of the launch plan |
| Coverage percentage as a misleading target | Not used as a target; tests are tied to behaviour and checklist cases instead |
| Load growing with the number of tenants | Processes that visit every tenant are measured and alerted (see [Observability](#observability)); the deferred scaling work starts when an alert fires |
