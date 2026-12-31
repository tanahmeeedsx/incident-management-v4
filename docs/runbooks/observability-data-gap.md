# Observability Data Gap Runbook

## When to use
Use when a dashboard shows missing or stale metrics/logs, an exporter disappears, or a service appears healthy but telemetry is absent.

## 1. Define the gap
Record the affected signal (metrics, logs, or traces), source service/host/container, dashboard panel, last known good timestamp, and whether the gap affects one target or many.

## 2. Metrics path
Check Prometheus target state and scrape errors. Confirm the target endpoint is reachable from the Prometheus runtime and that the configured scrape path/port matches the exporter. Inspect service discovery and recent configuration reloads.

Useful checks:
```bash
docker compose ps
docker compose logs --since=15m --tail=200 prometheus
docker compose logs --since=15m --tail=200 node-exporter
```
Use the actual service names in the deployment. Verify target health before changing scrape intervals or relabeling rules.

## 3. Logs path
Inspect the log collector/agent, its positions or checkpoint state, file permissions, container log paths, and Loki ingestion errors. Confirm timestamps and labels are consistent; avoid broad label changes that create high cardinality.

## 4. Common causes
- Exporter or collector stopped.
- Network/DNS or firewall path changed.
- Scrape path, port, or credentials changed.
- Disk pressure prevents log writes or ingestion.
- Retention or query time range hides older data.
- Clock skew or incorrect timestamps make data appear missing.

## 5. Recovery
Fix the smallest confirmed break in the telemetry path. Preserve agent and backend logs. Avoid deleting positions files, metric storage, or Loki data as a generic recovery step.

## 6. Verify
Confirm the target is healthy, fresh samples arrive, new logs are queryable, and dashboard timestamps advance. Compare the restored signal with host/application health to ensure telemetry is not merely reporting an empty result.

## Closure
Record the missing interval, affected signals, root cause, recovery action, data-loss limitations, and a preventive alert or test.
