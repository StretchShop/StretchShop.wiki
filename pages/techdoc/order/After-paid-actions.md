[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) -
[orders.service](https://github.com/StretchShop/StretchShop/wiki/orders.service)

# After paid actions

Unified extension point that runs after StretchShop has accepted a payment — for **product** charges and **subscription** charges alike. Override `afterPaidActions` on the orders service to provision access, create tenants, unlock digital goods, or trigger fulfillment in a fork or SaaS project.

In-repo mirror: [`services/orders/README.after-paid-actions.md`](https://github.com/StretchShop/StretchShop/blob/master/services/orders/README.after-paid-actions.md).

## Why it exists

Gateway webhooks (Stripe and others) historically went through `orderPaymentReceived` and **did not** call the old admin-only `afterPaidActions` hook. Admin “mark paid” and some subscription paths did. That split made product payments miss project-specific post-pay logic (digital delivery, SaaS provisioning, and other side effects).

Built-in Packeta packet creation is not this hook. It runs when an admin marks the order expeded. See [Packeta](https://github.com/StretchShop/StretchShop/wiki/Packeta).

All paid paths now share **`invokeAfterPaidActions`**, which always runs built-in user updates and then the overridable `afterPaidActions` hook with order + payment context.

## Call graph

```
Stripe / other gateway webhook
        │
        ▼
orderPaymentReceived(ctx, order, paymentData, paymentProvider, action)
        │  persist paid → invoice PDF / paid email → save order
        ▼
invokeAfterPaidActions(order, ctx, payment)
        │
        ├── afterPaidUserUpdates(order, ctx)     # built-in contentDependencies
        └── afterPaidActions(order, ctx, payment) # override this

Admin “mark paid” (orders.paid)
        │  sets status paid, then
        └── orderPaymentReceived(..., "admin", "products")  → same path

Subscription payment (invoice.payment_succeeded → subscriptionPaymentReceived)
        │
        └── afterSubscriptionPaidOrderActions
                │  when priceTotalToPay ≤ 0
                └── invokeAfterPaidActions(..., action: "subscription", subscription)
```

| Entry | Location | Notes |
| --- | --- | --- |
| `orderPaymentReceived` | `services/orders/methods/order-payment.methods.js` | Stripe product PaymentIntent / charge paths; admin mark paid |
| `afterSubscriptionPaidOrderActions` | `services/orders/methods/subscription.methods.js` | First and later subscription invoice payments |
| `invokeAfterPaidActions` | `services/orders/methods/order-payment.methods.js` | Shared runner |
| `afterPaidActions` | `services/orders/orders.service.js` | Empty default — **the** project override |
| `afterPaidUserUpdates` | `services/orders/orders.service.js` | Built-in; merges paid product codes via `users.addContentDependencies` (`visibility: "protected"`); runs before `afterPaidActions` |

## When it runs

`invokeAfterPaidActions` runs only when:

1. The order’s `status` is `"paid"`.
2. Invoice / paid-email work for this payment has just finished inside `orderPaymentReceived`, **or** a subscription path finished updating the order with `priceTotalToPay <= 0`.
3. It is **not** an idempotent webhook re-entry where `dates.emailPaidSent` and `invoice.id` are already set (those retries skip invoice **and** the hook).

Hook errors are logged and **do not** fail the payment or invoice flow.

## `payment` argument

Third argument to `afterPaidActions`:

| Field | Type | Meaning |
| --- | --- | --- |
| `paymentData` | object \| null | Gateway payload (e.g. Stripe PaymentIntent-shaped data) or admin marker (`status`, `amount`, `userId`, …) |
| `paymentProvider` | string \| null | `"stripe"`, `"admin"`, payment codename on subscription path, etc. |
| `action` | string \| null | `"products"` or `"subscription"` |
| `invoice` | object \| null | Invoice result after PDF generation when available |
| `subscription` | object \| null | Related subscription document (subscription path only) |

## Overriding for a SaaS / digital product

Replace the default method on the orders service (`orders.service.js` `methods.afterPaidActions`). You do **not** need to call `afterPaidUserUpdates` yourself — `invokeAfterPaidActions` always runs it first.

```js
afterPaidActions(order, ctx, payment = {}) {
	this.logger.info("afterPaidActions", {
		orderId: order?._id,
		provider: payment.paymentProvider,
		action: payment.action
	});

	if (payment.action === "subscription" && payment.subscription) {
		// e.g. activate tenant plan for payment.subscription
		return ctx.call("tenants.activateFromSubscription", {
			orderId: order._id.toString(),
			subscriptionId: payment.subscription._id.toString()
		});
	}

	// e.g. unlock digital SKUs from order.items
	return ctx.call("licenses.issueForOrder", { orderId: order._id.toString() });
}
```

Keep the hook **idempotent** where possible: Stripe may retry webhooks; StretchShop skips the hook when the paid email was already sent, but other entry paths may still re-enter.

## Related pages

- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — checkout sequence including Stripe webhook
- [orders.service](https://github.com/StretchShop/StretchShop/wiki/orders.service) — module map
- [subscriptions.service](https://github.com/StretchShop/StretchShop/wiki/subscriptions.service) — recurring billing flows
- In-repo statuses: [README.order-statuses.md](https://github.com/StretchShop/StretchShop/blob/master/services/orders/README.order-statuses.md)
