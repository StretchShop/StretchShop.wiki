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
      },
      "bankAccount": {
        "iban": "SK8975000000000012345671",
        "name": "StretchShop s.r.o.",
        "bankName": "CESKOSLOVENSKA OBCHODNA BANKA, A.S.",
        "bankCode": "CEKOSKBXXXX"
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

`bankAccount` is required before checkout will offer `bank_transfer` and before a payment QR can be built. `bankCode` is sent as a BIC only when it is 8 or 11 letters (ISO 9362). The shop country (`address.countryCode` or `address.country`) chooses PAY by square (`sk` / `cz`) or an EPC SEPA QR. See [Bank transfer](https://github.com/StretchShop/StretchShop/wiki/Bank-transfer).

The same company block is the seller on the [e-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice). An optional `invoiceData.einvoice.format` overrides `E_INVOICE_FORMAT`.

`getSiteSettings("business")` caches this file for the life of the process. Restart after editing it.

See the full file in the [StretchShop repository](https://github.com/StretchShop/StretchShop/blob/master/resources/settings/business.json) for `priceLevels`, `sorting`, and `editableSettings` sections.

For tax types and discount configuration, see [Settings](https://github.com/StretchShop/StretchShop/wiki/Settings).
