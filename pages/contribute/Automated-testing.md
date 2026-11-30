[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Automated testing

StretchShop uses **Jest** for unit tests and **GitHub Actions** for CI. Automated tests complement the manual [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios) checklist.

How to add tests as a contributor: [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing).

## Running tests locally

Prerequisites: **Node.js 22.23+**, MongoDB reachable at `MONGO_URI` (CI uses `mongodb://127.0.0.1:27017/stretchshop_test`).

```bash
npm ci --ignore-scripts   # skip demo postinstall (same as CI)
npm run lint              # ESLint on services/ and modules/
npm test                  # Jest with coverage
```

`npm test` is `jest --coverage`. Coverage is collected from `services/**/*.js`, `mixins/**/*.js`, and `modules/**/*.js`. The run **fails** if global **statements** or **lines** are under **60%** (`jest.config.js`).

`test/setup/jest.setup.js` sets `NODE_ENV=test` and dummy `JWT_SECRET`, `COOKIES_KEY`, and Stripe keys when they are missing.

Do not commit the `coverage/` directory.

## Test layout

```
test/
├── setup/
│   ├── jest.setup.js    # env defaults for every spec
│   ├── broker.js        # createTestBroker()
│   └── seed.js
├── mocks/               # CJS stubs for ESM-only packages (jsdom, slug, cookie)
├── extensions/          # custom Jest matchers
└── unit/
    ├── mixins/          # Mixin unit tests
    └── services/        # Per-service tests (api, users, orders, stripe, …)
```

Tests use a lightweight Moleculer broker from `createTestBroker()` in `test/setup/broker.js`. Service tests import the real service module and call actions directly.

## Example: metrics health check

```javascript
const result = await broker.call("metrics.health");
expect(result.status).toBe("ok");
expect(result.checks.broker).toBe("ok");
```

## CI pipeline

GitHub Actions runs on push to `main`/`master` and on pull requests (`.github/workflows/ci.yml`):

| Step | Details |
|------|---------|
| Runtime | Node.js 22 |
| Database | MongoDB 7 service container |
| Install | `npm ci --ignore-scripts` |
| Lint | `npm run lint` |
| Test | `npm test` (coverage threshold enforced) |

Required environment variables in CI:

```
NODE_ENV=test
MONGO_URI=mongodb://127.0.0.1:27017/stretchshop_test
JWT_SECRET=test-jwt-secret
STRIPE_SECRET_KEY=sk_test_dummy
STRIPE_PUBLISHABLE_KEY=pk_test_dummy
STRIPE_WEBHOOK_ENDPOINT_SECRET=whsec_test_dummy
```

## Writing new tests

1. Create a spec file in `test/unit/services/` or `test/unit/mixins/` named `*.spec.js`.
2. Use `createTestBroker()` for Moleculer actions, or require modules and call methods for helpers.
3. Cover the behavior you changed so the 60% threshold stays green.
4. Run `npm test` locally before opening a pull request.

Frontend unit tests (Vitest, coverage on components and composables) live in the private [stretchshop-front-vue](https://github.com/StretchShop/stretchshop-front-vue) repository (buy access at [https://stretchshop.app/en/products](https://stretchshop.app/en/products)) and are **not** part of this backend CI job.

## Related pages

- [Contributing](https://github.com/StretchShop/StretchShop/wiki/Contributing)
- [How to train our StretchShop](https://github.com/StretchShop/StretchShop/wiki/How-to-train-our-StretchShop)
- [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios)
- [metrics.service](https://github.com/StretchShop/StretchShop/wiki/metrics.service)
