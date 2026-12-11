# AI-Assisted Development Workflow

| | |
|---|---|
| **Status** | Describes the workflow in force on 2026-12-10 |
| **Provenance** | Summarised from the project's agent workflow document, its engineering standard, the agent tooling decision (ADR-0035), the agent profile (subagent and skill definitions) and the repository hooks. All of these exist in the private repositories and were written before this showcase |

## Operating model in one sentence

**AI agents (Claude Code and OpenAI Codex) design, implement, test, review and push the
code; I set the direction, accept decisions, answer questions and accept the working
product.** This is stated as policy in the project's workflow document, not added for this
showcase.

## Building blocks

| Element | What it ensures | Mechanism |
|---|---|---|
| **One engineering standard** | Both tools in all seven repositories follow the same rules | A 15-section standard is copied into each repository's agent instructions (`AGENTS.md`, imported by `CLAUDE.md`) by a sync script. The copy carries a SHA-256 marker, so the pre-commit hook rejects a hand-edited copy |
| **Decisions and tasks** | Direction is decided before implementation | Architecture decision records accepted by me; one backlog where every item has a "Done when" condition |
| **Roles** | Decisions and state changes stay in one place | The main session decides, commits and pushes. Subagents get narrow jobs: `Explore` (read-only search, cheaper model) and `reviewer` (independent review in a fresh context) |
| **Skills** | Repeatable procedures are followed step by step | `triage` (assess before building), `adr` (propose a decision), `known-issue` (record or close a backlog item), `browser-check` (verify UI in a real browser), `ship` (finish, review, push) |
| **Quality gates** | Nothing reaches `main` unchecked | `pre-commit` and `pre-push` hooks in every repository. Agent permissions deny bypassing them (`--no-verify`, changing the hooks path) |
| **Parallel work** | Several agent sessions work at once without collisions | Five persistent worktree slots leased per session; a push queue that rebases under a per-repository lock |
| **Measurement** | Cost and effectiveness are visible | Context-size status line, token usage per task and model, a log of every gate result, a monthly review |
| **Acceptance** | User-visible changes are verified by a person | Each such change adds cases to the manual checklist |

## The lifecycle of one task

```mermaid
flowchart TB
    S1["1 Specification<br/>backlog item or owner request<br/>triage: need, over-engineering risk,<br/>how mature projects solve it, variants"] --> H1{{Owner decides}}
    H1 -->|changes direction| S2["2 Decision<br/>ADR proposal with changed points"] --> H2{{Owner accepts ADR}}
    H1 -->|within direction| S3
    H2 --> S3["3 Preparation<br/>check other sessions, lease slot,<br/>branch from origin/main"]
    S3 --> S4["4 Implementation<br/>test reproduces the problem first;<br/>UI checked in a real browser;<br/>side issues go to the backlog, not the diff"]
    S4 --> S5["5 Completeness<br/>docs of current state, search all repos<br/>for the old description; checklist cases"]
    S5 --> S6["6 Commit<br/>explicit file list, staged diff read,<br/>Conventional Commits, pre-commit gate"]
    S6 --> S7["7 Review (risky changes)<br/>code review + reviewer subagent<br/>in fresh context: diff + requirements only"]
    S7 --> S8["8 Push via queue<br/>rebase on main under lock,<br/>full pre-push gate on the exact result"]
    S8 -->|gate fails| S4
    S8 --> S9["9 Clean-up and summary<br/>slot released, temp files removed,<br/>report with evidence and what it teaches"]
    S9 --> H3{{"10 Owner acceptance<br/>checklist cases; backlog item closed<br/>only when every 'Done when' is proven"}}
```

The double-bordered nodes are **my decision checkpoints**. Everything else is done by
agents and checked by machines. In addition, I spot-check diffs while sessions are
running: a random sample, not every change.

## Rules that shape agent behaviour

The standard has fifteen sections. These rules matter most from a product perspective:

| Rule | Why it matters |
|---|---|
| **Remove the cause, not the symptom.** Before a fix, the agent must establish why the bug happened and why types, validation, tests or gates did not stop it. Retries, longer timeouts, sleeps and silenced tests are forbidden as fixes | Prevents the typical failure of AI agents: making the red test green without understanding why |
| **Every task needs a stated need**: a user requirement, a legal requirement, or a confirmed risk with an effect on users, the operator, data or security. "Do nothing" and the smallest sufficient variant are always considered | Stops scope creep and speculative engineering, which agents produce easily |
| **Stay in scope.** Confirmed side problems are recorded in the backlog, not fixed in passing | Keeps diffs reviewable and the backlog complete |
| **Ask before ambiguous or wide-impact work**; report any public contract change with a migration and compatibility strategy | Product decisions stay with the product owner |
| **Three failed attempts → stop** and present the diagnosis, the hypotheses checked and the results | Prevents agents from looping and burning budget |
| **Explain to the owner.** Triage verdicts, ADR proposals, questions and summaries name the class of problem and the industry pattern, with a pointer to the code | Lets me make technical decisions without reading the diff, and builds my own expertise |
| **One task, one session.** After a push the agent proposes a fresh session with a hand-off note | Cost grows with the context carried through every model call |

## Tool scope (ADR-0035)

I decided deliberately **not** to build custom agent infrastructure:

- no custom MCP server and no custom orchestrator: repositories, CLIs and standard
  tools suffice;
- the official Playwright MCP runs in a visible, isolated browser profile to check UI
  changes on the development environment; a regression scenario becomes an end-to-end test;
- multi-agent orchestration happens only on my explicit decision, with a token budget,
  and only for tasks that carry a **"Split"** field: at least three independent parts
  following a shared pattern, with no owner decision needed along the way.

## Cost governance

- A full CI run takes about 55 minutes, and the free CI plan allows 2,000 minutes a month.
  So CI runs on demand and weekly, while every push runs the full local gate. This was my
  decision of 2026-11-13.
- Token usage is measured per task and per model with a script over the session logs.
- A monthly review of agent effectiveness and cost is a standing backlog item.

## Related

- [Human and agent responsibilities](HUMAN_AND_AGENT_RESPONSIBILITIES.md)
- [How tasks are specified for agents](AGENT_TASK_SPECIFICATION.md)
- [AI quality control](AI_QUALITY_CONTROL.md)
- [Case study: localisation delivered by several agents](CASE_STUDY_LOCALIZATION.md)
