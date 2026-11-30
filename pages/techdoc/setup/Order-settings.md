[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Orders settings

Setup data for delivery and payment methods. Order forwarding to an external system (e.g. expedition center) is configured via environment variables — see [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) (`SENDING_ORDER_*`).

`./resources/settings/orders.json`

## Delivery methods

A method is a codename, a `physical` or `digital` type, translated names, and price ranges. Courier, personal pickup, and download have no supplier: marking the order expeded only changes the status.

Packeta is a physical method with a supplier. `data.destinationSelectionPlugin: true` requires a pickup point. `data.widgetApiKey` is Packeta’s public widget key. The API password stays in `PACKETA_API_PASSWORD`, not in this file. Full field list: [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta).

```json
{
  "codename": "packeta",
  "type": "physical",
  "name": { "en": "Packeta", "sk": "Packeta", "de": "Packeta", "es": "Packeta" },
  "prices": [
    { "range": { "from": 0, "to": 500 }, "price": 5, "tax": 0.2 },
    { "range": { "from": 500, "to": 1000000 }, "price": 0 }
  ],
  "data": {
    "destinationSelectionPlugin": true,
    "widgetApiKey": "00000000-0000-0000-0000-000000000000",
    "eshop": "my-eshop.com",
    "defaultWeightKg": 1,
    "trackingUrl": "https://tracking.packeta.com/{lang}/{trackingId}"
  }
}
```

## Payment methods

Cash on delivery (`cod`), bank transfer (`bank_transfer`), and Stripe (`online_stripe`) ship in `orders.json`. Bank transfer is offered only when `invoiceData.company.bankAccount` has `iban`, `name`, `bankName`, and `bankCode`. The QR is PAY by square for Slovakia and Czechia, and an EPC SEPA code otherwise. See [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer) and [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings).

Online card payments use Stripe:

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
