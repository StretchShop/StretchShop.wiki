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

UI source code lives in a separate **private** repository: [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue). Buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products). The `project_dictionary.json` file references source paths in that repo and maps translatable phrases to sk/en/de/es translations.

This separation means:

- Backend developers work in the StretchShop repo without building frontend assets.
- Frontend developers work in `stretchshop-front-vue` and deploy built output to `public/app/`.

## Development workflow

### Option 1: Use the bundled frontend

The default compiled frontend works out of the box after `npm run dev`. Suitable for backend development and small customizations via settings and CMS pages.

### Option 2: Customize the frontend

1. Buy access to the private `stretchshop-front-vue` repository at [https://stretchshop.app/en/products](https://stretchshop.app/en/products), then clone it.
2. Run the frontend dev server (typically on port 8080 with hot reload).
3. Point CORS in `.env` to the frontend dev server URL.
4. When ready, build for production and copy output to `public/app/`.

### Option 3: Build your own

StretchShop exposes a full REST API at `/api/v1`. Build any frontend (React, Angular, mobile app) against the API. See [API](https://github.com/StretchShop/StretchShop/wiki/API) and Swagger documentation.

## CORS for development

When running frontend and backend on different ports, set an explicit origin outside local defaults:

```
NODE_ENV=development
CORS_ORIGIN=http://localhost:8080
```

In `development` / `dockerdev`, CORS is enabled even if `CORS_ORIGIN` is unset (default `http://localhost:8080`, or `http://localhost:3000` for dockerdev). In **test** and **production**, CORS stays off until `CORS_ORIGIN` is a comma-separated allowlist. Production rejects `*`. See [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

## Auth and admin UI

Session uses HttpOnly cookies plus `Authorization: Token …` for API calls (`src/libs/auth-session.js`).

### Router guards

| Meta | Guard behavior |
|------|----------------|
| `requiresAuth` | Redirect to login if not logged in |
| `requiresAdmin` | Allow if `profile.type === "admin"` **or** `superadmined` (impersonation) |
| `restricted` | Permission key aligned with backend `user.restrictions` |

Nav items can use `v-restricted-check` to hide links when the user’s `restrictions` include `meta.restricted`. The router `restrictionsGuard` sends the browser to the homepage when the current route is listed in `user.restrictions`. The **API denylist** remains authoritative. See [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

### Admin impersonation UI

1. Profile → **Administration** → enter a non-admin email → **Login as** (`POST /user/impersonate`).
2. Header shows an **"A"** badge and **Return to admin**.
3. Restore via `POST /user/impersonate/restore`.

Details: [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation).

## Related pages

- [Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) — `public/app/` in repository layout
- [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization) — frontend translation workflow
- [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation)
- [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions)
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway and SPA fallback
- [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop) — frontend customization options
- [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing)
