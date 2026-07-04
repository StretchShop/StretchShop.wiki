[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Orders settings

Setup data for delivery and payment methods. Order forwarding to an external system (e.g. expedition center) is configured via environment variables — see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) (`SENDING_ORDER_*`).

`./resources/settings/orders.json`

## Delivery methods

```json
{
  "codename": "courier",
  "type": "physical",
  "name": {
    "en": "Courier",
    "sk": "Kuriér",
    "de": "Kurier",
    "es": "Mensajería"
  },
  "prices": [
    { "range": { "from": 0, "to": 500 }, "price": 5, "tax": 0.2 },
    { "range": { "from": 500, "to": 1000000 }, "price": 0 }
  ]
}
```

## Payment methods

Online payments use Stripe. Cash on delivery (`cod`) and Stripe (`online_stripe`) are the default methods:

```json
{
  "codename": "online_stripe",
  "name": {
    "en": "Pay online with Stripe (Card, PayPal)",
    "sk": "Zaplatiť online cez Stripe (Karta, PayPal)",
    "de": "Online mit Stripe bezahlen (Karte, PayPal)",
    "es": "Pagar online con Stripe (Tarjeta, PayPal)"
  },
  "prices": [
    { "range": { "from": 0, "to": 500 }, "price": 2, "tax": 0.2 },
    { "range": { "from": 500, "to": 1000000 }, "price": 0 }
  ]
}
```

## Stripe payment actions

The `availablePaymentActions` array lists enabled Stripe integrations:

```json
"availablePaymentActions": [
  "stripeOrderPaymentintent",
  "stripeOrderSubscription",
  "stripeOrderNotification",
  "stripeWebhook"
]
```

Configure Stripe API keys in `.env` — see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

For delivery/payment type matching to product subtypes, see [Settings](https://github.com/StretchShop/StretchShop/wiki/Settings).
