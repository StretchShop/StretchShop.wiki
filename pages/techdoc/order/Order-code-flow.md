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

### Stripe (online payment)

The bundled SPA uses an **embedded Stripe Payment Element** on the **order detail** page (not a redirect to hosted Stripe Checkout).

1. Backend creates a PaymentIntent (`payments.stripe.*` mixins).
2. Frontend mounts the Payment Element; the customer pays in place.
3. Stripe webhook (`POST /apis/v1/order/payment/webhook-raw/{supplier}`) notifies the backend. The signature is verified with `STRIPE_WEBHOOK_ENDPOINT_SECRET`.
4. Order status updated to paid; invoice PDF generated.
5. Guest shoppers keep access via HttpOnly cookie `order_no_verif` (JWT with order id + email) until they register or the cookie expires.

For subscription products in the cart, additional PaymentIntents / SetupIntents may run on the same order-detail page — see [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service).

## 7. Post-order actions

After successful save:

1. **Forward order** — if `SENDING_ORDER_URL` is configured, POST order data to external system.
2. **Clear cart** — remove ordered items from session cart.
3. **Send email** — order confirmation to customer.
4. **Generate invoice** — PDF from `resources/pdftemplates/invoice-{lang}.html`, written under `PATH_INVOICES`. The customer or an admin downloads it through `POST /api/v1/order/invoice/download/:userId.:invoiceId`. The file is not published under the static assets URL.

## 8. Subscription conversion

If the order contains subscription-type products, the subscriptions service converts them to subscription records for recurring billing.

## Related pages

- [Cart & Order](https://github.com/StretchShop/StretchShop/wiki/Cart-order) — UX philosophy behind the checkout flow
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — delivery and payment method configuration
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring payment lifecycle
