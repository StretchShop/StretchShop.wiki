[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Orders service](https://github.com/StretchShop/StretchShop/wiki/orders.service)

# E-invoice

After the PDF invoice is written, StretchShop builds a structured e-invoice and stores it beside the PDF. The file is submitted only when `E_INVOICE_URL` is set. A failed submission still keeps the XML and does not fail the PDF or the paid email.

The pipeline lives in `modules/einvoice`. The broker does not load it. `orders.generateEinvoice` calls `generateAndSend` from `order-fulfillment.methods.js`. The result is saved on `order.invoice.einvoice` (`format`, `lang`, `path`, `sent`, `status`, `error`).

## Format

The shipped format is **EN 16931** in the **Peppol BIS Billing 3.0** syntax (UBL 2.1):

| | |
|--|--|
| Format id | `en16931-peppolBisBilling30` (`E_INVOICE_FORMAT`, or `invoiceData.einvoice.format` in business settings; this id is the default) |
| Templates | `resources/e-invtemplates/en16931-peppolBisBilling30-{lang}.xml` for `sk`, `en`, `de`, `es`. A missing language file falls back to `-en`, then to the name without a language |
| Invoice type | `380` |

Slovakia requires this XML for domestic B2B and B2G from 1 January 2027, delivered through a certified Peppol access point. Point `E_INVOICE_URL` at that provider’s API. StretchShop does not speak Peppol AS4.

Another syntax is a file under `modules/einvoice/formats/` that exports `{ id, templateBase, buildModel }`.

Payment means on the document follow the order’s payment codename:

| Codename contains | UNCL 4461 |
|--------------------|-----------|
| `stripe`, `card`, `paypal`, `online` | `68` |
| `cod`, `cash` | `10` |
| `transfer`, `bank`, `wire`, `sepa` | `30` |
| anything else | `1` |

Seller identity comes from [Business settings](https://github.com/StretchShop/StretchShop/wiki/Business-settings) (`invoiceData.company`). Buyer identity comes from the order invoice address.

## Download

Same rule as the PDF: logged-in owner or admin.

`POST /api/v1/order/invoice/download/xml/:userId.:invoiceId`

The id is the user id, a dot, and the invoice id. The file is `{invoiceId}.xml` in the same directory as `{invoiceId}.pdf` (`PATH_INVOICES`, default `resources/invoices`). It is not published under the static assets URL.

## Submission

When `E_INVOICE_URL` is empty, the XML is stored and send is skipped (`sent: false`).

Auth, first match wins. A client certificate (mTLS) is applied as well when set, including the token request. That is how a Peppol access point authenticates the shop.

1. OAuth 2.0 client credentials (`E_INVOICE_OAUTH_TOKEN_URL`, `E_INVOICE_CLIENT_ID`, `E_INVOICE_CLIENT_SECRET`), then `Authorization: Bearer`
2. Static bearer (`E_INVOICE_TOKEN`)
3. API key (`E_INVOICE_API_KEY`, header `E_INVOICE_API_KEY_HEADER`, default `X-API-Key`)
4. HTTP Basic (`E_INVOICE_USER`, `E_INVOICE_PASSWORD`)

`E_INVOICE_OAUTH_CLIENT_AUTH=basic` sends the client id and secret as HTTP Basic on the token request. The default sends them in the form body. `E_INVOICE_METHOD` defaults to `POST`.

Variable list: [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

## Related

- [Orders service](https://github.com/StretchShop/StretchShop/wiki/orders.service) — invoice generation
- [Assets](https://github.com/StretchShop/StretchShop/wiki/Assets) — `PATH_INVOICES`
- [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout) — why `modules/einvoice` is not a service
