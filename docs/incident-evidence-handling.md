# Incident Evidence Handling

## Principles
Preserve evidence integrity, minimize access, and maintain a clear chain of custody.

## Procedure
1. Record incident ID, collector, timestamp, timezone, and source system.
2. Capture relevant logs, metrics, configuration versions, and command output using approved access.
3. Preserve original artifacts as read-only where possible; calculate checksums for exported files.
4. Store evidence in an access-controlled location with retention metadata.
5. Redact secrets and personal data from working copies before sharing broadly.

## Handoff
Document who accessed or transferred evidence and why. Do not modify originals or collect data outside the authorized incident scope.