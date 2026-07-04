[Home](https://github.com/StretchShop/StretchShop/wiki/Home)

# Automated testing

StretchShop uses Jest for unit tests and GitHub Actions for continuous integration. Automated tests complement the manual [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios) checklist.

## Running tests locally

Prerequisites: Node.js, MongoDB running at `MONGO_URI`.

```bash
npm install
npm test          # Jest with coverage
npm run lint      # ESLint on services/
```

## Test layout

```
test/
├── setup/
│   └── broker.js       # Test Moleculer broker factory
└── unit/
    ├── mixins/          # Mixin unit tests
    └── services/        # Per-service tests (users, metrics, orders, …)
```

Tests use a lightweight Moleculer broker created by `createTestBroker()` in `test/setup/broker.js`. Service tests import the real service module and call actions directly.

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
| Lint | `npm run lint` |
| Test | `npm test` |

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

1. Create a spec file in `test/unit/services/` or `test/unit/mixins/`.
2. Use `createTestBroker()` to spin up a broker with the service under test.
3. Call actions via `broker.call("service.action", params)`.
4. Run `npm test` to verify.

## Related pages

- [How to train our StretchShop](https://github.com/StretchShop/StretchShop/wiki/How-to-train-our-StretchShop) — ways to contribute
- [Test scenarios](https://github.com/StretchShop/StretchShop/wiki/Test-scenarios) — manual QA checklist
- [metrics.service](https://github.com/StretchShop/StretchShop/wiki/metrics.service) — health check tested in CI
