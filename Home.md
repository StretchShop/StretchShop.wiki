# Welcome to the StretchShop wiki!

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/Home/StretchShop-1800-whitebg.png)

StretchShop is an open-source e-commerce REST API (Moleculer + MongoDB) with a compiled Vue SPA. Source: [StretchShop/StretchShop](https://github.com/StretchShop/StretchShop). Frontend source: [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) (private — buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products)).

## Quick Start *(check it out)*
1. [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation) — npm, Docker, or Git. Node.js **22.23+** and MongoDB 7.
2. [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop) — database, `.env`, settings JSON, assets.
3. [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing) — local setup, tests, pull requests.

A DigitalOcean 1-click droplet existed in the past; it is **not available** now. The old notes are kept as [Online droplet](https://github.com/StretchShop/StretchShop/wiki/Online-droplet).

## StretchShop in detail *(dive into it)*

### Technical documentation *(what, where, how)*
1. [Setup](https://github.com/StretchShop/StretchShop/wiki/Setup) — environment, business information, navigation and other resources.
2. [Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) — repository layout. Folder rules: [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout).
3. [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — request flow, services, mixins, and deployment modes.
4. [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) — Vue SPA, separate frontend repo, and customization options.
5. [Products slider](https://github.com/StretchShop/StretchShop/wiki/Products-slider) — Editor.js page carousels (`getProductsById`, tags, bestsellers).
6. [API](https://github.com/StretchShop/StretchShop/wiki/API) — REST surface, OpenAPI UI, cookies, CSRF, guest checkout.
7. [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — checkout from cart to paid order.
8. [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions) — unified post-payment hook for products and subscriptions (SaaS / digital overrides).
9. [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer) — PAY by square (SK/CZ) and EPC SEPA QR codes on the order and the invoice.
10. [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice) — EN 16931 / Peppol BIS Billing 3.0 XML next to the PDF, optional submit to an access point.
11. [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta) — pickup points, packet creation, labels, and tracking.
12. [Import and export](https://github.com/StretchShop/StretchShop/wiki/import-export.service) — admin catalog migration for StretchShop JSON, Shoptet, and WooCommerce.
13. [Server rendering](https://github.com/StretchShop/StretchShop/wiki/Server-rendering) — cached Vue HTML for anonymous public pages.
14. [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) — admin login-as flow, cookies, and restore.
15. [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions) — per-user API path denylist and frontend meta.
16. [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability) — monolith vs micro vs mixed Docker.
17. [Assets](https://github.com/StretchShop/StretchShop/wiki/Assets) — images, invoices, labels, and uploads.
18. [Features](https://github.com/StretchShop/StretchShop/wiki/Features) — product, order, and infrastructure overview.
19. [Security](https://github.com/StretchShop/StretchShop/wiki/Security) — roles, admin email code, cookies, CSRF, sessions, secrets, payments.

### Philosophy behind code *(passion for asking "why?")*
1. [Why Stretchshop?](https://github.com/StretchShop/StretchShop/wiki/Why-Stretchshop) — why should you choose Stretchshop?
2. [Cart & Order](https://github.com/StretchShop/StretchShop/wiki/Cart-order) — how an order is made and what the checkout steps are.
3. [4 Roles](https://github.com/StretchShop/StretchShop/wiki/Roles) — visitor, user, admin, and developer.

## Contribute *(come with us)*
1. [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing) — clone, test, open a pull request. Same content as [CONTRIBUTING.md](https://github.com/StretchShop/StretchShop/blob/master/CONTRIBUTING.md).
2. [How to train our StretchShop](https://github.com/StretchShop/StretchShop/wiki/How-to-train-our-StretchShop) — share, QA, docs, and code.
3. [Automated testing](https://github.com/StretchShop/StretchShop/wiki/Automated-testing) — Jest, coverage threshold, GitHub Actions.
4. [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios) — manual QA checklist.
5. [ToDo lists](https://github.com/StretchShop/StretchShop/wiki/ToDo-lists) — how work is tracked (GitHub issues).

## Review

Last review date: 30 November 2026 for version 0.7.13.