[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Users service

User management: registration, authentication, profile, translations, admin operations, impersonation, and route restrictions.

## Module structure

```
services/users/
├── users.service.js
├── methods/
│   ├── core.methods.js      # JWT, tokenVersion, superloginJWT, restoreAdminSession, transformEntity
│   ├── profile.methods.js
│   ├── mfa.methods.js       # admin email-code challenge
│   ├── admin.methods.js
│   ├── content.methods.js
│   ├── core-data.methods.js
│   └── assets.methods.js
└── mixins/
    ├── auth.mixin.js        # login, loginAs, restoreAdmin, logout, resolveToken, me
    └── email.mixin.js
```

## Key actions

| Action | Description |
|--------|-------------|
| `login` | Check email and password. Customers receive a JWT. Admins receive an email-code challenge and no session |
| `loginMfa` | Accept the admin 6-digit code and issue the session |
| `loginMfaResend` | Send a new code for an open admin challenge |
| `loginAs` | Admin impersonates a non-admin user by email |
| `restoreAdmin` | Restore admin session after impersonation |
| `register` | Create a new user. Schema is strict: username, email, password, and optional profile fields. A client `_id` is not stored. Password must pass the policy (8–72 characters, not a denylisted value) |
| `profile` | Get user profile by username |
| `updateUser` | Update allowed profile fields. `restrictions`, `security`, and `data.contentDependencies` are ignored for every caller. Changing an admin email requires `currentPassword` and notifies both addresses. A new password bumps `tokenVersion` |
| `resetPassword` | Email a reset link. Does not clear `dates.dateActivated` or change the password. Same `{ success: true }` if the email is unknown |
| `updateMyProfileImage` | Upload profile image. An empty upload is rejected |
| `deleteProfile` | Schedule account deletion |
| `cancelDelete` | Cancel scheduled deletion |
| `checkIfUserExists` | Username availability as a literal string (regex characters are escaped), rate-limited |
| `checkIfEmailExists` | Email availability, rate-limited |
| `logout` | Bump `tokenVersion`, then clear `token` and `admin_token` cookies |

## Admin email code

`type === "admin"` accounts always take a second step. See [Security](https://github.com/StretchShop/StretchShop/wiki/Security) for timings (10 minutes, 5 attempts, 60-second resend cooldown) and [API](https://github.com/StretchShop/StretchShop/wiki/API) for the routes. `remember: true` on the password step is applied when the code is accepted.

## Sessions

`generateJWT` puts `tv` (token version) in the payload. Default expiry is 8 hours; `remember` is 60 days. `resolveToken` rejects a token whose `tv` does not match `user.security.tokenVersion`. Logout and password changes increment that counter.

## Profile fields a customer may set

`username`, `email`, `password`, `addresses`, `company`, `settings`, `bio`, `image`.

Paid-content access (`data.contentDependencies`) is updated from paid orders and subscription reactivation, not from this action.

## Impersonation

Dedicated endpoints (do **not** use `login` with an `admin` flag):

| HTTP | Action |
|------|--------|
| `POST /api/v1/user/impersonate` | `users.loginAs` |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` |

See [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) for cookies, JWT claims (`actAs`, `adminId`, `superadmined`), rate limits, and security rules.

## Route restrictions

User model field `restrictions` is an optional array of strings (API path denylist). `updateUser` never writes it. Set the array on the user document in the database. Enforcement happens in the API gateway — see [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

## Core data and translations

The `core-data` methods serve site-wide configuration and translation data to the frontend via `/api/v1/coredata` routes. Impersonation state (`superadmined`) is included so the SPA can restore the flag after reload.

## CRON jobs

| Job | Schedule | Action |
|-----|----------|--------|
| `UsersCleaner` | Daily | Remove expired or soft-deleted user records |

## Dependencies

Calls **products**, **categories**, and **pages** services for content that references user-owned data.

## Related pages

- [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation)
- [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions)
- [4 Roles](https://github.com/StretchShop/StretchShop/wiki/Roles) — visitor, user, admin, developer permissions
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — `JWT_SECRET`, cookie settings, email SMTP
- [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing)
