# matu-alloy-deploy

Grafana Alloy sidecar that scrapes the Matu `bible-app` FastAPI service
on Railway and remote_writes to Grafana Cloud's hosted Prometheus
(G9 observability stack).

Deployed alongside `bible-app` in the same Railway project. See the
header comment in `config.alloy` for the required env vars and the
`docs/RUNBOOKS/OBSERVABILITY.md` runbook in the main repo for the full
bring-up sequence.

## Files

| File | Purpose |
|---|---|
| `Dockerfile` | Bakes `config.alloy` into the official `grafana/alloy:latest` image |
| `config.alloy` | Alloy pipeline: scrape bible-app `/metrics` → remote_write to Grafana Cloud |

## Why not the upstream template

`Shobhit-Nagpal/grafana-alloy-railway` was the starting point but missing:

- `scheme = "https"` — defaults to HTTP, which fails against Railway's public domain
- `bearer_token` — our `/metrics` is gated by `METRICS_SCRAPE_SECRET`
- Explicit `metrics_path` + `job` label — needed for dashboards
- 30s scrape interval (vs upstream 60s)

Fork-and-modify ended up the same effort as a fresh 30-line repo, with
the upside that the README owns the env-var contract.
