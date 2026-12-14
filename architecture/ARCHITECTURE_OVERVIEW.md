# Architecture Overview

| | |
|---|---|
| **Status** | Current implementation as of 2026-12-14; planned parts are marked |
| **Provenance** | Condensed from the project's architecture document (C4-style), the decision log and the terminal architecture. Written for a technically literate product reader: why each choice matters for the business, not how to code against it |

## System context

```mermaid
flowchart TB
    subgraph Users
        staff([Restaurant staff])
        waiter([Waiter / cashier])
        evclient([Event client])
        operator([Provider operator])
        prospect([Prospective restaurant])
    end
    subgraph FoodHub["FoodHub Atelier"]
        app[Restaurant web app]
        pos[Android POS terminal]
        api[Restaurant API]
        panel[B2B operator panel]
        site[Product website]
    end
    subgraph External["External systems"]
        payu[PayU<br/>payments]
        ksef[KSeF<br/>e-invoicing]
        reg[Company registry<br/>CEIDG]
        mail[E-mail delivery]
        obs[Grafana Cloud EU<br/>logs, metrics, alerts]
        hw[Fiscal and receipt printers<br/>in the venue LAN]
    end
    staff --> app
    evclient --> app
    waiter --> pos
    operator --> panel
    prospect --> site --> panel
    app --> api
    pos --> api
    pos --> hw
    panel --> api
    api --> payu
    api --> ksef
    panel --> payu
    panel --> ksef
    api --> reg
    panel --> reg
    api --> mail
    api --> obs
    panel --> obs
```

## Containers

```mermaid
flowchart LR
    subgraph Stack["Restaurant stack (one release for all tenants)"]
        web[nginx + web app]
        api[API<br/>PHP / Symfony]
        relay[Outbox relay]
        worker[Export worker]
        maint[Maintenance<br/>licence lifecycle, clean-ups]
        migrate[Migrate step<br/>all tenant DBs]
        cp[Control plane]
        prov[Provisioner<br/>only one allowed to create DBs]
        cat[(Tenant catalogue)]
        tdb[(One PostgreSQL DB<br/>per restaurant)]
        mq[[RabbitMQ]]
        redis[(Redis)]
        hub[Mercure hub<br/>real-time signals]
        pdf[PDF renderer<br/>isolated]
    end
    subgraph B2B["Operator stack (separate)"]
        panel[B2B panel<br/>Symfony + Vue]
        pdb[(Panel DB<br/>event-sourced clients<br/>and licences)]
    end
    term[Android terminal<br/>Room DB + sync queue] -->|REST + JWT| api
    term -->|SSE| hub
    web --> api
    api --> cat
    api --> tdb
    api --> redis
    api --> hub
    relay --> mq --> worker
    api --> pdf
    panel --> pdb
    panel -->|private network| cp --> cat
    cp --> prov --> tdb
    panel -->|"signed licence<br/>via durable queue"| api
```

## Key architectural approaches and why they matter

| Approach | What it is here | Business relevance |
|---|---|---|
| **Modular monolith** (ADR-0001) | One deployable API with nine bounded contexts; the B2B panel is a separate service | One release and one operation for a one-person team, while the boundaries keep the code changeable. Contexts could be split out later if scale demands it |
| **Domain-driven design** | Contexts own their aggregates; another context is reached only through its published contract, in acyclic directions | Changes to the event module cannot silently break sales; agents get a predictable layout |
| **CQRS** | Every state change is a command on a command bus (one transaction); every read is a query on a query bus | Clear audit points; read models optimised for reports without touching write models |
| **Event sourcing, where history matters** | Orders, receipts, invoices, corrections and schedule plans in the API; client accounts and licences in the panel | A complete, replayable history of money and contractual state; projections can be rebuilt |
| **Transactional outbox + RabbitMQ** (ADR-0005) | Jobs are written in the same transaction as the change and delivered after commit, with leases, retries and a dead-letter table | No lost or phantom exports and integrations after a crash |
| **Idempotency and concurrency control** | Terminal-generated IDs make retries no-ops; aggregate versions return 409 on conflict | Offline sales are safe to resend; two users never silently overwrite each other |
| **Multi-tenant SaaS, database per tenant** (ADR-0004, ADR-0009) | Shared application, tenant chosen by exact host; one database and one database role per client, with credentials encrypted in a tenant catalogue | Strong isolation of financial data; per-client backup, export and deletion; still one release for all |
| **Signed licences verified locally** | The panel sends an Ed25519-signed snapshot through a durable queue; the API stores it and checks it on every request | Provider outages do not stop restaurants; entitlements are enforced where they are used |
| **Offline-first terminal** | Local cache, write-ahead queue, FIFO sync with WorkManager; direct LAN printing and fiscalisation | Sales continue during connection outages |
| **Real-time as a signal, not data** | The hub only tells terminals to refresh; data always comes through REST | Simple consistency model; a lost signal cannot corrupt data |
| **Server-side pricing** (ADR-0029) | The API decides every price and discount, with proofs for offline-priced menus | Revenue protection against manipulated client apps |
| **Isolated PDF rendering** (ADR-0034) | A separate Chromium-based container with JavaScript and network access off | User content cannot turn PDF generation into an attack path |
| **Contract versioning** (ADR-0038) | Clients send a contract version; the API supports the current and previous releases | Terminals in the field can lag behind a release without breaking |
| **Observability** (ADR-0020) | Logs, metrics and alerts in Grafana Cloud (EU), labelled by tenant; collection by a vendor-neutral collector (Grafana Alloy), so applications stay vendor-neutral | Per-client incident detection; GDPR-friendly region; easy to switch vendors |

## Security and authorisation

- Web: a short-lived access token plus a rotating refresh session with idle and absolute
  limits. Credential changes, deactivation and deletion revoke all sessions. Passwords
  use Argon2id.
- Terminal: PIN sign-in within the venue, on a device paired with its POS station; the PIN
  is never stored in plain form.
- Every route declares a permission or an explicit public exemption, and a test checks
  the coverage.
- Operator panel: the API that restaurant instances call accepts requests only from
  private networks. Operator sign-in through zero-trust and SSO, with hardware-key
  confirmation of sensitive operations, is planned as a launch condition.
- Secrets live in environment variables or secret files of the deployment, never in code;
  every commit is scanned for secrets.

## Technology

| Layer | Technology |
|---|---|
| Backend (API and panel) | PHP, Symfony, Doctrine ORM (classic aggregates) and DBAL (event store, projections, reads), PostgreSQL, Redis, RabbitMQ, Mercure |
| Web frontends | Vue 3, TypeScript, Vite, zod, vue-i18n; TanStack Query and Pinia in the restaurant web app |
| Terminal | Kotlin, Jetpack Compose, Room, WorkManager |
| Product website | Static Nuxt site on an edge platform (ADR-0032) |
| Runtime | Docker Compose for development. **Planned for production:** k3s, Flux, Kyverno, CloudNativePG, OpenTofu (ADR-0036) |
| Quality | PHPStan level 9, Psalm (unused code), Deptrac, PHPUnit with ParaTest, Vitest, Playwright, ESLint, ktlint, detekt, gitleaks |

## Production readiness

- Production environment: the deployment pipeline and the production cluster are planned
  (ADR-0036); servers are bought once the readiness criteria are met.
- Image uploads depend on object storage; the production storage account is opened
  together with the production environment.
- Delivery-platform and guest-ordering integrations are outside the MVP scope and their
  code stays dormant (ADR-0030).
- Background processes that visit every tenant database have duration metrics and alert
  thresholds, which trigger the deferred scaling work.

See also: [domain context map](DOMAIN_CONTEXT_MAP.md) · [key decisions](ARCHITECTURAL_DECISIONS.md).
