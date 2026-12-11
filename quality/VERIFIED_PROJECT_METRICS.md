# Verified Project Metrics

| | |
|---|---|
| **Verification date** | 2026-12-10 |
| **Verified against** | The `main` branch of each private repository on that date |
| **Verified by** | Commands run locally by the author's AI agent session, listed per metric. No metric was taken from older documents without re-measurement |

## Read this first: different numbers mean different things

| Term | Meaning | Example below |
|---|---|---|
| **Test files** | Files containing tests | 869 backend test files |
| **Test methods / cases (static)** | Test functions found in source code, counted by pattern | 4,218 backend test methods |
| **Executed tests** | Tests actually run, including every data-provider case | 8,195 backend tests executed |
| **Assertions** | Individual checks inside executed tests | 324,664 backend assertions |
| **Passing** | Executed tests that passed in that run | Web app: 4,369 of 4,369 |
| **Coverage** | Share of code lines exercised by tests | **Not measured.** No coverage figure is claimed |

## Executed test runs

| Suite | Command and environment | Result |
|---|---|---|
| Restaurant API, default suite | Project test script in Docker: the image's PHP runtime, a temporary PostgreSQL database and RabbitMQ broker, four parallel processes (ParaTest). Local development databases untouched | **8,195 tests, 324,664 assertions, 8,194 passed, 1 failed**; 1,084 s of test time |
| Restaurant web app, unit | `vitest run` in a clean worktree at the head of `main` | **528 files, 4,369 tests, all passed**; 188 s |

**About the one backend failure.** The failing test checks that the list of suppressed
static-analysis findings equals the committed baseline. In the checkout used for the run,
it also picked up an old, git-ignored local tool directory, which is absent from clean
checkouts. Both unexpected entries came from that directory, and none from product code.
This points to a gate robustness issue: the test should read tracked files only. The run was not repeated in a clean checkout, so this explanation rests on the
diff of the failure, not on a second run.

**Not executed for this document:** end-to-end suites (web app, panel, website), panel PHP
tests, Android tests and stack tests. They run in their repositories' `pre-push` gates.
Only their static counts are given below.

## Static test inventory

| Repository | Test files | Test methods / cases | Method |
|---|---|---|---|
| API — unit | 314 | 1,562 | `*Test.php` files; `public function test…(` or `#[Test]` |
| API — integration | 208 | 826 | as above |
| API — functional (HTTP) | 345 | 1,827 | as above |
| **API — total** (including broker resilience suites) | **869** | **4,218** | as above |
| Restaurant web app — unit | 532 | 3,412 `it`/`test` calls | `*.spec.ts`/`*.test.ts` under `src` and `scripts`; parameterised cases expand when executed (4,369) |
| Restaurant web app — end-to-end | 122 | 558 `test(` calls | Playwright specs under `tests/e2e` |
| B2B panel — PHP | 132 | 612 | as API |
| B2B panel — frontend | 40 | 197 | as web app |
| Android terminal | 66 | 381 `@Test` | unit and instrumented test sources |
| Product website | 7 | 30 | as web app |
| Stack (deployment scripts) | 33 | 273 `def test_` | Python unittest |

## Static analysis and architecture rules

| Item | Value | Source |
|---|---|---|
| PHPStan level | **9** of 10 in the API and the panel (level 10 adds checks of implicit `mixed`) | analysis configuration |
| Architecture rule sets (API) | 4 Deptrac configurations (layers, contexts, HTTP, ORM) and 2 shrink-only baselines | repository root |
| Bounded contexts | 9 in the API, 4 in the panel | code structure |
| Command / query handlers (API) | 295 / 193 | code structure |
| Route attributes (API) | 597 | `#[Route(` occurrences |
| Migration files (API) | 98 | migrations directory |

## Delivery and governance

| Item | Value | Method |
|---|---|---|
| Repositories | 7: API, web app, B2B panel, Android terminal, product website, deployment stack, documentation | — |
| Architecture decision records | **54**, all accepted, dated 2026-10-04 to 2026-12-10 | decision index |
| Open backlog items | **82**: 5 High, 33 Medium, 9 Low, 35 Deferred | backlog tables |
| Manual acceptance cases | **2,162** in 12 area files; 439 tagged end-to-end, 485 tagged unit/integration | checklist files |
| Commits | **2,839** from 2026-10-07 to 2026-12-10 (October 1,343; November 1,170; 1–10 December 326) | `git rev-list --count`, per month |
| Commit mix (API) | 240 fix · 99 feat · 92 refactor · 57 test · 46 docs · 35 chore · 3 perf · 2 ci | Conventional Commit prefixes |

## Size

| Repository | Physical lines in tracked code files |
|---|---|
| API (PHP, including tests and migrations) | 353,822 |
| Restaurant web app (TypeScript, Vue) | 187,049 |
| B2B panel (PHP, TypeScript, Vue) | 67,551 |
| Android terminal (Kotlin) | 21,637 |
| Stack (Python, shell) | 9,306 |
| Product website | 4,699 |
| **Total** | **644,064** |

Method: `git ls-files` for code extensions, excluding lock files, OpenAPI snapshots,
baselines, SQL seeds and minified or vendored files; `wc -l`. Lines of code measure size,
not value or productivity. They include tests, which make up a large share.

## Limits of these metrics

- The current repositories' history starts on 2026-10-07. Earlier work is not counted.
- Commit counts reflect small, agent-made increments and are not comparable with
  human-team commit rates.
- No production, usage or business metrics exist; the product has not launched.
