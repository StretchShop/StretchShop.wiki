# Features

## Products

- Display only Active Products — activity can be set by start and end date
- Price Levels:
    - define your own user type for price levels and set it as user subtype
    - calculate their prices automatically — requires developer role to run command line
- Product types: standard product and subscription
- Physical and digital subtypes with matching delivery/payment methods
- Multilingual names and descriptions (sk, en, de, es)
- Category tree organization and filtering
- Stock management and import

## Orders

- Multi-step checkout (user data, delivery and payment, summary)
- Cash on delivery and Stripe online payments (Payment Element on order detail; webhook-verified)
- PDF invoice generation per language (stored outside the public static folder; owner or admin download)
- Server-side prices, taxes, and fees (the browser does not set the charged amount)
- Order forwarding to external systems via `SENDING_ORDER_URL`
- Guest and registered user checkout (guest order cookie `order_no_verif`)

## Subscriptions

- Recurring billing with configurable cycles, period, and duration
- Stripe subscription integration
- Automatic suspension of unpaid subscriptions

## Pages and content

- CMS pages with WYSIWYG blocks
- Multilingual page content
- Navigation configuration (main menu and footer)

## Users

- Registration, login, profile management
- Password length 8–72 characters, with a small denylist of common passwords
- Administrator sign-in: password, then a 6-digit code by email
- Role-based access (visitor, user, admin, developer)
- Price level discounts by user subtype
- Admin impersonation (login as non-admin user, restore session)
- Per-user API route restrictions (path/method denylist)

## Infrastructure

- Health check endpoint (`GET /health`)
- Prometheus metrics (default `127.0.0.1:3030/metrics`; `METRICS_ENABLED` / `METRICS_HOST`)
- Live OpenAPI / Swagger UI (`GET /openapi/ui` when enabled)
- Redis caching for production microservices
- Docker deployment modes (monolith, micro, mixed)
- Automated testing with Jest (60% coverage threshold) and GitHub Actions CI
- Production secret checks (`JWT_SECRET`, `COOKIES_KEY`; Redis when using a transporter)
- Baseline Content-Security-Policy, COOP, and CORP on API and SPA responses
