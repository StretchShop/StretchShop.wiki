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
| `data.blocks` | WYSIWYG content blocks |
| `categories` | Parent category slug paths |
| `type` / `subtype` | Page type classification |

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

## Related pages

- [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation) — menu items referencing pages
- [Internationalization](https://github.com/StretchShop/StretchShop/wiki/Internationalization) — multilingual page templates
