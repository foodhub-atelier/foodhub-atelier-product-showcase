# User Stories and Acceptance Criteria

| | |
|---|---|
| **Status** | Reconstructed specification, 2026-12-10 |
| **Provenance** | The product's working acceptance artefact is a manual checklist of 2,162 cases, written as short "action → expected result" lines, with links to automated tests where they exist. The stories below were rewritten for this showcase in user-story and Given/When/Then form from those cases and from the decision records. They are a representative selection, not the full set |

Each story ends with the evidence that would accept it: a test type, a checklist section,
or both.

---

## Sales

### US-01 — Sell at a table without internet

**As a** waiter **I want** to keep taking orders and closing bills when the venue's internet
drops **so that** service does not stop.

| # | Given | When | Then |
|---|---|---|---|
| 1 | The terminal is paired and I am logged in by PIN | The connection drops and I add items to a table's bill | The items appear on the bill immediately, and the operations wait in the local queue |
| 2 | Operations are queued | The connection returns | The queue is sent in order, one operation at a time, and the server holds the same bill |
| 3 | An operation was sent but the response was lost | It is sent again with the same ID | No duplicate line, document or document number is created |
| 4 | Prices changed while the terminal was offline | A line priced from the old menu is synchronised | The server rejects it with a specific error code, and the terminal reloads the menu |

Evidence: terminal sync queue and processor unit tests; API idempotency tests; checklist
"POS terminal". **Open:** acceptance on reference devices. **Open before launch:** handling of
a line rejected in case 4 (cashier notification and reconciliation); recorded in the
backlog.

### US-02 — Two waiters, one table

**As a** waiter **I want** the system to resolve the case where a colleague opens the
same table on another terminal **so that** the table never has two bills.

| # | Given | When | Then |
|---|---|---|---|
| 1 | Terminals A and B both start a bill for table 5 | Both synchronise | The server keeps one occupant; the terminal that lost moves its pending lines to the winning bill and drops its empty order |
| 2 | Terminal B has the table open | Terminal A changes the bill | B receives a refresh signal and reloads the bill |

Evidence: table occupancy tests (API); real-time signal tests.

### US-03 — Prices cannot be manipulated

**As an** owner **I want** prices and discounts decided by the server **so that** a
cashier or a modified client cannot sell below my price list.

| # | Given | When | Then |
|---|---|---|---|
| 1 | A client sends a line with a price different from the price list | The line is added | The API rejects it (price mismatch) |
| 2 | A cashier without the "grant discounts" permission | Applies a discount | The API refuses it (403) |
| 3 | A user with the permission | Applies a catalogue discount | The discount is applied once per line, and the grantor is recorded |

Evidence: price proof and line discount tests; discount authorisation tests (ADR-0029).

## Recipes and catalogue

### US-04 — Know the portion cost before pricing

**As a** chef **I want** to see the cost of a portion from its recipe **so that** I can
set a price with a known margin.

| # | Given | When | Then |
|---|---|---|---|
| 1 | A product with a recipe whose ingredients have purchase prices | I open the recipe | I see the net cost per portion, computed from the current purchase prices |
| 2 | A product has size variants | I open the recipe | Each variant has its own lines and cost |

**Planned** (ADR-0053): both criteria describe the target behaviour. Recipes exist
today; the one-recipe model and costing from purchase prices are in the backlog.

## Events

### US-05 — Prepare an event quote

**As an** event coordinator **I want** to build a menu for the expected number of guests
and get a cost estimate **so that** I can quote the client quickly and safely.

| # | Given | When | Then |
|---|---|---|---|
| 1 | A draft event with guests and dishes from recipes | I open the purchasing report | Ingredient quantities include the event's waste factor |
| 2 | Same event | I open the cost estimate | It shows the purchase cost, the margin, and net, VAT and gross totals |
| 3 | I saved a menu as a template | I create a new event from the template | The dishes are copied |

Evidence: e2e tests for cost estimate, purchasing report and menu templates (web app).

### US-06 — Client accepts an offer and pays a deposit

**As an** event client **I want** to review the offer and pay the deposit online without
creating an account **so that** I can confirm the booking in minutes.

| # | Given | When | Then |
|---|---|---|---|
| 1 | The coordinator sent an offer version | I open the link | I see the programme, prices and terms, but never the restaurant's margin |
| 2 | I accept the offer | — | The event becomes Confirmed |
| 3 | A deposit request was sent | I accept the terms and pay | Payment goes to the restaurant's own PayU point; a repeated payment attempt is supported |

Evidence: e2e tests for event offer and deposit; deposit controller and payment retry
tests. **Open:** owner's manual acceptance of the offer section; PayU sandbox acceptance.

### US-07 — Lock an event once it is completed

**As an** owner **I want** a completed or cancelled event's menu to be read-only **so
that** profitability reports stay trustworthy.

| # | Given | When | Then |
|---|---|---|---|
| 1 | An event is Completed or Cancelled | Anyone tries to add, edit, remove or reorder dishes | The API refuses with a specific error code, and the UI disables the actions |
| 2 | An event is Settled | Dishes are edited | Editing is allowed |

Evidence: e2e "event dishes"; API tests.

## Access

### US-08 — Lost password without account enumeration

**As a** user **I want** to reset my password safely **so that** nobody can find out
which e-mail addresses have accounts.

| # | Given | When | Then |
|---|---|---|---|
| 1 | Any e-mail address | I request a reset | The response is the same whether or not the account exists |
| 2 | I reset my password | — | All my sessions on every device end |
| 3 | Many requests from one source | — | The endpoint is rate-limited |

Evidence: authentication and session tests.

## Provider side

### US-09 — Licence keeps working when the back office is down

**As a** restaurant owner **I want** my system to keep working when the provider's panel
is unavailable **so that** a problem on the provider's side does not stop my sales.

| # | Given | When | Then |
|---|---|---|---|
| 1 | A valid signed licence is stored in the API | The operator panel is down | Every request is authorised against the stored licence |
| 2 | The licence ended yesterday | I try to save a change | Writing is blocked; reading and export still work for 30 days |
| 3 | A licence snapshot with an older revision arrives | — | It is ignored |

Evidence: licence enforcement and limit lock tests; checklist section "Licences",
accepted for the panel, API and web app (two terminal cases remain open).

### US-10 — Trial to working tenant

**As an** operator **I want** to approve a trial request and have the tenant created
automatically **so that** onboarding needs no manual database work.

| # | Given | When | Then |
|---|---|---|---|
| 1 | A trial request from the website | I approve it | A provisioning order creates the tenant's database and role, and the first manager gets an invitation valid for 72 hours |

Evidence: provisioning and client lifecycle tests (panel); checklist "B2B clients".
**Planned:** trial rules change before the public trial opens.
