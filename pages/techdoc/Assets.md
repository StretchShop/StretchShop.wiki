[Home](https://github.com/StretchShop/StretchShop/wiki/Home) -
[Setup](https://github.com/StretchShop/StretchShop/wiki/Setup)

# Assets

How to set up static assets (images, files, uploads) for your StretchShop instance.

## Environment variables

Configure asset paths in `.env`:

```
ASSETS_PATH=/var/www/html/stretchshop/static
ASSETS_URL=http://yoursite:3000/static/
```

| Variable | Description |
|----------|-------------|
| `ASSETS_PATH` | Directory where the application stores uploaded files |
| `ASSETS_URL` | Public URL prefix the browser uses to load assets |

## Recommended production setup

Serve static files from a separate web server (e.g. Nginx) for better performance:

1. Create a storage directory (e.g. `/var/www/static`).
2. Symlink from `public/assets/` to the storage directory, or mount it as a Docker volume.
3. Configure Nginx to serve `ASSETS_URL` from the storage path.
4. The application writes uploads via `ASSETS_PATH`; the browser reads them via `ASSETS_URL`.

Example from [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop):

```
ASSETS_PATH=assets/data/
ASSETS_URL=http://localhost:8888
```

Create a symlink from `./public/assets/data` to `/var/static`. Nginx serves `http://localhost:8888` from `/var/static`.

## Upload flow

1. Browser sends file to the API gateway.
2. `api.processUpload` validates and saves the file under `ASSETS_PATH`, organized by service and entity (e.g. `products/`, `users/`).
3. Response includes the public URL using `ASSETS_URL`.
4. Browser displays the asset from the public URL.

## Asset locations

| Content | Typical path |
|---------|-------------|
| Site logos and icons | `public/assets/_site/` |
| Product images | `ASSETS_PATH/products/` |
| User profile images | `ASSETS_PATH/users/` |
| Page uploads | `ASSETS_PATH/pages/` |
| Generated invoices | `PATH_INVOICES` (default `resources/invoices`), outside the public static tree. PDF and e-invoice XML. Download requires login: owner or admin |
| Shipping labels | `PATH_LABELS` (default `labels/` under `PATH_RESOURCES`). Admin download only |
| SSR HTML cache | `SSR_CACHE_DIR` (default `.ssr-cache`). Gitignored. Not a public asset |

## Docker volumes

Docker compose files mount a host directory for persistent assets:

```
/var/www/html/stretchshop/static:/app/public/assets/data
/var/www/html/stretchshop/resources/invoices:/app/resources/invoices
```

`PATH_INVOICES` is `/app/resources/invoices` in the compose env files. Monolith and mixed mount the host directory `/var/www/html/stretchshop/resources/invoices` on the API and on the container that writes invoices, so they share files. Micro mounts that host directory on `api` and `users`, and a separate named volume `invoices` on the `orders` service. Invoice write, email, and download run in `orders`, so the file is on that volume, not on the API host path. Mount the same host directory on `orders` when you want the PDFs on the host.

## Related pages

- [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup) — `ASSETS_PATH`, `ASSETS_URL`
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — `processUpload` method
- [How to start your e-shop](https://github.com/StretchShop/StretchShop/wiki/How-to-start-your-e-shop) — static files setup walkthrough
