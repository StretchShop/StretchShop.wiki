[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) -
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Code layout

Where new code goes. The folders below are not interchangeable: each one is loaded differently, and putting a file in the wrong place either starts a service the broker should not run, or hides a library inside a job script.

## `services/` — broker services only

`services/` is reserved for Moleculer services the broker loads (`*.service.js`).

A service is an independent logic block. In this project that usually means one database model and its collection: `users`, `products`, `orders`, and the rest. A few services have no collection because they are still broker nodes (`api` is the HTTP gateway, `openapi` serves the docs, `metrics` serves health and Prometheus).

Moleculer starts everything under `services/` that matches its service file pattern. A helper that only one service calls does not belong here. If it has no `*.service.js` and no collection, it is not a service.

Service-local pieces stay next to that service: `services/<name>/methods/`, `services/<name>/mixins/`, `services/<name>/models/`, `services/<name>/constants/`. Those files are part of the service. They are not a second kind of top-level module.

See [Services](https://github.com/StretchShop/StretchShop/wiki/Services) and [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture).

## `modules/` — runtime libraries

`modules/` holds libraries the running app calls. They stay loaded for the life of the process. The broker does not start them: there is no `*.service.js`, no collection, and no actions of their own.

A service imports a module and calls it. The broker never loads these folders:

| Module | Called by | What it does |
|--------|-----------|----------------|
| `modules/einvoice` | `orders.generateEinvoice` | EN 16931 / Peppol BIS Billing 3.0 XML after the PDF, stored beside it, submitted when `E_INVOICE_URL` is set |
| `modules/payments` | `orders` bank-transfer methods | PAY by square and EPC SEPA QR (`bank-transfer-qr.js`) |
| `modules/import-export` | `import-export` service | Shoptet, WooCommerce, and StretchShop JSON mappers |

Delivery suppliers are not modules. They stay next to the orders service in `services/orders/delivery/` because they are private to that service. Packeta is the first one.

Use `modules/` when the code is a pipeline with its own inputs and outputs (an order, settings, a file path) and it does not need the service instance.

Adding another format or another library means a folder under `modules/`, required by the service that uses it. Jest coverage and `npm run lint` include `modules/`.

## `scripts/` — jobs you run and leave

`scripts/` is for commands you run once and that then exit. They are not imported by the API process.

Today that is the OpenAPI build and export:

- `scripts/build-openapi-metadata.js`
- `scripts/openapi-export.js`

`npm run openapi:build` and `npm run openapi:export` invoke them. A library that orders (or any other service) calls during a request does not belong here.

## `mixins/` — behavior mixed into a service

A mixin is a piece of behavior composed into a service. It expects `this`: the service logger, settings, and adapter. It exposes `methods` or `actions` that run as part of that service.

Two places:

| Place | Scope |
|-------|--------|
| `mixins/` | Shared across services (`db.mixin`, `settings.mixin`, `pdfprint.mixin`, …) |
| `services/<name>/mixins/` | Behavior of that one service (order actions, Stripe payments, …) |

Mixins are not Moleculer nodes. The broker does not load `mixins/` on its own. The service lists them in its `mixins` array, and their methods become `this.someMethod`.

The mixin list and what each global mixin does is on [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture), under "Shared mixins".

## Choosing a folder

| The code… | Put it in |
|-----------|-----------|
| Is a broker service with a collection, or a gateway the broker must start | `services/<name>/` |
| Is private logic of one service and uses that service's `this` | `services/<name>/methods/` or `services/<name>/mixins/` |
| Is shared service behavior that uses `this` (logger, settings, adapter) | `mixins/` |
| Is a runtime library a service calls, with its own inputs and outputs | `modules/` |
| Is a command you run, which then exits | `scripts/` |

Pass a logger into a module when it needs to log. Do not turn the module into a mixin only so it can read `this.logger`.
