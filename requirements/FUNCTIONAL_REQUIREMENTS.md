# Functional Requirements

| | |
|---|---|
| **Status** | Reconstructed specification, as of 2026-12-14 |
| **Provenance** | Derived from the implemented behaviour, the architecture decision records (ADRs), the API contract documentation and the manual acceptance checklist. The requirement IDs were created for this showcase. The ADR numbers are real |

Status values are defined in the [PRD](../product/PRODUCT_REQUIREMENTS_DOCUMENT.md). "Evidence"
names the decision record and the kind of automated test that covers the behaviour. File-level
traceability is in [REQUIREMENTS_TRACEABILITY.md](REQUIREMENTS_TRACEABILITY.md).

## FR-SAL — Sales and sales documents

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-SAL-01 | A user can open a bill for a table; a table has one active bill at a time | Built | Terminal architecture document; API functional tests |
| FR-SAL-02 | A user can add products with variants, modifier choices (with surcharges), removed ingredients and special instructions | Built in the API and browser POS; on the terminal planned with the terminal release | ADR-0024 |
| FR-SAL-03 | Special instructions stay on the order and are not copied to the fiscal document | Built | ADR-0024 |
| FR-SAL-04 | A user can record a cash payment and issue a receipt | Built | Terminal and API tests |
| FR-SAL-05 | A sale to a business is a receipt with the buyer's tax ID; the invoice for that receipt is issued in KSeF (Poland's national e-invoicing system) by the API | Planned (depends on FR-KSF-02) | ADR-0050 |
| FR-SAL-06 | A user can issue invoices and corrections from the web app; documents inherit amounts from the order | Built | ADR-0029; API functional tests |
| FR-SAL-07 | Sale line names come from the catalogue version shown in the terminal menu; the fiscal name is used on receipts, invoices, corrections and KSeF invoices | Built | ADR-0048, ADR-0049 |
| FR-SAL-08 | Online payment for an order through the restaurant's own merchant account at PayU (a Polish online payment provider) | Built, acceptance open (PayU sandbox) | ADR-0021 |

## FR-PRC — Pricing and discounts

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-PRC-01 | The server determines each line's price from the device's price list or the default one | Built | ADR-0029 |
| FR-PRC-02 | A line sold from an outdated menu is rejected with a specific error code (version rejected, price proof expired, price mismatch). The price proof is a server-encrypted record of the price list and pricing time that the terminal attaches to each line | Built | ADR-0029, ADR-0049 |
| FR-PRC-03 | Discounts come only from the discount catalogue; granting one is a separate operation by a user with the "grant discounts" permission | Partial: API and catalogue built; granting on the terminal planned with the terminal release | ADR-0029 |
| FR-PRC-04 | A basic discount is a percentage or an amount, subtracted once per line, optionally limited by hours and by products or groups; one discount per line | Built | ADR-0052 |

## FR-POS — Android terminal

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-POS-01 | A device is paired with a POS station of a venue; one APK serves all restaurants | Partial: pairing built; a single APK for all restaurants planned before the first terminal deployment | ADR-0009; Terminal architecture document |
| FR-POS-02 | Staff log in with a PIN within the paired venue, without e-mail | Built | Terminal design decision |
| FR-POS-03 | Every operation is written to a local queue first and synchronised in order when the network is available | Built | Terminal architecture document |
| FR-POS-04 | Menu, prices and tables are cached and refreshed when the server signals a change | Built | Real-time signal (Mercure) |
| FR-POS-05 | Kitchen and bar tickets print on network ESC/POS printers (the standard receipt-printer protocol) by print direction | Built, hardware acceptance open | Terminal architecture document |
| FR-POS-06 | Receipts are fiscalised on Novitus and Posnet printers (the main Polish fiscal printer brands) through a replaceable driver | Built, hardware acceptance open | Terminal design decision |
| FR-POS-07 | The terminal confirms the licence with the API when a staff session starts and blocks work while the licence is inactive or unconfirmed; a connection drop during the session does not stop sales | Built | Architecture document |

## FR-CAT / FR-RCP — Catalogue and recipes

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-CAT-01 | Raw materials, semi-finished goods and products are categories of one product type | Built | ADR-0053 |
| FR-CAT-02 | Size variants (for example pizza sizes) each have their own current price and recipe, also in the terminal menu | Partial: pizza sizes built; other products and size choice on the terminal planned | ADR-0023 |
| FR-CAT-03 | Price lists and bulk price changes; a price change closes the current price row and opens a new one | Built | ADR-0029 |
| FR-CAT-04 | Dictionaries (units, sizes, tax groups) cannot be deleted while in use; a deleted entry stays for historical documents | Built | Architecture document |
| FR-RCP-01 | One recipe per product, with yield and size lines | Built | ADR-0053; API and e2e tests |
| FR-RCP-02 | Net portion cost is computed from purchase prices when read, without stock valuation | Planned | ADR-0053 |

## FR-EVT — Events and catering

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-EVT-01 | An event has a date and time, guests, venue, client, dietary notes, a waste factor and a status lifecycle | Built | Event module design |
| FR-EVT-02 | Dishes come from the catalogue or a recipe, with portions and course; menus can be saved as templates | Built | Event module design |
| FR-EVT-03 | Dishes are read-only from completion onward and after cancellation | Built for Completed and Cancelled; Settled planned | End-to-end and API tests |
| FR-EVT-04 | Kitchen report by course, purchasing report from recipes with a waste buffer, bar and equipment calculators | Built | Event module design |
| FR-EVT-05 | Cost estimate with margin, net, VAT and gross; planned vs. actual profitability from sales documents | Built | ADR-0010 |
| FR-EVT-06 | Versioned client offer, sent as PDF and through a portal; client acceptance confirms the event; margin visible only internally | Built, acceptance open | ADR-0010 |
| FR-EVT-07 | Deposit via a one-time link: accept terms, then pay through PayU | Built, acceptance open (PayU sandbox) | ADR-0021 |
| FR-EVT-08 | Staff assigned to an event appear as event shifts in the schedule, written in the same transaction | Built | ADR-0026 |

## FR-STF — Staff

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-STF-01 | Employee records | Built | API functional and e2e tests of employees |
| FR-STF-02 | Schedule plans with a generator and templates | Built | Event-sourced schedule plan |
| FR-STF-03 | Leave requests and "who works today" | Built | API functional and e2e tests of leave requests |
| FR-STF-04 | Report of hours worked | Built | Hours report API tests; work-time calculator unit tests |

## FR-RPT — Reports

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-RPT-01 | Sales reports by channel, discount and attribute; daily report | Built | ADR-0028 |
| FR-RPT-02 | PDF and XLS exports produced in the background; exports deleted after 7 days | Built | ADR-0005 |
| FR-RPT-03 | JPK_FA export (the Polish standard audit file of invoices, supplied to the tax office on request) for the accountant | Built, acceptance open | ADR-0028; backlog |
| FR-RPT-04 | Reports read only their own read model, rebuilt on demand from integration events | Built | ADR-0028 |

## FR-ACC — Access

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-ACC-01 | Login with e-mail and password; short-lived access token and rotating refresh session with idle and absolute limits | Built | Architecture document; engineering standard |
| FR-ACC-02 | Password reset does not reveal whether an account exists; login and reset are rate-limited | Built | Architecture document; engineering standard |
| FR-ACC-03 | Password or PIN reset, deactivation and deletion revoke all sessions | Built | Architecture document; engineering standard |
| FR-ACC-04 | Groups grant access/modify permissions per section, plus billing, interface and discount rights | Built | Permission resolver; route gate test |
| FR-ACC-05 | Each account chooses its own interface language; the server answers in the same language | Partial: mechanism built; remaining modules in progress | ADR-0054 |

## FR-KSF — KSeF e-invoicing

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-KSF-01 | Each restaurant has its own encrypted KSeF connection | Built | ADR-0033; backlog |
| FR-KSF-02 | Send invoices and corrections; handle offline mode | In progress (launch condition) | Backlog |

## FR-SUB — Subscription, trial and licensing

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-SUB-01 | A prospect requests a one-month trial on the website; an operator approves it, and the trial runs on a fixed Trial package | Built | ADR-0018 |
| FR-SUB-02 | Provisioning creates the tenant's database and role, and invites the first manager (link valid 72 h) | Built | ADR-0012, ADR-0014 |
| FR-SUB-03 | The panel publishes a signed licence after each change; a newer revision cannot be overwritten by an older one | Built | Architecture document |
| FR-SUB-04 | The licence carries plan, service level, dates, modules and limits for venues, stations and menus; limits are enforced atomically | Built | ADR-0041 |
| FR-SUB-05 | Licence lifecycle: full access → 30 days read and export → suspension → retention → deletion | Built | ADR-0039 |
| FR-SUB-06 | The client buys, renews and changes the plan by itself, with reminders | In progress | ADR-0041; backlog |
| FR-SUB-07 | The operator changes a plan after previewing its effect on the client's usage counters | Built | Architecture document |

## FR-LEG — Legal

| ID | Requirement | Status | Evidence |
|---|---|---|---|
| FR-LEG-01 | Legal documents: editable draft, immutable publication confirmed with a hardware key, change notice 30 days ahead | Partial: drafts and immutable publication built; hardware-key confirmation arrives with strong operator sign-in | ADR-0031 |
| FR-LEG-02 | Acceptance evidence and marketing consents recorded in the panel, kept 5 years after the client is deleted | Built, acceptance open | ADR-0019 |
