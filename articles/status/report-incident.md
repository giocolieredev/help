# How incidents are reported and closed

## Automatic incidents

The status monitor opens a GitHub issue when a service drops:

```
[OUTAGE] CDN is outage
```

- One issue per service (no spam while it stays down)
- Label `status-<slug>` groups issues by service
- When the service comes back, the issue is closed with a recovery comment

## Manual incidents

For planned maintenance or human-written notes, edit `status.json` in the
[status repo](https://github.com/giocolieredev/status) and add an entry to the
`incidents` array:

```json
{
  "id": "inc-2026-09-01-001",
  "title": "Scheduled maintenance",
  "status": "monitoring",
  "severity": "maintenance",
  "created": "2026-09-01T09:00:00Z",
  "services": ["cdn"],
  "updates": [
    {
      "time": "2026-09-01T09:00:00Z",
      "status": "monitoring",
      "message": "Planned maintenance on the CDN."
    }
  ]
}
```

Statuses: `investigating` → `identified` → `monitoring` → `resolved`.

## How to know when it's over

The banner flips back to **All Systems Operational** and the issue is closed —
usually within one monitoring cycle (≤ 10 minutes) of recovery.
