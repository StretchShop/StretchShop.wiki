[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) -
[Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) -
[pages.service](https://github.com/StretchShop/StretchShop/wiki/pages.service)

# Products slider

Embed product carousels in CMS page content (homepage and other pages) using the Editor.js **Products slider** block, or the equivalent page-function placeholder.

## Editor (frontend)

On **page edit** only:

1. Open the page editor.
2. Add a **Products slider** block from the Editor.js toolbox.
3. Enter product **order codes** and/or **keyword tokens** (add/remove rows as needed).
4. Save.

The block saves HTML of the form:

```html
<div data-ejs-type="productsSlider">{{{getProductsById(POC421T;bestsellers-5)}}}</div>
```

You can add **several** Products slider blocks on the same page. Each becomes its own placeholder and its own carousel on the public page.

A slider block counts as page content. Saving a page whose editor is otherwise empty stores `null` for that language.

Product and category editors do not register this tool.

## Tokens

| Token | Result |
|-------|--------|
| Exact order code | That product (e.g. `POC421T`) |
| `latest-N` | Newest active products |
| `bestsellers-N` | Products ranked by sold count (`data.stats.orderedNum`) |
| `{tag}-N` | Products tagged with `{tag}` in `data.tags` (e.g. `sale-8`, `bestoffer-2`) |

- **N** must be between **1** and **12**.
- Mix codes and tokens in one block; they are stored semicolon-separated.

### Product tags

In product edit, under **Slug**, use the **Tags** field (press Enter/Tab after typing). Example tag: `bestoffer` → use `bestoffer-2` in a slider to show up to two matching products.

## How it works

```text
Editor.js Products slider
  → HTML {{{getProductsById(...)}}}
  → page detail API runs getProductsById per placeholder
  → data.functions[] aligned with placeholders
  → PageDetailContent mounts ProductsSlide for each
```

| Layer | Location |
|-------|----------|
| Editor block | Frontend `ProductsSliderTool` (page edit tools) |
| Placeholder parse | FE `getPageFunctions` / BE `getPageFunctions` |
| Product resolve | BE `getProductsById` in `services/pages/methods/core.methods.js` |
| Render | FE `PageDetailContent` → `ProductsSlide` (also used on homepage) |

Only `getProductsById` is an allowed page-function method. See [pages.service](https://github.com/StretchShop/StretchShop/wiki/pages.service).

## Related

- In-repo BE notes: [docs/page-functions-products-slider.md](https://github.com/StretchShop/StretchShop/blob/master/docs/page-functions-products-slider.md)
- In-repo FE notes: [docs/editorjs-products-slider.md](https://github.com/StretchShop/stretchshop-front-vue/blob/master/docs/editorjs-products-slider.md) (frontend repo)
- [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend)
- [pages.service](https://github.com/StretchShop/StretchShop/wiki/pages.service)
