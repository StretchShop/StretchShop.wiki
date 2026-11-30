[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend) -
[api.service](https://github.com/StretchShop/StretchShop/wiki/api.service)

# Server rendering

Anonymous public pages can be served as HTML that the Vue app hydrates. StretchShop decides that per request, caches the document, and asks a renderer in [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) to fill a miss. The Vue render, the hydration boot, and the production build are documented in that repo at `docs/ssr.md`. The same operational guide ships in this backend at [docs/ssr.md](https://github.com/StretchShop/StretchShop/blob/master/docs/ssr.md).

Until `SSR_RENDER_URL` is set, every document is `public/index.html` and the browser renders the page itself.

Cart, account, checkout, search, and editors stay a client-side app. So does any request that already sends a `token` or `admin_token` cookie. Anonymous `session`, `cart`, and `csrf` cookies do not skip SSR.

## What is rendered

Only locale-prefixed public paths, with no query string: `/en`, `/en/products`, `/en/page/info`, a category, a product. Bare `/` stays the client shell (the SPA may redirect to `/en`).

| From cache or the renderer | Client shell |
|----------------------------|--------------|
| `/en` | `/` |
| `/en/products`, `/en/services` | `/en/cart`, `/en/login`, `/en/user` |
| `/en/products/books`, `/en/pages/news` | paths ending in `/edit` |
| `/en/products/books/product/bookmark/abc` | any path with `?` |
| `/en/page/info` | a request with `token` or `admin_token` |

The allow-list is `services/api/ssr-paths.js`. The frontend copy is `src/ssr/public-path.js`. Change both files together.

## Request path

1. `api.service.js` stores the original path, then the history fallback rewrites extension-less URLs to `/index.html`.
2. Middleware after that rewrite calls `serveStorefrontHtml` (`services/api/ssr-html.js`). A `/index.html` alias never runs for these URLs, because Moleculer resolves aliases against the original path.
3. `ssr-cache.js` reads `.ssr-cache/<sha256>.html`. Files older than `SSR_CACHE_TTL_MS` (default one hour) are removed. Files without `__SSR_STATE__` are ignored.
4. On a miss, the API `POST`s `{ "path": "/en/page/info" }` to `SSR_RENDER_URL` with `Authorization: Bearer <SSR_RENDER_SECRET>` when a secret is set. The wait is `SSR_RENDER_TIMEOUT_MS` (default 15 seconds).
5. A body that contains `id="app"` and `__SSR_STATE__` is stored and returned with `Cache-Control: private, no-cache` and `Vary: Cookie`.
6. Any other outcome sends `public/index.html`. The visitor still gets the shop.

## Cache invalidation

Page, product, and category saves and deletes set `ctx.meta.afterCallAction` to `{ type: "render", ... }`. After the route handler writes the response, `resources/routes/apiV1.js` calls `afterCallAction`, and `services/api/methods/core.methods.js` deletes the whole cache directory.

The wipe is global. The next anonymous request renders that URL again.

## Turning it on

The renderer is a second process. It is not inside this repo and it must not be published on the shop vhost. It reads its own `dist/index.html` and returns HTML only. The browser then loads `/app/*` from this app’s `public/`.

In `stretchshop-front-vue`, `npm run build` then `npm run ssr` (port `3900` by default). `postbuild` copies `dist/` into this repo’s `public/`. `public/index.html` must still contain `<!--ssr-outlet-->`, `<!--ssr-state-->`, and a `/app/<hash>.js` script. Rebuild the client and the server bundle in one `npm run build`.

On the API:

```bash
SSR_RENDER_URL=http://127.0.0.1:3900/render
SSR_RENDER_SECRET='the-same-secret-as-the-renderer'
SSR_RENDER_TIMEOUT_MS=15000
# SSR_CACHE_DIR=
# SSR_CACHE_TTL_MS=3600000
```

| Variable | Default | Purpose |
|----------|---------|---------|
| `SSR_RENDER_URL` | unset, SSR off | Renderer endpoint |
| `SSR_RENDER_SECRET` | empty | Bearer token sent on each render |
| `SSR_RENDER_TIMEOUT_MS` | `15000` | Then send `index.html` |
| `SSR_CACHE_DIR` | `<cwd>/.ssr-cache` | HTML files. Gitignored |
| `SSR_CACHE_TTL_MS` | `3600000` | Max age before a file is rendered again |

The renderer process needs `SSR_API_ORIGIN` (default `http://127.0.0.1:3000`) so it can read core data and the page payload from this API, and the same `SSR_RENDER_SECRET`.

Restart the API after changing these. In Docker, `SSR_RENDER_URL` must be an address the API container can open. Every worker that serves HTML, and the worker that handles content saves, has to see `SSR_CACHE_DIR`. On more than one machine, use a shared filesystem.

Send shop URLs without a file extension to this Node process. Serve `/app/*` from `public/` as static files. Do not route the public site at the renderer.

A private window on `/en` should show page HTML inside `#app` and `window.__SSR_STATE__`. The same URL with a `token` cookie, and `/en/cart`, stay the empty shell. After a page, product, or category save, the next anonymous load shows the new content. If the renderer is down, slow, or returns 204, the response is still `index.html`.

## Related

- [Frontend](https://github.com/StretchShop/StretchShop/wiki/Frontend)
- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup)
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service)
