# Customer Memory Resource Limits

Limits observed as of 2026-03-26. Verify against current documentation for updates.

## Store Limits

| Resource | Limit | Notes |
|----------|-------|-------|
| Stores per account | 15 | Check docs for deletion support |
| Profiles per store | 10,000 | Soft limit; contact Twilio for increase |
| Trait groups per store | 50 | Permanent assignment |
| Traits per group | 95 | Cannot move between groups |
| displayName length | 32 chars | `^[a-zA-Z0-9-_]+$` |

## Profile Limits

| Resource | Limit | Notes |
|----------|-------|-------|
| Observations per profile | 500 | AI-reconciled (older observations merged) |
| Identifiers per type per profile | 100 | FIFO overflow when exceeded |
| Observations per batch | 10 | Via POST `/Observations` |
| Events per batch | 1,000 | Via POST `/Events` |
| Event properties per event | 10 | Key-value pairs |
| Bulk upsert profiles per request | 1,000 | Async processing |
| CSV import rows | 1,000,000 | Console only |

## Recall Limits

| Parameter | Range | Default |
|-----------|-------|---------|
| observationsLimit | 0-100 | 20 |
| summariesLimit | 0-100 | 5 |
| communicationsLimit | 0-100 | 0 |
| relevanceThreshold | 0-1 | None (return all) |

## Rate Limits

Observed behavior:
- Control Plane operations: Low throughput expected (configuration changes)
- Data Plane reads (GET, Recall): No observed throttling at moderate volumes
- Data Plane writes (POST profiles, observations): Async queue — no immediate throttling but processing delay increases under load

## Data Retention

| Item | Retention |
|------|-----------|
| All data (profiles, observations, traits) | 3 years |
| Profile deletion | Async, HTTP 202 — completion time not guaranteed |
| Observation extraction from conversations | After conversation close/inactive timeout |

## Naming Constraints

| Field | Constraint |
|-------|-----------|
| Store displayName | 32 chars, alphanumeric + hyphens + underscores |
| Trait names | camelCase convention (enforced by default Contact group) |
| Trait group displayName | No documented limit |
| Observation content | No documented max length |
| Event name | No documented max length |
