# Case Study 02 — An Offline-First POS Terminal Without Revenue Leakage

| | |
|---|---|
| **Competencies shown** | Translating a business-continuity need into explicit service levels, risk acceptance, security-driven requirements, readiness assessment |
| **Status** | Built; production build and acceptance on reference devices are launch conditions |
| **Provenance** | Reconstructed from the terminal architecture document (numbered design decisions, offline-first section), ADR-0011, ADR-0029, ADR-0049 and ADR-0050, the terminal code structure and its tests |

## Business problem

A restaurant cannot stop serving when its internet connection drops. A terminal that
depends on the server stops sales. A terminal that works offline without rules risks
three things: duplicated documents after retries, two bills for one table, and sales at
outdated or manipulated prices.

## Product objective

Sales continue through typical outages, and **no revenue is lost or duplicated**: every
operation reaches the server exactly once, and the server remains the authority on
prices.

## Requirements

| Type | Requirement |
|---|---|
| Functional | PIN login within the paired venue; tables and bills; menu tiles per device; payment recording; fiscal receipt; kitchen and bar tickets |
| Continuity | Operation through outages of **minutes to a few hours** |
| Integrity | Idempotent operations; one active bill per table; ordered synchronisation |
| Security | Server-side price and discount decisions; licence checked when a cashier session starts |
| Legal | Fiscal receipts on certified fiscal printers (Novitus and Posnet, the main Polish brands); a business buyer gets an invoice for the receipt through KSeF (Poland's national e-invoicing system) |

## Scope

| Included | Excluded |
|---|---|
| Offline queue for all terminal operations | A full local copy of the API: the queue is not a local server |
| Direct LAN printing and fiscalisation | USB printing |
| One APK for all restaurants, served by the API (*planned before the first deployment*) | Mobile device management (MDM) until the fleet grows |
| Payment method recording | Card payment processing on the terminal |
| — | Push notifications and kiosk mode |

## Product and technical decisions

| Decision | Reasoning and alternatives |
|---|---|
| **Native Kotlin/Compose** (ADR-0011) | Direct access to printers and fiscal devices; a web-based shell was evaluated and deferred |
| **Explicit offline service level: minutes to hours, not days** | A longer outage means a stale menu and a growing queue to review. That risk is **accepted** and revisited only if clients document frequent long outages |
| **Write-ahead queue with terminal-generated IDs** | The UI confirms instantly; a retry with the same ID is a no-op on the server, so there are no duplicate documents or numbers |
| **One table, one occupant** | The terminal that loses a race moves its pending lines to the winning bill and abandons its empty order |
| **Server decides price and discount** (ADR-0029) | Without it, an authenticated cashier or a modified client app could sell at any price. Because the terminal sells from a cached menu, the server accepts a price with a time-limited proof and rejects stale ones with specific codes |
| **Fiscal printer prints receipts only; invoice for a receipt goes through KSeF** (ADR-0050) | Each sale is counted once, from the receipt, and the fiscal printer never prints an invoice. In a sale without a fiscal device, for example in the browser POS, a business buyer gets an invoice instead of a receipt |
| **Real-time hub as a "refresh" signal only** | Data always comes through REST, so a lost signal cannot corrupt state |
| **Replaceable fiscal driver per manufacturer** | A new manufacturer or a virtual fiscal device needs no rebuild |
| **Recommended hardware from vendor practice** | No public market-share data exists, so the recommendation follows devices that Polish restaurant-software vendors test and sell |

## Implementation approach

```mermaid
sequenceDiagram
    participant UI as Terminal UI
    participant Q as Local queue (Room)
    participant W as Sync worker
    participant API as Restaurant API
    UI->>Q: occupy table / add line (ID from terminal)
    Q-->>UI: success immediately
    W->>API: send oldest operation (FIFO)
    alt accepted
        API-->>W: 200
    else duplicate
        API-->>W: 200, no-op
    else token expired
        API-->>W: 401 → refresh token → retry
    else stale price or menu
        API-->>W: 422 (specific code) → mark failed, reload menu
    else already processed
        API-->>W: 422 transition not allowed → check order state, treat as done
    end
```

Terminal modules: core (network, database, sync, printing, fiscal, real-time, auth,
design system) and features (auth, tables, menu, sales).

## Acceptance criteria (examples)

See [user stories US-01 to US-03](../requirements/USER_STORIES_AND_ACCEPTANCE_CRITERIA.md#sales):
an instant UI response offline; ordered sync after reconnection; no duplicates on retry;
rejection of stale prices with a specific code; convergence on one bill per table.

## Quality verification

| Evidence | Type |
|---|---|
| Sync queue and processor tests, including a test for outdated menus | Terminal unit tests |
| Fiscal coordinator tested against a fake fiscal device server | Terminal unit tests |
| Price proof, line discount and idempotent document issue tests | API tests |
| Table occupancy tests | API tests |
| ktlint, detekt, unit tests, build, instrumented test compilation | Terminal gate |

## Current status

| Item | Status |
|---|---|
| Offline sales, printing, fiscalisation | Built; acceptance on reference devices is part of the launch plan |
| Production build | Release build pipeline built; production deployment configuration and acceptance of the full sales path on a release build planned (launch condition) |
| Licence on the terminal | Built: checked when a cashier session starts, while an active session keeps selling offline; two terminal acceptance cases open (read-only period, start without a connection) |
| Rejected-line handling | Planned before launch: tell the cashier and reconcile the line with the printed receipt |

## Lessons learned

*Supported by the documents:*

- **Name the service level.** Writing "minutes to hours, not days" turned an open-ended
  engineering problem into a bounded one with an explicit, revisitable risk.
- **Offline and server-side pricing pull in opposite directions.** The time-limited price
  proof is the compromise. It needs a UX answer for rejected lines.

*Retrospective recommendation:* treat rejected-line handling as part of launch
readiness. How a cashier learns about a rejected item, and how it is reconciled with the
receipt, affects trust in the bill and in the sales records, not only the technical flow.
