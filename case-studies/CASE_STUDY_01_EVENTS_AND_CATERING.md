# Case Study 01 — Events and Catering in the Same System as Sales

| | |
|---|---|
| **Competencies shown** | Product positioning, scope definition, domain decisions, increment planning, status reporting |
| **Status** | Built (API and web app); next increments are on the roadmap |
| **Provenance** | Reconstructed from the event module design document (11 numbered design decisions), ADR-0010 and ADR-0026, the events roadmap, the manual checklist and the code. The module's foundation predates the current repositories; this study covers its design decisions and later increments |

## Business problem

Restaurants that also host weddings, banquets and corporate events plan them outside
their POS: menus and portion counts in spreadsheets, quotes in documents, deposits by bank
transfer, and staff arranged in a messenger. The quote is not tied to recipe costs, so
nobody checks afterwards whether the event made money.

## Product objective

Let an event coordinator go from enquiry to settlement inside the restaurant's own
system, reusing the catalogue, recipes, purchase prices, staff and sales documents that
the restaurant already maintains for everyday service.

**Business hypothesis (not yet validated):** this combination is the product's main
differentiator.

## Requirements

| Type | Requirement |
|---|---|
| Functional | Event with lifecycle; menu in portions from catalogue or recipe; templates; cakes, bar and equipment; schedule; staffing; floor plan; kitchen, purchasing and banquet event order (BEO) reports; cost estimate with margin; versioned client offer; deposit; profitability |
| Non-functional | All calculations on the backend; confirmed quantities frozen; client access without accounts; permission pair (access/modify) plus a licence module |
| Legal | Deposit terms accepted with one click, recorded with IP address and time; payment through the restaurant's own payment account |

## Scope

| Included | Excluded (and why) |
|---|---|
| Planning, logistics, documents, costing, offer, deposit, profitability | **Inventory:** the system has no inventory context, so actual consumption is entered by hand (design decision 11) |
| Staff assignment that writes event shifts into the schedule | **Industry norms for bar and linen:** per-guest rates are set manually, with no built-in taxonomy (decision 10) |
| PDF/XLS exports generated in the browser | **Server-side PDF for event reports:** the frontend already renders them (decision 6) |
| Client portal through one-time links | **Client accounts:** a token link is the lowest barrier for the client (decision 9) |

## Product and technical decisions

| Decision | Alternatives and reasoning |
|---|---|
| Quantities in **portions** per dish | That is how kitchens and clients plan (decision 1) |
| A recipe is broken into ingredients only when a recipe is actually linked; a "produced in-house" flag is ignored | The real link decides, not a declaration, which avoids silent gaps (decision 2) |
| **Backend computes** all reports and the cost estimate; saving creates an immutable estimate version; the UI sends only the margin and manual prices | One source of truth; auditability (decision 3) |
| Portion count vs. guest count mismatch is a **soft warning**, not a block | Coordinators legitimately plan more or fewer portions (decision 4) |
| Waste factor at event level, overridable per product and per bar or equipment item | Per-recipe-ingredient waste was considered and rejected (decision 5) |
| **Ingredient snapshot** frozen once the event leaves Draft | A confirmed event must not change when someone edits a recipe later (decision 7) |
| The event client is a **Customer** (private person or company); a Contractor is only a supplier | One client model for private and corporate offers (ADR-0010) |
| Event reads venue and staff data **through the owners' contracts**; staffing writes event shifts through the Staff contract in the Event transaction | Keeps module boundaries; one source of event shifts (ADR-0026) |

## Implementation approach

- A separate bounded context (Event) with 65 command and 22 query handlers. It depends on
  Order, Product, Place, Staff and Core only through their contracts, and no context
  depends on Event, so the dependency graph stays acyclic.
- The web app has an events feature (calendar, tabs per area) and two public, no-login
  pages for the offer and the deposit.
- Later increments include recipe names in reports and the event version sent with every
  change (optimistic concurrency: a save based on stale data is rejected). Staff work
  periods assigned to an event now become shifts in the schedule.

## Agentic engineering

The Event context follows the same layout as every other context (ADR-0001): each
command and query has its own handler, and other contexts are reached only through their
contracts. Agents extend the module by copying these reference patterns. Each later
increment went through the standard
[AI development workflow](../agentic-engineering/AI_DEVELOPMENT_WORKFLOW.md): a backlog
item with a stated need and "Done when" conditions, a test that reproduces the problem
first, and an independent review for risky changes.

## Acceptance criteria (examples)

- The menu is read-only from Completed onward: completed and cancelled events refuse any
  change to dishes with a specific error code. Extending the same lock to settled events
  is planned.
- Purchasing quantities include the waste factor; dishes without ingredients are listed
  separately.
- The client sees the offer without the margin; acceptance confirms the event.
- Status flow: Draft → Confirmed → In progress → Completed → Settled. Cancelled is
  possible from Draft, Confirmed or In progress. The domain model enforces the same
  transitions.

See [user stories US-05 to US-07](../requirements/USER_STORIES_AND_ACCEPTANCE_CRITERIA.md#events).

## Quality verification

- End-to-end specs for dishes, cost estimate, purchasing report, profitability, offer,
  deposit, menu templates, calendar, bar package, floor plan and staffing.
- Backend tests for deposits, including payment retry.
- Manual checklist section "Events": nearly half of its cases point to an automated test
  (e2e, unit or integration).

## Current status

| Item | Status |
|---|---|
| Module | Built (API and web app) |
| Offer section | Built; manual acceptance open |
| Deposit payment | Built; PayU sandbox acceptance open |
| Next increments | **Ideas** on the roadmap: readiness dashboard and change management (High); resource conflicts, "event in progress" mode, organiser portal, seating (Medium). Each needs rules, roles and read contracts; a new direction goes through an ADR |

## Lessons learned

*Supported by the documents:*

- Freezing quantities at confirmation (decision 7) was needed to make profitability
  meaningful: without it, editing a recipe would rewrite the history of past events.
- Writing the exclusions down (no inventory, manual rates) keeps the sales message
  accurate: profitability compares planned use with *manually entered* actual use.

*Retrospective recommendation:* before building the High-priority roadmap items, validate
with pilot venues which pain is bigger, readiness tracking or change management.

*Roadmap principle:* the basic flow works without AI; any future assistant only explains
and suggests.
