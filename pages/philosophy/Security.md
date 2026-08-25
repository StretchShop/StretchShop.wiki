[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Security

StretchShop tries to keep shops safe without making everyday shopping or admin work harder than it needs to be.

Security here is not one big lock. It is a set of simple rules that work together: who you are, what you may do, how data is sent, and how money and secrets are handled.

Report vulnerabilities privately — [SECURITY.md](https://github.com/StretchShop/StretchShop/blob/master/SECURITY.md).

## Who can do what

Access follows the same idea as [Roles](https://github.com/StretchShop/StretchShop/wiki/Roles):

1. **Visitor** — browse products, fill a cart, start checkout. No account required until it is useful. Guests can complete checkout; payment access uses a short-lived order cookie, not a user session.
2. **User** — signed-in customer. Can manage their own profile, cart, and orders.
3. **Admin** — manage catalog, content, and orders. Can also [impersonate](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) a non-admin user to help them, then restore their own session.
4. **Developer** — full technical access to code, files, and database outside the shop UI.

Inside the app, privilege is mostly a simple user `type` (`user`, `admin`, …). Admins can also attach [route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions) to block specific API paths for a given user.

## Login and cookies

Login uses email and password. Passwords are hashed (bcrypt) before saving.

After a successful login, StretchShop sets a signed **token cookie** (JWT). That cookie is HttpOnly, so ordinary page scripts cannot read it. The API uses it to know who is calling. `COOKIES_SECURE=true` marks cookies Secure and enables HSTS.

A separate **session cookie** plus header `x-xsrf-token` protect against CSRF: change requests on `csrfCheck` actions must carry matching proof of intent, not only the login cookie.

Logout clears the auth cookies. Guest carts use their own cart cookie. Guest **orders** use `order_no_verif` (JWT with order id and email) so a shopper can pay without registering.

## Guarding the API

The public API only exposes routes that are declared (`mappingPolicy: "restrict"`). Typical protections include:

- **CORS** — in production, credentialed cross-origin access is allowed only with an explicit `CORS_ORIGIN` allowlist (`*` is rejected).
- **Security headers** — `X-Frame-Options: DENY`, `nosniff`, CSP `frame-ancestors 'none'`, and related headers on API responses.
- **TRUST_PROXY** — off unless you set `TRUST_PROXY=true` behind a reverse proxy you control.
- **Input checks** — actions validate parameters; MongoDB queries and uploaded files are sanitized.
- **HTML cleaning** — content that may contain markup is cleaned (DOMPurify) so scripts cannot be injected.
- **Rate limits** — sensitive actions like register, login, password reset, and impersonation are limited in-process. For production traffic, edge limits (for example nginx) are still recommended.

## Orders and payments

Guests can check out. Payment and order ownership are still scoped: a user (or `order_no_verif`) may only touch their own order, unless they are an admin.

Payment provider webhooks (Stripe) are verified with the provider’s signature (`STRIPE_WEBHOOK_ENDPOINT_SECRET`), so random callers cannot fake payment events.

## Secrets and production

Sensitive values — JWT signing key, cookie signing key, database, payment, and mail credentials — come from environment variables, not from code.

When `NODE_ENV=production`, missing `JWT_SECRET` / `COOKIES_KEY` (and well-known placeholders such as `generate-with-openssl-rand-hex-32`) cause startup to fail. Production microservices also require `REDIS_URL` when `TRANSPORTER` is set. Prometheus metrics bind to **localhost** by default (`METRICS_HOST`).

Keep credentials out of public repositories and issues.

## Design idea in one sentence

StretchShop prefers **simple boundaries** (visitor / user / admin), **cookie-based login with CSRF protection**, and **defense in depth** on inputs, uploads, payments, and secrets — so a shop can stay usable for guests while still protecting accounts, orders, and admin power.
