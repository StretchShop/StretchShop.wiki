For basic information about how to run StretchShop, first see https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop

[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)

# Scalability

StretchShop can run as a single Node.js process or split across Docker containers. Choose the mode that fits your traffic, team size, and operations capacity.

## Deployment modes

| Mode | Path | When to use |
|------|------|-------------|
| npm dev | `npm run dev` | Local development; all services in one process with hot reload |
| Docker monolith | `docker/mono/` | Small production or demo; single StretchShop container |
| Docker micro | `docker/micro/` | Scale individual services independently |
| Docker mixed | `docker/mixed/` | Balance between simplicity and separation |

## npm development

```bash
npm run dev
```

Runs `moleculer-runner --repl --hot services` — all services share one process. Uses an in-memory cacher. MongoDB is required; NATS and Redis are not.

## Docker monolith (`docker/mono/`)

One `stretchshop` container runs all services. The compose stack includes:

- **MongoDB 7** — primary database
- **NATS** — message transporter (available for future scaling)
- **Redis 7.4** — cache layer when production microservice mode is enabled
- **Traefik 3** — reverse proxy on port `3100`

Suitable for small shops where operational simplicity matters more than horizontal scaling.

## Docker micro (`docker/micro/`)

Each service runs in its own container: `api` (also `metrics` + `openapi`), `users`, `products`, `pages`, `categories`, `cart`, `orders`, `subscriptions`. Containers communicate over **NATS**.

`import-export` is loaded automatically when the broker starts the whole `services/` directory (`npm run dev` and the monolith). The micro and mixed compose files do not list it in `SERVICES`, so those stacks do not expose `/api/v1/import-export` until you add the service (the catalog container is the natural place).

Requirements for production microservices:

| Component | Purpose |
|-----------|---------|
| `TRANSPORTER` | NATS connection string in `.env` |
| `REDIS_URL` | Shared action cache across nodes (`NODE_ENV=production`) |
| MongoDB | Shared database |
| Traefik | Routes HTTP to the API gateway container |

When `NODE_ENV=production` and `TRANSPORTER` is set, Redis caching is enabled automatically via `mixins/env.helpers.js`.

## Docker mixed (`docker/mixed/`)

A hybrid layout grouping related services:

| Container | Services |
|-----------|----------|
| `api` | api, users, metrics, openapi |
| `products` | products, pages, categories |
| `orders` | cart, orders, subscriptions |

`import-export` is not in this list. Add it to the catalog container (`products,pages,categories`) when that stack should accept catalog migration uploads. Invoice files: monolith and mixed share one host directory; micro writes them on the `orders` named volume `invoices`, which is not the host path mounted on `api`. See [Assets](https://github.com/StretchShop/StretchShop/wiki/Assets).

Useful when you want to scale the commerce stack separately from the catalog, without managing eight individual containers.

## Choosing a mode

```mermaid
flowchart TD
  start[Start here]
  dev{Developing locally?}
  small{Small production shop?}
  scale{Need independent service scaling?}

  start --> dev
  dev -->|yes| npmDev["npm run dev"]
  dev -->|no| small
  small -->|yes| mono["docker/mono/"]
  small -->|no| scale
  scale -->|partial| mixed["docker/mixed/"]
  scale -->|full| micro["docker/micro/"]
```

## Health monitoring

All deployment modes expose `GET /health` on the API gateway. In micro and mixed modes, health checks verify MongoDB, NATS transporter, and Redis connectivity. Prometheus metrics bind to `METRICS_HOST` (default `127.0.0.1`) port `METRICS_PORT` (default `3030`). See [metrics.service](https://github.com/StretchShop/StretchShop/wiki/metrics.service) and [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service).

## Related pages

- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — service graph and infrastructure
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — `TRANSPORTER`, `REDIS_URL`, secrets
- [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation) — Docker quick start
