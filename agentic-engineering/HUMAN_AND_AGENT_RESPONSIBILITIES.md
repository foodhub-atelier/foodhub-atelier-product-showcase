# Human and Agent Responsibilities

| | |
|---|---|
| **Status** | Describes the operating model in force on 2026-12-14 |
| **Provenance** | Based on the project's workflow document, engineering standard (sections 1, 2, 12 and 14) and agent definitions. The responsibility matrix was drawn up for this showcase |

## Responsibility matrix

R = does the work · A = accountable, makes the final call · C = consulted · I = informed

| Activity | Product owner (me) | Main agent session | `Explore` subagent | `reviewer` subagent | Automated gates |
|---|---|---|---|---|---|
| Product vision, scope, what is out of scope | **A/R** | C | | | |
| Priority order of the backlog | **A/R** | C (proposes position for new items) | | | |
| Whether a task is needed at all | **A** | R (triage with variants, including "do nothing") | R (fact gathering) | | |
| Architecture decision (ADR) | **A** | R (drafts proposal with alternatives and sources) | | | |
| Changing an accepted decision | **A** (approves specific changed points) | R | | | |
| Reference patterns (exemplar module, exemplar tests, code layout) | **A/R** (builds them with the agents) | R (copies them in further modules) | | | |
| Implementation and tests | I (spot-checks diffs while the session runs) | **A/R** | | | |
| Static analysis, architecture rules, tests | **A** (owns the gate rules) | R (runs, fixes causes) | | | R (blocks the push) |
| Independent review of risky changes | I (reads summary of findings) | **A**/R (fixes confirmed findings, justifies rejected ones) | | **R** (fresh context, diff + requirements only) | |
| Integration to `main` | **A** (owns the gate rules) | R | | | R (queue + full gate on the rebased result) |
| Documentation of the current state | I | **A/R** | | | R (link and structure checks) |
| Acceptance of user-visible behaviour | **A/R** (manual checklist) | R (writes the cases and the e2e tests) | | | |
| Closing a backlog item | **A** (accepts the result) | R (proves each "Done when" with evidence in the commit) | | | |
| Accounts, purchases, legal | **A/R** | C (prepares what is needed) | | | |

## Patterns first, then replication

Together with the agents, I build the reference patterns the application rests on: a
predictable code layout (ADR-0001), an exemplar module for persistence (the staff module)
and an exemplar test for each test level. Agents then copy these patterns when they build
further modules. A new module therefore looks like the existing ones, and a reviewer,
human or agent, knows where to look. Evidence and examples are in the
[development workflow](AI_DEVELOPMENT_WORKFLOW.md#reference-patterns-then-replication).

## Product, architecture and implementation decisions

| Decision type | Who decides | How it is recorded | Example |
|---|---|---|---|
| **Product** (what and why) | Me | Backlog item with the "decision of the owner" and its date; roadmap; ADR when it changes direction | Guest ordering deferred out of the MVP (ADR-0030); one fixed Trial package with every module, excluding hardware, e-invoicing, tax audit files and online payments (decision 2026-12-10, ADR-0018) |
| **Architecture** (how the system is shaped) | Me, from an agent's proposal | ADR with context, decision, rejected variants, consequences, enforcement and revision trigger | One database per tenant (ADR-0004); `vue-i18n` with one reference model (ADR-0054) |
| **Implementation** (how the code does it) | Agent, within the standard, the ADRs and the reference patterns | Code, tests, commit message | Choice of test fixtures, refactoring inside the task |
| **Quality verdict** | Gates and reviewer, not opinion | Gate log; review verdict PASS/BLOCK | Push refused when the Deptrac baseline would grow |

## The deliberate trade-off: sampled code review, systematic gates

I read diffs **as a random sample while agent sessions are running**, not every change.
No change waits for my code review before it is pushed. Oversight works at four levels:

1. **Before code:** I decide whether a task is needed (triage) and accept every
   direction-changing decision (ADR). The most expensive mistakes are prevented here.
2. **During the session:** I spot-check what the agents are building and step in when
   the direction or the quality is wrong. This catches misread requirements early and
   shows me where the written standard needs another rule.
3. **During integration:** machines and an independent agent check every change. These
   checks are strict static type checks, enforced architecture boundaries,
   reproducing tests, a secret scan, size limits, and a reviewer in a fresh context for
   risky changes.
4. **After integration:** I accept behaviour against a checklist. A backlog item closes
   only when each "Done when" condition is proven.

**Why this model.** One person cannot review the output of several parallel agents line by
line, and reviewing everything superficially would give a false sense of control.
Systematic assurance therefore comes from explicit rules and gates that cannot be bypassed.
Sampling gives me a direct view of the actual code and feeds improvements back into the
standard.

**Risks of this model and how they are managed:**

| Risk | Control in place |
|---|---|
| Code that passes gates but encodes a wrong requirement | Triage and ADR before work; manual acceptance after |
| Gates themselves weakened by an agent | Baselines can only shrink; new gate rules must be proven by a deliberate violation; hook bypass denied in agent permissions |
| Review agent misses a defect | Gates run regardless of the review; manual acceptance after integration; sampled diff reading |
| Knowledge concentrated in one person | Decisions, the standard, the reference patterns and the docs are written down; tests are extensive. An external review of the terminal code before its first deployment is planned in the backlog |

## Where the human must stay in the loop

- Anything that changes a public contract, the database schema, security or authorisation
  requires a stated migration and compatibility strategy and an independent review.
- Weakening a security policy, even by moving its configuration key, requires my
  explicit decision.
- Production data changes only through the application and migrations. Agents may change
  development data, but must take a database dump first and report what they changed.
- Agents never publish anything externally on their own: pushes go only to the project's
  repositories, through the queue.
