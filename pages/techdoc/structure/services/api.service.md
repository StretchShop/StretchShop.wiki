[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# API service

Gateway service for all external HTTP traffic. Routes requests to domain services via Moleculer actions. Built on `moleculer-web`.

## Module structure

```
services/api/
├── api.service.js
├── ssr-html.js               # cache, renderer, or client shell
├── ssr-cache.js
├── ssr-paths.js              # public paths and login cookies
└── methods/
    ├── core.methods.js       # authenticate, cookies, uploads, SSR cache wipe
    ├── helpers.methods.js
    └── settings.methods.js
```

## Settings

Settings strongly affect how the application works and are bound to `.env` variables.

| Setting | Description |
|---------|-------------|
| `https` | Direct HTTPS (development only; use reverse proxy in production) |
| `cors` | Credentialed CORS: on in `development`/`dockerdev`; otherwise requires `CORS_ORIGIN` (no `*` in production) |
| `port` | Listen port (default `3000`) |
| `routes` | Route definitions including `/api/v1`, `/health`, webhooks |
| `assets` | Static file serving from `public/` |

API route groups use `mappingPolicy: "restrict"` — only explicitly aliased paths are callable. Responses include baseline security headers from `mixins/security.headers.js`: `nosniff`, `X-Frame-Options: DENY`, a Content-Security-Policy for the shop, Stripe, and Google reCAPTCHA / gtag, `Cross-Origin-Opener-Policy: same-origin`, and `Cross-Origin-Resource-Policy: same-origin`. `Cross-Origin-Embedder-Policy` is sent only when `COEP_REQUIRE_CORP=true`. HSTS is sent when `COOKIES_SECURE=true`.

## Special routes

| Route | Handler | Notes |
|-------|---------|-------|
| `GET /health` | `metrics.health` | No authentication; infrastructure health probe |
| `/api/v1/*` | Domain services | JWT / cookie authentication + CSRF where `authType` requires it |
| `POST /api/v1/user/impersonate` | `users.loginAs` | Admin login-as |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` | Restore admin session |
| `/apis/v1/order/payment/webhook-raw` | Stripe webhook | Raw body parser; note `apis` not `api` |
| `/openapi/*` | [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) | When that service is loaded and enabled |
| `/*` (fallback) | SPA static files | History fallback, then `serveStorefrontHtml` when SSR is on. See [Server rendering](https://github.com/StretchShop/StretchShop/wiki/Server-rendering) |
| `POST /api/v1/import-export/import` | `processImportExportUpload` | Admin multipart catalog import |

## Authentication pipeline

1. Resolve JWT from cookie `token` (or Authorization header).
2. For `csrfCheck` / `csrfOnly` actions, validate the CSRF proof. The `session` cookie is HttpOnly; the readable `csrf` cookie is what the client sends as `x-xsrf-token`.
3. Load user fields including `restrictions`, and propagate impersonation claims (`actAs`, `adminId`, `superadmined`) onto `ctx.meta`.
4. Enforce per-user path denylist — matching `restrictions` → `RESTRICTION_VIOLATION`. See [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).
5. Action-level `auth: "required"` rejects missing users.

Cookies are signed with `COOKIES_KEY`. `COOKIES_SECURE` must be the string `true` to set the Secure flag. Impersonation may set both `token` and `admin_token` in one response; the gateway merges multiple `Set-Cookie` headers so both survive on non-HTTPS.

Guest checkout uses a separate cookie `order_no_verif` issued by the orders service — see [API](https://github.com/StretchShop/StretchShop/wiki/API) and [orders.service](https://github.com/StretchShop/StretchShop/wiki/orders.service).

## Methods

### authorize / authenticate

JWT-based authentication with HTTPS and signed cookies (`COOKIES_KEY`). Applies role context and route restrictions.

### processUpload

Global file upload handler. Saves files to the assets directory organized by service and entity type. Valid user types for uploads typically include `user`, `author`, and `admin`. A request with no file returns 400 and does not stop the process. Upload names are limited to a safe basename and an allowlisted extension. Page attachment paths cannot leave the attachments directory.

### processImportExportUpload

Admin-only multipart handler for catalog import. Accepts XML, CSV, JSON, and ZIP up to 50 MB and calls `import-export.import`. See [import-export.service](https://github.com/StretchShop/StretchShop/wiki/import-export.service).

### afterCallAction

Post-processing hook called after a mapped route. Page, product, and category saves set `{ type: "render" }`, and the hook deletes the SSR cache directory.

## Related pages

- [API](https://github.com/StretchShop/StretchShop/wiki/API) — REST endpoint overview and OpenAPI
- [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service)
- [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation)
- [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions)
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow diagram
- [Security](https://github.com/StretchShop/StretchShop/wiki/Security)
- [metrics.service](https://github.com/StretchShop/StretchShop/wiki/metrics.service) — health check details
