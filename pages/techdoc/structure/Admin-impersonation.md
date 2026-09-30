[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[users.service](https://github.com/StretchShop/StretchShop/wiki/users.service) -
[Roles](https://github.com/StretchShop/StretchShop/wiki/Roles)

# Admin impersonation

Admins can temporarily log in as a non-admin user to diagnose issues, verify permissions, or support customers. This is also called **superadmin** / **login as** in the UI.

> **Breaking change:** Impersonation used to be triggered via `POST /users/login` with `{ admin: true }`. That parameter was removed. Use the dedicated endpoints below.

## Who can impersonate

| Rule | Detail |
|------|--------|
| Caller | Must have `type === "admin"` |
| Target | Must be an activated non-admin user |
| Nesting | Not allowed — cannot impersonate while already impersonating |
| Admin → admin | Not allowed |

## API endpoints

| Method / path | Action | Body |
|---------------|--------|------|
| `POST /api/v1/user/impersonate` | `users.loginAs` | `{ "email": "user@example.com" }` |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` | (empty) |

Both require authentication (`auth: "required"`). Rate limits (IP-keyed, in-memory):

- Impersonate: **10 requests / 15 minutes**
- Restore: **20 requests / 15 minutes**

## Session cookies and JWT

### Normal session

HttpOnly signed cookie `token` contains:

```js
{ id, username, exp, tv }  // tv = security.tokenVersion
// default 8 hours; remember: true → 60 days
```

Admin accounts reach this cookie only after the email code (`users.loginMfa`). Logout and a password change increment `tv`, so a token copied elsewhere stops working.

### During impersonation

1. The current admin JWT is saved to cookie `admin_token` (for restore).
2. A new short-lived `token` cookie is issued for the target user:

```js
{ id: targetUserId, username, exp, tv, actAs: true, adminId: adminUserId }
// expiresInHours: 1
```

3. The API response user object includes `superadmined: true` and `adminId`.

`superadmined` is a **session flag**, not a database privilege. While impersonating, `ctx.meta.user.type` is the **target’s** type — admin-only service actions fail as expected.

### Restore

`POST /api/v1/user/impersonate/restore`:

1. Prefers the `admin_token` cookie.
2. Falls back to JWT claim `actAs.adminId` if `admin_token` was lost.
3. Clears `admin_token`, issues a fresh admin `token`, returns the admin user.

Logout clears both `token` and `admin_token`.

## Flow

```mermaid
sequenceDiagram
  participant Admin as Admin browser
  participant API as API
  participant Users as users service
  participant Mail as email

  Admin->>API: POST /user/impersonate email
  API->>Users: loginAs
  Users->>Users: verify admin JWT, rate limit
  Users->>Users: save admin JWT to admin_token
  Users->>Users: issue target JWT with actAs 1h
  Users->>Mail: admin/adminlogin template
  Users-->>Admin: user with superadmined true

  Admin->>API: requests as target user
  Note over API: resolveToken sets actAs adminId on ctx.meta

  Admin->>API: POST /user/impersonate/restore
  Users-->>Admin: admin user, clear admin_token
```

## Frontend UI (`stretchshop-front-vue`)

This UI lives in the private [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) repository. Buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products).

1. **Start:** Profile → **Administration** (`/:lang/user/admin`) → enter non-admin email → **Login as**.
2. **While impersonating:** header shows an **"A"** badge; menu offers **Return to admin**. The Administration tab stays available via the `superadmined` flag so restore works even though `profile.type` is not `admin`.
3. **Restore:** header or Administration page → **Return to admin** → `POST /user/impersonate/restore`.

Auth guard note: routes with `meta.requiresAdmin` allow access when `isAdmin || superadmined`, so the admin UI remains reachable during impersonation.

## Security and audit

- Caller JWT `id` must match `ctx.meta.user._id`; admin is re-loaded from DB and re-checked
- Target user is emailed via `resources/emails/user/admin/adminlogin-*.{html,txt}`
- Audit logs: `users.superloginJWT audit` / `users.restoreAdminSession audit` (adminId, emails, IP, timestamp)
- Impersonation JWT TTL is **1 hour**; token refresh via `me` clamps remaining TTL ≤ 1h while `actAs` is set

## Related pages

- [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions) — per-user API path denylist
- [users.service](https://github.com/StretchShop/StretchShop/wiki/users.service) — auth actions
- [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) — SPA guards and admin UI
- [4 Roles](https://github.com/StretchShop/StretchShop/wiki/Roles) — role model
