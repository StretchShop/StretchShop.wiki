[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Cart service

Handles shopping cart logic for visitors and registered users. Carts persist in MongoDB and are linked to the browser via a signed cookie.

## Module structure

```
services/cart/
├── cart.service.js
├── methods/
│   └── core.methods.js
└── mixins/
    ├── cart.actions.shop.mixin.js
    └── cart.actions.admin.mixin.js
```

Cart is created for every user and visitor. The `cart` cookie is a random 32-byte hex id (signed, HttpOnly), not derived from IP address or time. A cart that already belongs to a user is returned only to that user; anyone else receives a new empty cart. Unused carts are removed after 1 month.

## Key actions

### me

Returns the current user's cart. Cached per session. Creates a new cart if none exists.

### add

Add a product to the cart.

| Param | Type | Description |
|-------|------|-------------|
| `itemId` | string | Product ID |
| `amount` | number | Quantity |
| `requirements` | array | Optional product requirements |

Calls the **products** service to validate the item and fetch current pricing.

### delete

Remove an item or reduce quantity from the cart.

| Param | Type | Description |
|-------|------|-------------|
| `itemId` | string | Product ID (optional — clears all if omitted) |
| `amount` | number | Quantity to remove (optional) |

### cleanCarts

CRON action that removes carts older than 1 month. Runs via `CartsCleaner` job.

## CRON jobs

| Job | Schedule | Action |
|-----|----------|--------|
| `CartsCleaner` | Daily | `cart.cleanCarts` — purge expired carts |

## Related pages

- [Cart & Order](https://github.com/StretchShop/StretchShop/wiki/Cart-order) — cart UX philosophy
- [Order code flow](https://github.com/StretchShop/StretchShop/wiki/Order-code-flow) — checkout from cart
