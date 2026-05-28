# Customer Memory Data Modeling Guide

## Trait Group Taxonomy Design

Design your trait groups BEFORE creating them — groups and trait assignments are permanent.

### Recommended Structure

| Group | Purpose | Example Traits |
|-------|---------|----------------|
| Contact | Identity + communication | firstName, lastName, email, phone, city, country |
| Preferences | Customer choices | language, contactMethod, timezone, marketingOptIn |
| Account | Business relationship | tier, accountId, plan, signupDate, renewalDate |
| Behavior | Patterns from observations | preferredChannel, avgResponseTime, topicInterests |

### Design Rules

1. **Group by domain, not by source** — "Loyalty" not "CRM-imported-data"
2. **Use camelCase for trait names** — Matches the default Contact group convention
3. **Pre-register all traits** — Cannot add ad-hoc; API rejects unregistered names
4. **Use STRING for dates** — No DATE type; store ISO 8601 strings
5. **Use ARRAY for multi-value** — `{"dataType": "ARRAY", "items": {"dataType": "STRING"}}`
6. **Max 50 groups × 95 traits** — Plan within these limits

### Supported Data Types

| Type | JSON | Notes |
|------|------|-------|
| STRING | `"value"` | Most flexible; use for dates, enums, free text |
| INTEGER | `123` | Whole numbers only |
| BOOLEAN | `true/false` | Binary flags |
| ARRAY | `[...]` | Must specify `items.dataType` |

## Traits vs Observations: Decision Matrix

| Question | If YES → Traits | If YES → Observations |
|----------|----------------|----------------------|
| Is it structured with a known schema? | ✓ | |
| Is it free-text or contextual? | | ✓ |
| Does it change with each interaction? | | ✓ |
| Is it a stable fact (name, email, tier)? | ✓ | |
| Should it be searchable via Recall? | | ✓ |
| Is it needed for routing/segmentation? | ✓ | |
| Should AI reconcile contradictions? | | ✓ |
| Is it sourced from CRM/bulk import? | ✓ | |

### Rules of Thumb

- **Traits** = what you'd put in a CRM field (structured, queryable, overwritable)
- **Observations** = what you'd write in a case note (unstructured, contextual, AI-managed)
- **Events** = what you'd log in analytics (named actions with properties, append-only)

## Identity Resolution Configuration

### Default Setup (Automatic on Store Creation)

4 identifier types pre-configured: phone, email, chat, whatsapp. All use:
- `matchingAlgo: "exact"` (no fuzzy matching)
- `enforceUnique: true` (one profile per identifier value)
- `limit: 100` (max identifiers per profile per type)
- `overflowBehavior: "fifo"` (oldest dropped when limit hit)

### How Resolution Works

```
New profile/identifier arrives
    │
    ├── Matches 0 existing profiles → Create new profile
    ├── Matches 1 existing profile → Update that profile
    └── Matches 2+ existing profiles → Merge profiles
```

### Adding Custom Identifier Types

```json
PUT /ControlPlane/Stores/{storeId}/IdentityResolutionSettings
{
  "identifierConfigs": [
    // Keep existing 4...
    {"type": "phone", "matchingAlgo": "exact", "normalization": "phone", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "email", "matchingAlgo": "exact", "normalization": "email", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "chat", "matchingAlgo": "exact", "normalization": "trim", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "whatsapp", "matchingAlgo": "exact", "normalization": "trim", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    // Add new type
    {"type": "loyalty_id", "matchingAlgo": "exact", "normalization": "trim", "enforceUnique": true, "limit": 1, "overflowBehavior": "fifo"}
  ]
}
```

### idTypePromotion (Auto-Identifier from Traits)

When a trait has `idTypePromotion` configured, setting that trait on a profile automatically creates an identifier:

- Set `Contact.email = "jane@example.com"` → email identifier `jane@example.com` auto-created
- Set `Contact.phone = "+15551234567"` → phone identifier auto-created with E.164 normalization

The default Contact group has promotion for: phone, email, chat, whatsapp.

## Recall Strategy Selection

| Scenario | Config | Why |
|----------|--------|-----|
| Voice AI: low-latency context at call start | Omit `query`, `observationsLimit: 10`, `summariesLimit: 3` | Fast path (~37ms); get recent context without semantic overhead |
| Agent handoff: full customer history | `query: "customer history"`, `observationsLimit: 50`, `summariesLimit: 10` | Comprehensive but slower (800-10000ms) |
| Focused lookup: specific topic | `query: "billing disputes"`, `relevanceThreshold: 0.3` | Semantic search filtered by relevance |
| Conversation continuation | `conversationId: "conv_..."`, `communicationsLimit: 20` | Pull prior messages from same conversation |

### Latency Budget

- **Without query**: ~37ms (returns recent observations chronologically)
- **With query**: 800-10000ms (semantic search + TF-IDF ranking)
- **With conversationId + communications**: Adds variable overhead

For voice AI where first-response latency matters (<200ms budget for memory), always use the fast path (no query).
