[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Business settings

Setup information about your business — invoice data, tax configuration, price levels, and contacts.

`./resources/settings/business.json`

```json
{
  "invoiceData": {
    "eshop": {
      "numberCodePrefix": "5"
    },
    "company": {
      "name": "StretchShop s.r.o.",
      "address": {
        "street": "Internátná 32",
        "city": "Banská Bystrica",
        "zip": "97404",
        "country": "Slovakia",
        "countryCode": "sk"
      },
      "orgId": "123456789",
      "taxId": "9876543210",
      "taxVatId": "SK9876543210",
      "registration": "Okresný súd Banská Bystrica, Vložka číslo: 38180/S",
      "contacts": {
        "phone": "+012 987 654 321",
        "email": "support@stretchshop.app",
        "web": "https://stretchshop.app/"
      }
    }
  },
  "taxData": {
    "global": {
      "taxDecimal": 0.21,
      "taxType": "VAT",
      "taxTypes": ["VAT", "IT"]
    }
  }
}
```

See the full file in the [StretchShop repository](https://github.com/StretchShop/StretchShop/blob/master/resources/settings/business.json) for `priceLevels`, `sorting`, and `editableSettings` sections.

For tax types and discount configuration, see [Settings](https://github.com/StretchShop/StretchShop/wiki/Settings).
