[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Security

StretchShop tries to keep shops safe without making everyday shopping or admin work harder than it needs to be.

Security here is not one big lock. It is a set of simple rules that work together: who you are, what you may do, how data is sent, and how money and secrets are handled.

Report vulnerabilities privately — [SECURITY.md](https://github.com/StretchShop/StretchShop/blob/master/SECURITY.md).

## Who can do what

Access follows the same idea as [Roles](https://github.com/StretchShop/StretchShop/wiki/Roles):

1. **Visitor** — browse products, fill a cart, start checkout. No account required until it is useful. Guests can complete checkout; payment access uses a short-lived order cookie, not a user session.
2. **User** — signed-in customer. Can manage their own profile, cart, and orders.
3. **Admin** — manage catalog, content, and orders. Sign-in needs a password and an email code. Can also [impersonate](https://github.com/StretchShop/StretchShop/wiki/Admin-impersonation) a non-admin user to help them, then restore their own session.
4. **Developer** — full technical access to code, files, and database outside the shop UI.

Inside the app, privilege is mostly a simple user `type` (`user`, `admin`, …). A user document can also carry [route restrictions](https://github.com/StretchShop/StretchShop/wiki/Route-restrictions) that block specific API paths. The profile API ignores `restrictions` for every caller, including admins, so that list is set on the document in the database. Matching is case-insensitive and uses path segments, so a different letter case in the URL does not skip the denylist.

## Login and cookies

Login uses email and password. Passwords are hashed (bcrypt) before saving.

**Customers** receive a session after the password is accepted.

**Administrators** do not. After a correct password the API returns `{ mfaRequired: true, challengeId }` and emails a 6-digit code (template `auth/mfacode`). The session is issued only by `POST /api/v1/users/login/mfa`. The code lasts 10 minutes, allows 5 wrong attempts, and can be resent after 60 seconds (at most 5 sends) with `POST /api/v1/users/login/mfa/resend`. If the mail send fails, the challenge is removed. Outside production, `MFA_DEBUG_RETURN_CODE=1` adds `debugCode` to that JSON for automated tests. Production ignores the flag.

Changing an administrator’s sign-in email requires `currentPassword` and notifies both the old and the new address.

### Passwords

Registration and password changes require 8 to 72 characters (72 bytes). A short denylist rejects common values such as `password`. StretchShop does not require mixed character types.

Requesting a password reset emails a link and leaves the current password and the activated account unchanged. The API answers `{ success: true }` whether or not that email exists. Login keeps working until the owner uses the link.

### Sessions

The `token` cookie is a signed HttpOnly JWT.

| Claim | Meaning |
|-------|---------|
| `id`, `username`, `exp` | Who the token is for, and when it expires |
| `tv` | `security.tokenVersion` stored on the user |

Default lifetime is **8 hours**. `remember: true` on login — kept through the admin email step — extends it to **60 days**. Impersonation tokens stay at 1 hour.

Logout and a password change increment `tokenVersion`. Tokens issued before that fail, including a copy kept in another browser. Logout also clears `token` and `admin_token`.

### CSRF cookies

The **session** cookie is HttpOnly. A separate **csrf** cookie (not HttpOnly) holds the value the SPA sends as `x-xsrf-token`. Change requests on `csrfCheck` actions must carry that proof. Page scripts cannot read the session JWT.

`COOKIES_SECURE=true` marks cookies Secure and enables HSTS. `.env.example` sets `COOKIES_SAME_SITE=lax`. Use `None` only when the shop frontend and the API are on different sites.

Guest carts use their own random cart cookie. Guest **orders** use `order_no_verif` (JWT with order id and email) so a shopper can pay without registering.

## Guarding the API

The public API only exposes routes that are declared (`mappingPolicy: "restrict"`). Typical protections include:

- **CORS** — in production, credentialed cross-origin access is allowed only with an explicit `CORS_ORIGIN` allowlist (`*` is rejected).
- **Security headers** — `nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy`, `Cross-Origin-Opener-Policy: same-origin`, `Cross-Origin-Resource-Policy: same-origin`, and a Content-Security-Policy that allows the shop plus Stripe (including Link and 3-D Secure), Google reCAPTCHA / gtag, the Packeta pickup widget, and YouTube / Vimeo embeds. `Permissions-Policy` keeps camera and microphone off; geolocation is allowed for the shop and the Packeta widget origins so the map can center. OpenAPI UI uses a stricter nonce policy and loads only `/openapi/openapi.json`. `Cross-Origin-Embedder-Policy: require-corp` stays off unless `COEP_REQUIRE_CORP=true`, because it breaks Stripe and reCAPTCHA until every embed sends CORP.
- **TRUST_PROXY** — off unless you set `TRUST_PROXY=true` behind a reverse proxy you control. The client address is then `X-Real-IP`, or the last `X-Forwarded-For` hop. The first forwarded hop is not used.
- **Input checks** — registration accepts only declared fields (a client-supplied `_id` is dropped). Mongo filters are built from allowlisted fields and operators; `$where` is rejected. Page placeholders `{{{…}}}` may call only `getProductsById`. An upload with no file returns 400. File names and page slugs must be a single path segment inside the intended directory.
- **HTML cleaning** — content that may contain markup is cleaned (DOMPurify) so scripts cannot be injected.
- **Rate limits** — in-process sliding windows. Production defaults: login **5 failed attempts / 15 minutes** per email and IP (a successful customer login clears that bucket; an admin password success clears it only after the email code); register **3 / hour** per IP; password reset **3 / hour**; username and email checks **20 / minute**. Override with `RATE_LIMIT_<ACTION>_LIMIT` and `RATE_LIMIT_<ACTION>_WINDOW_MS` (for example `RATE_LIMIT_LOGIN_LIMIT`). Outside production the floors are higher unless `RATE_LIMIT_STRICT=true`. For production traffic, edge limits (for example nginx on `POST /api/v1/users/login`) are still recommended.

## Profile and paid content

A customer may update username, email, password, addresses, company, settings, bio, and image. They cannot set `type`, `restrictions`, `security`, or `data.contentDependencies`.

Paid-content codes in `contentDependencies` are written only after a payment is accepted — via `afterPaidUserUpdates` inside `invokeAfterPaidActions` (and when a subscription is reactivated). That users action is **`visibility: "protected"`** (service-to-service only; not exposed on the public HTTP API). The list is **merged** with existing entitlements (`users.addContentDependencies`), not replaced from the client.

Locked pages check that list. A missing entitlement returns a generic **unauthorized** (401, no signed-in user / empty list) or **forbidden** (403, signed-in but codes do not match) error and **does not name the product codes**. Admins skip the check. Project-specific post-pay logic belongs in overridable `afterPaidActions` — see [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions). That hook does not bypass the gates below; it runs only after them.

## Orders and payments

Guests can check out. Payment and order ownership are still scoped: a user (or `order_no_verif`) may only touch their own order, unless they are an admin.

Checkout accepts addresses, language, country, delivery and payment method codes, and a customer note. Item prices, taxes, fees, and totals are calculated on the server from the catalog and shop settings. Each request keeps its own checkout draft, so concurrent orders do not share customer data.

Invoice PDFs and the e-invoice XML beside them are stored under `PATH_INVOICES` (default `resources/invoices`), outside the public static folder. Download is `POST /api/v1/order/invoice/download/:userId.:invoiceId` for the PDF and `POST /api/v1/order/invoice/download/xml/:userId.:invoiceId` for the XML, both for the logged-in owner or an admin. Shipping-label PDFs live under `PATH_LABELS` and are admin-only.

`PACKETA_API_PASSWORD` and e-invoice credentials (`E_INVOICE_*`) stay in the environment. `resources/settings/orders.json` is sent to the browser, so it may hold Packeta’s public `widgetApiKey` and must not hold the API password. The bank-transfer QR preview route exists only when `NODE_ENV` is `development` or `dockerdev`. The Vue SSR renderer must stay off the public vhost; `SSR_RENDER_SECRET` is a bearer token between the API and that process.

Payment provider webhooks (Stripe) are verified with the provider’s signature (`STRIPE_WEBHOOK_ENDPOINT_SECRET`), so random callers cannot fake payment events. Marking an order paid from the admin UI requires an authenticated admin. `orderPaymentReceived` only marks the order paid when the charged amount matches the expected total (or the admin path already set `status: "paid"`). Only then does `invokeAfterPaidActions` run — so entitlements and custom after-pay logic are not triggered by an unverified or unauthorized caller.

## Secrets and production

Sensitive values — JWT signing key, cookie signing key, database, payment, and mail credentials — come from environment variables, not from code.

When `NODE_ENV=production`, missing `JWT_SECRET` / `COOKIES_KEY` (and well-known placeholders such as `generate-with-openssl-rand-hex-32`) cause startup to fail. Production microservices also require `REDIS_URL` when `TRANSPORTER` is set. Prometheus metrics bind to **localhost** by default (`METRICS_HOST`). OpenAPI UI is off in production unless `OPENAPI_ENABLED=true`.

Keep credentials out of public repositories and issues.

## Design idea in one sentence

StretchShop prefers **simple boundaries** (visitor / user / admin), **cookie-based login with an email code for admins**, and **defense in depth** on inputs, uploads, payments, and secrets — so a shop can stay usable for guests while still protecting accounts, orders, and admin power.

## Independent penetration testing

StretchShop underwent an independent penetration test conducted by Remediata s.r.o. between 31 August and 8 September 2026, covering version 0.7.9. Identified findings were promptly reviewed and remediated by the StretchShop development team; however, the assessment represents the security posture of the tested version at the time of testing and does not guarantee that future changes or versions will be free from vulnerabilities.