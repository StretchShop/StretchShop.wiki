[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Security

StretchShop tries to keep shops safe without making everyday shopping or admin work harder than it needs to be.

Security here is not one big lock. It is a set of simple rules that work together: who you are, what you may do, how data is sent, and how money and secrets are handled.

## Who can do what

Access follows the same idea as [Roles](https://github.com/StretchShop/StretchShop/wiki/Roles):

1. **Visitor** — browse products, fill a cart, start checkout. No account required until it is useful.
2. **User** — signed-in customer. Can manage their own profile, cart, and orders.
3. **Admin** — manage catalog, content, and orders. Can also [impersonate](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) a non-admin user to help them, then restore their own session.
4. **Developer** — full technical access to code, files, and database outside the shop UI.

Inside the app, privilege is mostly a simple user `type` (`user`, `admin`, …). Admins can also attach [route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions) to block specific API paths for a given user.

## Login and cookies

Login uses email and password. Passwords are never stored as plain text — they are hashed before saving.

After a successful login, StretchShop gives the browser a signed **token cookie** (JWT). That cookie is HttpOnly, so ordinary page scripts cannot read it. The API uses it to know who is calling.

A separate **session cookie** helps protect against CSRF (cross-site request forgery): when the browser sends a change request, StretchShop checks that the request carries matching proof of intent, not only the login cookie.

Logout clears the auth cookies. Guest carts use their own cart cookie so shopping can continue without an account.

## Guarding the API

The public API only exposes routes that are declared. Typical protections include:

- **CORS** — in production, cross-origin access is allowed only when you configure an origin allowlist.
- **Security headers** — browsers are told not to embed the site in frames, and related hardening headers are set.
- **Input checks** — actions validate parameters; MongoDB queries and uploaded files are sanitized so unexpected input cannot reach dangerous places.
- **HTML cleaning** — content that may contain markup is cleaned so scripts cannot be injected.
- **Rate limits** — sensitive actions like register, login, password reset, and impersonation are limited. For production traffic, edge limits (for example nginx) are still recommended.

## Orders and payments

Guests can check out. Payment and order ownership are still scoped: a user (or a short-lived guest order cookie) may only touch their own order, unless they are an admin.

Payment provider webhooks (such as Stripe) are verified with the provider’s signature, so random callers cannot fake payment events.

## Secrets and production

Sensitive values — JWT signing key, cookie signing key, database, payment, and mail credentials — come from environment variables, not from code.

In production, required secrets must be set. Development may fall back to local defaults so you can run the shop easily; that is for local use only.

Keep credentials out of public repositories and issues. Report real vulnerabilities privately — see the project’s [SECURITY.md](https://github.com/StretchShop/StretchShop/blob/master/SECURITY.md) for how to contact the maintainers.

## Design idea in one sentence

StretchShop prefers **simple boundaries** (visitor / user / admin), **cookie-based login with CSRF protection**, and **defense in depth** on inputs, uploads, payments, and secrets — so a shop can stay usable for guests while still protecting accounts, orders, and admin power.
