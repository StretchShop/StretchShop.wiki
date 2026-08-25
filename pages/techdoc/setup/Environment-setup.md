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
PATH_DICTIONARY=./public/project_dictionary.json

SITE_URL=http://localhost:8080
SITE_NAME=StretchShop
SITE_SUPPORT_EMAIL=support@stretchshop.app
SITE_IMG_LOGO=logo.svg
SITE_IMG_EMAIL_HEADER=logo-words-horizontal.svg
```

## Cookies, proxy, CORS, HTTPS

```
COOKIES_SECURE=false
COOKIES_SAME_SITE=lax
# Set true only behind a trusted reverse proxy that sets X-Forwarded-For / X-Real-IP:
# TRUST_PROXY=true
# Comma-separated allowlist for credentialed CORS (required outside development/dockerdev):
# CORS_ORIGIN=https://shop.example.com
HTTPS_KEY=/etc/letsencrypt/live/yoursite.tld/privkey.pem
HTTPS_CERT=/etc/letsencrypt/live/yoursite.tld/cert.pem
```

| Variable | Behavior |
|----------|----------|
| `COOKIES_SECURE` | Must be the string `true` to mark cookies Secure and send HSTS |
| `TRUST_PROXY` | Must be `true` to trust `X-Forwarded-For` / `X-Real-IP` |
| `CORS_ORIGIN` | Comma-separated origins. In `development` / `dockerdev`, CORS is on with a localhost default if unset. Elsewhere CORS is **off** unless this is set. `*` is rejected in production |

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
```

## Order forwarding

```
SENDING_ORDER_URL=https://example.tld/api/v1/orders
SENDING_ORDER_PORT=80
SENDING_ORDER_LOGIN=yourOrdersUser
SENDING_ORDER_PWD=yourPASS4ordersUSER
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

Live docs: `GET /openapi/ui` and `GET /openapi/openapi.json` when enabled. In Docker micro/mixed, the API container `SERVICES` list must include `openapi`. See [openapi.service](https://github.com/StretchShop/StretchShop/wiki/openapi.service) and [docs/openapi](https://github.com/StretchShop/StretchShop/blob/master/docs/openapi/README.md).

## Production secrets

When `NODE_ENV=production`, `getRequiredSecret()` in `mixins/env.helpers.js` refuses to start without values:

| Variable | When required |
|----------|---------------|
| `JWT_SECRET` | Always in production. Well-known placeholders (`jwt-secret-SOMETHING`, `generate-with-openssl-rand-hex-32`, `CHANGE-ME…`) are rejected |
| `COOKIES_KEY` | Always in production (signed cookies). Same placeholder rules |
| `REDIS_URL` | Production microservices (`TRANSPORTER` set) |

In `development`, `test`, and `dockerdev`, documented fallbacks are used when these variables are not set. Those fallbacks are **not** for the public internet.
