# Business Rules

| | |
|---|---|
| **Status** | Reconstructed from accepted decisions, as of 2026-12-14 |
| **Provenance** | Each rule restates an accepted architecture decision (ADR) or the documented behaviour of the system. Exact amounts and prices are omitted |

## Sales and pricing

| ID | Rule | Source |
|---|---|---|
| BR-01 | The price of a sale line comes from the server: from the price list assigned to the device, or the default one | ADR-0029 |
| BR-02 | A line priced from an outdated menu is rejected. The terminal refreshes the menu and drops the line | ADR-0029, ADR-0049 |
| BR-03 | A discount comes only from the discount catalogue and is granted by a user with the "grant discounts" permission; the grantor is recorded | ADR-0029 |
| BR-04 | One discount per line: a percentage or a fixed amount, subtracted once, optionally limited to hours and to products or groups. Discount types other than these two are not active | ADR-0052 |
| BR-05 | Invoices and corrections inherit amounts from the order; they never recalculate them | ADR-0029 |
| BR-06 | A fiscal printer prints receipts only. A business buyer gets a receipt with their tax ID, and the invoice for that receipt is issued in KSeF (Poland's national e-invoicing system). A sale is counted once, from the receipt | ADR-0050 |
| BR-07 | The fiscal name of the product version shown on the menu appears on every document | ADR-0048 |
| BR-08 | Removed ingredients and special instructions belong to the order, not to the sales document | ADR-0024 |
| BR-09 | A table has one active bill. When two terminals race, the losing terminal moves its pending lines to the winning bill | Terminal architecture document |

## Catalogue

| ID | Rule | Source |
|---|---|---|
| BR-10 | Planned: portion cost is net, from the purchase price, computed when read, with no stock valuation method | ADR-0053 |
| BR-11 | A dictionary entry in use cannot be deleted. A deleted entry is kept for historical documents | Architecture document |

## Events

| ID | Rule | Source |
|---|---|---|
| BR-20 | Event status flow: Draft → Confirmed → In progress → Completed → Settled; Cancelled is possible from Draft, Confirmed or In progress | Event module design |
| BR-21 | An event's dishes are read-only from completion onward and after cancellation. Completed and Cancelled events reject dish changes; the same lock for Settled events is planned | Event module design; tests; backlog |
| BR-22 | The client's acceptance of an offer version confirms the event. The margin is never shown to the client | ADR-0010 |
| BR-23 | The deposit is paid to the restaurant's own payment account, never to a shared provider account | ADR-0021 |
| BR-24 | Staff assigned to an event become event shifts in the schedule, written in the same transaction | ADR-0026 |

## Subscription and licensing

| ID | Rule | Source |
|---|---|---|
| BR-30 | The subscription is charged per location. The entitlement catalogue is defined in code, and the operator sells it as versioned packages | ADR-0041 |
| BR-31 | Full access lasts until the end of the licence's last day. Then writes are blocked, and reading and export remain for 30 days | Architecture document |
| BR-32 | After the read-only period, access is blocked and the instance is suspended. A renewal automatically resumes only an instance suspended by the licence cycle | Architecture document |
| BR-33 | A suspended client's data is kept for 90 days, with a warning 30 days before deletion. An administrator then orders the deletion with a reason, the typed client ID and a hardware-key confirmation | ADR-0039 |
| BR-34 | A client whose only licence was a trial is kept for 30 days after suspension, warned on the day of suspension, and then deleted automatically. The operator can hold the deletion, giving a reason | ADR-0018, ADR-0039 |
| BR-35 | An older licence revision can never overwrite a newer one | Architecture document |
| BR-36 | The invitation for the client's first manager is valid for 72 hours | ADR-0014 |
| BR-37 | Changing the terms of service requires 30 days' notice. Continued use means consent, and the client has a right to terminate | ADR-0031 |
| BR-38 | Evidence of accepting legal documents is kept for 5 years after the client is deleted | ADR-0019 |

## Data retention

| ID | Rule | Source |
|---|---|---|
| BR-40 | Report exports are deleted after 7 days, and their history after 30 days | ADR-0005 |
| BR-41 | A restaurant's customer contacts are removed 3 calendar months after its last licence ends | ADR-0039 |
| BR-42 | Personal data in the sales event history is limited to what the document requires; everything else is referenced by ID | ADR-0042 |
