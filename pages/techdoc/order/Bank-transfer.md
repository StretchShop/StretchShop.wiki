[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings)

# Bank transfer

Payment method `bank_transfer` lets a customer pay by transfer. StretchShop builds a payment QR, stores it on the order, and prints it on the invoice. Slovak and Czech shops use **PAY by square**. Every other shop country uses an **EPC SEPA** credit-transfer QR (EPC069-12, version 002).

The generator is `modules/payments/bank-transfer-qr.js`. Orders calls it from `services/orders/methods/bank-transfer.methods.js`. A change to the generator or to `business.json` is invisible until the process restarts: `getSiteSettings("business")` caches that file for the life of the process. `npm run dev` does not hot-reload this module.

## Shop account

The account comes from `resources/settings/business.json` at `invoiceData.company.bankAccount`. All four fields are required before checkout will offer the method and before a QR can be built:

| Field | Use |
|-------|-----|
| `iban` | Spaces removed, uppercased |
| `name` | Account holder. Diacritics removed, max 70 characters |
| `bankName` | Shown to the customer. Not a PAY by square or EPC field |
| `bankCode` | Used as BIC only when it matches ISO 9362 (8 or 11 characters). A local numeric bank code is omitted. Do not pad an 8-character BIC |

Country decides the QR type. `sk`, `cz`, `slovakia`, `slovensko`, `czechia`, `czech republic`, `cesko`, and `česko` use PAY by square. Anything else uses EPC. Amount, currency, and the payment note come from the order (`prices.priceTotalToPay`, otherwise `priceTotal` minus `data.paymentData.paidAmountTotal`).

Checkout rejects `bank_transfer` when any account field is missing (`Payment type` / `bank account not configured`).

## What is stored

On create, and again when the invoice is generated, `generateBankTransferQr` writes:

- `data.paymentData.lastQr` — SVG
- `data.paymentData.bankAccount` — the public account fields used for that code

The variable symbol is **not** stored. It is derived when the code is built: SHA-256 of the order id, first 8 digest bytes modulo 10^10, zero-padded to 10 digits. A 24-character hex ObjectId is lowercased first. Matching accepts 1 to 10 digits because some bank apps drop leading zeros.

The payment note is the order id (punctuation removed), then the customer email (`@` written as `(at)`), then the shop name, cut at 140 characters.

PAY by square is encoded with `bysquare` at header version `0x00` and error correction **L**. The library default version is rejected by Fio and mBank. EPC uses error correction **M**. The SEPA character set has no `@` and no `_`; those are rewritten before encoding.

The invoice HTML template receives the SVG through `<!-- payment_qr //-->` (replaced when a QR exists).

## Development preview

`GET /api/v1/dev/bank-transfer-qr/:orderId` returns the SVG. `NODE_ENV` must be `development` or `dockerdev`. Any other environment answers 404 before the order is loaded. A missing order is 404. An incomplete bank account is 422. The route does not log in and does not save the QR.

## Related

- [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings) — `bankAccount`
- [Order settings](https://github.com/StretchShop/StretchShop/wiki/Order-settings) — method `bank_transfer`
- [E-invoice](https://github.com/StretchShop/StretchShop/wiki/E-invoice) — payment means code `30` for bank transfer
- In-repo notes: [modules/payments/bank-transfer-qr.readme.md](https://github.com/StretchShop/StretchShop/blob/master/modules/payments/bank-transfer-qr.readme.md)
