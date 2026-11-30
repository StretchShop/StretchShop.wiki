[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# .env file

Environment files define how the application runs. Development, test, Docker, and production need different values. The template in the repo is [`.env.example`](https://github.com/StretchShop/StretchShop/blob/master/.env.example). Docker stacks use `docker/<mode>/docker-compose.env`.

Never commit real secrets. Generate signing keys with:

```bash
openssl rand -hex 32
```

`./.env`

## `NODE_ENV` values

| Value | Typical use |
|-------|-------------|
| `development` | `npm run dev` on a laptop |
| `dockerdev` | Containerized local stack |
| `test` | Jest (`npm test`) and CI |
| `production` | Live shop; required secrets are enforced |

OpenAPI docs and some looser defaults apply in `development`, `dockerdev`, and `test`. Production must set secrets explicitly.

## Basic settings

```
NODE_ENV=development
PORT=3000
NAMESPACE=stretchshop
LOGLEVEL=info
JWT_SECRET=generate-with-openssl-rand-hex-32
COOKIES_KEY=generate-with-openssl-rand-hex-32
SERVICEDIR=services
```

## Database and messaging

```
MONGO_URI=mongodb://yourMONGOlogin:yourMONGOpassword@mongo:27017/stretchshop?authMechanism=DEFAULT&authSource=admin
TRANSPORTER=nats://yourNATSname:yourNATSpassword@nats-server:4222
REDIS_URL=redis://redis:6379
CACHER_PREFIX=stretchshop
CACHER_TTL=3600
```

`REDIS_URL` is required when running production microservices (`NODE_ENV=production` **and** `TRANSPORTER` is set). In development and monolith mode, an in-memory cacher is used instead.

## Assets and site

```
ASSETS_PATH=/var/www/html/stretchshop/static
ASSETS_URL=http://yoursite:3000/static/
PATH_RESOURCES=../resources
PATH_PUBLIC=./public
# Invoice PDFs live outside the public static folder (download requires login):
# PATH_INVOICES=./data/invoices
PATH_DICTIONARY=./public/project_dictionary.json

SITE_URL=http://localhost:8080
SITE_NAME=StretchShop
SITE_SUPPORT_EMAIL=support@stretchshop.app
SITE_IMG_LOGO=logo.svg
SITE_IMG_EMAIL_HEADER=logo-words-horizontal.svg
```

`PATH_INVOICES` defaults to `resources/invoices` under `PATH_RESOURCES`. Those PDFs are not published through `ASSETS_URL`. See [Assets](https://github.com/StretchShop/StretchShop/wiki/Assets).

## Cookies, proxy, CORS, HTTPS

```
COOKIES_SECURE=false
COOKIES_SAME_SITE=lax
# Set true only behind a trusted reverse proxy that sets X-Real-IP (preferred) or X-Forwarded-For.
# The API uses X-Real-IP, otherwise the last X-Forwarded-For hop — never the spoofable first hop.
# TRUST_PROXY=true
# Auth rate limits (production defaults: login 5 failed / 15min per email+IP; register 3 / hour per IP).
# Outside production, limits are relaxed unless RATE_LIMIT_STRICT=true.
# RATE_LIMIT_STRICT=true
# RATE_LIMIT_LOGIN_LIMIT=5
# RATE_LIMIT_LOGIN_WINDOW_MS=900000
# Comma-separated allowlist for credentialed CORS (required outside development/dockerdev):
# CORS_ORIGIN=https://shop.example.com
# Cross-Origin-Embedder-Policy is off unless every embed (Stripe, reCAPTCHA) sends CORP:
# COEP_REQUIRE_CORP=true
HTTPS_KEY=/etc/letsencrypt/live/yoursite.tld/privkey.pem
HTTPS_CERT=/etc/letsencrypt/live/yoursite.tld/cert.pem
```

| Variable | Behavior |
|----------|----------|
| `COOKIES_SECURE` | Must be the string `true` to mark cookies Secure and send HSTS |
| `COOKIES_SAME_SITE` | Cookie `SameSite`. Example file uses `lax`. Set `None` only when the frontend and API are cross-site |
| `TRUST_PROXY` | Must be `true` to trust proxy client-IP headers. Prefers `X-Real-IP`, otherwise the **last** `X-Forwarded-For` hop |
| `CORS_ORIGIN` | Comma-separated origins. In `development` / `dockerdev`, CORS is on with a localhost default if unset. Elsewhere CORS is **off** unless this is set. `*` is rejected in production |
| `RATE_LIMIT_<ACTION>_LIMIT` / `RATE_LIMIT_<ACTION>_WINDOW_MS` | Override an in-process auth limit. Action names become env suffixes (`login` → `LOGIN`, `loginMfa` → `LOGIN_MFA`, `resetPassword` → `RESET_PASSWORD`) |
| `RATE_LIMIT_STRICT` | `true` keeps production-sized limits outside production (local and CI otherwise use higher floors) |
| `COEP_REQUIRE_CORP` | `true` sends `Cross-Origin-Embedder-Policy: require-corp`. Leave unset until Stripe and reCAPTCHA embeds are compatible |
| `MFA_DEBUG_RETURN_CODE` | `1` outside production adds `debugCode` to the admin email-code response. Ignored when `NODE_ENV=production` |

## Email

```
EMAIL_DEFAULTS_FROM="Your support" <support@example.tld>
EMAIL_DEFAULTS_SUBJECT='StretchShop - '
EMAIL_SMTP_HOST=smtp.example.tld
EMAIL_SMTP_PORT=587
EMAIL_SMTP_SECURE=false
EMAIL_SMTP_AUTH_USER=support@example.tld
EMAIL_SMTP_AUTH_PASS=yourPASS4smptACCOUNT
EMAIL_SMTP_CIPHERS=SSLv3
# Local and CI only. Ignored in production. Lets tests finish the admin email step:
# MFA_DEBUG_RETURN_CODE=1
```

## Order forwarding

```
SENDING_ORDER_URL=https://example.tld/api/v1/orders
SENDING_ORDER_PORT=80
SENDING_ORDER_LOGIN=yourOrdersUser
SENDING_ORDER_PWD=yourPASS4ordersUSER
```

## E-invoice

Structured EN 16931 / Peppol BIS Billing 3.0 XML is written next to the PDF invoice. It is submitted only when `E_INVOICE_URL` is set. The shop does not speak Peppol AS4 — point the URL at a certified access point. See [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice).

```
# E_INVOICE_FORMAT=en16931-peppolBisBilling30
# E_INVOICE_URL=https://api.example-access-point.eu/invoices
# E_INVOICE_METHOD=POST
# Auth, first match wins: OAuth2 client credentials, bearer, API key, HTTP Basic.
# mTLS is applied as well when both cert and key are set.
# E_INVOICE_OAUTH_TOKEN_URL=https://auth.example-access-point.eu/oauth/token
# E_INVOICE_CLIENT_ID=
# E_INVOICE_CLIENT_SECRET=
# E_INVOICE_OAUTH_SCOPE=
# E_INVOICE_OAUTH_CLIENT_AUTH=body
# E_INVOICE_TOKEN=
# E_INVOICE_API_KEY=
# E_INVOICE_API_KEY_HEADER=X-API-Key
# E_INVOICE_USER=
# E_INVOICE_PASSWORD=
# E_INVOICE_CLIENT_CERT=./certs/ap.crt
# E_INVOICE_CLIENT_KEY=./certs/ap.key
# E_INVOICE_CLIENT_KEY_PASSPHRASE=
# E_INVOICE_CLIENT_CA=
```

## Packeta

`PACKETA_API_PASSWORD` is the secret API password for `createPacket`, the label PDF, and tracking. Do not put it in `resources/settings/orders.json` — that file is sent to the browser. The public widget key belongs on the delivery method as `data.widgetApiKey`. See [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta).

```
# PACKETA_API_PASSWORD=yourPacketaApiPassword
# Sender name. If unset, the packeta method's data.eshop in orders.json is used.
# PACKETA_ESHOP=my-eshop.com
# PATH_LABELS=./data/labels
```

## Stripe payments

```
STRIPE_ENV=test
STRIPE_PUBLISHABLE_KEY=stripePublishableKey
STRIPE_SECRET_KEY=stripeSecretKey
STRIPE_WEBHOOK_ENDPOINT_SECRET=stripeWebhookEndpointSecret
```

## reCAPTCHA and analytics

```
RECAPTCHA_URL=https://www.google.com/recaptcha/api/siteverify
RECAPTCHA_SECRET=YOURrecaptchaSECRET
RECAPTCHA_PUBLIC=yourRECAPTCHApublicFROMsameSOURCE
GOOGLE_TAG=G-YOURgoogleTAGid
```

## OpenAPI and metrics

```
# Enable Swagger UI in production (on by default in development/dockerdev/test):
# OPENAPI_ENABLED=true
# Prometheus on METRICS_HOST:METRICS_PORT (off in development/dockerdev/test; on in production unless METRICS_ENABLED=false):
# METRICS_ENABLED=true
# METRICS_HOST=127.0.0.1
# METRICS_PORT=3030
```

| Variable | Behavior |
|----------|----------|
| `OPENAPI_ENABLED` | `true` / `false` override. If unset: on in `development`, `dockerdev`, `test`, or when `SITE_URL` contains `demo.stretchshop.app` |
| `METRICS_ENABLED` | `true` force on, `false` force off. Default: on in production, off in local/test |
| `METRICS_HOST` | Prometheus bind address (default `127.0.0.1` — scrape locally or via sidecar, not the public interface) |

## Server rendering

Anonymous public pages can be served as hydrated HTML when `SSR_RENDER_URL` points at the Vue renderer. Leave it unset to keep the client shell. See [Server rendering](https://github.com/StretchShop/StretchShop/wiki/Server-rendering).

```
# SSR_RENDER_URL=http://127.0.0.1:3900/render
# SSR_RENDER_SECRET=
# SSR_RENDER_TIMEOUT_MS=15000
# SSR_CACHE_DIR=
# SSR_CACHE_TTL_MS=3600000
```

The renderer process (not this API) needs `SSR_API_ORIGIN` (default `http://127.0.0.1:3000`) and the same `SSR_RENDER_SECRET`. Do not publish the renderer on the shop vhost.

Live docs: `GET /openapi/ui` and `GET /openapi/openapi.json` when enabled. In Docker micro/mixed, the API container `SERVICES` list must include `openapi`. See [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) and [docs/openapi](https://github.com/StretchShop/StretchShop/blob/master/docs/openapi/README.md).

## Production secrets

When `NODE_ENV=production`, `getRequiredSecret()` in `mixins/env.helpers.js` refuses to start without values:

| Variable | When required |
|----------|---------------|
| `JWT_SECRET` | Always in production. Well-known placeholders (`jwt-secret-SOMETHING`, `generate-with-openssl-rand-hex-32`, `CHANGE-ME…`) are rejected |
| `COOKIES_KEY` | Always in production (signed cookies). Same placeholder rules |
| `REDIS_URL` | Production microservices (`TRANSPORTER` set) |

In `development`, `test`, and `dockerdev`, documented fallbacks are used when these variables are not set. Those fallbacks are **not** for the public internet.
