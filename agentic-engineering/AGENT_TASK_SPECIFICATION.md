# How Tasks Are Specified for AI Agents

| | |
|---|---|
| **Status** | Template and examples as of 2026-12-14 |
| **Provenance** | The template restates the structure of real backlog items. The examples are translated and lightly shortened from real backlog items; internal file paths are generalised |

## Why the specification is the product

With AI agents doing the implementation, **the specification is the main lever on
quality**. An agent will do exactly what the task says, so a vague task produces
plausible but wrong work. Every backlog item therefore has the same parts, and the agent
closes it only when each "Done when" condition is proven.

## Template

| Field | Content | Purpose |
|---|---|---|
| **Title** | The problem, phrased as a defect or a gap, not as a solution | Keeps the "why" visible |
| **State** | What is true today, with measurements and file references | Agents start from facts, not assumptions |
| **Need** | The rule or requirement that makes it necessary: user requirement, legal requirement, confirmed risk, or a section of the standard | Filters out work without a need |
| **To do** | The decided approach, with the owner's decision and its date where relevant | Records who decided what |
| **Rules** (optional) | Constraints the agent must not break | Prevents "creative" shortcuts |
| **Split** (optional) | Independent parts, the shared pattern, and the integration step | Lets several agent sessions work in parallel |
| **Done when** | Verifiable conditions in code and tests | Objective closure |
| **Priority / Execution** | High, Medium, Low, or Deferred with a revisit trigger; programming, manual or mixed | Ordering and routing |

## Example 1 — A mechanical migration split across agent sessions

*Real backlog item, recorded 2026-12-10 and closed 2026-12-13. The owner assigned it to Codex sessions, one per part.*

> **Title.** API responses in functional tests are not type-checked.
>
> **State.** A typed pattern already exists: the status is checked by a status assertion,
> and the body is read by typed accessors that static analysis checks. Two contexts follow
> the pattern. The remaining tests read the response through an untyped helper, kept
> outside static analysis, so they read it as implicit `mixed` (a value of undeclared
> type), which level 9 does not check. (PHPStan, the PHP static analyser, has levels 0 to
> 10; the project runs level 9.) Measured on 2026-12-10: **2,250 calls in 270 files**,
> broken down by context (Event: 545 calls in 44 files; Product: 501 in 57; Order: 359 in 42; …).
>
> **Need.** Standard sections 3 (strict typing) and 8 (tests).
>
> **To do.** (1) Done earlier: the typed pattern, in two contexts. (2) Replicate the
> pattern: one Codex session per part, strictly following the pattern and the migration
> rules. (3) Close: delete the untyped helper and bring the whole `tests` directory under
> static analysis.
>
> **Migration rules.**
> (a) The status is checked with the status assertion, without adding the response body to the message.
> (b) Reads apply to the last response, so store values needed after the next request.
> (c) Use the right accessor for a single value, for several fields, or for values used later; narrow with type assertions, never with casts.
> (d) **No assertion may be weakened:** same values, same strictness, exact comparisons stay exact, and no `?? null` fallbacks. No suppressions, casts, baseline entries or request changes.
> (e) If static analysis reports an impossible type, a test fails after migration, or an accessor is missing, report it with file and line instead of working around it.
> (f) Do not touch the shared base files or the analysis configuration.
>
> **Split.** Event and Product contexts (two batches each), Order, Core, Place, User,
> Report, the rest. Pattern: the two migrated contexts. A part is done when its files no
> longer call the helper and analysis and tests pass. Integration: step 3.
>
> **Done when.** The helper does not exist, the analysis configuration covers the whole
> `tests` directory with a single path entry, and full static analysis (with no new
> suppressions) and the full test suite pass.

**Outcome:** closed on 2026-12-13 with every "Done when" proven: the helper is gone, and
the whole `tests` directory is under static analysis.

**What this example shows:** a measured baseline, rules that close every shortcut an agent
might take (rule d), an escalation path instead of improvisation (rule e), and parts
small enough for one session each.

## Example 2 — Scoping acceptance automation instead of "test everything"

*Real backlog item, recorded 2026-10-28, scope decided 2026-11-02. Shown with the fields
the item uses.*

> **Title.** Acceptance of the restaurant app requires a manual pass through the checklist.
>
> **State.** The restaurant app has two Playwright projects: one with an intercepted API
> (runs on every push) and one against the development stack (runs in the release check,
> a manual pre-release run on a disposable full stack).
> A classification assigns a test category to every section of the manual checklist.
> Fourteen older specs still use permissive API stubs instead of the strict fixtures.
> Covering every section at once is not justified by its cost. **The owner chose the
> critical paths now and the other sections incrementally, when their behaviour changes.**
>
> **To do.** Critical paths: login and access; sale with invoice; reports; payments;
> companies; fiscal printers. Tests by category, tags in the checklist, specs moved to
> strict fixtures.
>
> **Split.** Each critical-path group is an independent part. Pattern: an existing smoke
> spec on strict fixtures. Integration: one session merges the checklist tags,
> regenerates the manual testing page and runs the full gates.
>
> **Done when.** Every critical-path case has a test run by the gate, or a recorded reason
> for manual acceptance, and the tests pass in the repository gate.

**What this example shows:** a product decision about where test investment pays off. The
critical paths are the money-handling and access flows. The rest is covered when it
changes.

## Example 3 — Triage output the owner decides on

Before implementation, the `triage` skill returns a read-only assessment in a fixed shape:

1. **Ground:** is the problem real today, confirmed on the main branch?
2. **Need:** which requirement, legal rule or confirmed risk it rests on.
3. **Over-engineering check:** is the scope larger than the need?
4. **Practice:** two to four primary sources showing how official guidance and mature
   projects solve it.
5. **Variants table:** always including "do nothing" and the smallest sufficient variant.
6. **Verdict** for the owner, with a recommendation and its cost.

The localisation ADR shows the result: nine variants were considered, including "do
nothing", a shared npm package and a home-grown translation function. Each rejection has a
reason ([case study](CASE_STUDY_LOCALIZATION.md)).
