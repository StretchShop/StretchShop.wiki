[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure)

# Settings

Shop configuration is JSON under `resources/settings/`, loaded by `mixins/settings.mixin.js`. Files: `business.json`, `orders.json`, `locals.json`. See also [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings), [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings), and [Locals settings](https://github.com/StretchShop/StretchShop/wiki/Locals-settings).

## Business

Settings that define core data of your business - invoice data like name, address, IDs, taxes, price levels and discounts.

### Tax types

Two options for tax types:
1. **VAT** - tax included in price.
2. **IT** - tax not included.

### Discounts

Values for discounts `priceLevels.discounts` properties are defined as objects in `usertype.usersubtype`.

We keep list of valid user types property in `priceLevels.validTypes.userTypes`. For example by default it is:
```
"userTypes": [
    "user.partner",
    "admin.partner"
]
```

Then we should have defined discounts for these user types:
```
"discounts":{
  "user.partner":{ // defined as usertype.usersubtype
      "type":"percent", // percent / amount with +/-
      "value":-5
  },
  "admin.partner":{ // defined as usertype.usersubtype
      "type":"percent", // percent / amount with +/-
      "value":-10
  }
}
```
Where type can be `percent` or `amount`. And value can be positive or negative number or zero.


## Locals

Settings for languages and currencies

### Currency

Default currency code can be set in `currency` parameter, only in internationally accepted 3 characters format - see https://www.iban.com/currency-codes . Currencies must be supported by your payment provider (Stripe). Set other available currencies with conversion rate (ratio) in `currencies` parameter.


## Orders

Settings about order delivery and payment methods. See https://github.com/StretchShop/StretchShop/wiki/products.service to learn more about product subtypes.

### Delivery methods - types

Delivery methods is an array of objects that define available delivery methods, their properties and behavior. `deliveryMethods[].type` must match the product subtype in the cart (for example `"physical"` or `"digital"`) for that method to appear.

### Payment methods - types

Payment methods is an array of objects that define available **payment** methods. Optional `paymentMethods[].type` means the method is shown only when the cart contains **only** those product subtypes. If `type` is omitted, the method is available for all subtypes. Values should match product subtypes (`physical`, `digital`, …).
