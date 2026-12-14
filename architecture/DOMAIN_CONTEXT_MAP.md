# Domain Context Map

| | |
|---|---|
| **Status** | Current implementation as of 2026-12-14 |
| **Provenance** | From the context map decision (ADR-0008), the architecture document's dependency table and the code structure. The handler counts were taken from the code |

## Restaurant API — nine bounded contexts

| Context | Owns | Command / query handlers | Event-sourced aggregates |
|---|---|---|---|
| **Order** | Orders, receipts, invoices, corrections, KSeF (Poland's national e-invoicing system) connection | 28 / 18 | Order, Receipt, Invoice, Correction |
| **Product** | Products, recipes, menus, price lists, sizes, units | 62 / 44 | — |
| **Place** | Venues, rooms, tables, POS stations, devices, printers, fiscal devices, delivery zones | 55 / 31 | — |
| **Event** | Events, offers, deposits, cost estimates, menu templates, attractions | 65 / 22 | — |
| **Staff** | Employees, leave, schedule plans and templates | 20 / 12 | Schedule plan |
| **User** | Accounts, authentication, permissions, groups | 22 / 10 | — |
| **Discount** | Discount catalogue and line discount policy | 3 / 2 | — |
| **Report** | Its own reporting read model and exports | 6 / 18 | — (fed by integration events) |
| **Core** | Reference dictionaries, contractors, customers, company lookup, settings | 33 / 37 | — |

Handlers are counted by their location in the code (commands vs. queries). With one
shared command handler outside the contexts, the API has 295 command and 194 query
handlers.

## Dependency directions

Arrows point from the context that uses a contract to the context that publishes it.
Directions are acyclic, and a tool (Deptrac) blocks any push that breaks them.

```mermaid
flowchart LR
    Event --> Order
    Event --> Product
    Event --> Place
    Event --> Staff
    Report --> Order
    Report --> Product
    Report --> Place
    Report --> User
    Report --> Discount
    Place --> Product
    Place --> Order
    Product --> Order
    User --> Place
    User --> Order
    Discount --> Order
    Event --> Core
    Report --> Core
    Place --> Core
    Product --> Core
    Order --> Core
    User --> Core
    Discount --> Core
```

**Order depends only on Core.** Order publishes ports (price, options, catalogue version,
discount policy, cashier), and the data owners (Product, Place, User, Discount) implement
them. So the sales core never depends on the catalogue, the venue or the user modules.
This is dependency inversion at the module level.

**Report owns its read model.** It receives integration events from the other contexts'
contracts and keeps its own tables, which can be rebuilt by a command. Reports and the
JPK_FA tax export (the Polish standard audit file of invoices, supplied to the tax office
on request) never run SQL against other contexts' tables (ADR-0028).

## Collaboration rules

- Contexts do not subscribe to each other's domain events. An event feeds the projections
  of its own context. The only exception is integration events published in a context's
  contract for the Report read model.
- References across contexts use IDs only, with no ORM associations.
- A context runs SQL only against its own tables, and an architecture test enforces this.
- Event and Staff: staff assigned to an event become event shifts in the schedule. They
  are written through Staff's contract inside the Event transaction (ADR-0026).

## B2B operator panel — four contexts

| Context | Owns | Event-sourced |
|---|---|---|
| **Client** | Client accounts, client users, entitlements, trials, provisioning state, renewal reminders | Client account, client entitlement (personal data in events encrypted per person) |
| **License** (code name) | Licence package and plan catalogue, plan changes | — |
| **Order** | Licence orders, checkout, PayU notifications, subscription invoices, KSeF submission, bank transfers, billing incidents | — |
| **Legal** | Legal document versions, publication, change notices, acceptance evidence, consent withdrawal | — |
