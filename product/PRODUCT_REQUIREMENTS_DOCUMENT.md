# Product Requirements Document — FoodHub Atelier

*FoodHub Atelier is a working name.*

| | |
|---|---|
| **Document status** | Reconstructed specification, version 1.1, as of 2026-12-14 |
| **Provenance** | Consolidated in English from the product's private repositories: product README, architecture document, architecture decision records (ADRs), backlog, roadmap, business documents and the manual acceptance checklist, all originally in Polish |
| **Product owner** | Author of this repository |

**Status legend** used in this document:

| Label | Meaning |
|---|---|
| **Built** | Implemented in API and user interface, covered by automated tests |
| **Built, acceptance open** | Implemented; manual acceptance or hardware testing not completed |
| **Partial** | Some of the requirement is implemented; the remaining part is named |
| **In progress** | Implementation under way; part of the launch plan |
| **Planned** | Decided and in the backlog, not implemented |
| **Deferred** | Out of the MVP by decision; code may exist but is dormant |
| **Idea** | On the roadmap as a concept; no decision to build |
| **Proposed** | Written for this PRD as a recommendation; not a recorded decision |

---

## 1. Executive summary

FoodHub Atelier is a subscription system for restaurants that brings floor sales, menu
and recipe costing, events and catering, staff scheduling and reporting into one
product. Each restaurant gets its own isolated database. An Android terminal keeps
selling when the internet connection drops.

Its intended differentiator is **events and catering in the same system as the point of
sale**. The kitchen costs a portion on the same products the waiter sells, and an event
quote uses the same menu and recipes. This positioning is a hypothesis to
be validated with pilot venues.

The product is functionally broad: nine backend domain areas, a web app with more than
fifteen modules, an Android terminal and an operator panel. The launch
conditions are listed in §18.

## 2. Product vision

> **Everyday restaurant operations and exceptional events, organised in one place.**

A restaurant should not need five tools that each know one part of the business. One
product should let the owner see one consistent picture of the day: what was sold, what
it cost to make, who worked and which events are coming.

## 3. Business context

- **Market.** Restaurants and bars in Poland. Subscription POS systems are an established
  category, so the product has to differentiate on scope rather than on price.
- **Regulation shapes scope.** Polish structured e-invoicing (KSeF) is mandatory for
  invoices to business buyers in 2026, and the remaining transitional exemptions expire on
  1 January 2027. Fiscal printers are required for sales to consumers, and the JPK_FA
  file (the Polish standard audit file of invoices) must be supplied when the tax office
  requests it.
- **Positioning hypothesis.** Venues that also run catering and events gain the most from
  one system that connects sales, recipes and event planning.

## 4. Problem statement

Restaurants run on disconnected tools: a POS, recipe notebooks, quote spreadsheets, an
event calendar and staff schedules arranged in a messenger. Each tool knows one part of
the venue, so staff re-key data between them. The consequences:

1. Portion cost and selling price drift apart, because recipes are kept away from the menu
   and price lists.
2. Event quotes are built by hand and are not reconciled with what was actually used and
   sold.
3. Schedules are made without the people and events the rest of the system knows about.
4. The owner sees the day only after consolidating several sources.
5. A connection outage at the venue can stop sales when the POS depends on the server.

## 5. Target users

Personas are **assumptions derived from the product's documented roles and flows**, not
research findings.

| Persona | Primary job | Key needs | Main surface |
|---|---|---|---|
| **Owner** | Run a profitable venue | One view of sales and costs; control over prices, discounts and access | Web app, reports |
| **Manager** | Run the day | Staff schedule, leave, who is working today, POS and printer set-up | Web app |
| **Chef** | Control food cost | Recipes, portion cost, kitchen reports for events | Web app |
| **Event coordinator** | Sell and deliver events | Calendar, menu templates, cost estimate, client offer, deposit, kitchen and purchasing reports | Web app (sends client portal links) |
| **Waiter / cashier** | Serve tables fast | Tables, bills, modifiers, payment, receipt or invoice, offline operation | Android terminal |
| **Event client** | Agree and pay for an event | Review the offer, accept it, pay the deposit without creating an account | Tokenised web links |
| **Provider operator** | Sell, provision and bill the service | Client accounts, plans, trials, licences, invoices, legal documents | B2B operator panel |

## 6. Objectives

### 6.1 Business objectives

| ID | Objective | Status |
|---|---|---|
| BO-1 | Sell the product as a monthly subscription per location, with a free first month | Pricing model defined |
| BO-2 | Keep the cost of serving many clients flat: one application release for all tenants, not one instance per client | Decided (ADR-0004) |
| BO-3 | Start selling only when legal obligations are met (fiscalisation, KSeF, JPK_FA, personal-data retention) | Launch conditions defined; KSeF in progress |
| BO-4 | Enter through the events-and-catering niche rather than compete on POS price | Positioning hypothesis; needs validation |

### 6.2 Product objectives

| ID | Objective |
|---|---|
| PO-1 | One shared catalogue (products, recipes, prices) behind sales, costing and events |
| PO-2 | Sales continue through typical connection outages (minutes to a few hours) |
| PO-3 | Each restaurant's data is isolated and can be exported and deleted on request |
| PO-4 | The server, not the client, decides prices and discounts |
| PO-5 | A tenant keeps working when the provider's back office is down |
| PO-6 | Every screen and endpoint enforces permissions |

## 7. Scope

### 7.1 In scope (MVP)

- **Sales:** Android terminal and browser POS; receipts, invoices and corrections.
- **Catalogue:** products, variants, price lists and discounts.
- **Recipes** and portion cost.
- **Events and catering:** client offer and deposit.
- **Staff:** schedules, leave and hours.
- **Reports and exports,** including JPK_FA.
- **Venue set-up:** rooms, tables, POS devices and printers.
- **Access:** users, groups and permissions.
- **Subscription, trial and licensing** through the operator panel.

### 7.2 Out of scope (by decision)

| Item | Decision |
|---|---|
| Guest QR menu and online ordering | Deferred out of the MVP (ADR-0030); API code dormant, screens hidden, no plan sells it |
| Delivery platforms (aggregators) | Deferred with the above; one-way menu export exists but is dormant |
| Offline web app | Only the terminal works offline. The web app needs a connection by design |
| In-product AI assistant | Idea only; requires a separate decision |

### 7.3 Later releases

Features beyond the MVP are kept on the
[roadmap](ROADMAP_AND_BACKLOG.md#roadmap-undecided-features). A topic moves into the
backlog only when a decision to build it is made.

## 8. Functional requirements (summary)

The full catalogue, with status and evidence per requirement, is in
[FUNCTIONAL_REQUIREMENTS.md](../requirements/FUNCTIONAL_REQUIREMENTS.md).

| Area | Requirement summary | Status |
|---|---|---|
| FR-SAL | Open table bills, add items with variants and modifiers, take payment, issue receipt or invoice, correct documents | Built, PayU acceptance open; invoice for a fiscal receipt planned (after KSeF) |
| FR-POS | Pair a device to a venue, log in by PIN, queue every operation offline, print kitchen and bar tickets, fiscalise on Novitus and Posnet printers (Polish fiscal printer brands) | Built, hardware acceptance open |
| FR-PRC | Server-side price and discount calculation for every sale line; discounts only from the catalogue, granted by a permitted user | Partial: discount granting on the terminal planned with the terminal release |
| FR-CAT | Products, raw materials and semi-finished goods; variants and sizes; price lists; bulk price change | Partial: size prices for pizza only; portion variants and terminal variants planned |
| FR-RCP | One recipe per product with yield and size lines; cost from purchase price | Partial: one recipe per product with yield and size lines built; costing from purchase prices planned (ADR-0053) |
| FR-EVT | Event lifecycle, menus and templates, kitchen and purchasing reports, cost estimate, client offer, deposit via PayU, profitability | Built, acceptance open |
| FR-STF | Employee records, schedule with generator and templates, leave requests, today's staff, hours report | Built |
| FR-RPT | Sales reports by channel, discount and attribute; daily report; PDF/XLS; JPK_FA | Built, acceptance open (JPK_FA) |
| FR-ACC | Password login with rotating refresh sessions, PIN on terminal, groups and section-level permissions; interface language per account | Built; interface language per account partial (remaining web-app modules in progress) |
| FR-KSF | Structured e-invoices in KSeF for restaurant sales | In progress |
| FR-SUB | Plans, trial request and approval, provisioning, signed licences, self-service purchase and renewal | Partial: self-service purchase in progress |
| FR-LEG | Legal documents published by the operator, acceptance evidence, marketing consent | Built, acceptance open; hardware-key confirmation of publication arrives with strong operator sign-in |

## 9. Non-functional requirements (summary)

Full list: [NON_FUNCTIONAL_REQUIREMENTS.md](../requirements/NON_FUNCTIONAL_REQUIREMENTS.md).

| Quality | Requirement |
|---|---|
| Availability of sales | Terminal sells through outages of minutes to a few hours (documented service level); longer outages are an accepted risk |
| Business continuity | Licence verified locally from a signed token; provider panel outage does not stop sales |
| Data isolation | One PostgreSQL database and database role per tenant; tenant chosen from the exact request host |
| Consistency | Each command runs in one transaction with its projections and outbox entries; optimistic concurrency returns 409 |
| Idempotency | Terminal-generated IDs; repeating an operation creates no duplicate document or number |
| Security | Permission on every route; JWT with rotating refresh sessions and an absolute lifetime; Argon2id passwords; rate limits on authentication; all sessions revoked on password or PIN change |
| Privacy | Personal data retention rules (ADR-0039); no PII or secrets in logs |
| Compatibility | API contract version header; current and previous terminal and panel releases supported |
| Maintainability | Static analysis at PHPStan level 9 of 10, enforced architecture boundaries, size limits per file |
| Observability | Central logs, metrics and e-mail alerts per tenant (Grafana Cloud, EU) |

## 10. Key business workflows

Diagrams: [USER_FLOWS_AND_WORKFLOWS.md](../product-design/USER_FLOWS_AND_WORKFLOWS.md).

1. **Table sale on the terminal**: PIN login → open table → add items → payment → fiscal
   receipt or receipt with buyer's tax ID → sync to the API, offline if needed.
2. **Event from enquiry to settlement**: draft → menu and logistics → cost estimate →
   offer version sent → client accepts (event confirmed) → deposit paid → in progress →
   completed → settled, with planned-versus-actual profitability.
3. **Recipe-driven pricing** (target flow; costing from purchase prices is planned):
   define product and recipe → cost per portion from purchase prices → set price list →
   menu on terminal.
4. **Trial to paying tenant**: trial request on the website → operator approval →
   tenant provisioned and first manager invited → signed licence delivered to the API →
   purchase or expiry, then read-only period, suspension and retention.

## 11. User roles and permissions

| Aspect | How it works |
|---|---|
| Restaurant groups | Administrator, Manager and Cashier groups; each group carries section permissions (`access` and `modify` per area: products, menu, sales, reports, discounts, contractors, events, staff, settings, users) plus separate rights for billing, interface configuration and granting discounts |
| Web login | E-mail and password |
| Terminal login | PIN within the venue of a paired device |
| Event client | No account; single-purpose tokenised links for the offer and the deposit |
| Provider operator | Separate B2B panel with its own accounts. Sensitive operations, such as publishing legal documents, require confirmation with a hardware security key; the operator sign-in and confirmation flow is planned as a launch condition |
| Enforcement | Every API route declares a permission or an explicit public exemption; the web router hides sections the user cannot access and fails closed |

## 12. Business rules (selection)

Full list: [BUSINESS_RULES.md](../requirements/BUSINESS_RULES.md).

- The price of a sale line is set by the server from the device's price list or the
  default one. A price shown by the client app is accepted only with a time-limited proof
  that it came from the current menu; an expired proof or a different price is rejected.
- One discount per line, either a percentage or a fixed amount, optionally limited by
  hours and products; only from the discount catalogue; granting it requires a
  permission.
- A fiscal printer prints receipts only. A business buyer gets a receipt with their tax
  ID, and the API issues the invoice for that receipt in KSeF (planned, after KSeF). Each
  sale is counted once, from the receipt. Without a fiscal device, for example in the
  browser POS, the business buyer gets an invoice instead of a receipt (ADR-0050).
- A table has exactly one active bill. Two terminals racing for one table converge on
  the same bill.
- Every aggregate is soft-deleted; historical documents keep the names they were issued
  with.
- Licence: full access to the end of the last day; then 30 days of read and export only;
  then the tenant is suspended. Data is kept for 90 days after suspension; deletion is
  then ordered by a provider administrator with a reason, the typed client ID and a
  hardware-key confirmation. A client that only ever had a trial is deleted automatically
  30 days after suspension (ADR-0039).

## 13. Constraints

- **Legal:** fiscal printers (Novitus and Posnet protocols), KSeF, JPK_FA, GDPR retention
  and data processing.
- **Resources:** one person, with AI agents. Continuous integration runs manually and
  weekly, not on every push, because one run of the two weekly workflows takes about
  55 minutes and the free plan allows 2,000 minutes a month. Every code push still runs
  the full local gate.
- **Hardware:** recommended terminals are chosen; acceptance on reference devices is
  part of the launch plan.
- **Infrastructure:** production servers are bought only after the production readiness
  criteria are met. That is deliberate, to avoid paying for idle infrastructure.

## 14. Dependencies

| Dependency | Needed for | State |
|---|---|---|
| KSeF (Ministry of Finance) | Invoices for business buyers | In progress |
| PayU | Event deposits, subscription payments | Code ready; sandbox acceptance pending |
| Fiscal printers and terminal hardware | Production sales | Reference terminal selected; fiscal printer brands supported |
| Company registries (CEIDG, the Polish register of sole traders; REGON/BIR, the national business register and its API) | Auto-filling company data by tax ID | CEIDG done; REGON/BIR planned |
| Mail delivery, object storage | Invitations, documents, images | Mail delivery works in development; production storage is set up with the production environment |
| Legal and compliance readiness | Terms, privacy policy, consents | Part of the launch plan |
| Identity provider | Operator authentication | Planned (launch condition) |

## 15. Acceptance criteria

Each requirement is accepted when:

1. its automated tests reproduce the expected behaviour and pass in the repository gate;
2. the matching cases in the manual acceptance checklist pass on the development
   environment, unless the checklist points to an end-to-end test that covers them;
3. documentation describes the current behaviour.

Representative criteria in Given/When/Then form:
[USER_STORIES_AND_ACCEPTANCE_CRITERIA.md](../requirements/USER_STORIES_AND_ACCEPTANCE_CRITERIA.md).

## 16. Risks and assumptions

| Type | Item | Mitigation |
|---|---|---|
| Assumption | Venues with events and catering value an all-in-one product enough to switch | **Needs validation** with pilot venues before scaling the go-to-market |
| Risk | Demand not yet validated | Pilot venues first; record churn reasons from the first customer |
| Risk | KSeF not ready before 2027 | KSeF is a launch condition in the sales-readiness group (see §18) |
| Risk | Hardware surprises at first deployment | Acceptance on reference devices is a launch condition (before the first terminal deployment) |
| Risk | Single-person dependency | Documentation, ADRs and tests make the system transferable; an external review of the terminal code is planned before its first deployment |
| Risk | AI-generated code: quality drift | Written standard, strict gates and independent review (see [AI quality control](../agentic-engineering/AI_QUALITY_CONTROL.md)) |
| Risk | IP protection of AI-assisted code | Legal opinion planned; human contribution documented in decisions, specifications and reviews |

Full register: [RISK_REGISTER.md](../project-management/RISK_REGISTER.md).

## 17. Success metrics

**Product metrics start with the pilot.** The indicators below are
**proposed KPIs** for the pilot phase, chosen to test the product's hypotheses. Targets
are deliberately left open until a baseline is measured.

| Hypothesis | Proposed KPI | How it would be measured |
|---|---|---|
| Sales survive outages | Share of terminal operations synced without manual intervention; time to drain the queue after reconnect | Sync queue status and server logs |
| Sales survive outages | Sale lines rejected after sync (stale price or menu) per 1,000 lines | API 422 rates by error code |
| The terminal is fast | Median time from opening a table to a printed receipt | Terminal timestamps |
| Events are cheaper to prepare | Time from event draft to a sent offer | Event and offer version timestamps |
| Events are profitable | Gap between planned and actual cost per event | Built-in profitability report |
| Recipes drive pricing | Share of sold products with a costed recipe | Catalogue query |
| One system replaces several | Weekly active locations; modules used per location | Usage per tenant |
| Trial converts | Trial-to-paid conversion; days from approval to first sale | Operator panel |
| Customers stay | Monthly logo churn and its stated reasons | Operator panel |
| Billing is reliable | Failed or disputed subscription payments | Billing incidents in the panel |

## 18. Release considerations

**Launch conditions** recorded in the backlog:

1. Production architecture: secrets management, a pre-production environment and
   production readiness criteria, agreed before the servers are bought.
2. Self-service purchase, renewal and plan changes; automatic start of confirmed trial requests.
3. KSeF: direct connections per restaurant, invoices sent to KSeF when the restaurant
   decides, then invoices for fiscal receipts.
4. Strong authentication for operators and secure terminal sign-in.
5. Terminal: production build, acceptance on real hardware and an external review of its
   code before the first deployment.
6. Legal and compliance readiness.

**Release mechanics:** each application is versioned with semantic versioning
independently. Clients send the API contract version, and the API supports the current
and previous terminal and panel releases. Production is planned as immutable signed
container images on Kubernetes with GitOps (ADR-0036). Details: [DELIVERY_AND_PRIORITIZATION.md](../project-management/DELIVERY_AND_PRIORITIZATION.md#release-strategy).

## 19. Open questions

| Question | Owner |
|---|---|
| Which first segment (event-heavy restaurants vs. general restaurants) gives the best pilot evidence? | Product owner |
| What is the minimum first-release scope that meets the production readiness criteria? | Product owner |
| Is the planned per-location price acceptable to the target segment? | Validate in pilots |
| Should inventory management precede delivery-platform integrations after launch? | Product owner, after pilot feedback |
| When should the terminal move from direct APK distribution to device management? | Revisit with fleet growth |
