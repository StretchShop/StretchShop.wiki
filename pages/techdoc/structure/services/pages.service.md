[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Pages service

CMS service for static and dynamic content pages. Pages can be tied to categories and support multilingual HTML content.

## Module structure

```
services/pages/
├── pages.service.js
├── methods/
│   ├── core.methods.js
│   └── helpers.methods.js
└── mixins/
    ├── pages.actions.list.mixin.js
    └── pages.actions.content.mixin.js
```

## Model highlights

| Field | Description |
|-------|-------------|
| `slug` | URL identifier (e.g. `info`, `homepage`) |
| `name` | Multilingual page title |
| `data.blocks` | WYSIWYG HTML per language; `null` means that language has no editor content |
| `categories` | Parent category slug paths |
| `type` / `subtype` | Page type classification |

## Templates

`getTemplateVars` picks the HTML file. The slug is one path segment, or `name---group` when the page lives outside `_default` (the group becomes the folder under `resources/pages/`). The homepage slug always uses the `homepage` subtype.

The subtype is the template directory name inside that group. Subtype `slug` looks in `resources/pages/_slugs/{slug}` first. A missing file falls back to `default` in the same group. Language files are `{name}-{lang}.html`. Slugs, groups, subtypes, and language codes must be a single path segment.

## Default content

Starter pages live in `resources/pages/_default/` with language-specific HTML files:

```
resources/pages/_default/
├── homepage/homepage-{lang}.html
├── info/info-{lang}.html
└── default/default.html
```

## Responsibilities

- Page listing and detail rendering
- Multilingual content management
- Linking pages to navigation (`navigation-main.json`)
- Admin CRUD for page content

## WYSIWYG content

Page templates include `<!-- {{editor_WYSIWYG}} //-->`. Detail rendering replaces that comment with `data.blocks[0][lang]` wrapped in `<div data-editable data-name="content">…</div>` when the language value is present. A `null` or empty value leaves the slot empty, so a homepage can keep only its template HTML.

The admin Editor.js UI may still show an empty paragraph while editing. Saving that empty state stores `null`.

Content path: Vue Editor.js save → `data.blocks[0][lang]` → template slot `<!-- {{editor_WYSIWYG}} //-->` → shop `page.body`. Homepage slug `homepage` still shows template HTML when that language value is `null`.

## Placeholders and queries

A block may include `{{{method(args)}}}`. The only method that runs is `getProductsById`. Other names are ignored, so page content cannot read application settings or secrets.

`getProductsById` accepts semicolon-separated order codes and keyword tokens (`latest-N`, `bestsellers-N`, `{tag}-N`). Multiple placeholders per page are supported; results land in `data.functions[]`. Full authoring and token reference: [Products slider](https://github.com/StretchShop/StretchShop/wiki/Products-slider).

List and filter queries keep an allowlist of page fields (`slug`, `categories`, `type`, `name`, …) and operators (`$in`, `$eq`, `$ne`, `$exists`). Client operators such as `$where` are dropped.

Slugs and template language codes must be a single path segment. Files are read only under the pages directory.

## Paid pages

If a page lists required product codes, the visitor must already have those codes in `data.contentDependencies`. That list is filled from paid orders, not from a profile edit. A missing entitlement returns a generic unauthorized or forbidden error and does not include the product codes. Admins skip this check.

## Related pages

- [Products slider](https://github.com/StretchShop/StretchShop/wiki/Products-slider) — Editor.js block, tokens, tags, bestsellers
- [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation) — menu items referencing pages
- [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization) — multilingual page templates
