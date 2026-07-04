[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Categories service

Manages the category tree used to organize products and pages. Categories support multilingual names, hierarchical paths, and filtering.

## Module structure

```
services/categories/
├── categories.service.js
├── methods/
│   ├── core.methods.js
│   └── helpers.methods.js
└── mixins/
    ├── categories.actions.list.mixin.js
    ├── categories.actions.detail.mixin.js
    └── categories.actions.admin.mixin.js
```

## Model highlights

| Field | Description |
|-------|-------------|
| `slug` | URL identifier for the category |
| `parentPath` | Array of ancestor category slugs |
| `type` / `subtype` | Category type (e.g. products root, services root) |
| `name` | Multilingual display name object |
| `activity` | Optional start/end dates to show or hide the category |

## Responsibilities

- Category tree listing and detail views
- Linking products and pages to categories
- Admin CRUD for category management
- Filter definitions for product listing

## Dependencies

Interacts with **products** and **pages** services — categories reference content items and vice versa.

## Related pages

- [products.service](https://github.com/StretchShop/StretchShop/wiki/products.service) — products assigned to categories
- [pages.service](https://github.com/StretchShop/StretchShop/wiki/pages.service) — CMS pages in categories
