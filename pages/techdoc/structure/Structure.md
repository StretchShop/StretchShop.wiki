[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Structure

Here we will try to explain the structure of this project. First, what files can be found in repository and what are they for.

The most important is the **[services](https://github.com/StretchShop/StretchShop/wiki/Services)** directory - it contains the broker services, each one a collection and the actions around it.
Runtime libraries those services call live in **modules**. One-shot commands live in **scripts**. Behavior mixed into a service lives in **mixins**. The rules are on **[Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout)**.
Next are the **resources** and **public** directory - they hold the settings, templates and assets of the application.

For a visual overview of how services connect, see **[Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)**.

## This repository - development

This repository contains the backend and a compiled frontend. Layout:

* `demo/` — demo data installer (`demo.js`, runs on `postinstall`)
* `docker/`
  - `mono/` — single-container deployment
  - `micro/` — one container per service (API also runs metrics + openapi)
  - `mixed/` — hybrid service grouping
* `docs/` — in-repo docs index and OpenAPI metadata ([docs/README.md](https://github.com/StretchShop/StretchShop/blob/master/docs/README.md))
* `mixins/` — behavior mixed into a service (`this`: logger, settings, adapter)
* `modules/` — runtime libraries a service calls; the broker does not load them (`einvoice`, `payments`, `import-export`)
* `data/` — NeDB fallback files for development without MongoDB
* `test/` — Jest unit tests (`test/unit/`, coverage from `services/`, `mixins/`, and `modules/`)
* `scripts/` — jobs you run and leave (OpenAPI build/export)
* `Dockerfile` — multistage production image (Node 22 Alpine, non-root user)
* `CONTRIBUTING.md` — how to develop and send pull requests
* *node_modules/*
* `public/`
  - `app/` — pre-built Vue SPA bundles (source in the private `stretchshop-front-vue` repo; buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products))
  - `assets/` — static assets (logos, uploads)
  - `index.html` — SPA entry point
  - `project_dictionary.json` — frontend translation dictionary
* `resources/`
  - `emails/` — Handlebars email templates per language
  - `navigation/` — main and footer navigation JSON
  - `pages/` — CMS page content
  - `pdftemplates/` — invoice PDF templates
  - `e-invtemplates/` — e-invoice XML templates (EN 16931 / Peppol BIS Billing 3.0)
  - `routes/` — API route definitions (`apiV1.js`)
  - [settings](https://github.com/StretchShop/StretchShop/wiki/Settings)/ — business, locals, orders JSON
* [services](https://github.com/StretchShop/StretchShop/wiki/Services)/
  - `<name>/` — per-service folder with `methods/`, `mixins/`, and optionally `models/`, `constants/`
  - `openapi/` — Swagger UI service
  - `metrics.service.js` — health + Prometheus probes
* `.env` — environment configuration (see `.env.example`)

For frontend development workflow, see [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend). For tests and PRs, see [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing).
