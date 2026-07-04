[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# .env file

Environment files define how your application runs. You want different settings for development than for production.

Here is the list of items that can be set in the `.env` file in the root of the project:

`./.env`

## Basic settings

```
NODE_ENV=development
PORT=3000
NAMESPACE=stretchshop
LOGLEVEL=info
JWT_SECRET=jwt-secret-SOMETHING
COOKIES_KEY=change-me-to-a-long-random-string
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

`REDIS_URL` is required when running production microservices (`NODE_ENV=production` and `TRANSPORTER` is set). In development and monolith mode, an in-memory cacher is used instead.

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
SITE_IMG_EMAIL_HEADER=stretchshop_email_header.jpg
```

## Cookies and HTTPS

```
COOKIES_SECURE=false
COOKIES_SAME_SITE=lax
HTTPS_KEY=/etc/letsencrypt/live/yoursite.tld/privkey.pem
HTTPS_CERT=/etc/letsencrypt/live/yoursite.tld/cert.pem
```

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

## Production secrets

When `NODE_ENV=production`, the application enforces required secrets via `getRequiredSecret()` in `mixins/env.helpers.js`. Missing values cause startup to fail:

| Variable | When required |
|----------|---------------|
| `JWT_SECRET` | Always in production |
| `COOKIES_KEY` | Always in production (signed cookies) |
| `REDIS_URL` | Production microservices (`TRANSPORTER` set) |

In development, test, and dockerdev environments, dev fallbacks are used when these variables are not set.
