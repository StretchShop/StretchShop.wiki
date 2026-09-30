[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# OpenAPI service

Generates live API docs with [`@spailybot/moleculer-auto-openapi`](https://github.com/spailybot/moleculer-auto-openapi). It does not persist data.

## Module

```
services/openapi/openapi.service.js
mixins/openapi.enabled.js
docs/openapi/          # components, action metadata, README
```

## When it is enabled

See `isOpenApiEnabled()` in `mixins/openapi.enabled.js`:

| Condition | Docs |
|-----------|------|
| `OPENAPI_ENABLED=true` | On |
| `OPENAPI_ENABLED=false` | Off |
| `NODE_ENV` is `development`, `dockerdev`, or `test` | On (unless forced off) |
| `SITE_URL` contains `demo.stretchshop.app` | On |
| Production, unset | Off — set `OPENAPI_ENABLED=true` to publish |

## Endpoints

| Path | Purpose |
|------|---------|
| `GET /openapi/ui` | Swagger UI |
| `GET /openapi/openapi.json` | OpenAPI 3 JSON |

Auth schemes in the spec: `CookieAuth` (JWT `token` cookie) and `CsrfHeader` (`x-xsrf-token`).

`GET /openapi/ui` loads only `/openapi/openapi.json`. A `url` query that points anywhere else (another host, `javascript:`, HTML) is rejected. The HTML response uses a per-response Content-Security-Policy nonce for its scripts.

## Docker

In **micro** and **mixed** compose files the API container must list `openapi` in `SERVICES` (for example `api,metrics,openapi`). Env flags alone are not enough — without the service the gateway returns `503 ServiceUnavailableError`.

## Maintaining the spec

```bash
npm run openapi:build    # refresh components + action metadata from SwaggerHub
npm run openapi:export   # write generated spec for drift checks
```

Details: [docs/openapi/README.md](https://github.com/StretchShop/StretchShop/blob/master/docs/openapi/README.md).

## Related pages

- [API](https://github.com/StretchShop/StretchShop/wiki/API)
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup)
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service)
