[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# API

StretchShop uses a REST API for the Vue SPA and any other client. Routes are declared in `resources/routes/apiV1.js` with `mappingPolicy: "restrict"` — only aliased paths are callable.

## OpenAPI documentation

When OpenAPI is enabled ([Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup)):

| Endpoint | Purpose |
|----------|---------|
| `GET /openapi/ui` | Swagger UI |
| `GET /openapi/openapi.json` | OpenAPI 3 document |

On the public demo: https://demo.stretchshop.app/openapi/ui

In Docker **micro** / **mixed** layouts the API container must load the `openapi` service (`SERVICES` includes `openapi`) or the gateway returns `503`. See [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) and [docs/openapi/README.md](https://github.com/StretchShop/StretchShop/blob/master/docs/openapi/README.md).

Historical SwaggerHub snapshot (not always in sync with git):

https://app.swaggerhub.com/apis/marcelzubrik/StretchShop_API/1.0.0-oas3

## Auth, CSRF, and cookies

| Mechanism | Cookie / header | Role |
|-----------|-----------------|------|
| Logged-in user | HttpOnly signed cookie `token` (JWT) | Session. Also `Authorization: Token …` from the SPA |
| CSRF | Session cookie + `x-xsrf-token` header | Required on `authType: "csrfCheck"` actions (login, register, existence checks, …) |
| Admin impersonation | `token` (target user, 1h) + `admin_token` (saved admin JWT) | [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) |
| Guest checkout | HttpOnly cookie `order_no_verif` (JWT with order id + email) | Lets a guest pay or view the order they just created, without a user `token` |

Per-user path denylists run after JWT resolve: [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## Auth-related endpoints

| Method / path | Action | Notes |
|---------------|--------|-------|
| `POST /api/v1/users/login` | `users.login` | CSRF check |
| `POST /api/v1/user/impersonate` | `users.loginAs` | Admin only |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` | Restore admin after impersonation |
| `GET /api/v1/user` / `me` | current user | May include `superadmined`, `restrictions` |

## Other notable routes

| Method / path | Notes |
|---------------|--------|
| `GET /health` | `metrics.health` — no auth; load-balancer probe |
| `POST /apis/v1/order/payment/webhook-raw/{supplier}` | Stripe webhook; **`apis`** (not `api`); raw body; signature verified |
| `GET /api/v1/coredata` | Languages, currencies, navigation, translations for the SPA |

## CORS

Credentialed CORS is enabled in `development` / `dockerdev` (default origin `http://localhost:8080` or `http://localhost:3000` for dockerdev). In other environments set `CORS_ORIGIN` to a comma-separated allowlist. Production rejects `*`. See [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

## Related pages

- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway, cookies, authentication pipeline
- [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) — generated docs
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow
- [Security](https://github.com/StretchShop/StretchShop/wiki/Security)
