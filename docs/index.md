# Veeam Licenses Exporter

A **Veeam Backup Enterprise Manager** license exporter for the Prometheus/Grafana
stack. It polls the Enterprise Manager `/api/licensing` resource for one or more
Enterprise Managers and normalizes capacity/usage/expiration data into the shared `license_` Prometheus schema,
exposed via **both** a Prometheus `/metrics` endpoint and an OTLP metric push, fed from a
single shared snapshot.

!!! important "Requires Veeam Backup Enterprise Manager (:9398)"
    License data is read exclusively from the Enterprise Manager REST API (`:9398/api`).
    A standalone Veeam Backup & Replication server (`:9419`) has **no** license REST
    endpoint: Enterprise Manager must be installed and reachable.

Part of the `licenses_exporter` family, built on
[`licenses-exporter-core`](https://github.com/fjacquet/licenses-exporter-core); see
[ADR-0001](adr/0001-consume-core-resty-em.md).

## Metrics

One `license_` prefix is shared across the family; vendors are distinguished by labels:
`license_seats_total`, `license_seats_used`, `license_expiration_timestamp_seconds`,
`license_up`, `license_collector_last_success_timestamp_seconds`,
`license_scrape_duration_seconds` and `license_build_info`.

Raw facts only: unlimited or perpetual entitlements omit the sample rather than emit a
`0`/`9999` sentinel, and expiry or compliance verdicts are derived in PromQL. See the
[Metrics Reference](metrics.md) for details.

## Quick start

```bash
make cli
./bin/veeam_licenses_exporter --config config.yaml
# metrics: http://localhost:9107/metrics   health: http://localhost:9107/health
# probes:  http://localhost:9107/livez     http://localhost:9107/readyz
```

`--once --debug` runs a single collection cycle and dumps every sample instead of serving.

The collector is toggled in `config.yaml` (`veeam.enabled`). Secrets are `${ENV}`
placeholders inside `config.yaml` (or `passwordFile` for file-based secrets).

## Required permissions

The collector authenticates against Enterprise Manager's session API, calls
`GET /api/licensing`, then logs out, once per collection cycle. Grant the service account
the least-privileged Enterprise Manager role that can authenticate and read the licensing
resource. No restore, backup-management or configuration privileges are required.

## Demo stack

```bash
docker compose up
```

Brings up the exporter (`:9107`), Prometheus and Grafana, auto-provisioned. See
[Deployment › Docker](deployment/docker.md) and [Dashboards](dashboards.md).
