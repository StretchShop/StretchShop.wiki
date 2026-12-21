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
- Cash on delivery, bank transfer, and Stripe online payments (Payment Element on order detail; webhook-verified)
- Bank transfer QR on the order and the invoice: PAY by square for Slovakia and Czechia, EPC SEPA everywhere else
- PDF invoice generation per language, plus an EN 16931 / Peppol BIS Billing 3.0 XML e-invoice stored beside it (submitted only when `E_INVOICE_URL` is set)
- Server-side prices, taxes, and fees (the browser does not set the charged amount)
- Order forwarding to external systems via `SENDING_ORDER_URL`
- Guest and registered user checkout (guest order cookie `order_no_verif`)
- Packeta pickup points, packet creation on expedition, shipping-label PDF, and tracking

## Catalog migration

- Admin import and export for StretchShop JSON, Shoptet product XML, and WooCommerce CSV / WXR / ZIP
- Shoptet covers products and categories. WooCommerce and the native JSON format also cover pages

## Subscriptions

- Recurring billing with configurable cycles, period, and duration
- Stripe subscription integration
- Automatic suspension of unpaid subscriptions

## Pages and content

- CMS pages with WYSIWYG blocks, including an Editor.js products slider; empty editor content is stored as `null`
- Page subtype selects the HTML template (`slug` uses `_slugs`); a missing file falls back to `default`
- Multilingual page content
- Navigation configuration (main menu and footer)
- Optional Vue server rendering for anonymous public pages (home, category, product, page)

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
- Baseline Content-Security-Policy (shop, Stripe, reCAPTCHA, Google tag, Packeta widget, YouTube and Vimeo), COOP, and CORP on API and SPA responses
