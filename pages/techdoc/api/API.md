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
| Logged-in user | HttpOnly signed cookie `token` (JWT) | Session. Default **8 hours**; `remember: true` → **60 days**. Claim `tv` must match `security.tokenVersion`. Also `Authorization: Token …` from the SPA |
| CSRF | HttpOnly `session` cookie + readable `csrf` cookie sent as `x-xsrf-token` | Required on `authType: "csrfCheck"` actions (login, register, existence checks, …). Scripts cannot read `session` |
| Cart | HttpOnly signed cookie `cart` | Random 32-byte id. Not derived from IP or time |
| Admin impersonation | `token` (target user, 1h) + `admin_token` (saved admin JWT) | [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) |
| Guest checkout | HttpOnly cookie `order_no_verif` (JWT with order id + email) | Lets a guest pay or view the order they just created, without a user `token` |

Per-user path denylists run after JWT resolve: [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## Auth-related endpoints

| Method / path | Action | Notes |
|---------------|--------|-------|
| `POST /api/v1/users/login` | `users.login` | CSRF check. Customers get a session. Admins get `{ mfaRequired: true, challengeId }` and an email code — no session yet |
| `POST /api/v1/users/login/mfa` | `users.loginMfa` | Body `{ challengeId, code }`. Issues the admin session after the 6-digit code |
| `POST /api/v1/users/login/mfa/resend` | `users.loginMfaResend` | New code for the same challenge (60s cooldown, 5 sends, 10-minute expiry) |
| `POST /api/v1/user/reset` | `users.resetPassword` | Emails a reset link. Does not deactivate the account or change the password. Always `{ success: true }` |
| `POST /api/v1/user/impersonate` | `users.loginAs` | Admin only |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` | Restore admin after impersonation |
| `GET /api/v1/user` / `me` | current user | May include `superadmined`, `restrictions` |
| `PUT /api/v1/user` | `users.updateUser` | Own profile, or another user if the caller is admin. Ignores `restrictions`, `security`, and `data.contentDependencies`. Admin email changes need `currentPassword` |

## Other notable routes

| Method / path | Notes |
|---------------|--------|
| `GET /health` | `metrics.health` — no auth; load-balancer probe |
| `POST /apis/v1/order/payment/webhook-raw/{supplier}` | Stripe webhook; **`apis`** (not `api`); raw body; signature verified |
| `GET /api/v1/coredata` | Languages, currencies, navigation, translations for the SPA |
| `POST /api/v1/order/progress` | Checkout step. Client sends addresses and method codes; prices and totals are calculated on the server |
| `POST /api/v1/order/invoice/download/:userId.:invoiceId` | Invoice PDF for the logged-in owner or an admin. Files are not under the public static URL |
| `POST /api/v1/order/invoice/download/xml/:userId.:invoiceId` | E-invoice XML stored beside that PDF. Same owner-or-admin rule |
| `POST /api/v1/order/invoice/expeded/:orderId` | Admin. Marks the order expeded. Packeta creates the packet and stores the label |
| `POST /api/v1/order/delivery/label/:orderId` | Admin. Shipping-label PDF |
| `GET /api/v1/dev/bank-transfer-qr/:orderId` | SVG preview. `development` and `dockerdev` only; 404 otherwise. No login, does not save the QR |
| `GET /api/v1/import-export/providers` | Admin. StretchShop, Shoptet, and WooCommerce providers |
| `POST /api/v1/import-export/export` | Admin. JSON body `{ provider, entities }`, file returned as base64 |
| `POST /api/v1/import-export/import` | Admin multipart upload (`provider`, `entities`, `file`) |

## CORS

Credentialed CORS is enabled in `development` / `dockerdev` (default origin `http://localhost:8080` or `http://localhost:3000` for dockerdev). In other environments set `CORS_ORIGIN` to a comma-separated allowlist. Production rejects `*`. See [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

## Related pages

- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway, cookies, authentication pipeline
- [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) — generated docs
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow
- [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer), [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice), [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta)
- [import-export.service](https://github.com/StretchShop/StretchShop/wiki/import-export.service)
- [Security](https://github.com/StretchShop/StretchShop/wiki/Security)
