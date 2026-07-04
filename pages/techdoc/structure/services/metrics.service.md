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

In addition to the health action, `moleculer.config.js` enables a Prometheus reporter:

```
http://localhost:3030/metrics
```

This exposes standard Moleculer process metrics (request counts, latency, etc.).

## Related pages

- [Architecture](https://github.com/StretchShop/StretchShop/wiki/Architecture) — infrastructure overview
- [api.service](https://github.com/StretchShop/StretchShop/wiki/api.service) — gateway routes including `/health`
- [Scalability](https://github.com/StretchShop/StretchShop/wiki/Scalability) — when Redis and NATS checks apply
