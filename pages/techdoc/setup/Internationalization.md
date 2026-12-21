[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Internationalization

StretchShop supports multiple languages across the backend, frontend, emails, invoices, and CMS content. The default languages are Slovak, English, German, and Spanish.

## Language configuration

Primary language settings are in `resources/settings/locals.json`:

```json
"langs": [
  { "code": "sk", "longCode": "sk-SK", "name": "Slovenčina" },
  { "code": "en", "longCode": "en-US", "name": "English" },
  { "code": "de", "longCode": "de-DE", "name": "Deutsch" },
  { "code": "es", "longCode": "es-ES", "name": "Español" }
]
```

The `lang` field sets the default language. See [Locals settings](https://github.com/StretchShop/StretchShop/wiki/Locals-settings).

## Where translations live

| Area | Path pattern | Example |
|------|-------------|---------|
| Settings labels | `resources/settings/*.json` — `name` objects per language | Order delivery method names |
| Email templates | `resources/emails/user/<category>/<template>-<lang>.{html,txt}` | `order/ordered-en.html` |
| PDF invoices | `resources/pdftemplates/invoice-<lang>.html` | `invoice-de.html` |
| CMS pages | `resources/pages/_default/<page>/<page>-<lang>.html` | `homepage/homepage-es.html` |
| Navigation | `resources/navigation/*.json` — `langs` per item | Menu item names |
| Frontend UI | Private `stretchshop-front-vue` repo + `public/project_dictionary.json` | Button labels, form text |

## Email templates

Templates are organized by category under `resources/emails/user/`:

```
resources/emails/user/
├── auth/          registration, pwdreset
├── order/         ordered, orderpaid, payment/
├── profile/       profiledelete, profileundelete
├── admin/         adminlogin
└── subscription/  suspended
```

Each template has language-specific files: `registration-en.html`, `registration-de.html`, etc.

## PDF invoices

Invoice templates per language in `resources/pdftemplates/`:

- `invoice-en.html`
- `invoice-sk.html`
- `invoice-de.html`
- `invoice-es.html`

The orders service selects the template matching the order's `lang` field.

## CMS pages

Default pages ship with multilingual HTML in `resources/pages/_default/`:

```
homepage/homepage-en.html
homepage/homepage-sk.html
homepage/homepage-de.html
homepage/homepage-es.html
```

Admin-created pages can store WYSIWYG blocks per language via the pages service. A language with no editor content is stored as `null`; page detail then leaves that language’s WYSIWYG slot empty.

## Frontend translations

The compiled SPA in `public/app/` uses translations from [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue). That repository is **private** — buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products). It uses **JaMLin** (`translate="yes"` in Vue files → `project_dictionary.json` → locale JSON). The backend copies `public/project_dictionary.json` as a bridge file.

To add or edit UI translations:

1. After buying access, clone and edit `stretchshop-front-vue` (`npm run i18n:sync` there).
2. Rebuild the frontend.
3. Copy output to `public/app/` (and the dictionary if your workflow updates it).

See [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) for the full workflow.

## Adding a new language

1. Add the language to `langs` in `locals.json`.
2. Create email templates with the new language suffix for each category.
3. Add a PDF invoice template (`invoice-<lang>.html`).
4. Translate CMS page HTML files.
5. Add navigation labels in `navigation-main.json` and `navigation-footer.json`.
6. Translate delivery and payment method names in `orders.json`.
7. After buying access, rebuild the frontend with the new language in `stretchshop-front-vue`.

## Related pages

- [Locals settings](https://github.com/StretchShop/StretchShop/wiki/Locals-settings) — languages, countries, currencies
- [Navigation](https://github.com/StretchShop/StretchShop/wiki/Navigation) — multilingual menu items
- [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) — SPA translation workflow
