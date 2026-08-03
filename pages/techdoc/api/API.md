[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# API

StretchShop uses a REST API for communication between the backend and other applications.

## OpenAPI documentation

Live OpenAPI UI (when the demo or your instance exposes it):

https://demo.stretchshop.app/openapi/ui

Historical SwaggerHub snapshot:

https://app.swaggerhub.com/apis/marcelzubrik/StretchShop_API/1.0.0-oas3

## Auth-related endpoints

| Method / path | Action | Notes |
|---------------|--------|-------|
| `POST /api/v1/users/login` | `users.login` | Normal login (no impersonation flag) |
| `POST /api/v1/user/impersonate` | `users.loginAs` | Admin only — see [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` | Restore admin after impersonation |
| `GET /api/v1/user` / `me` | current user | May include `superadmined`, `restrictions` |

Routes use `mappingPolicy: "restrict"`. Per-user path denylists are enforced after auth — see [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## Related pages

- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway, cookies, authentication pipeline
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow
