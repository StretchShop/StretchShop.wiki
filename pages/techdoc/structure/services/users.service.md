[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Users service

User management: registration, authentication, profile, translations, and admin operations.

## Module structure

```
services/users/
├── users.service.js
├── methods/
│   ├── core.methods.js
│   ├── auth.mixin.js (via mixins/)
│   ├── profile.methods.js
│   ├── admin.methods.js
│   ├── content.methods.js
│   ├── core-data.methods.js
│   └── assets.methods.js
└── mixins/
    ├── auth.mixin.js
    └── email.mixin.js
```

## Key actions

| Action | Description |
|--------|-------------|
| `login` | Authenticate user, return JWT |
| `register` | Create new user account |
| `profile` | Get user profile by username |
| `updateUser` | Update user data (admin) |
| `updateMyProfileImage` | Upload profile image |
| `deleteProfile` | Schedule account deletion |
| `cancelDelete` | Cancel scheduled deletion |
| `checkIfUserExists` | Validate username availability |
| `checkIfEmailExists` | Validate email availability |

## Core data and translations

The `core-data` methods serve site-wide configuration and translation data to the frontend via `/api/v1/coredata` routes.

## CRON jobs

| Job | Schedule | Action |
|-----|----------|--------|
| `UsersCleaner` | Daily | Remove expired or soft-deleted user records |

## Dependencies

Calls **products**, **categories**, and **pages** services for content that references user-owned data.

## Related pages

- [4 Roles](https://github.com/StretchShop/StretchShop/wiki/Roles) — visitor, user, admin, developer permissions
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — `JWT_SECRET`, email SMTP
