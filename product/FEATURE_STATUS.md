# Feature Inventory and Status

| | |
|---|---|
| **Status** | Snapshot as of 2026-12-10 |
| **Provenance** | The **implementation status** and **dependencies** columns come from the architecture document, the backlog and the code structure. The **priority** column restates priorities recorded in the backlog and roadmap. The **user need** and **expected business value** columns are my reconstruction for this showcase; they were not recorded in this form before implementation |

**Status:** Built · Built, acceptance open · Partial · In progress · Planned · Deferred · Idea.
**Priority:** as recorded in the backlog or roadmap. *Launch condition* = must be done before the first sale.
"Done" means implemented and tested in the development environment; nothing is in commercial production.

## Core operations

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-01 | Floor sales (terminal) | Waiter serves tables quickly, even without internet | Revenue capture does not depend on the venue's connection | Built, hardware acceptance and production build open | Launch condition | Terminal hardware; fiscal printers; F-03 |
| F-02 | Browser POS | Sell without a terminal (counter, small venues) | Lower entry cost; same pricing rules as the terminal | Built (no fiscal device) | — | F-03 |
| F-03 | Server-side pricing and discounts | Owner controls prices and discounts; cashier cannot override them | Prevents revenue leakage and manipulated prices | Built | — | Catalogue (F-05) |
| F-04 | Receipts, invoices, corrections | Legally valid sales documents | Legal compliance; trust | Built | — | F-11 for business invoices |
| F-05 | Catalogue: products, variants, sizes, price lists, bulk prices | Maintain one menu across channels | One source of truth for sales and costing | Partial: size prices for pizza only; portion and terminal variants planned | — | — |
| F-06 | Recipes and portion cost | Chef knows portion cost before pricing | Margin control | Partial: one-recipe model and purchase-price costing planned | — | F-05 |
| F-07 | Venues, rooms, tables, POS devices, printers | Configure the venue once | Faster onboarding | Built | — | — |
| F-08 | Users, groups, permissions | Each person sees and changes only what they should | Security, accountability | Built | — | — |
| F-09 | Reports and exports (sales, daily, PDF/XLS) | Owner sees the day and the period | Decision support | Built | — | Report read model fed by sales events |
| F-10 | JPK_FA tax export | Accountant receives the statutory file | Legal compliance | Partial: implemented, remaining acceptance open | High (data correctness) | F-04 |
| F-11 | KSeF e-invoicing for restaurants | Issue mandatory structured invoices | Without it no invoices to business buyers; blocks sales | In progress | Launch condition | KSeF test environment and certificates |
| F-12 | Invoice for a fiscal receipt in KSeF | Business buyer at the table gets an invoice | Legal compliance for B2B sales on fiscal printers | Planned | Launch condition (after F-11) | F-11 |

## Events and catering

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-20 | Event planning (lifecycle, schedule, menus, templates, cakes, bar, equipment, staffing, floor plan) | Coordinator prepares an event in one place | Main differentiator (hypothesis) | Built, acceptance open | — | F-05, F-06, F-30 |
| F-21 | Kitchen, purchasing and BEO reports | Kitchen and purchasing get exact quantities | Less waste, fewer mistakes | Built | — | F-06 |
| F-22 | Cost estimate and profitability (planned vs. actual) | Owner knows whether an event paid off | Margin control on high-value sales | Built | — | F-04, F-06 |
| F-23 | Client offer with versions and acceptance | Client reviews and accepts online | Faster close, fewer disputes | Built, acceptance open | — | F-20 |
| F-24 | Online deposit (PayU) | Client pays a deposit by link | Reduces no-shows; cash flow | Built; sandbox acceptance waiting for credentials | — | Restaurant's own PayU account |
| F-25 | Readiness dashboard; change management with team confirmations | Nothing is forgotten before the event; changes reach everyone | Reliability of delivery | Idea | High (roadmap) | F-20 |
| F-26 | Resource conflicts; "event in progress" mode; organiser portal; guest seating | Avoid double-booking; run the event live | Operational quality | Idea | Medium (roadmap) | F-20, F-30 |

## Staff

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-30 | Employees, schedule with generator and templates, leave, today's staff, hours report | Manager plans shifts without a separate tool | Fewer tools; payroll input | Built | — | — |
| F-31 | Event staffing written into the schedule | Event shifts appear in the normal schedule | No double planning | Built | — | F-20, F-30 |
| F-32 | Staff self-service login to own schedule | Employees check their own shifts | Fewer questions to the manager | Idea | Low | F-30 |

## Commercial platform (provider side)

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-40 | Tenant provisioning (database per client) | Operator creates a client without manual database work | Scalable onboarding | Built (control plane and provisioner) | — | — |
| F-41 | Plans, packages and entitlements | Sell plans | Revenue model | Built | — | — |
| F-42 | Signed licences enforced locally by the API | Client keeps working when the back office is down | Business continuity; enforcement of what was sold | Built | — | F-41 |
| F-43 | Trial request and approval | Prospect tries the product for a month | Acquisition | Built; changes required before the public trial | Launch condition | Website; CRM account |
| F-44 | Self-service purchase, renewal and plan change | Client pays without contacting the provider | Revenue without manual work | Partial (in progress) | Launch condition | PayU; billing model confirmation |
| F-45 | Subscription invoicing to KSeF (provider's own invoices) | Provider issues its own invoices | Legal compliance | Built against the KSeF test environment; acceptance waiting for a test certificate | — | KSeF certificate |
| F-46 | Legal documents, acceptance evidence, marketing consent | Provable acceptance of terms | Legal compliance | Built, acceptance open | Launch condition (compliance readiness) | — |
| F-47 | Strong operator authentication | Operators sign in securely | Protects the provider's administration | Planned | Launch condition | Identity provider |
| F-48 | Data retention and deletion | Personal data removed on schedule | GDPR compliance | Built (rules in ADR-0039); trial-specific changes planned | Launch condition | — |

## Deferred and future

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-50 | Guest QR menu and online ordering | Guests order from their phone | New sales channel | Deferred by decision | Deferred (no date) | Separate ordering product |
| F-51 | Delivery platforms | Receive aggregator orders on the terminal | Market parity | Deferred; dormant one-way menu export | Deferred | Partner access from platforms |
| F-52 | Order completion → inventory update → notification | Stock follows sales | Inventory accuracy | Planned | High (roadmap) | Inventory (not built) |
| F-53 | Supplier offers and purchase orders; goods receipt and complaints | Buy cheaper, track deliveries | Cost reduction | Idea | Medium | Inventory |
| F-54 | Support centre; idea rewards programme | Faster support; product feedback loop | Retention | Idea | Medium / Low | — |
| F-55 | MFA (TOTP) for restaurant users | Stronger account security | Security | Idea | Low | — |
| F-56 | In-app AI assistant | Wizards and automation | Productivity | Idea; needs its own decision | Low | Model provider choice |
