[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Order code flow

Checkout sequence from cart to completed order. For service module details see [orders.service](https://github.com/StretchShop/StretchShop/wiki/orders.service).

![](images/techdoc/order/Order-code-flow/order-flow.png)

## 1. Cart validation

1. Check that the cart contains items.
2. Validate product availability, stock, and activity dates.

## 2. User data

Collect delivery and invoice addresses, language, and country.

### A1. Registered user

If the user is logged in, pre-fill data from their profile (`ctx.meta.user`).

### A2. Guest user

Guest checkout collects email and address. The orders service issues cookie `order_no_verif` so the guest can finish payment and open the order they created. Optionally create an account after the order.

## 3. Delivery and payment selection

User selects delivery method and payment method from options defined in `resources/settings/orders.json`. Available methods depend on product subtypes in the cart (physical vs digital).

## 4. Order summary

Display totals for goods, delivery, payment, and tax. Those amounts are calculated on the server from the catalog and shop settings. A price sent by the browser is not used.

## 5. Order creation

Backend creates the order record (`orders.createEmptyOrder`), copies cart items, calculates prices, and saves to MongoDB.

## 6. Payment branch

### COD (Cash on Delivery)

1. Order status set to sent/accepted.
2. Cart cleared.
3. Confirmation email sent.
4. User sees order detail page.

### Bank transfer

1. Checkout accepts `bank_transfer` only when `invoiceData.company.bankAccount` has IBAN, account name, bank name, and bank code.
2. The order stores an SVG QR (`data.paymentData.lastQr`) and the account fields. Slovakia and Czechia use PAY by square; other countries use an EPC SEPA code.
3. The same QR is printed on the invoice when it is generated. The customer pays outside the shop. An admin marks the order paid, which then follows the same `orderPaymentReceived` path as other payments.
4. See [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer).

### Stripe (online payment)

The bundled SPA uses an **embedded Stripe Payment Element** on the **order detail** page (not a redirect to hosted Stripe Checkout).

1. Backend creates a PaymentIntent (`payments.stripe.*` mixins).
2. Frontend mounts the Payment Element; the customer pays in place.
3. Stripe webhook (`POST /apis/v1/order/payment/webhook-raw/{supplier}`) notifies the backend. The signature is verified with `STRIPE_WEBHOOK_ENDPOINT_SECRET`.
4. Order status updated to paid; invoice PDF generated, then the e-invoice XML beside it.
5. **`invokeAfterPaidActions`** runs — built-in content-dependency updates, then the overridable `afterPaidActions` hook (same path as admin “mark paid” and subscription invoice payments). See [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions).
6. Guest shoppers keep access via HttpOnly cookie `order_no_verif` (JWT with order id + email) until they register or the cookie expires.

For subscription products in the cart, additional PaymentIntents / SetupIntents may run on the same order-detail page — see [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service).

## 7. Post-order actions

After successful save (checkout accept — not the same as payment received):

1. **Forward order** — if `SENDING_ORDER_URL` is configured, POST order data to external system.
2. **Clear cart** — remove ordered items from session cart.
3. **Send email** — order confirmation to customer.
4. **Generate invoice** — for COD / non-online paths as configured; for Stripe online payment the paid invoice is generated inside `orderPaymentReceived` (step 6 above). PDF from `resources/pdftemplates/invoice-{lang}.html`, written under `PATH_INVOICES`. The EN 16931 XML is written beside it and submitted only when `E_INVOICE_URL` is set. The customer or an admin downloads the PDF through `POST /api/v1/order/invoice/download/:userId.:invoiceId` and the XML through `…/download/xml/…`. The files are not published under the static assets URL.

## Expedition

An admin marks the order expeded with `POST /api/v1/order/invoice/expeded/:orderId`. Courier and personal pickup only change the status. Packeta creates the packet, stores the tracking id, and saves the label PDF. See [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta).

## 8. Subscription conversion

If the order contains subscription-type products, the subscriptions service converts them to subscription records for recurring billing.

## Related pages

- [Cart & Order](https://github.com/StretchShop/StretchShop/wiki/Cart-order) — UX philosophy behind the checkout flow
- [After paid actions](https://github.com/StretchShop/StretchShop/wiki/After-paid-actions) — unified post-payment hook (products + subscriptions)
- [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer), [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice), [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta)
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — delivery and payment method configuration
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring payment lifecycle
