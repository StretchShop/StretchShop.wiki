[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[products.service](https://github.com/StretchShop/StretchShop/wiki/products.service)

# Price Levels

Tiered pricing based on user type and subtype. Visitors see the default `price`; registered users with a matching subtype see their tier price.

## Configuration

Price levels are configured in two places:

### Business settings (`resources/settings/business.json`)

```json
"priceLevels": {
  "defaultPriceSortValue": "price",
  "validTypes": {
    "userTypes": ["user.partner", "admin.partner"]
  },
  "discounts": {
    "user.partner": { "type": "percent", "value": -5 },
    "admin.partner": { "type": "percent", "value": -10 }
  }
}
```

| Field | Description |
|-------|-------------|
| `validTypes.userTypes` | Allowed `usertype.usersubtype` combinations |
| `discounts` | Default discount per user type (`percent` or `amount`, positive or negative) |

### Product model

Each product can define tier prices in `priceLevels`:

```json
"priceLevels": {
  "user": {
    "partner": { "price": 95 }
  }
}
```

The key path is `priceLevels.{user.type}.{user.subtype}.price`.

## How it works

The `price.levels.mixin` provides methods used by products, orders, users, and pages services:

| Method | Purpose |
|--------|---------|
| `isValidUsertype(usertype)` | Check if a user type is in `validTypes.userTypes` |
| `priceByUser(product, user)` | Replace `product.price` with the tier price for the user |
| `getPriceVariable(user)` | Return the MongoDB sort field for price-level-aware listing |
| `addPriceLevelVariables(product)` | Calculate and attach tier prices from business discounts |

When a logged-in user browses products, `priceByUser` selects the correct price. Administrators always see all price levels and activity dates.

## Setting user subtypes

Assign a user subtype in the admin panel or via the users service. The combination `user.type + "." + user.subtype` must match an entry in `validTypes.userTypes`.

## Related pages

- [Settings](https://github.com/StretchShop/StretchShop/wiki/Settings) — tax types and discount configuration
- [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings) — `priceLevels` section
- [products.service](https://github.com/StretchShop/StretchShop/wiki/products.service) — product model with `priceLevels` field
- [Features](https://github.com/StretchShop/StretchShop/wiki/Features) — price level feature summary
