[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Structure

Here we will try to explain the structure of this project. First, what files can be found in repository and what are they for.

The most important is the **[services](https://github.com/StretchShop/StretchShop/wiki/Services)** directory - it contains most of the business logic of the project.
Next are the **resources** and **public** directory - they hold the settings, templates and assets of the application.

For a visual overview of how services connect, see **[Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)**.

## This repository - development

This repository contains all you need for backend development and production. Here is the structure of this repository (click items with link to learn more about them):

* `demo/` — demo data installer (`demo.js`, runs on `postinstall`)
* `docker/`
  - `mono/` — single-container deployment
  - `micro/` — one container per service
  - `mixed/` — hybrid service grouping
* `mixins/` — shared code composed into services
* `data/` — NeDB fallback files for development without MongoDB
* `test/` — Jest unit tests
* `Dockerfile` — multistage production image (Node 22 Alpine)
* *node_modules/*
* `public/`
  - `app/` — pre-built Vue SPA bundles (source in separate `stretchshop-front-vue` repo)
  - `assets/` — static assets (logos, uploads)
  - `index.html` — SPA entry point
  - `project_dictionary.json` — frontend translation dictionary
* `resources/`
  - `emails/` — Handlebars email templates per language
  - `navigation/` — main and footer navigation JSON
  - `pages/` — CMS page content
  - `pdftemplates/` — invoice PDF templates
  - `routes/` — API route definitions (`apiV1.js`)
  - [settings](https://github.com/StretchShop/StretchShop/wiki/Settings)/ — business, locals, orders JSON
* [services](https://github.com/StretchShop/StretchShop/wiki/Services)/
  - `<name>/` — per-service folder with `methods/`, `mixins/`, and optionally `models/`, `constants/`
* `.env` — environment configuration

For frontend development workflow, see [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend).
