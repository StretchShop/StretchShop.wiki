[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Locals settings

Setup shop languages, countries, and currencies.

`./resources/settings/locals.json`

```json
{
  "lang": "en",
  "langs": [
    { "code": "sk", "longCode": "sk-SK", "name": "Slovenčina" },
    { "code": "en", "longCode": "en-US", "name": "English" },
    { "code": "de", "longCode": "de-DE", "name": "Deutsch" },
    { "code": "es", "longCode": "es-ES", "name": "Español" }
  ],
  "country": "sk",
  "countries": [
    { "name": "Slovakia", "code": "sk" },
    { "name": "Germany", "code": "de" },
    { "name": "Spain", "code": "es" }
  ],
  "currency": "EUR",
  "currencies": [
    { "code": "EUR", "symbol": "€", "ratio": 1 },
    { "code": "USD", "symbol": "$", "ratio": 1.1 }
  ]
}
```

The `countries` array in the repository lists all supported countries. Currency codes use the internationally accepted 3-character format (see https://www.iban.com/currency-codes) and must be supported by your payment provider (Stripe).

For email templates, PDF invoices, and CMS pages in each language, see [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization).
