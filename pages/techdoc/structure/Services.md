[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure)

# Services

Services are the main blocks when it comes to business logic. The `services/` folder holds only these broker services. A runtime library a service calls belongs in `modules/`, not here. See [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout).

See **[Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)** for diagrams of request flow, inter-service calls, mixins, and deployment modes.

For every part of business, there is a service, with a model and related business logic. A service can be defined as a single file (best for simple ones), or as a folder with a modular structure. Every service is defined by an actions file (`*.service.js`) and related files (methods, mixins, models). Smaller services can keep everything in a single file.

Every service has defined its:
 - name - simple string that matches the first part of file name.
 - mixins - pieces of code shared across services.
 - settings - model fields and validator and other specific settings.
 - actions - reachable blocks of logic which can be called from outside if routed in API.
 - methods - private functions specific for that service.
 - events - trigger that will be called when event is called.

## Service folder convention

Complex services split logic into focused modules:

```
services/<name>/
  <name>.service.js    # entry point, settings, action wiring
  methods/             # private method modules
  mixins/              # action and behavior mixins
  models/              # data models (orders service)
  constants/           # shared constants (orders service)
```

Services following this pattern: **orders**, **cart**, **products**, **categories**, **pages**, **users**, **subscriptions**, **api**.

**import-export** is a single service file plus `modules/import-export`. It has no collection. **metrics** and **openapi** remain a small folder or a single file.

## List of services

StretchShop consists of these services (in alphabetical order):

- [API](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway for HTTP calls from outside.
- [Cart](https://github.com/StretchShop/StretchShop/wiki/cart.service) — cart actions.
- [Categories](https://github.com/StretchShop/StretchShop/wiki/categories.service) — grouping products and pages.
- [Metrics](https://github.com/StretchShop/StretchShop/wiki/metrics.service) — health checks and Prometheus metrics.
- [OpenAPI](https://github.com/StretchShop/StretchShop/wiki/openapi.service) — Swagger UI and OpenAPI JSON (`/openapi/ui`).
- [Import-export](https://github.com/StretchShop/StretchShop/wiki/import-export.service) — admin catalog migration (StretchShop JSON, Shoptet, WooCommerce).
- [Orders](https://github.com/StretchShop/StretchShop/wiki/orders.service) — checkout, invoices, Stripe, bank transfer, Packeta, e-invoice, guest JWT.
- [Pages](https://github.com/StretchShop/StretchShop/wiki/pages.service) — CMS pages.
- [Products](https://github.com/StretchShop/StretchShop/wiki/products.service) — catalog items that can be added to the cart.
- [Subscriptions](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring billing.
- [Users](https://github.com/StretchShop/StretchShop/wiki/users.service) — registration, login, profile, impersonation.
