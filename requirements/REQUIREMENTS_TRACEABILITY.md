# Requirements Traceability

| | |
|---|---|
| **Status** | Snapshot as of 2026-12-14 |
| **Provenance** | Built for this showcase by matching requirements to the decision records, the code areas and the automated tests in the private repositories. Tests are described by what they check, not by internal names. The matrix itself is new and selective: it covers the requirements with the highest business risk, not the full catalogue |

## How traceability works in the project

The project keeps no separate traceability tool. Traceability comes from four linked
artefacts:

```mermaid
flowchart LR
    ADR[Decision record<br/>names its enforcement] --> CODE[Code area<br/>bounded context]
    REQ["Backlog item<br/>#quot;Done when#quot; condition"] --> CODE
    CODE --> TEST[Automated test<br/>in the repository gate]
    TEST --> CHK[Checklist case<br/>tagged with its test file]
    CHK --> ACC[Owner acceptance]
```

- Every ADR has an **Enforcement** field: the gate, test or rule that keeps the decision
  true.
- A backlog item is closed only when each "Done when" condition is confirmed in code and
  tests, and the commit message records the evidence.
- A manual checklist case covered by an automated test carries a tag with the test's
  file. More than 400 of the 2,200+ cases point to an end-to-end test, and more than 550
  to a unit or integration test.

## Matrix (selected high-risk requirements)

| Requirement | Decision | Code area | Automated evidence | Acceptance |
|---|---|---|---|---|
| FR-PRC-01/02 Server-side price | ADR-0029, ADR-0049 | API: Order and Product contexts | Unit tests of price proofs (web and terminal) and of sale lines | Checklist "Sales and reports" |
| FR-PRC-03/04 Discounts | ADR-0029, ADR-0052 | API: Discount context | Line discount tests; authorisation tests for discount changes; e2e test of the discount editor | Checklist "Sales and reports" |
| FR-POS-03 Offline queue | Terminal service level for outages | Terminal sync module | Unit tests of the sync queue and processor, including outdated menus | Checklist "POS terminal"; hardware acceptance open |
| NFR-DI-03 Idempotent documents | Terminal architecture | API: Order context | Idempotency test for issuing sales documents | Repository gate (automated) |
| NFR-DI-04 Replay-safe projections | ADR-0002 | API: event store | Replay test of the sales document projection | Repository gate (automated) |
| FR-SAL-01 One bill per table | Terminal architecture | API: Place context | Table occupancy domain and repository tests | Checklist "POS terminal" |
| FR-POS-06 Fiscalisation | Terminal design decision on fiscal drivers | Terminal fiscal module | Fiscal coordination and VAT mapping tests against a simulated fiscal device | Hardware acceptance open |
| FR-EVT-03 Locked event menu | Event module design | API: Event context; web app | End-to-end test of event dishes | Checklist "Events" |
| FR-EVT-05 Cost estimate, profitability | ADR-0010 | API: Event context | End-to-end tests of the cost estimate, profitability and purchasing report | Checklist "Events"; manual acceptance open |
| FR-EVT-06/07 Offer and deposit | ADR-0010, ADR-0021 | API: Event context; public pages | End-to-end tests of the offer and deposit pages; deposit payment retry test | PayU sandbox acceptance open |
| FR-RPT-03 JPK_FA (Polish audit file of invoices) | ADR-0028 | API: Report context | XML regression and historical snapshot tests | Remaining acceptance open |
| NFR-SEC-01 Permission on every route | Architecture document | API: all contexts | Route permission coverage and enforcement tests | Repository gate (automated) |
| FR-ACC-01/03 Sessions | Architecture document; engineering standard | API: User context | Refresh session and token service tests; session management controller tests | Checklist "Staff and access" |
| NFR-MT-02 Tenant isolation | ADR-0004, ADR-0009 | API: tenancy | Tenant isolation tests for licences, report exports and request language | Repository gate (automated) |
| FR-SUB-04 Licence limits | ADR-0041 | API: licensing | Database-level licence limit lock test; licence declaration coverage test | Checklist "Licences"; accepted for the panel, API and web app |
| NFR-MNT-03 Own tables only | ADR-0008 | API: all contexts | Architecture test: each context queries only its own tables | Repository gate (automated) |
| FR-KSF-01 KSeF connection (Polish national e-invoicing) | ADR-0033 | API: Order context; web app | End-to-end test of the KSeF connection settings | Sending invoices in progress |
| FR-ACC-05 Interface language | ADR-0054 | Web app, panel, API | End-to-end test of switching the interface language; catalogue tests | Remaining modules in progress |

## Next steps

- Planned: automated end-to-end acceptance of the critical paths, in two backlog items,
  one for the restaurant app and one for the B2B panel. Each is split into independent
  parts, one per critical path.
- Terminal cases that need real devices are accepted manually on reference hardware.
