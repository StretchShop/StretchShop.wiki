[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) -
[Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend)

# Route restrictions

StretchShop restricts access at several layers: Moleculer route mapping, action auth flags, role checks, and a per-user **API path denylist** (`user.restrictions`).

## Layers of access control

| Layer | Where | Behavior |
|-------|--------|----------|
| Mapping policy | `api` gateway routes | `mappingPolicy: "restrict"` — only aliased paths are callable |
| Action auth | Moleculer `auth: "required"` | Unauthenticated callers get `NO_RIGHTS` |
| Role checks | Service handlers | `user.type` must be `admin` (or owner) for mutations |
| Path denylist | `user.restrictions[]` | Matching request path/method → `RESTRICTION_VIOLATION` |
| Frontend meta | Vue router + directive | Hides nav links; API remains source of truth |

## Per-user API path denylist

Admins can assign a `restrictions` array on a user record (not editable by the user themselves — not in non-admin `SELF_ALLOWED` fields).

### Format

Each entry is a string:

| Example | Meaning |
|---------|---------|
| `"PUT /api/v1/products"` | Deny `PUT` requests whose path includes `/api/v1/products` |
| `"/settings"` | Deny **any** method whose path includes `/settings` |
| `"/api/v1/user/impersonate"` | Deny impersonation endpoints for that user |

Rules:

- If the string contains a space, the first token is the HTTP method and the rest is the path substring.
- If there is no space, method is treated as `*` (any method).
- Matching uses **substring** include on `req.parsedUrl` — denylist semantics (match → deny).

### Enforcement

After JWT resolve in `api.authenticate()` (`services/api/methods/core.methods.js`):

1. Load user including `restrictions`.
2. If any restriction matches the current method + path → throw `UnAuthorizedError("RESTRICTION_VIOLATION")`.

The API is the **source of truth**. Even if the frontend shows a link, restricted API calls fail.

## Frontend (`stretchshop-front-vue`)

This behavior is implemented in the private [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) repository. Buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products).

### Route meta

| Meta | Purpose |
|------|---------|
| `requiresAuth` | Must be logged in |
| `requiresAdmin` | Must be admin **or** impersonating (`superadmined`) |
| `restricted` | Permission key matching a `user.restrictions` entry |

Example restricted admin routes:

| Route | `meta.restricted` |
|-------|-------------------|
| Administration / impersonate | `/api/v1/user/impersonate` |
| Product edit | `PUT /api/v1/products` |
| Page edit | `PUT /api/v1/pages` |
| Category edit | `PUT /api/v1/categories` |
| Settings | `/settings` |
| Translations | `/coredata/translation` |

### Nav hiding

Directive `v-restricted-check` hides navigation items when `route.meta.restricted` is present in `user.profile.restrictions` (exact string match).

### Router guard

`restrictionsGuard` in `stretchshop-front-vue` (`src/router/guards/restrictions.js`) redirects to the homepage when `route.meta.restricted` is present in `user.restrictions` (exact string match). Combined with `v-restricted-check`, restricted admin screens are hidden and deep links bounce home.

The **API denylist** remains the source of truth: even if the UI were stale, matching requests still return `RESTRICTION_VIOLATION`.

## Assigning restrictions

1. Log in as admin.
2. Update the target user via admin profile / `PUT /api/v1/user` with a `restrictions` array.
3. Confirm: as that user, restricted API calls return unauthorized; matching admin nav items are hidden.

## Related pages

- [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) — login-as flow and `superadmined`
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — authentication pipeline
- [users.service](https://github.com/StretchShop/StretchShop/wiki/users.service) — user model fields
- [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) — Vue guards and directives
- [4 Roles](https://github.com/StretchShop/StretchShop/wiki/Roles) — visitor / user / admin / developer
