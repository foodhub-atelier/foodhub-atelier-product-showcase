# Key Architectural and Product Decisions

| | |
|---|---|
| **Status** | Digest of decisions in force as of 2026-12-14 |
| **Provenance** | The project keeps 54 architecture decision records (ADRs), all accepted, written in Polish and amended in place as decisions evolve. This page summarises fifteen of them in English, chosen for their product impact. Summaries are mine; the decisions, dates and rejected variants come from the ADRs |

## How decisions are governed

- **One ADR per topic.** It records context, decision, rejected variants, consequences,
  an **Enforcement** field (which gate or test keeps it true) and a **revision trigger**.
- **Agents propose, the owner accepts.** An ADR has the status *proposed* until I accept it.
- **Change in place, not by supersession.** To change a decision, the agent presents the
  changed points (current vs. proposed text) with reasoning. After acceptance, the ADR,
  the index, the affected backlog items and the agent instructions change together. Git
  keeps the history.
- **Short and checked:** ADRs are kept short and continuously numbered; the documentation
  checker enforces both.

## Selected decisions

| ADR | Decision | Why (product view) | Rejected alternative (example) |
|---|---|---|---|
| 0001 | Modular monolith with DDD contexts and CQRS; the B2B panel as a separate service | Sales and fiscal invariants stay in one transactional core; module boundaries keep the code changeable | Microservices per context: a network instead of in-memory calls, sagas instead of transactions, a "distributed monolith" |
| 0004 | Multi-tenant SaaS: shared application and one release line, database per restaurant (tenant); private operator panel instead of public sign-up | Isolation of financial data and per-restaurant deletion, without per-restaurant upkeep that grows linearly | A separate instance per restaurant |
| 0005 | RabbitMQ for background jobs, outbox after commit; exports deleted after 7 days | No lost jobs; bounded storage of exported personal data | Kafka: a durable multi-consumer stream is not needed for a job queue |
| 0011 | POS terminal in Kotlin and Jetpack Compose | Native access to printers and fiscal devices, and offline reliability | Web app wrapped for Android: evaluated and deferred |
| 0012 | Sales through a contract or an approved trial; provisioning in the API; a fixed list of panel entry points, each with its own protection | Controlled onboarding during the pre-launch phase | Public self-registration |
| 0018 | One-month trial on a fixed Trial package, requested on the website and approved in the operator panel; hardware, KSeF, JPK_FA and online payments excluded in the API; a trial-only client is deleted automatically 30 days after suspension | Acquisition without a sales call, with control over resources | Instant automatic provisioning for every request (automatic start for confirmed requests is planned; ADR-0018 pt 2 under revision) |
| 0021 | Each restaurant has its own PayU (Polish online payment provider) merchant account; no shared payment credentials | Money flows directly to the restaurant; the provider never holds clients' funds | Shared payment credentials of the platform |
| 0029 | The server decides price and discount for every sale line | Protects revenue against manipulated client apps | Trusting prices from the terminal |
| 0030 | Guest QR ordering and delivery platforms out of the MVP; code dormant | Focus on core operations and legal compliance first | Building integrations before launch |
| 0033 | Direct KSeF (Poland's national e-invoicing system) connections: one for the provider's own invoicing, separate encrypted ones per restaurant | Legal obligation; separate identities and evidence for each issuer | An invoicing intermediary as the gateway for all restaurant invoices: an extra vendor with no confirmed need |
| 0035 | No custom MCP (Model Context Protocol, the standard way to give agents tools) server or orchestrator for agents; Playwright MCP for UI checks; multi-agent orchestration only for tasks with a "Split" field, on the owner's decision | Avoids building and maintaining agent infrastructure without a proven gap | A custom orchestrator |
| 0036 | Immutable images built and signed in CI; Compose for development, Kubernetes for production; migrations as a separate deployment step | Releases that do not interrupt restaurants; reproducible environments. **Production part planned** | Images built on the server |
| 0039 | Personal-data retention: 30 days read-only after expiry, 90 days of storage after suspension (30 days, then automatic deletion, after a trial only), warning 30 days before deletion, deletion by an administrator with hardware-key confirmation | GDPR compliance with time to recover the account or collect the export | Keeping clients' sales archives for 5 years: the provider would take on the taxpayer's obligation |
| 0041 | Entitlements catalogue in code, versioned operator packages, billing per location, enforcement in the API | Operators compose and version packages from the code-defined entitlements, so new tiers need no deployment; limits are enforced where they apply | Modules hidden only in the interface: hiding in the UI is not a security boundary |
| 0054 | One localisation model for both web frontends; the interface language is the account's language | Add a language without touching screens; built so successive agent sessions can replicate it | Shared npm package; home-grown `t()` |

## Decision quality in practice

- **Variants always include "do nothing".** For example, ADR-0054 lists nine variants
  with a reason for each rejection.
- **Decisions name their enforcement.** For example, the context map (ADR-0008) is
  enforced by Deptrac, and localisation (ADR-0054) by ESLint rules and catalogue tests.
- **Decisions name their revision trigger.** For example, terminal distribution without
  device management is revisited when the fleet grows; the offline limit of hours is
  revisited if clients document frequent long outages.
