# Feature Inventory and Status

| | |
|---|---|
| **Status** | As of 2026-12-14 |
| **Provenance** | Status and dependencies come from the architecture document, backlog and code; priority restates the backlog and roadmap. User need and business value are my reconstruction for this showcase |

**Status:** Built · Built, acceptance open · Partial · In progress · Planned · Deferred · Idea, as defined in the [PRD legend](PRODUCT_REQUIREMENTS_DOCUMENT.md).
**Priority:** as recorded in the backlog or roadmap. *Launch condition* = must be done before the first sale.
**Built** means implemented and covered by automated tests in the development environment.

## Core operations

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-01 | Floor sales (terminal) | Waiter serves tables quickly, even without internet | Revenue capture does not depend on the venue's connection | Built, hardware acceptance and production build open | Launch condition | Terminal hardware; fiscal printers; F-03 |
| F-02 | Browser POS | Sell without a terminal (counter, small venues) | Lower entry cost; same pricing rules as the terminal | Built (no fiscal device; a business buyer gets an invoice instead of a receipt, ADR-0050) | — | F-03 |
| F-03 | Server-side pricing and discounts | Owner controls prices and discounts; cashier cannot override them | Prevents revenue leakage and manipulated prices | Partial: discount granting on the terminal planned with the terminal release | — | Catalogue (F-05) |
| F-04 | Receipts, invoices, corrections | Legally valid sales documents | Legal compliance; trust | Built | — | F-11 for business invoices |
| F-05 | Catalogue: products, variants, sizes, price lists, bulk prices | Maintain one menu across channels | One source of truth for sales and costing | Partial: size prices for pizza only; portion and terminal variants planned | — | — |
| F-06 | Recipes and portion cost | Chef knows portion cost before pricing | Margin control | Partial: one recipe per product with yield and size lines built; costing from purchase prices planned | — | F-05 |
| F-07 | Venues, rooms, tables, POS devices, printers | Configure the venue once | Faster onboarding | Built | — | — |
| F-08 | Users, groups, permissions | Each person sees and changes only what they should | Security, accountability | Built | — | — |
| F-09 | Reports and exports (sales, daily, PDF/XLS) | Owner sees the day and the period | Decision support | Built | — | Report read model fed by sales events |
| F-10 | JPK_FA tax export (the Polish standard audit file of invoices) | Accountant receives the statutory file | Legal compliance | Built, acceptance open | Medium (data correctness) | F-04 |
| F-11 | KSeF (Poland's national e-invoicing system) for restaurants | Issue mandatory structured invoices | Without it no invoices to business buyers; blocks sales | In progress | Launch condition | KSeF test environment and certificates |
| F-12 | Invoice for a fiscal receipt in KSeF | Business buyer at the table gets an invoice | Legal compliance for B2B sales on fiscal printers | Planned | Launch condition (after F-11) | F-11 |

## Events and catering

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-20 | Event planning (lifecycle, schedule, menus, templates, cakes, bar, equipment, staffing, floor plan) | Coordinator prepares an event in one place | Main differentiator (hypothesis) | Built, acceptance open | — | F-05, F-06, F-30 |
| F-21 | Kitchen, purchasing and banquet event order (BEO) reports | Kitchen and purchasing get exact quantities | Less waste, fewer mistakes | Built | — | F-06 |
| F-22 | Cost estimate and profitability (planned vs. actual) | Owner knows whether an event paid off | Margin control on high-value sales | Built | — | F-04, F-06 |
| F-23 | Client offer with versions and acceptance | Client reviews and accepts online | Faster close, fewer disputes | Built, acceptance open | — | F-20 |
| F-24 | Online deposit (PayU) | Client pays a deposit by link | Reduces no-shows; cash flow | Built, acceptance open (PayU sandbox) | — | Restaurant's own PayU account |
| F-25 | Event readiness dashboard (gaps, owners, deadlines); change management with team confirmations | Nothing is forgotten before the event; changes reach everyone | Reliability of delivery | Idea | High (roadmap) | F-20 |
| F-26 | Resource conflicts; "event in progress" mode; organiser portal; guest seating | Avoid double-booking; run the event live | Operational quality | Idea | Medium (roadmap) | F-20, F-30 |

## Staff

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-30 | Employees, schedule with generator and templates, leave, today's staff, hours report | Manager plans shifts without a separate tool | Fewer tools; payroll input | Built | — | — |
| F-31 | Event staffing written into the schedule | Event shifts appear in the normal schedule | No double planning | Built | — | F-20, F-30 |
| F-32 | Staff login to view their own schedule (separate from the mobile-app idea) | Employees check their own shifts | Fewer questions to the manager | Idea | Low | F-30 |

## Commercial platform (provider side)

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-40 | Tenant provisioning (database per client) | Operator creates a client without manual database work | Scalable onboarding | Built (control plane and provisioner) | — | — |
| F-41 | Plans, packages and entitlements | Sell plans | Revenue model | Built | — | — |
| F-42 | Signed licences enforced locally by the API | Client keeps working when the back office is down | Business continuity; enforcement of what was sold | Built | — | F-41 |
| F-43 | Trial request and approval | Prospect tries the product for a month | Acquisition | Built, with a fixed Trial package and operator approval; automatic start of confirmed requests planned before the public trial | Launch condition | Website; CRM account |
| F-44 | Self-service purchase, renewal and plan change | Client pays without contacting the provider | Revenue without manual work | In progress | Launch condition | PayU; billing model confirmation |
| F-45 | Subscription invoicing to KSeF (provider's own invoices) | Provider issues its own invoices | Legal compliance | Built, acceptance open (KSeF test certificate) | — | KSeF certificate |
| F-46 | Legal documents, acceptance evidence, marketing consent | Provable acceptance of terms | Legal compliance | Built, acceptance open | Launch condition (compliance readiness) | — |
| F-47 | Strong operator authentication | Operators sign in securely | Protects the provider's administration | Planned | Launch condition | Identity provider |
| F-48 | Data retention and deletion | Personal data removed on schedule | GDPR compliance | Built (ADR-0039): retention, warnings and automatic deletion of trial-only clients; administrator-ordered deletion and deletion holds need the hardware-key confirmation that arrives with strong operator sign-in (F-47) | Launch condition | F-47 (hardware-key confirmation of deletion) |

## Deferred and future

| ID | Business area | User need | Expected business value | Implementation status | Priority | Dependencies |
|---|---|---|---|---|---|---|
| F-50 | Guest QR menu and online ordering | Guests order from their phone | New sales channel | Deferred by decision | Deferred (no date) | Separate ordering product |
| F-51 | Delivery platforms | Receive aggregator orders on the terminal | Market parity | Deferred; dormant one-way menu export | Deferred | Partner access from platforms |
| F-52 | Order completion → inventory update → notification | Stock follows sales | Inventory accuracy | Idea | High (roadmap) | Inventory |
| F-53 | Supplier offers and purchase orders; goods receipt and complaints | Buy cheaper, track deliveries | Cost reduction | Idea | Medium | Inventory |
| F-54 | Support centre; rewards for product ideas | Faster support; product feedback loop | Retention | Idea | Medium / Low | — |
| F-55 | MFA (TOTP) for restaurant users | Stronger account security | Security | Idea | Low | — |
| F-56 | In-app AI assistant | Wizards and automation | Productivity | Idea; needs its own decision | Low | Model provider choice |
