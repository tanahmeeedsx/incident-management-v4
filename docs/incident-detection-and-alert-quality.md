# Incident Detection and Alert Quality

## Detection design
Alert on user-visible symptoms and service-level objectives where possible, not every internal metric fluctuation.

## Quality checklist
- Every alert has an owner and action.
- Thresholds include an appropriate evaluation window.
- Severity matches customer impact and urgency.
- Runbook links describe safe first steps.
- Notifications route to an actively monitored channel.
- Duplicate alerts are grouped and correlated.

## Review
Track false positives, missed incidents, time to detect, and alert fatigue. Tune rules using incident evidence rather than simply raising thresholds.