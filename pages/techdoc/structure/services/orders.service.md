[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Orders service

Business logic for checkout, payment processing, invoicing, and order lifecycle management. Integrates with Stripe for online payments and generates PDF invoices.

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
│   └── subscription.methods.js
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
| Order creation | `order-create.methods` | Build order from cart, validate items and user data |
| Checkout flow | `order-flow.methods` | Post-save actions: forward to external system, clear cart, send email |
| Pricing | `order-pricing.methods` | Calculate totals, taxes, delivery and payment fees |
| Payments | `payments.stripe.*` | Stripe PaymentIntent, Checkout, webhooks, subscriptions |
| Fulfillment | `order-fulfillment.methods` | Order status transitions, expedition |
| Invoicing | `pdfprint.mixin` | Generate PDF invoices from Handlebars templates |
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
- **Stripe** (`online_stripe`) — card and PayPal via Stripe Checkout

Stripe actions are listed in `availablePaymentActions` and require `STRIPE_*` environment variables.

## Related pages

- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — step-by-step checkout sequence
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — delivery and payment configuration
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring billing
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — Stripe keys
