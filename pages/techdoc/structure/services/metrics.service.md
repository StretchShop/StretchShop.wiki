[Home](https://github.com/StretchShop/StretchShop/wiki/Home) - 
[Structure](https://github.com/StretchShop/StretchShop/wiki/Structure) - 
[Services](https://github.com/StretchShop/StretchShop/wiki/Services)

# Metrics service

Lightweight Moleculer service for health checks and observability. It does not persist data to MongoDB.

## Health check action

`metrics.health` probes infrastructure dependencies and returns a status report.

### Public endpoint

The API gateway exposes this action at:

```
GET /health
```

### Response shape

```json
{
  "status": "ok",
  "timestamp": "2026-07-01T12:00:00.000Z",
  "uptime": 3600,
  "nodeID": "stretchshop-node-1",
  "namespace": "stretchshop",
  "checks": {
    "broker": "ok",
    "mongo": "ok",
    "transporter": "ok",
    "redis": "ok"
  }
}
```

| Field | Values | Meaning |
|-------|--------|---------|
| `status` | `ok`, `degraded`, `error` | Overall health |
| `checks.broker` | `ok`, `not started` | Moleculer broker state |
| `checks.mongo` | `ok`, `error` | MongoDB ping (when `MONGO_URI` set) |
| `checks.transporter` | `ok`, `error` | NATS connectivity (when `TRANSPORTER` set) |
| `checks.redis` | `ok`, `error` | Redis cacher (production microservices only) |

Any failed check sets `status` to `degraded`. Use this endpoint for load balancer health probes and uptime monitoring.

## Prometheus metrics

`moleculer.config.js` can start a Prometheus reporter:

```
http://127.0.0.1:3030/metrics
```

| Variable | Default / behavior |
|----------|-------------------|
| `METRICS_ENABLED` | `true` force on, `false` force off. If unset: **on** in production, **off** in `development` / `dockerdev` / `test` |
| `METRICS_HOST` | `127.0.0.1` — do not bind the public interface unless you intend to scrape it |
| `METRICS_PORT` | `3030` |

This exposes standard Moleculer process metrics (request counts, latency, etc.). Scraping should happen from localhost or a sidecar.

## Related pages

- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — infrastructure overview
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway routes including `/health`
- [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability) — when Redis and NATS checks apply
