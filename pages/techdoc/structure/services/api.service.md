[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# API service

Gateway service for all external HTTP traffic. Routes requests to domain services via Moleculer actions. Built on `moleculer-web`.

## Module structure

```
services/api/
├── api.service.js
└── methods/
    ├── core.methods.js
    ├── helpers.methods.js
    └── settings.methods.js
```

## Settings

Settings strongly affect how the application works and are bound to `.env` variables.

| Setting | Description |
|---------|-------------|
| `https` | Direct HTTPS (development only; use reverse proxy in production) |
| `cors` | CORS headers for development hot-reload |
| `port` | Listen port (default `3000`) |
| `routes` | Route definitions including `/api/v1`, `/health`, webhooks |
| `assets` | Static file serving from `public/` |

## Special routes

| Route | Handler | Notes |
|-------|---------|-------|
| `GET /health` | `metrics.health` | No authentication; infrastructure health probe |
| `/api/v1/*` | Domain services | JWT authentication enabled |
| `/apis/v1/order/payment/webhook-raw` | Stripe webhook | Raw body parser; note `apis` not `api` |
| `/*` (fallback) | SPA static files | `connect-history-api-fallback` for Vue router |

## Methods

### authorize

JWT-based authentication with HTTPS and signed cookies (`COOKIES_KEY`).

### processUpload

Global file upload handler. Saves files to the assets directory organized by service and entity type.

### afterCallAction

Post-processing hook called after an action completes. Can be used for server-side rendering of static frontend entries.

## Related pages

- [API](https://github.com/StretchShop/StretchShop/wiki/API) — REST endpoint overview and Swagger link
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow diagram
- [metrics.service](https://github.com/StretchShop/StretchShop/wiki/metrics.service) — health check details
