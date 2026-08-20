# How the status page works

The status page at **status.crii.me** monitors every service automatically.

## Monitoring

- A GitHub Action runs **every 10 minutes** (free — public repo)
- Each service URL is checked over HTTPS
- `2xx/3xx` → operational · `4xx` → degraded · `5xx`/timeout → outage
- Results are written to `status.json` and pushed back automatically

## What the page shows

- **Banner** — overall status (operational / degraded / outage)
- **Service cards** — one per service
- **Uptime bars** — last 24 hours, hour by hour
- **Incident history** — resolved and ongoing incidents

## Outages become GitHub issues

When a service goes down, the monitor **opens a GitHub issue** in the
[status repo](https://github.com/giocolieredev/status/issues). When the
service recovers, the same issue is **closed automatically**.

> Note: while GitHub is provisioning a new HTTPS certificate for a subdomain,
> the monitor still counts the site as online (it serves content) — the
> certificate resolves itself within a few hours.
