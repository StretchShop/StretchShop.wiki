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

Guest checkout collects email and address manually. Optionally create an account after order.

## 3. Delivery and payment selection

User selects delivery method and payment method from options defined in `resources/settings/orders.json`. Available methods depend on product subtypes in the cart (physical vs digital).

## 4. Order summary

Display calculated totals including goods, delivery fee, payment fee, and tax.

## 5. Order creation

Backend creates the order record (`orders.createEmptyOrder`), copies cart items, calculates prices, and saves to MongoDB.

## 6. Payment branch

### COD (Cash on Delivery)

1. Order status set to sent/accepted.
2. Cart cleared.
3. Confirmation email sent.
4. User sees order detail page.

### Stripe (online payment)

1. Backend requests Stripe Checkout or PaymentIntent URL via `payments.stripe.*` mixins.
2. Frontend redirects user to Stripe.
3. User completes payment on Stripe.
4. Stripe webhook (`/apis/v1/order/payment/webhook-raw`) notifies the backend.
5. Order status updated to paid; invoice PDF generated.
6. User redirected back to order detail page.

For subscription products in the cart, the flow may require multiple payment approvals — see [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service).

## 7. Post-order actions

After successful save:

1. **Forward order** — if `SENDING_ORDER_URL` is configured, POST order data to external system.
2. **Clear cart** — remove ordered items from session cart.
3. **Send email** — order confirmation to customer.
4. **Generate invoice** — PDF from `resources/pdftemplates/invoice-{lang}.html`.

## 8. Subscription conversion

If the order contains subscription-type products, the subscriptions service converts them to subscription records for recurring billing.

## Related pages

- [Cart & Order](https://github.com/StretchShop/StretchShop/wiki/Cart-order) — UX philosophy behind the checkout flow
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — delivery and payment method configuration
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring payment lifecycle
