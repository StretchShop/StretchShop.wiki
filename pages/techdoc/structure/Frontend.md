[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure)

# Frontend

StretchShop ships with a pre-built Vue.js single-page application (SPA). The backend repository contains compiled bundles, not frontend source code.

## What is in this repository

```
public/
├── index.html                  # SPA entry point
├── app/                        # Compiled JS/CSS bundles (Vite output)
├── assets/                     # Static assets (logos, uploads)
└── project_dictionary.json     # Translation dictionary bridge
```

The browser loads hashed JS and CSS from `/app/`. Vue Router handles client-side navigation; the API gateway serves `index.html` as fallback for all non-API routes.

## Frontend source repository

UI source code lives in a separate repository: `stretchshop-front-vue`. The `project_dictionary.json` file references source paths in that repo and maps translatable phrases to sk/en/de/es translations.

This separation means:

- Backend developers work in the StretchShop repo without building frontend assets.
- Frontend developers work in `stretchshop-front-vue` and deploy built output to `public/app/`.

## Development workflow

### Option 1: Use the bundled frontend

The default compiled frontend works out of the box after `npm run dev`. Suitable for backend development and small customizations via settings and CMS pages.

### Option 2: Customize the frontend

1. Clone `stretchshop-front-vue`.
2. Run the frontend dev server (typically on port 8080 with hot reload).
3. Point CORS in `.env` to the frontend dev server URL.
4. When ready, build for production and copy output to `public/app/`.

### Option 3: Commercial frontend

Purchase the ready-to-use frontend source from https://stretchshop.app/en/products for faster customization. See [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop).

### Option 4: Build your own

StretchShop exposes a full REST API at `/api/v1`. Build any frontend (React, Angular, mobile app) against the API. See [API](https://github.com/StretchShop/StretchShop/wiki/API) and Swagger documentation.

## CORS for development

When running frontend and backend on different ports:

```
NODE_ENV=development
CORS_ORIGIN=http://localhost:8080
```

The API service enables CORS automatically in development mode.

## Related pages

- [Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) — `public/app/` in repository layout
- [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization) — frontend translation workflow
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway and SPA fallback
- [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop) — frontend customization options
