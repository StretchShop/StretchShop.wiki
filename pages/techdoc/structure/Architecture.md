[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) -
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Architecture

Overview of the StretchShop backend: request flow, Moleculer services, persistence, and shared mixins. Namespace: `stretchshop`. Broker: Moleculer **0.15**. Runtime: **Node.js 22.23+**.

## Layered request flow

All HTTP traffic enters the **api** gateway (`moleculer-web`, default port `3000`). Domain services run in one Node process (`npm run dev` / monolith Docker) or communicate over **NATS** when split into microservice containers (`docker/micro`).

```mermaid
flowchart TB
  Browser["Browser / SPA<br/>public/app/"]
  API["api<br/>moleculer-web · :3000"]
  OpenAPI["openapi<br/>/openapi/ui"]
  Domain["Domain services<br/>users · products · cart · …"]
  Mongo[(MongoDB<br/>moleculer-db)]
  Redis[(Redis<br/>production cache)]
  Stripe["Stripe<br/>webhooks / payments"]

  Browser --> API
  API --> Domain
  API --> OpenAPI
  Domain --> Mongo
  Domain --> Redis
  Stripe --> API
  Domain --> Stripe
```

| Layer | Component | Role |
|--------|-----------|------|
| Client | Browser / SPA | Compiled frontend from `public/app/`. Anonymous public pages can be hydrated HTML when `SSR_RENDER_URL` is set — [Server rendering](https://github.com/StretchShop/StretchShop/wiki/Server-rendering) |
| Gateway | `api` | REST `/api/v1`, CORS, JWT + CSRF, static assets, global search, `/health` |
| Docs | `openapi` | Swagger UI when enabled |
| Domain | Moleculer services | Business logic (see below) |
| Data | MongoDB 7 | Collections per service via `mixins/db.mixin.js` |
| Cache | Redis / Memory | Shared action cache; Redis in production microservices |
| External | Stripe | PaymentIntents / Payment Element; raw webhooks at `/apis/v1/order/payment/webhook-raw` |

## Service dependency graph

Inter-service calls use Moleculer `ctx.call`. The API gateway routes HTTP to actions; services also call each other directly.

```mermaid
flowchart TB
  Client[Client]
  API["api<br/>REST /api/v1"]

  users[users]
  products[products]
  categories[categories]
  pages[pages]
  cart[cart]
  orders["orders<br/>Stripe · PDF"]
  subscriptions[subscriptions]
  metrics[metrics]
  openapi[openapi]
  Mongo[(MongoDB)]

  Client --> API
  API --> users
  API --> products
  API --> categories
  API --> pages
  API --> cart
  API --> orders
  API --> subscriptions
  API --> metrics
  API --> openapi

  cart --> products
  orders --> cart
  orders --> subscriptions
  subscriptions -.->|cycle| orders
  subscriptions --> users

  categories --> products
  categories --> pages
  pages --> categories
  products --> categories

  users --> products
  users --> categories
  users --> pages

  users --> Mongo
  products --> Mongo
  categories --> Mongo
  pages --> Mongo
  cart --> Mongo
  orders --> Mongo
  subscriptions --> Mongo
```

Dashed edge: **subscriptions** and **orders** call each other during billing lifecycle.

## Services and persistence

| Service | Mongo collection | Responsibility |
|---------|------------------|----------------|
| [api](https://github.com/StretchShop/StretchShop/wiki/api.service) | — | HTTP gateway, CORS, JWT, CSRF, static assets, global search |
| [openapi](https://github.com/StretchShop/StretchShop/wiki/openapi.service) | — | `/openapi/ui` and OpenAPI JSON |
| [users](https://github.com/StretchShop/StretchShop/wiki/users.service) | `users` | Login, registration, profile, translations |
| [products](https://github.com/StretchShop/StretchShop/wiki/products.service) | `products` | Catalog, pricing, stock, import |
| [categories](https://github.com/StretchShop/StretchShop/wiki/categories.service) | `categories` | Category tree, filters, CMS links |
| [pages](https://github.com/StretchShop/StretchShop/wiki/pages.service) | `pages` | Content pages tied to categories |
| [cart](https://github.com/StretchShop/StretchShop/wiki/cart.service) | `cart` | Session cart, line items |
| [orders](https://github.com/StretchShop/StretchShop/wiki/orders.service) | `orders` | Checkout, invoices, Stripe, bank transfer, Packeta, e-invoice, guest JWT |
| [subscriptions](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) | `subscriptions` | Recurring billing lifecycle |
| [import-export](https://github.com/StretchShop/StretchShop/wiki/import-export.service) | — | Admin catalog migration. Calls products, categories, and pages |
| [metrics](https://github.com/StretchShop/StretchShop/wiki/metrics.service) | — | Health checks, Prometheus metrics |

## Shared mixins (`mixins/`)

Mixins are pieces of behavior mixed into a service. They expect `this` (logger, settings, adapter) and expose methods or actions. They are not separate Moleculer nodes, and they are not runtime libraries — those live in `modules/`. Folder rules: [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout).

| Mixin | Used by | Purpose |
|-------|---------|---------|
| `db.mixin` | All DB services | Mongo adapter via `moleculer-db` |
| `env.helpers` | api, orders, users, moleculer.config | Secret validation, Redis cacher, cookie/proxy flags |
| `helpers.mixin` | api, users, orders, products, … | Shared utilities |
| `settings.mixin` | api, products, orders, users | `resources/settings/*.json` |
| `cache.cleaner.mixin` | products, cart, orders, … | Event-driven cache invalidation |
| `price.levels.mixin` | products, orders, users, pages | Tiered pricing |
| `email.mixin` | users | Nodemailer templates |
| `pdfprint.mixin` | orders | Handlebars → PDF invoices |
| `validate.address.mixin` | orders, users | Address validation |
| `file.helpers.mixin` | api, products | File upload helpers |
| `subproject.helper` | api | Subproject path resolution |
| `openapi.enabled` | openapi, api | Whether Swagger UI is on |
| `security.headers` | api | Baseline CSP, COOP, and CORP |
| `order-work.mixin` | orders | Per-request checkout draft |

Stripe payment mixins live under `services/orders/mixins/` (`payments.stripe.*`, `payments.webhook.mixin`).

## API surface (`resources/routes/apiV1.js`)

Mounted at `/api/v1` by the api service (authentication enabled on that route group).

| Area | Example routes |
|------|----------------|
| Health | `GET /health` → `metrics.health` |
| Auth / users | `/users/login`, `/users/login/mfa`, `/users/login/mfa/resend`, `/user`, `/user/impersonate`, `/user/impersonate/restore` |
| Commerce | `/cart`, `/products`, `/category`, `/order`, `/subscription` |
| Content and admin | `/pages`, `/users`, `/user`, `/find`, `/settings`, `/coredata`, `/import-export` |
| Payments | `/order/payment/:supplier/:action`; Stripe raw webhook under `/apis/v1/order/payment/webhook-raw`; bank-transfer QR preview under `/dev/bank-transfer-qr` in development |
| Docs | `/openapi/ui` (openapi service) |
| Static | SPA fallback from `public/` via `connect-history-api-fallback` |

See [API](https://github.com/StretchShop/StretchShop/wiki/API). Impersonation and path denylists: [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation), [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions). Guest checkout cookie: `order_no_verif`.

## Shared infrastructure

- **Broker:** Moleculer `0.15`, namespace `stretchshop`
- **Cacher:** In-memory (development, monolith) or Redis (production microservices when `TRANSPORTER` is set) — `getCacherConfig()` in `mixins/env.helpers.js` / `moleculer.config.js`
- **Observability:** `GET /health` (broker, Mongo, transporter, Redis probes), Prometheus reporter (`METRICS_HOST:METRICS_PORT/metrics`, default `127.0.0.1:3030`), console tracing (development)
- **Resources:** `resources/routes/`, `resources/settings/`, `resources/pdftemplates/`
- **Configuration:** `moleculer.config.js`, `.env` (see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup))

## Deployment modes

| Mode | How | Notes |
|------|-----|-------|
| Development | `npm run dev` | All services in one process (`moleculer-runner --repl --hot services`) |
| Docker monolith | `docker/mono/` | Single container + Mongo 7 + NATS + Redis + Traefik |
| Docker micro | `docker/micro/` | One container per service; API also runs `metrics` + `openapi` |
| Docker mixed | `docker/mixed/` | api+users+metrics+openapi / catalog / commerce |

Traefik exposes port `3100` in Docker stacks. See [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability).

## Related pages

- [Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) — repository layout
- [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout) — `services`, `modules`, `scripts`, `mixins`
- [Services](https://github.com/StretchShop/StretchShop/wiki/Services) — service list and conventions
- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — checkout sequence
- [Security](https://github.com/StretchShop/StretchShop/wiki/Security)
