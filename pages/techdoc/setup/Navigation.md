[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Main navigation

Navigation for the top menu and footer of the site.

`./resources/navigation/navigation-main.json`

```json
{
  "main": {
    "items": [
      {
        "codename": "home",
        "typeName": "--link",
        "slugParams": "/",
        "langs": {
          "sk": { "name": "Domov" },
          "en": { "name": "Home" },
          "de": { "name": "Startseite" },
          "es": { "name": "Inicio" }
        }
      },
      {
        "codename": "products",
        "typeName": "productsHome",
        "slugParams": null,
        "langs": {
          "sk": { "name": "Produkty" },
          "en": { "name": "Products" },
          "de": { "name": "Produkte" },
          "es": { "name": "Productos" }
        }
      }
    ]
  }
}
```

## Item properties

| Property | Description |
|----------|-------------|
| `codename` | Unique identifier for the nav item |
| `typeName` | Frontend route component (e.g. `--link`, `pageDetailShort`, `productsHome`, `servicesHome`) |
| `slugParams` | URL path or slug object (e.g. `{ "slug": "info" }`) |
| `langs` | Display name per language code |

Footer navigation uses the same structure in `./resources/navigation/navigation-footer.json`, with an additional `links` section for social media URLs.

See the full files in the [StretchShop repository](https://github.com/StretchShop/StretchShop/tree/master/resources/navigation).
