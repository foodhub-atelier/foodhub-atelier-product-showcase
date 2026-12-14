# Agentic Engineering Case Study — Interface Localisation Delivered by Several Agents

| | |
|---|---|
| **Status** | Mechanism and reference modules done; remaining modules in progress (as of 2026-12-14) |
| **Provenance** | Reconstructed from the accepted decision record (ADR-0054), the backlog items, and the commit history from 2026-12-09 in four repositories. Dates are commit dates. Assignments to Claude Code or Codex are recorded in the backlog |

## Business need

I required (decision of 2026-12-09) that:

1. the interface language is a **personal setting of each account**, not of the restaurant;
2. the restaurant app and the B2B operator panel use **one translation model** with the same
   code structure and behaviour;
3. translation catalogues are filled in during normal work, and **adding a language needs no
   change to the screens**.

The decision record gives the timing rationale: the cost of doing it grows with every new
screen of the app, so "do nothing" was rejected. The B2B operator panel already has full
Polish and English catalogues; the restaurant app adds English when the first restaurant
or its staff need it.

## The agentic engineering problem

Text was hard-coded across more than fifteen modules of the web app, and the panel had its own,
different mechanism. Done by one agent session, this would be a very long, high-context task.
Done naively by several sessions, it would produce several slightly different
implementations. **The ADR states the constraint directly: "the implementation is carried
out by successive agent sessions, so the model must be unambiguous and repeatable."**

## Approach: decide once, build a reference, then replicate in parallel

```mermaid
flowchart TB
    D["ADR-0054 accepted<br/>nine variants assessed,<br/>vue-i18n + one reference model"] --> A
    A["API: account reads and changes<br/>its own language<br/>assigned to Claude Code"] --> B
    B["Web app: mechanism +<br/>reference modules + written model<br/>assigned to Claude Code"] --> C
    B --> M
    C["B2B panel: align with<br/>the reference model<br/>assigned to Codex"]
    M["Remaining app modules<br/>split by module<br/>assigned to Codex, one part per session"]
    M --> M1[settings<br/>split further by subfolder]
    M --> M2[events<br/>split further]
    M --> M3[products, menu, staff,<br/>orders, users, ...]
```

1. **Decision first.** The ADR compared nine variants, including "do nothing", "app only",
   a shared npm package, catalogues served by the backend, a home-grown `t()` function and
   a separate language preference. Each rejection is stated with its reason. It also defines
   the enforcing gates (point 9 of the ADR) and the revision trigger.
2. **Assignment by task type.** The same day I recorded who does what: the design-heavy
   parts (API contract, mechanism and reference modules) went to Claude Code; the
   pattern-copying parts (panel alignment, module-by-module migration) went to Codex.
3. **A written reference model.** A separate document describes the file structure, key
   conventions, functions and a step-by-step recipe for migrating one module. Any
   divergence from the model is defined as a defect.
4. **Gates make the model enforceable.** ESLint rejects raw text in templates; missing,
   unused and dynamic keys; and Polish-letter literals in TypeScript. A catalogue test
   checks that every language has the same namespaces, keys, variables and plural forms.
   Existing violations sit in a suppression file that can only shrink, so every migrated
   module visibly reduces it and nothing can be added back.
5. **Split for parallel work.** When it was recorded on 2026-12-10, the remaining-modules
   item listed each module with its measured size (files containing Polish text):
   settings 129, events 86, products 60, menu 52, staff 45, shared 39, orders 23, and
   smaller ones. Settings and events are split further by subfolder. By 2026-12-14 the
   sales, subscription and contractors modules and several settings sections had been
   migrated. One integration session merges the shared catalogue and the
   suppression list, runs the full gates and updates the checklist.

## Timeline (from commit history)

| When | Repository | What happened |
|---|---|---|
| 2026-12-09 | docs, app, panel | Interface language described as a personal account setting; panel moves the language switch to the account page |
| 2026-12-09 | docs | ADR-0054 accepted |
| 2026-12-09 | docs | Work assigned: reference model to Claude Code, copies to Codex |
| 2026-12-09 | docs | ADR amended the same day: pre-sign-in language kept in browser storage in both frontends (approved change of specific points) |
| 2026-12-09 | api | Signed-in account can read and change its own interface language |
| 2026-12-09 | docs | API backlog item closed |
| 2026-12-10 | app | Mechanism through `vue-i18n` catalogues and the account language; shell, sign-in and error screens migrated |
| 2026-12-10 | app | Hardening: sign-in keeps working when a catalogue fails to load; form fallbacks are read at failure time |
| 2026-12-10 | docs | Mechanism backlog item closed with the reference modules |
| 2026-12-10 | app | Dashboard, public offer, deposit, interface configuration and discounts modules migrated, each with a docs commit recording coverage |
| 2026-12-10 | panel, docs | Panel aligned with the reference model; panel backlog item closed |
| 2026-12-10 | app | First subfolder of the largest module (settings) migrated |

## Quality controls applied

- **Hardening during the reference build** (2026-12-10): a failed catalogue load must not
  block sign-in. The edge case was handled at its cause in the reference module, before
  the pattern was copied.
- **Regression coverage:** e2e test for switching the interface language; catalogue tests
  in both frontends; panel tests for the language contract and the precedence of the
  account language. The panel also has a script that proves each new gate rule by a
  deliberate violation.
- **Backward compatibility:** the API gained a field and an endpoint without breaking
  existing clients; the panel changed only a contract used by its own frontend, which
  ships together with it.

## Result and status

| Item | Status |
|---|---|
| API: own interface language per account | Done (2026-12-09) |
| Web app: mechanism, reference modules, written model | Done (2026-12-10) |
| B2B panel aligned with the model | Done (2026-12-10) |
| Remaining web app modules | In progress, part by part; closes when the suppression file has no entries for the localisation rules and the full test suites pass |
| English catalogue for the web app | Deferred until the first restaurant or its staff need an English interface; the panel already has one |

## Lessons learned

*Supported by the evidence above:*

- **Sequencing matters more than parallelism.** Parallel sessions started only after the
  mechanism, the reference modules and the written model existed. Copying a reference
  that is still changing multiplies rework.
- **A shrinking suppression list is a progress bar and a guardrail at the same time.**
  It measures the remaining work and stops regressions without extra tooling.
- **Assign work by its nature.** Design under uncertainty and pattern replication are
  different jobs, and they were routed to different agents.

*Recommendation for the next split task:* record the token cost per part, so
the monthly agent review can compare the cost of the reference build with the cost of
replication.
