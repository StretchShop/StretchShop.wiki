[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Orders service

Business logic for checkout, payment processing, invoicing, delivery suppliers, and order lifecycle management. Integrates with Stripe for online payments, builds bank-transfer QR codes, writes PDF and e-invoice files, and creates Packeta packets when an order is expeded.

## Module structure

Complex services in StretchShop split logic across focused modules:

```
services/orders/
├── orders.service.js          # entry, settings, CRON, action wiring
├── methods/
│   ├── core.methods.js        # shared order utilities
│   ├── helpers.methods.js     # helper functions
│   ├── order-create.methods.js
│   ├── order-flow.methods.js
│   ├── order-payment.methods.js
│   ├── order-pricing.methods.js
│   ├── order-fulfillment.methods.js
│   ├── order-user.methods.js
│   ├── subscription.methods.js
│   └── bank-transfer.methods.js
├── delivery/
│   ├── registry.js
│   └── suppliers/packeta.js
├── mixins/
│   ├── order-actions.progress.mixin.js
│   ├── order-actions.lifecycle.mixin.js
│   ├── order-actions.payment.mixin.js
│   ├── order-actions.fulfillment.mixin.js
│   ├── payments.stripe.mixin.js
│   ├── payments.stripe.checkout.mixin.js
│   ├── payments.stripe.webhook.mixin.js
│   ├── payments.stripe.subscription.mixin.js
│   └── payments.webhook.mixin.js
├── models/
│   ├── payment.model.js
│   └── metadata.model.js
└── constants/
    ├── order.constants.js
    ├── product.constants.js
    └── subscription.constants.js
```

## Responsibilities

| Area | Module | Description |
|------|--------|-------------|
| Order creation | `order-create.methods` | Build order from cart, validate items and user data. Client `orderParams` may set addresses, language, country, method codes, and a customer note — not prices, line items, or status (`mixins/order-params.security.js`) |
| Checkout draft | `mixins/order-work.mixin` | Per-request order draft and errors, so concurrent checkouts do not share customer data |
| Checkout flow | `order-flow.methods` | Post-save actions: forward to external system, clear cart, send email |
| Pricing | `order-pricing.methods` | Totals, taxes, delivery and payment fees from the catalog and `orders.json` |
| Payments | `payments.stripe.*` | Stripe PaymentIntent / Payment Element, webhooks, subscriptions |
| After payment | `order-payment.methods` → `invokeAfterPaidActions` | Unified hook after paid (products + subscriptions); override `afterPaidActions` — see [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions) |
| Guest access | `helpers.methods` `generateJWT` | HttpOnly cookie `order_no_verif` (JWT: order id + email) |
| Fulfillment | `order-fulfillment.methods`, `delivery/` | Status transitions. Packeta creates a packet and label on expede; other methods only change status. See [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta) |
| Bank transfer | `bank-transfer.methods`, `modules/payments/bank-transfer-qr.js` | QR on the order and the invoice. See [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer) |
| Invoicing | `pdfprint.mixin`, `modules/einvoice` | PDF from Handlebars, then EN 16931 XML beside it. Stored under `PATH_INVOICES` (default `resources/invoices`), not in the public static folder. See [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice) |
| Invoice download | `invoiceDownload`, `invoiceDownloadXml` | PDF and XML for the logged-in owner or an admin |
| Subscriptions | `subscription.methods` | Convert subscription products in orders to subscription records |

## Key dependencies

- **cart** — reads cart items during checkout
- **subscriptions** — recurring billing lifecycle
- **products** — product data and pricing
- **Stripe** — online payment processing via webhooks at `/apis/v1/order/payment/webhook-raw`

## CRON jobs

| Job | Schedule | Action |
|-----|----------|--------|
| `OrdersCleaner` | Daily 01:10 | `orders.cleanOrders` — remove stale orders |

## Payment methods

Configured in `resources/settings/orders.json`:

- **COD** (`cod`) — cash on delivery, no online payment
- **Bank transfer** (`bank_transfer`) — offered only when the shop bank account is complete. QR is PAY by square (SK/CZ) or EPC SEPA
- **Stripe** (`online_stripe`) — card (and other methods configured in Stripe) via the **Payment Element** on the order detail page (not a full-page redirect to Stripe Checkout)

Stripe actions are listed in `availablePaymentActions` and require `STRIPE_*` environment variables. After checkout, guests prove ownership with cookie `order_no_verif` so they can pay without a user session.

Canonical vs written `order.status` values: [README.order-statuses.md](https://github.com/StretchShop/StretchShop/blob/master/services/orders/README.order-statuses.md).

After a payment is accepted (webhook, admin mark paid, or subscription invoice), StretchShop runs `invokeAfterPaidActions` → built-in `afterPaidUserUpdates`, then the overridable `afterPaidActions` hook. Details and SaaS override example: [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions).

## Related pages

- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — step-by-step checkout sequence
- [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions) — unified post-payment hook for products and subscriptions
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — delivery and payment configuration
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring billing
- [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer), [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice), [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta)
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — Stripe, Packeta, and e-invoice keys
