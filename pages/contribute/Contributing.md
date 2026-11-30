[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Contributing

This page is the wiki companion to **[CONTRIBUTING.md](https://github.com/StretchShop/StretchShop/blob/master/CONTRIBUTING.md)** in the backend repository. Prefer that file as the source of truth for commands; this page adds wiki links and how to edit these docs.

Please follow the [Code of Conduct](https://github.com/StretchShop/StretchShop/blob/master/CODE_OF_CONDUCT.md). Report vulnerabilities privately via [SECURITY.md](https://github.com/StretchShop/StretchShop/blob/master/SECURITY.md).

## Two repositories

| Repo | Role |
|------|------|
| [StretchShop](https://github.com/StretchShop/StretchShop) | Moleculer REST API, Docker, demo data, compiled SPA in `public/` |
| [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) | Vue 3 SPA source (Vite). **Private** — buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products). Production build is copied into the backend `public/app/` |

Backend PRs belong in StretchShop. UI changes belong in the frontend repo (after you have access).

## Local backend setup

Requires **Node.js 22.23+** and **MongoDB 7**.

```bash
git clone https://github.com/StretchShop/StretchShop.git
cd StretchShop
cp .env.example .env
npm install          # postinstall loads demo data
npm run dev          # http://localhost:3000
```

CI installs with `npm ci --ignore-scripts` so demo data is not loaded on GitHub Actions.

Generate production secrets with `openssl rand -hex 32` — never commit `.env`. See [Environment setup](https://github.com/StretchShop/StretchShop/wiki/Environment-setup).

## Tests

```bash
npm run lint
npm test             # Jest + coverage; fails under 60% statements/lines
```

Details: [Automated testing](https://github.com/StretchShop/StretchShop/wiki/Automated-testing). Manual flows: [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios).

## Pull requests

1. Discuss larger work in [issues](https://github.com/StretchShop/StretchShop/issues) first when you can.
2. Keep the diff focused. Match existing ESLint style (tabs, double quotes, semicolons).
3. Add or extend `test/unit/` specs when you change `services/`, `mixins/`, or `modules/`. Where each folder is for: [Code layout](https://github.com/StretchShop/StretchShop/wiki/Code-layout).
4. Do not include secrets, customer data, or exploit write-ups.

License of contributions is GPL-3.0.

## Editing this wiki

The wiki is a separate git remote (`git@github.com:StretchShop/StretchShop.wiki.git`). Clone it, edit the Markdown, and push to `master`.

Page files are grouped under `pages/` (quickstart, techdoc, contribute, philosophy). GitHub wiki URLs use the **file title**, not the folder — for example `pages/quickstart/Installation.md` is [Installation](https://github.com/StretchShop/StretchShop/wiki/Installation). Keep titles unique.

Update [_Sidebar.md](https://github.com/StretchShop/StretchShop/wiki/_Sidebar) when you add a page that should appear in the menu. Update [Home](https://github.com/StretchShop/StretchShop/wiki/Home) when the page is a primary entry.

## Related pages

- [How to train our StretchShop](https://github.com/StretchShop/StretchShop/wiki/How-to-train-our-StretchShop) — non-code ways to help
- [Automated testing](https://github.com/StretchShop/StretchShop/wiki/Automated-testing)
- [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios)
- [ToDo lists](https://github.com/StretchShop/StretchShop/wiki/ToDo-lists) — how work is tracked
- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture)
- [Security](https://github.com/StretchShop/StretchShop/wiki/Security)
