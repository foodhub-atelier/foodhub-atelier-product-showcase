# Quality Strategy, Testing and Quality Gates

| | |
|---|---|
| **Status** | Controls in force on 2026-12-10 |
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
| Manual | 2,162-case acceptance checklist in 12 area files | | Device and printer cases |

Backend tests run in four parallel processes, each with its own database. A PHP warning or
notice fails the run.

## Quality gates per repository

| Repository | `pre-commit` (staged content) | `pre-push` (full gate) | CI |
|---|---|---|---|
| API | Secret scan, agent-standard hash, code style, static analysis of staged files | OpenAPI snapshot, Composer audit, PHPStan 9, Psalm (unused code), SQL analysis on an isolated database, Deptrac (shrink-only baselines), file-size gate, full PHPUnit | Weekly and on demand: the same, plus an image build (no keys in layers, console starts in prod and dev, HTTP server hides error details and versions) |
| Restaurant web app | Secret scan, linters on staged content | OpenAPI type check, npm audit (expiring exceptions, with tests of the rules), type checks, ESLint (shrink-only suppressions), CSS contract with negative samples, Vitest, Playwright with intercepted API, build | Weekly and on demand; release check runs e2e on a disposable full stack |
| B2B panel | Secret scan | Composer audit, PHPStan 9, Deptrac, layout test, code style, migrations, PHPUnit (fail on risky), ORM-to-database consistency, HTTP tests, immutable image test, npm audit | On demand |
| Android terminal | Secret scan, ktlint | ktlint, detekt, unit tests, debug build, instrumented test compilation | On demand |
| Product website | Secret scan | npm audit, type check, ESLint (no cookies or browser storage in the app), Vitest, static generation with a check for third-party assets, Playwright on desktop and mobile | On demand |
| Stack | Secret scan | Stack tests (Compose start-up and scripts) | — |
| Documentation | Secret scan, docs checker, script tests, agent-standard copy check | Same | Docs quality |

**Cross-cutting rules**

- Every code repository enforces file-size limits: 400 lines for TypeScript and Vue, 500
  for PHP and Kotlin. Exceptions sit in a justified registry that can only shrink.
- Every commit is scanned for secrets with gitleaks, from an image pinned by digest,
  without network access and with a read-only checkout. The scan itself is tested on a
  copy of the hook.
- Pre-commit checks the content being committed, not the working tree, so unstaged edits
  cannot hide or cause failures.
- A push that changes only documentation runs only the dependency audits; any doubt
  triggers the full gate.

## Continuous integration: a deliberate budget decision

CI runs **on demand and weekly** (backend and web app quality, every Monday night), not on
every push. One run of both workflows takes about 55 minutes, and the free plan has 2,000
minutes a month. The full local gate on every push is the primary control. The weekly run
catches runner image changes and newly published vulnerabilities within a week. Every
CI job has a time limit.

## Security checks

Dependency audits in every gate; secret scanning on every commit; route permission
coverage test; HTTP server hardening tests in CI; image checks for embedded keys; an
independent review for risky changes; isolated PDF rendering.

## Observability

Logs with rotation and central collection in Grafana Cloud (EU), metrics and e-mail alerts,
labelled by tenant. Development alerts were verified. Production alerting is configured
but production is not running yet.

## Manual acceptance

- 2,162 cases in 12 area files (restaurant app areas, terminal, B2B clients, console,
  licences, stack and infrastructure, product website, environment).
- A case covered by automation carries a tag with the test file: 439 end-to-end, 485 unit
  or integration (as of 2026-12-10).
- The checklist is published as an interactive page where each case is marked "not tested",
  "works" or "needs fixing".

## Known weaknesses

| Weakness | Plan |
|---|---|
| Manual acceptance lags implementation (for example, the event offer section still awaits the owner's manual pass) | Critical-path automation in two backlog items |
| Terminal cases that need real devices | Acceptance on reference devices is part of the launch plan |
| No coverage percentage is tracked | Not used as a target; tests are tied to behaviour and checklist cases instead. **Recommendation:** report coverage as a trend, not a gate |
| No performance or load tests | Thresholds will come from the planned measurement of cross-tenant processes |
