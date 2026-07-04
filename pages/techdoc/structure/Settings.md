[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure)

# Settings



## Business

Settings that define core data of your business - invoice data like name, address, IDs, taxes, price levels and discounts.

### Tax types

Two options for tax types:
1. **VAT** - tax included in price.
2. **IT** - tax not included.

### 2. Discounts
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

Delivery methods is an array of objects, that define available delivery methods, their properties and behavior. Definitions in required property `deliveryMethods[].type` say what subtype of products need to be in cart to show this type of delivery method.  Property `deliveryMethods[].type` should have same value as subtype of product (eg. "physical" or "digital").

### Payment methods - types

Payment methods is an array of objects, that define available delivery methods, their properties and behavior. Definitions in optional property `paymentMethods[].type` say that this type of payment shows if cart contains ONLY those subtypes of product. If not set, it's available for all subtypes of products. Property `paymentMethods[].type` should have same value as subtype of product (eg. "physical" or "digital").
