[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) -
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Import-export service

Admin catalog migration. The service has no Mongo collection. It parses a provider file and calls `products.import`, `categories.import`, and `pages.import`, or it reads those collections and serializes an export.

| Piece | Role |
|-------|------|
| `services/import-export/import-export.service.js` | Admin actions `providers`, `import`, `export` |
| `modules/import-export/` | Providers. The broker does not load this folder |
| `services/api/methods/core.methods.js` | `processImportExportUpload` for the multipart route |

`npm run dev` and the Docker monolith load every service, so this one is included. The micro and mixed compose files do not list `import-export` in `SERVICES`. Those stacks answer the routes only after you add the service to a container (the catalog group is the natural place: products, pages, categories).

## Providers

| Id | Import | Export | Entities |
|----|--------|--------|----------|
| `stretchshop` | JSON object `{ products, categories, pages }` | `stretchshop-export.json` | products, categories, pages |
| `shoptet` | Shoptet complete-products XML (`SHOP` / `SHOPITEM`). Categories are rebuilt from category paths on the items | `shoptet-products.xml` | products, categories. **Pages are rejected** |
| `woocommerce` | Product CSV, WXR XML (pages), a JSON bundle, or a `.zip` of those | CSV, WXR, or `woocommerce-export.zip` when products and pages are both requested | products, categories, pages. Variation rows are skipped |

WooCommerce categories come from the category paths on product rows. Default entity set, when the request omits `entities`, is products, categories, and pages, then filtered to what that provider supports.

This is a first-phase mapper. Check a sample file on a copy of the shop before importing a full catalog.

## Routes

All of these require an admin session.

| Method / path | Body | Result |
|---------------|------|--------|
| `GET /api/v1/import-export/providers` | — | `{ id, label, entities, accept }[]` |
| `POST /api/v1/import-export/export` | JSON `{ "provider": "shoptet", "entities": ["products", "categories"] }` | `{ filename, contentType, contentBase64 }` |
| `POST /api/v1/import-export/import` | Multipart. Fields: `provider`, `entities` (JSON array or comma-separated), file field `file` or `upload` | `{ created, updated, skipped, errors }` per entity |

The upload allows XML, CSV, JSON, and ZIP, up to 50 MB. A missing file is 400. A non-admin is 403. Unknown provider is 400 (`ERR_UNKNOWN_PROVIDER`). An entity the provider does not support is 400 (`ERR_UNSUPPORTED_ENTITIES`). A file that does not parse is 422.

Import runs categories, then products, then pages. The signed-in admin’s email is stored as `publisher` when the row has none. Created vs updated is inferred from `dates.dateCreated` and `dates.dateUpdated` being equal.

The same `import` action accepts JSON `{ provider, filename, contentBase64, entities }` when called inside the broker. The HTTP alias is the multipart handler, not that JSON body.

## Related

- [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout) — `modules/import-export`
- [API](https://github.com/StretchShop/StretchShop/wiki/API)
- [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability) — which containers load which services
