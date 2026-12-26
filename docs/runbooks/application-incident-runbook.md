# Application Incident Response Runbook

## 1. Purpose
This runbook provides a structured procedure for identifying, investigating, and responding to common application incidents.

## 2. Incident: Application Is Unavailable

**Symptoms**
- Application endpoint returns HTTP 5xx errors.
- Application is unreachable.
- Prometheus shows increased error rates.

**Investigation Steps**
1. Check application container status:
   ```bash
   docker ps -a
   ```
2. Inspect application logs:
   ```bash
   docker logs --tail 100 [container_name]
   ```
3. Check service resource usage:
   ```bash
   docker stats --no-stream
   ```
4. Verify application health endpoint:
   ```bash
   curl -I http://localhost:[PORT]
   ```
5. Review Prometheus metrics and Grafana dashboards.

**Recovery Steps**
1. Identify the root cause before restarting services.
2. Apply the appropriate fix.
3. Restart the affected service only if necessary:
   ```bash
   docker restart [container_name]
   ```
4. Verify application availability and health.

## 3. Incident: High CPU or Memory Usage

**Investigation Steps**
1. Check system resource usage:
   ```bash
   top
   free -h
   df -h
   ```
2. Identify resource-intensive containers:
   ```bash
   docker stats
   ```
3. Review application logs and monitoring dashboards.

**Recovery Steps**
1. Identify the resource-consuming process or container.
2. Investigate abnormal workloads or memory leaks.
3. Apply corrective action.
4. Verify resource utilization returns to normal.

## 4. Post-Incident Checklist
- [ ] Confirm service availability.
- [ ] Verify application health endpoint.
- [ ] Check logs for recurring errors.
- [ ] Review monitoring metrics.
- [ ] Document root cause and corrective actions.

## 5. Important Notes
- Avoid restarting services without investigating the issue.
- Never expose credentials, secrets, or sensitive logs.
- Record incident findings and recovery actions.
