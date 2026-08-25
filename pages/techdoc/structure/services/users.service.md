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
│   ├── core.methods.js      # JWT, superloginJWT, restoreAdminSession, transformEntity
│   ├── profile.methods.js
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
| `login` | Authenticate user, return JWT |
| `loginAs` | Admin impersonates a non-admin user by email |
| `restoreAdmin` | Restore admin session after impersonation |
| `register` | Create new user account |
| `profile` | Get user profile by username |
| `updateUser` | Update user data (admin; can set `restrictions`) |
| `updateMyProfileImage` | Upload profile image |
| `deleteProfile` | Schedule account deletion |
| `cancelDelete` | Cancel scheduled deletion |
| `checkIfUserExists` | Validate username availability |
| `checkIfEmailExists` | Validate email availability |
| `logout` | Clear `token` and `admin_token` cookies |

## Impersonation

Dedicated endpoints (do **not** use `login` with an `admin` flag):

| HTTP | Action |
|------|--------|
| `POST /api/v1/user/impersonate` | `users.loginAs` |
| `POST /api/v1/user/impersonate/restore` | `users.restoreAdmin` |

See [Admin impersonation](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) for cookies, JWT claims (`actAs`, `adminId`, `superadmined`), rate limits, and security rules.

## Route restrictions

User model field `restrictions` is an optional array of strings (API path denylist). Only admins can set it. Enforcement happens in the API gateway — see [Route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions).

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
