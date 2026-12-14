# Verified Project Metrics

| | |
|---|---|
| **As of** | 2026-12-14 |
| **Measured against** | The `main` branch of each private repository on that date |
| **Measured by** | Commands run by the author's AI agent session on that date, listed per metric |

This is the only document with exact figures. Other documents round them down (for example,
"8,000+ backend tests").

## Read this first: different numbers mean different things

| Term | Meaning | Example below |
|---|---|---|
| **Test files** | Files containing tests | 875 backend test files |
| **Test methods / cases (static)** | Test functions found in source code, counted by pattern | 4,249 backend test methods |
| **Executed tests** | Tests actually run, including every data-provider case | 8,181 backend tests executed |
| **Assertions** | Individual checks inside executed tests | 436,549 backend assertions |
| **Passing** | Executed tests that passed in that run | All, in both runs below |
| **Coverage** | Share of code lines exercised by tests | Not measured, so no coverage figure is claimed |

## Executed test runs

Both runs used a clean worktree at the head of `main` on 2026-12-14.

| Suite | Command and environment | Result |
|---|---|---|
| Restaurant API, default suite | The project's Docker test script in parallel mode: the image's PHP runtime, a temporary PostgreSQL database and RabbitMQ broker, four parallel processes (ParaTest). Local development databases untouched | **8,181 tests, 436,549 assertions, all passed**; 9 min 28 s |
| Restaurant web app, unit | `vitest run` | **562 files, 4,646 tests, all passed**; 120 s |

End-to-end suites (web app, panel, website), panel PHP tests, Android tests and stack tests
run in their repositories' `pre-push` gates. Their static counts are below.

## Static test inventory

| Repository | Test files | Test methods / cases | Method |
|---|---|---|---|
| API — unit | 314 | 1,575 | `*Test.php` files; `public function test…(` or `#[Test]` |
| API — integration | 213 | 849 | as above |
| API — functional (HTTP) | 346 | 1,822 | as above |
| **API — total** (including broker resilience suites) | **875** | **4,249** | as above |
| Restaurant web app — unit | 562 | 3,505 `it`/`test` calls | `*.spec.ts` under `src`, the files Vitest runs; parameterised cases expand when executed (4,646) |
| Restaurant web app — end-to-end | 122 | 557 `test(` calls | Playwright specs under `tests/e2e` |
| B2B panel — PHP | 135 | 641 | as API |
| B2B panel — frontend | 44 | 214 | `*.spec.ts`/`*.test.ts` outside `tests/e2e` |
| Android terminal | 66 | 381 `@Test` | unit and instrumented test sources |
| Product website | 7 | 30 | as web app |
| Stack (deployment scripts) | 33 | 270 test functions | Python unittest |

## Static analysis and architecture rules

| Item | Value | Source |
|---|---|---|
| PHPStan level | **9** of 10 in the API and the panel (level 10 adds checks of implicit `mixed`) | analysis configuration |
| Architecture rule sets (API) | 4 Deptrac configurations (layers, contexts, HTTP, ORM) and 2 shrink-only baselines | repository root |
| Bounded contexts | 9 in the API, 4 in the panel | code structure |
| Command / query handlers (API) | 295 / 194 | `Application/Command` and `Application/Query` handler classes |
| Route attributes (API) | 598 | `#[Route(` occurrences |
| Migrations (API) | 98, plus 10 tenant-catalogue migrations | migrations directories |

## Delivery and governance

| Item | Value | Method |
|---|---|---|
| Repositories | 7: API, web app, B2B panel, Android terminal, product website, deployment stack, documentation | — |
| Commits | **2,979** from 2026-10-07 to 2026-12-14 (October 1,343; November 1,170; 1–14 December 466) | `git log` on `main`, by author month |
| Pace | About 300 commits a week over about 10 weeks | commits ÷ weeks |
| Architecture decision records | **54**, all accepted 2026-10-04 to 2026-12-09; the latest in-place amendment is dated 2026-12-14 | decision index |
| Manual acceptance cases | **2,260** in 12 area files; 879 point to an automated test (438 to an end-to-end test, 580 to a unit or integration test, 139 to both) | checklist files |
| Open backlog items | **85**: 5 High, 34 Medium, 9 Low, 37 Deferred | backlog tables |
| Commit mix (API, 634 commits) | 249 fix · 103 feat · 96 refactor · 65 test · 47 docs · 36 chore · 3 perf · 2 ci · 2 build · 1 style · 30 without a Conventional Commit prefix | commit subject prefixes |

## Size

| Repository | Physical lines in tracked code files |
|---|---|
| API (PHP, including tests and migrations) | 351,876 |
| Restaurant web app (TypeScript, Vue, JavaScript) | 190,890 |
| B2B panel (PHP, TypeScript, Vue, JavaScript) | 68,839 |
| Android terminal (Kotlin) | 20,115 |
| Stack (Python, shell) | 9,152 |
| Product website | 4,524 |
| **Total** | **645,396** |

Method: code files tracked on `main` (`git ls-tree`), excluding lock files, minified files,
OpenAPI snapshots, baselines, SQL seeds and vendored files; `wc -l`. Lines of code measure
size, not value or productivity. They include tests, which make up a large share.

## Scope of these metrics

- The current repositories' history starts on 2026-10-07 (the stack and website
  repositories were added on 2026-10-08 and 2026-10-27). Development began earlier in
  previous repositories of the same product; every figure here counts only the current ones.
- Commit counts reflect small, agent-made increments and are not comparable with
  human-team commit rates.
- The product is pre-launch, so production, usage and business metrics do not exist yet.
