[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) -
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Architecture

Overview of the StretchShop backend: request flow, Moleculer services, persistence, and shared mixins. Exported from the StretchShop codebase architecture canvas (Moleculer namespace `stretchshop`).

## Layered request flow

All HTTP traffic enters the **api** gateway (`moleculer-web`, default port `3000`). Domain services run in one Node process (npm dev / monolith Docker) or communicate over **NATS** when split into microservice containers (`docker/micro`).

```mermaid
flowchart TB
  Browser["Browser / SPA<br/>public/app/"]
  API["api<br/>moleculer-web · :3000"]
  Domain["Domain services<br/>users · products · cart · …"]
  Mongo[(MongoDB<br/>moleculer-db)]
  Redis[(Redis<br/>production cache)]
  Stripe["Stripe<br/>webhooks / payments"]

  Browser --> API
  API --> Domain
  Domain --> Mongo
  Domain --> Redis
  Stripe --> API
  Domain --> Stripe
```

| Layer | Component | Role |
|--------|-----------|------|
| Client | Browser / SPA | Compiled frontend from `public/app/`, HTML5 history fallback |
| Gateway | `api` | REST `/api/v1`, CORS, JWT, static assets, global search, `/health` |
| Domain | Moleculer services | Business logic (see below) |
| Data | MongoDB | Collections per service via `mixins/db.mixin.js` |
| Cache | Redis / Memory | Shared action cache; Redis in production microservices |
| External | Stripe | Payment intents; raw webhooks at `/apis/v1/order/payment/webhook-raw` |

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
| [api](https://github.com/StretchShop/StretchShop/wiki/api.service) | — | HTTP gateway, CORS, JWT, static assets, global search |
| [users](https://github.com/StretchShop/StretchShop/wiki/users.service) | `users` | Login, registration, profile, translations |
| [products](https://github.com/StretchShop/StretchShop/wiki/products.service) | `products` | Catalog, pricing, stock, import |
| [categories](https://github.com/StretchShop/StretchShop/wiki/categories.service) | `categories` | Category tree, filters, CMS links |
| [pages](https://github.com/StretchShop/StretchShop/wiki/pages.service) | `pages` | Content pages tied to categories |
| [cart](https://github.com/StretchShop/StretchShop/wiki/cart.service) | `cart` | Session cart, line items |
| [orders](https://github.com/StretchShop/StretchShop/wiki/orders.service) | `orders` | Checkout, invoices, Stripe payments |
| [subscriptions](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) | `subscriptions` | Recurring billing lifecycle |
| [metrics](https://github.com/StretchShop/StretchShop/wiki/metrics.service) | — | Health checks, Prometheus metrics |

## Shared mixins (`mixins/`)

Mixins are composed into services — they are not separate Moleculer nodes.

| Mixin | Used by | Purpose |
|-------|---------|---------|
| `db.mixin` | All DB services | Mongo adapter via `moleculer-db` |
| `env.helpers` | api, orders, users, moleculer.config | Secret validation, Redis cacher config |
| `helpers.mixin` | api, users, orders, products, … | Shared utilities |
| `settings.mixin` | api, products, orders, users | `resources/settings/*.json` |
| `cache.cleaner.mixin` | products, cart, orders, … | Event-driven cache invalidation |
| `price.levels.mixin` | products, orders, users, pages | Tiered pricing |
| `email.mixin` | users | Nodemailer templates |
| `pdfprint.mixin` | orders | Handlebars → PDF invoices |
| `validate.address.mixin` | orders, users | Address validation |
| `file.helpers.mixin` | api, products | File upload helpers |
| `subproject.helper` | api | Subproject path resolution |

Stripe payment mixins live under `services/orders/mixins/` (`payments.stripe.*`, `payments.webhook.mixin`).

## API surface (`resources/routes/apiV1.js`)

Mounted at `/api/v1` by the api service (authentication enabled on that route group).

| Area | Example routes |
|------|----------------|
| Health | `GET /health` → `metrics.health` |
| Auth / users | `/users/login`, `/user`, `/user/impersonate`, `/user/impersonate/restore` |
| Commerce | `/cart`, `/products`, `/category`, `/order`, `/subscription` |
| Content and admin | `/pages`, `/users`, `/user`, `/find`, `/settings`, `/coredata` |
| Payments | `/order/payment/:supplier/:action`; Stripe raw webhook under `/apis/v1/order/payment/webhook-raw` |
| Static | SPA fallback from `public/` via `connect-history-api-fallback` |

See [API](https://github.com/StretchShop/StretchShop/wiki/API) for endpoint documentation. Impersonation and path denylists are covered in [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) and [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## Shared infrastructure

- **Broker:** Moleculer `0.15`, namespace `stretchshop`
- **Cacher:** In-memory (development, monolith) or Redis (production microservices when `TRANSPORTER` is set) — configured in `mixins/env.helpers.js` via `getCacherConfig()`
- **Observability:** `GET /health` (broker, Mongo, transporter, Redis probes), Prometheus reporter (`:3030/metrics`), console tracing (development)
- **Resources:** `resources/routes/`, `resources/settings/`, `resources/pdftemplates/`
- **Configuration:** `moleculer.config.js`, `.env` (see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup))

## Deployment modes

| Mode | How | Notes |
|------|-----|-------|
| Development | `npm run dev` | All services in one process (`moleculer-runner --hot services`) |
| Docker monolith | `docker/mono/` | Single container + Mongo 7 + NATS + Redis + Traefik |
| Docker micro | `docker/micro/` | One container per service; Mongo, NATS, Redis, Traefik required |
| Docker mixed | `docker/mixed/` | Hybrid grouping (api+users+metrics / catalog / commerce) |

Traefik exposes port `3100` in Docker stacks. For scalability background see [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability).

## Related pages

- [Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) — repository layout
- [Services](https://github.com/StretchShop/StretchShop/wiki/Services) — service list and conventions
- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — checkout sequence
