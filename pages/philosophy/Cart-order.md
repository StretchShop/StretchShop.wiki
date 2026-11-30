[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Cart

The cart holds items a visitor is about to buy.

## Meaning of cart

The idea comes from real-life shopping: see prices, change quantities, add or remove lines.

Listing and searching for items, they can be added or removed from cart:
 - products - physical or digital products to buy.
 - subscriptions - products or services billed on a cycle.
 - any other product types you define.

The cart is independent of login. When a visitor logs out or leaves and returns, the cart cookie keeps items for about **30 days**.

# Order

An order is the checkout process for items in the cart. StretchShop stores order data and returns **progress** — which steps passed and which fields were invalid.

## Steps and options

Fewer steps usually means more completed checkouts. StretchShop balances:
1. showing enough information in one step
2. keeping each screen readable

The bundled UI uses **3 steps**:
1. **User** — invoice and tax identity (name, email, addresses). Guests enter this without registering; registered users get profile defaults.
2. **Delivery & Payment** — how goods ship and how they are paid (cash on delivery, bank transfer, or Stripe Payment Element after the order exists). Packeta can ask for a pickup point in this step.
3. **Summary** — the full order plus confirmation that the customer agrees to the terms.

![](https://raw.githubusercontent.com/wiki/StretchShop/StretchShop/images/techdoc/order/Order-code-flow/order-flow.png)

See [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) for the backend sequence, including guest cookie `order_no_verif`.
