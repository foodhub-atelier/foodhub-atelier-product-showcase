# User Flows and Business Workflows

| | |
|---|---|
| **Status** | Reflects implemented behaviour as of 2026-12-14, unless a step is marked *planned* |
| **Provenance** | Diagrams drawn for this showcase from the product README, the terminal architecture, the event module design and the licensing decisions |

## 1. A day in the restaurant

The product's own (private) README frames the product through one day. Every role works on the same data.

| Time | Who | What they do in FoodHub Atelier |
|---|---|---|
| 08:00 | Chef | Checks a recipe and its ingredients before the dish goes on the menu (*portion cost from purchase prices: planned*) |
| 11:00 | Manager | Reviews the staff schedule and leave requests |
| 13:00 | Waiter | Opens a table on the terminal and takes the order; tickets print in the kitchen and at the bar |
| 16:00 | Event coordinator | Puts together the menu, guest count and costs for the next event |
| 23:00 | Owner | Opens the reports and checks the day's result |

## 2. Table sale on the terminal (offline-capable)

```mermaid
sequenceDiagram
    actor W as Waiter
    participant T as Terminal (local DB + queue)
    participant P as Kitchen / bar printer
    participant F as Fiscal printer
    participant A as Restaurant API
    participant O as Other terminals
    W->>T: PIN login (paired venue)
    W->>T: Open table, add items
    T->>T: Write each operation to the queue with its own ID
    T-->>W: Shown immediately
    T->>P: Print tickets by print direction (LAN)
    W->>T: Take payment
    T->>F: Fiscal receipt (direct TCP connection on the LAN)
    Note over T,A: Network may be down here
    T->>A: Sync queue in order, one operation at a time
    A-->>T: Accepted, or duplicate ignored (same ID)
    A-->>T: 422 stale price or menu → terminal reloads the menu
    A-->>O: Real-time signal: refresh
```

## 3. Recipe-driven pricing

*Target flow (ADR-0053): costing from purchase prices is planned.*

```mermaid
flowchart LR
    A[Define raw materials<br/>with purchase prices] --> B[Create product<br/>and recipe with yield]
    B --> C[Portion cost<br/>computed on read]
    C --> D[Set price in a price list<br/>or bulk price change]
    D --> E[Terminal menu<br/>tiles per device]
    E --> F[Server prices each sale line<br/>from the device's price list]
```

## 4. Event lifecycle

```mermaid
stateDiagram-v2
    [*] --> Draft
    Draft --> Confirmed: client accepts offer<br/>or coordinator approves
    Draft --> Cancelled
    Confirmed --> InProgress: start
    Confirmed --> Cancelled
    InProgress --> Completed: finish
    InProgress --> Cancelled
    Completed --> Settled: settlement
    Completed: Completed<br/>(menu locked)
    Cancelled: Cancelled<br/>(menu locked)
    Settled: Settled<br/>(menu lock planned)
    Settled --> [*]
    Cancelled --> [*]
```

Around this lifecycle:

```mermaid
flowchart TB
    E1[Enquiry: event draft<br/>date, guests, client, dietary notes] --> E2[Menu from catalogue,<br/>recipes or template]
    E2 --> E3[Logistics: schedule, bar,<br/>equipment, staffing, floor plan]
    E3 --> E4[Kitchen and purchasing reports<br/>with waste buffer]
    E4 --> E5[Cost estimate with margin]
    E5 --> E6[Offer version: PDF and portal]
    E6 --> E7{Client accepts?}
    E7 -- no, changes --> E6
    E7 -- yes --> E8[Event confirmed]
    E8 --> E9[Deposit link: terms, then PayU]
    E9 --> E10[Event shifts appear<br/>in the staff schedule]
    E10 --> E11[Delivery and settlement]
    E11 --> E12[Profitability:<br/>planned vs actual]
```

## 5. From trial to paying tenant

```mermaid
sequenceDiagram
    actor R as Restaurant
    participant S as Product website
    participant O as Operator panel (B2B)
    actor Op as Operator
    participant CP as Control plane (API side)
    participant DB as Tenant database
    R->>S: Request a one-month trial
    S->>O: Forward request
    Op->>O: Approve
    O->>CP: Provisioning order (private network)
    CP->>DB: Create database and role
    CP-->>R: Invitation for the first manager (72 h)
    O->>CP: Signed licence (Ed25519) via durable queue
    Note over CP: API verifies the licence locally on every request
    R->>O: Purchase or renewal (self-service: in progress)
    Note over O,CP: Expiry → 30 days read-only → suspension → retention → deletion
```

## 6. Licence lifecycle seen by the restaurant

```mermaid
flowchart LR
    A[Active licence<br/>full access] -->|end of last day| B[Read and export only<br/>30 days]
    B -->|renewal| A
    B -->|no renewal| C[Access blocked,<br/>instance suspended]
    C -->|renewal| A
    C -->|90 days<br/>warning 30 days before| D[Deletion ordered by an administrator<br/>with hardware-key confirmation]
    C -->|trial-only client<br/>after 30 days| E[Automatic deletion]
```

## 7. On the roadmap

| Flow | Status |
|---|---|
| Event readiness dashboard: missing items, owners and deadlines | Idea, high priority on the roadmap |
| Client change requests with impact on the plan and team confirmations | Idea, high priority |
| Order completion → inventory update → notification | Idea, high priority on the roadmap; needs inventory |
| Guest ordering and delivery platforms | Deferred by decision |
