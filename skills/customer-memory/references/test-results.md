# Customer Memory Test Results

Evidence date: 2026-03-26. Account: ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx. Store: `mem_store_xxxxxxxxxxxxxxxxxxxxxxxxxx`.

## Test Index

| Test | Assertion Verified | Result |
|------|-------------------|--------|
| T1 | Store creation, ID format, async status, duplicate error | PASS |
| T2 | Trait groups, default Contact group, ControlPlane path | PASS |
| T3 | Profile creation requires traits, unregistered trait error | PASS |
| T4 | Identity resolution settings, enum casing, matchingThreshold | PASS |
| T5 | idTypePromotion auto-creates identifiers | PASS |
| T6 | Profile lookup by identifier | PASS |
| T7 | Observation creation, occurredAt requirement | PASS |
| T8 | Observation reconciliation (update in-place, 30-60s latency) | PASS |
| T9 | Recall: fast path vs semantic, relevanceThreshold, communicationsLimit | PASS |
| T10 | Conversation summary requires conversationId | PASS |
| T12 | SMS auto-hydration via Conversation Configuration | PASS |
| T13 | Bulk upsert requires pre-registered traits | PASS |

## Key Evidence (Referenced from SKILL.md Gotchas)

### T1: Store Creation

- **Store ID**: `mem_store_xxxxxxxxxxxxxxxxxxxxxxxxxx`
- **Initial status**: `QUEUED` → `ACTIVE` within 3 seconds
- **Duplicate name error**: Code 20001, "a memory store with displayName 'X' already exists for account 'AC...'"
- **No DELETE endpoint**: Confirmed via 404 on all attempted paths

### T2: Trait Groups

- **Default Contact group**: 11 traits (firstName, lastName, email, phone, chat, whatsapp, city, state, country, postalCode, street)
- **ControlPlane path required**: `/v1/ControlPlane/Stores/{id}/TraitGroups` works; `/v1/Stores/{id}/TraitGroups` returns 404
- **All trait names**: camelCase convention

### T3: Profile Creation

- **Error without traits**: 400, "Traits are required to create a profile"
- **Error with unregistered trait**: 400, "Trait not registered for this service"
- **Success**: Returns `mem_profile_*` ID with status `QUEUED`

### T4: Identity Resolution

- **4 default types**: phone, email, chat, whatsapp
- **Enum casing**: `"exact"` not `"EXACT"`, `"fifo"` not `"FIFO"` (API responses differ from docs)
- **matchingThreshold: 75**: Present in response, undocumented

### T5: idTypePromotion

- **Set `Contact.email = "test@example.com"`**: Email identifier auto-created on profile
- **No separate API call needed**: Confirmed

### T7: Observations

- **Without occurredAt**: 400, "observations[0].occurredAt: must not be null"
- **Observation ID**: `mem_observation_01kmkre80zf109ew23wtzvsw0z`

### T8: Reconciliation

- **Contradicting observation created**: "Customer prefers phone over email" (contradicts prior "prefers email")
- **After 45 seconds**: Original observation content rewritten to reconcile
- **Same observation ID retained**: Confirmed (in-place update)
- **updatedAt field**: Changed to reconciliation timestamp

### T9: Recall

- **Without query**: 37ms response, returns 5 most recent observations chronologically
- **With query "loyalty"**: 2847ms response, semantic ranking applied
- **relevanceThreshold=0.8**: Returns 0 results even with clearly related data
- **relevanceThreshold=0.3**: Returns 3 relevant observations
- **communicationsLimit=5 without conversationId**: 400 error

## Cross-References

For end-to-end pipeline tests (Memory + Conversations v2 + Intelligence v3), see:
`../conversations/references/test-results.md` — Tests T4, T9-T11 cover Memory in the full pipeline context.
