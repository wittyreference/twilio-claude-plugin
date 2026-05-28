# Customer Memory API Reference

**Base URL**: `https://memory.twilio.com/v1`
**Auth**: HTTP Basic (`AccountSid:AuthToken` or `ApiKey:Secret`)
**Content-Type**: `application/json` (all requests)
**ID Format**: `mem_store_*`, `mem_profile_*`, `mem_observation_*` (not Twilio SIDs)

## Control Plane Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/ControlPlane/Stores` | Create Memory Store |
| GET | `/ControlPlane/Stores` | List Stores |
| GET | `/ControlPlane/Stores/{storeId}` | Fetch Store |
| POST | `/ControlPlane/Stores/{storeId}` | Update Store |
| GET | `/ControlPlane/Stores/{storeId}/IdentityResolutionSettings` | Fetch ID Resolution |
| PUT | `/ControlPlane/Stores/{storeId}/IdentityResolutionSettings` | Update ID Resolution |
| POST | `/ControlPlane/Stores/{storeId}/TraitGroups` | Create Trait Group |
| GET | `/ControlPlane/Stores/{storeId}/TraitGroups` | List Trait Groups |
| GET | `/ControlPlane/Stores/{storeId}/TraitGroups/{groupId}` | Fetch Trait Group |
| POST | `/ControlPlane/Stores/{storeId}/TraitGroups/{groupId}` | Update Trait Group |
| DELETE | `/ControlPlane/Stores/{storeId}/TraitGroups/{groupId}` | Delete Trait Group |

## Data Plane Endpoints

| Method | Endpoint | Description |
|--------|----------|-------------|
| POST | `/Stores/{storeId}/Profiles` | Create Profile (async) |
| GET | `/Stores/{storeId}/Profiles` | List Profiles (`?idType=X&value=Y` for lookup) |
| GET | `/Stores/{storeId}/Profiles/{profileId}` | Fetch Profile with traits |
| PATCH | `/Stores/{storeId}/Profiles/{profileId}` | Update Profile Traits |
| DELETE | `/Stores/{storeId}/Profiles/{profileId}` | Delete Profile (async, 202) |
| PUT | `/Stores/{storeId}/Profiles/Bulk` | Bulk Upsert (max 1000, async) |
| POST | `/Stores/{storeId}/Profiles/{profileId}/Identifiers` | Create Identifier |
| GET | `/Stores/{storeId}/Profiles/{profileId}/Identifiers` | List Identifiers |
| DELETE | `/Stores/{storeId}/Profiles/{profileId}/Identifiers/{id}` | Delete Identifier |
| POST | `/Stores/{storeId}/Profiles/{profileId}/Observations` | Create Observations (batch, async) |
| GET | `/Stores/{storeId}/Profiles/{profileId}/Observations` | List Observations |
| GET | `/Stores/{storeId}/Profiles/{profileId}/Observations/{id}` | Fetch Observation |
| DELETE | `/Stores/{storeId}/Profiles/{profileId}/Observations/{id}` | Delete Observation |
| POST | `/Stores/{storeId}/Profiles/{profileId}/ConversationSummaries` | Create Summary |
| GET | `/Stores/{storeId}/Profiles/{profileId}/ConversationSummaries` | List Summaries |
| POST | `/Stores/{storeId}/Profiles/{profileId}/Events` | Create Events (batch) |
| POST | `/Stores/{storeId}/Profiles/{profileId}/Recall` | Semantic + Lexical search |

## Key Request/Response Shapes

### Create Store

```json
// Request
POST /ControlPlane/Stores
{
  "displayName": "my-store",  // max 32 chars, ^[a-zA-Z0-9-_]+$
  "description": "Production memory store"
}

// Response (201)
{
  "id": "mem_store_xxxxxxxxxxxxxxxxxxxxxxxxxx",
  "displayName": "my-store",
  "description": "Production memory store",
  "status": "QUEUED",  // becomes ACTIVE within seconds
  "dateCreated": "2026-03-26T10:00:00Z"
}
```

### Create Profile

```json
// Request
POST /Stores/{storeId}/Profiles
{
  "traits": {
    "Contact": {"firstName": "Jane", "email": "jane@example.com"},
    "Loyalty": {"tier": "Gold", "points": 1500}
  }
}

// Response (202 — async)
{
  "id": "mem_profile_01kmkrcxxgf9kahsweqs451kc0",
  "status": "QUEUED"
}
```

### Create Observations

```json
// Request
POST /Stores/{storeId}/Profiles/{profileId}/Observations
{
  "observations": [
    {
      "content": "Prefers email over phone calls",
      "source": "crm-import",
      "occurredAt": "2026-03-25T10:00:00Z"  // REQUIRED despite docs
    }
  ]
}

// Response (202 — async)
{ "status": "QUEUED" }
```

### Recall

```json
// Request
POST /Stores/{storeId}/Profiles/{profileId}/Recall
{
  "query": "loyalty preferences",       // Optional — omit for fast path (~37ms)
  "conversationId": "conv_conversation_...",  // Required if communicationsLimit > 0
  "observationsLimit": 20,              // 0-100, default 20
  "summariesLimit": 5,                  // 0-100, default 5
  "communicationsLimit": 0,             // 0-100, default 0
  "relevanceThreshold": 0.3,           // 0-1, optional
  "beginDate": "2026-01-01T00:00:00Z", // Optional
  "endDate": "2026-03-26T00:00:00Z"    // Optional
}

// Response
{
  "observations": [
    { "id": "mem_observation_...", "content": "Prefers email", "score": 0.85 }
  ],
  "summaries": [
    { "id": "...", "content": "Customer has been a Gold member since 2024...", "score": 0.72 }
  ],
  "communications": []
}
```

### Create Trait Group

```json
// Request
POST /ControlPlane/Stores/{storeId}/TraitGroups
{
  "displayName": "Loyalty",
  "description": "Customer loyalty program data",
  "traits": {
    "tier": {"dataType": "STRING", "description": "Gold/Silver/Bronze"},
    "points": {"dataType": "INTEGER", "description": "Accumulated points"},
    "memberSince": {"dataType": "STRING", "description": "ISO date"},
    "tags": {"dataType": "ARRAY", "items": {"dataType": "STRING"}}
  }
}
```

### Identity Resolution Settings

```json
// GET /ControlPlane/Stores/{storeId}/IdentityResolutionSettings
{
  "identifierConfigs": [
    {"type": "phone", "matchingAlgo": "exact", "normalization": "phone", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "email", "matchingAlgo": "exact", "normalization": "email", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "chat", "matchingAlgo": "exact", "normalization": "trim", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"},
    {"type": "whatsapp", "matchingAlgo": "exact", "normalization": "trim", "enforceUnique": true, "limit": 100, "overflowBehavior": "fifo"}
  ],
  "matchingThreshold": 75
}
```

## MCP Tool Mapping

| API Operation | MCP Tool Name |
|---------------|---------------|
| Create Store | `create_memory_store` |
| List Stores | `list_memory_stores` |
| Get Store | `get_memory_store` |
| Create Trait Group | `create_trait_group` |
| List Trait Groups | `list_trait_groups` |
| Get Trait Group | `get_trait_group` |
| Delete Trait Group | `delete_trait_group` |
| Create Profile | `create_memory_profile` |
| Resolve Profile (by identifier) | `resolve_memory_profile` |
| List Profiles | `list_memory_profiles` |
| Get Profile | `get_memory_profile` |
| Delete Profile | `delete_memory_profile` |
| Update Traits | `update_profile_traits` |
| Create Observations | `create_observations` |
| List Observations | `list_observations` |
| Recall | `recall_memories` |
| Get ID Resolution | `get_identity_resolution_settings` |
| Update ID Resolution | `update_identity_resolution_settings` |

## Error Codes

| Code | Status | Meaning |
|------|--------|---------|
| 20001 | 400 | Validation error (missing field, duplicate name, unregistered trait) |
| 20404 | 404 | Resource not found (wrong path or invalid ID) |
| 20422 | 422 | Wrong content type (form-encoded instead of JSON) |

## Pagination

Token-based only. No page numbers.

```
GET /Stores/{storeId}/Profiles?PageSize=50
→ Response includes meta.nextToken
GET /Stores/{storeId}/Profiles?PageSize=50&PageToken={nextToken}
```
