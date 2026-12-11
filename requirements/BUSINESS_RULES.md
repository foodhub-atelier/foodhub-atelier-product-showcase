# Business Rules

| | |
|---|---|
| **Status** | Reconstructed from accepted decisions, 2026-12-10 |
| **Provenance** | Each rule restates an accepted architecture decision (ADR) or the documented behaviour of the system. Exact amounts and prices are omitted |

## Sales and pricing

| ID | Rule | Source |
|---|---|---|
| BR-01 | The price of a sale line comes from the server: from the price list assigned to the device, or the default one | ADR-0029 |
| BR-02 | A line priced from an outdated menu is rejected. The terminal refreshes the menu and drops the line | ADR-0029, ADR-0049 |
| BR-03 | A discount comes only from the discount catalogue and is granted by a user with the "grant discounts" permission; the grantor is recorded | ADR-0029 |
| BR-04 | One discount per line: a percentage or a fixed amount, subtracted once, optionally limited to hours and to products or groups. Discounts of other forms are inactive | ADR-0052 |
| BR-05 | Invoices and corrections inherit amounts from the order; they never recalculate them | ADR-0029 |
| BR-06 | A fiscal printer prints receipts only. A business buyer gets a receipt with their tax ID, and the invoice for that receipt is issued in KSeF. A sale is counted once, from the receipt | ADR-0050 |
| BR-07 | The fiscal name of the product version shown on the menu appears on every document | ADR-0048 |
| BR-08 | Removed ingredients and special instructions belong to the order, not to the sales document | ADR-0024 |
| BR-09 | A table has one active occupant. When two terminals race, the loser moves its pending lines to the winning bill | Terminal architecture document |

## Catalogue

| ID | Rule | Source |
|---|---|---|
| BR-11 | Portion cost is net, from the purchase price, computed when read. There is no stock valuation method. **Planned** | ADR-0053 |
| BR-12 | A dictionary entry in use cannot be deleted. A deleted entry is kept for historical documents | Architecture |

## Events

| ID | Rule | Source |
|---|---|---|
| BR-20 | Event status flow: Draft → Confirmed → In progress → Completed → Settled; Cancelled is possible before completion | Event module design |
| BR-21 | Dishes cannot change once an event is completed or cancelled. A settled event does not lock them | Event module design; tests |
| BR-22 | The client's acceptance of an offer version confirms the event. The margin is never shown to the client | ADR-0010 |
| BR-23 | The deposit is paid to the restaurant's own payment account, never to a shared provider account | ADR-0021 |
| BR-24 | Staff assigned to an event become event shifts in the schedule, written in the same transaction | ADR-0026 |

## Subscription and licensing

| ID | Rule | Source |
|---|---|---|
| BR-30 | The subscription is charged per location; plans are versioned packages of entitlements defined in code | ADR-0041 |
| BR-31 | Full access lasts until the end of the licence's last day. Then writes are blocked, and reading and export remain for 30 days | Architecture document |
| BR-32 | After the read-only period, access is blocked and the instance is suspended. A renewal automatically resumes only an instance suspended by the licence cycle | Architecture document |
| BR-33 | A suspended client's data is kept for 90 days, with a warning 30 days before deletion. For a client whose only licence was a trial, a 30-day period with automatic deletion is decided and planned. Deleting an instance requires a second administrator's approval | ADR-0039 |
| BR-34 | An older licence revision can never overwrite a newer one | Architecture document |
| BR-35 | The invitation for the client's first manager is valid for 72 hours | ADR-0014 |
| BR-36 | Changing the terms of service requires 30 days' notice. Continued use means consent, and the client has a right to terminate | ADR-0031 |
| BR-37 | Evidence of accepting legal documents is kept for 5 years after the client is deleted | ADR-0019 |

## Data retention

| ID | Rule | Source |
|---|---|---|
| BR-40 | Report exports are deleted after 7 days, and their history after 30 days | ADR-0005 |
| BR-41 | A restaurant's customer contacts are removed 3 calendar months after its last licence ends | ADR-0039 |
| BR-42 | Personal data in the sales event history is limited to what the document requires; everything else is referenced by ID | ADR-0042 |
