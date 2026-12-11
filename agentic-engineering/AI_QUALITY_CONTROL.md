# Quality Control of AI-Generated Changes

| | |
|---|---|
| **Status** | Controls in force on 2026-12-10 |
| **Provenance** | Summarised from the repository hooks, the engineering standard, the reviewer agent definition and the agent permission settings |

AI agents produce plausible code quickly. The controls below make sure plausible code is
also correct, consistent with the architecture, and does not erode quality over time.

## Layered controls

```mermaid
flowchart LR
    subgraph Before["Before code"]
        T[Triage: need, variants,<br/>practice of mature projects]
        ADR[ADR accepted<br/>by the owner]
    end
    subgraph Commit["At commit"]
        SEC[Secret scan<br/>gitleaks]
        FMT[Formatter and linter<br/>on staged content]
        STD[Agent-standard copy<br/>hash check]
    end
    subgraph Push["At push (full gate)"]
        TYP[Static analysis<br/>PHPStan level 9 · TS typecheck]
        ARC[Architecture rules<br/>Deptrac · import boundaries<br/>own-tables test]
        TST[Unit, integration,<br/>functional and e2e tests]
        SIZE[File-size limits]
        API[OpenAPI snapshot<br/>matches generator]
        AUD[Dependency audit]
    end
    subgraph Review["Risky changes"]
        REV[Independent reviewer<br/>fresh context]
    end
    subgraph After["After integration"]
        MAN[Manual acceptance<br/>checklist]
        WEEK[Weekly CI on main]
    end
    Before --> Commit --> Push --> Review --> After
```

## Controls against typical AI-agent failure modes

| Failure mode | Control |
|---|---|
| Makes the test pass without understanding the bug | "Remove the cause" rule: establish the mechanism and why no gate caught it; a test must reproduce the problem before the fix. Retries, timeouts, sleeps and silenced tests are forbidden as fixes |
| Weakens the gate instead of fixing the code | Suppression lists (PHPStan, Psalm, Deptrac, ESLint, CSS, file size) can only shrink, and the pre-push hook compares them with the remote. Deptrac configurations may not contain `skip_violations` or `exclude_files`. A new gate rule must be proven by a deliberate violation |
| Bypasses hooks | Agent permission settings deny `--no-verify`, `commit -n`, changing or unsetting the hooks path, and `docker … prune`. The pre-push hook rejects an agent's push to `main` that does not come through the push queue |
| Changes unrelated code "while there" | Scope rule; side issues go to the backlog; the reviewer reports out-of-scope changes and abstractions that no requirement needs |
| Over-engineers | Every task needs a stated need, and "do nothing" and the smallest variant must be considered. No abstraction without a second real use case |
| Breaks module boundaries | Deptrac enforces context-map directions; HTTP code of each context may only use the command and query buses; frontend features import only themselves and shared code |
| Leaks tenant data | Every tenant-specific resource comes from the current tenant context; tenant features need A/B tests on two databases; the reviewer checks tenant isolation |
| Commits secrets | Secret scan before every commit in every repository, with no network access and a read-only checkout |
| Concurrent agents overwrite each other | Leased worktree slots; push queue with rebase under a per-repository lock; the full gate runs on the exact rebased result |
| Loops on a failing fix | After three failed attempts the agent stops and reports the diagnosis to the owner |
| Writes stale documentation | Documentation must describe the current state, and the agent searches all repositories for the old description. A docs checker validates links, anchors and structure |

## The independent reviewer

For risky changes (security and authorisation, schema or data migration, public
contract, several contexts or repositories, a quality-gate rule), the agent that wrote the
change does not judge it alone:

- the reviewer runs **in a fresh context** and receives **the diff and the requirements,
  not the author's conclusions**;
- it is read-only: it cannot edit, commit or push;
- its checklist covers authorisation on every endpoint and handler, input validation,
  CSRF and rate limits, safe errors, secrets, webhook authentication and idempotency,
  session revocation, transactions and concurrency control, tenant isolation, and scope;
- it reports only defects it can show in the code with a concrete failure scenario, marked
  CONFIRMED or PLAUSIBLE, and gives a verdict of PASS or BLOCK;
- the author fixes the confirmed findings and justifies any rejected finding in the
  task summary.

## Evidence that the controls work

| Signal | Evidence |
|---|---|
| Gates run on every push | Repository hooks; the gate result log |
| Commit mix | In the backend repository, 240 of 606 commits are fixes, 92 are refactors and 57 are test commits. Defects are found and fixed in small, traceable steps, not hidden |

## Limits

- Weekly and on-demand CI means the remote check of `main` can lag by up to a week. The
  local full gate on every push is the primary control.
- The reviewer comes from the same family of models as the author. An external human
  review of the Android terminal is planned before the first deployment.
- Manual acceptance lags behind implementation; see [quality strategy](../quality/QUALITY_STRATEGY.md).
