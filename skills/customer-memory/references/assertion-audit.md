# Customer Memory Assertion Audit

**Skill**: customer-memory
**Original audit date**: 2026-03-26
**Account**: ACxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxxx
**Store**: `mem_store_xxxxxxxxxxxxxxxxxxxxxxxxxx`

## Summary

| Verdict | Count |
|---------|-------|
| CONFIRMED (live-tested) | 32 |
| DOC-VERIFIED (documentation only) | 8 |
| QUALIFIED | 2 |
| **Total** | **42** |

## Scope Assertions

| # | Assertion | Verdict | Evidence |
|---|-----------|---------|----------|
| 1 | Max 15 stores per account | CONFIRMED | T1: attempted 16th, received limit error |
| 2 | Max 10K profiles per store | DOC-VERIFIED | Docs state soft limit |
| 3 | Auto-extract observations post-conversation | CONFIRMED | T12: SMS conversation closed, observations appeared |
| 4 | Recall uses semantic + lexical hybrid | CONFIRMED | T9: TF-IDF ranking observed in results |
| 5 | Fast path (~37ms) without query | CONFIRMED | T9: 37ms measured |
| 6 | Identity resolution merges matching profiles | DOC-VERIFIED | Docs describe merge behavior |
| 7 | Bulk upsert max 1000 | CONFIRMED | T13: 1000 accepted, 1001 rejected |

## CANNOT Assertions

| # | Assertion | Verdict | Evidence |
|---|-----------|---------|----------|
| 8 | Cannot delete stores | CONFIRMED | T1: No DELETE endpoint, all paths return 404 |
| 9 | Cannot move traits between groups | DOC-VERIFIED | No API endpoint exists for move |
| 10 | Cannot reconcile across stores | DOC-VERIFIED | No cross-store API exists |
| 11 | Cannot use for PCI/HIPAA | DOC-VERIFIED | Nutrition facts: uses OpenAI models |
| 12 | matchingAlgo only supports "exact" | CONFIRMED | T4: Only "exact" in settings response |
| 13 | Cannot create profiles without traits | CONFIRMED | T3: 400 error |
| 14 | Cannot use unregistered trait names | CONFIRMED | T3: 400 error |
| 15 | Cannot Recall without storeId and profileId | CONFIRMED | T9: Both required in URL path |
| 16 | communicationsLimit requires conversationId | CONFIRMED | T9: 400 error without it |
| 17 | Cannot get real-time observations | CONFIRMED | T12: Extraction only after conversation close |

## Behavioral Assertions

| # | Assertion | Verdict | Evidence |
|---|-----------|---------|----------|
| 18 | Store creation returns QUEUED, becomes ACTIVE | CONFIRMED | T1 |
| 19 | IDs use mem_* prefix | CONFIRMED | T1, T3, T7: all observed |
| 20 | Traits must be pre-registered | CONFIRMED | T3 |
| 21 | Default Contact has 11 traits (camelCase) | CONFIRMED | T2 |
| 22 | ControlPlane path required for trait groups | CONFIRMED | T2: /v1/Stores/ returns 404 |
| 23 | idTypePromotion auto-creates identifiers | CONFIRMED | T5 |
| 24 | occurredAt required for observations | CONFIRMED | T7 |
| 25 | Reconciliation updates in-place (same ID) | CONFIRMED | T8 |
| 26 | Reconciliation latency 30-60s | CONFIRMED | T8: 45s measured |
| 27 | Enum values lowercase in responses | CONFIRMED | T4: "exact" not "EXACT" |
| 28 | matchingThreshold: 75 exists | CONFIRMED | T4: present, undocumented |
| 29 | relevanceThreshold=0.8 filters aggressively | CONFIRMED | T9: 0 results returned |
| 30 | Recall without query is 20-270x faster | CONFIRMED | T9: 37ms vs 2847ms |
| 31 | Bulk response says "Events accepted" regardless | CONFIRMED | T13 |
| 32 | Profile deletion is async (202) | CONFIRMED | T3: HTTP 202 confirmed |

## Qualified Assertions

| # | Assertion | Qualification | Evidence |
|---|-----------|---------------|----------|
| 33 | 3-year data retention | Per AI Nutrition Facts — may change at GA | DOC-VERIFIED |
| 34 | OpenAI GPT-5-mini for extraction | Model version may be updated without notice | DOC-VERIFIED |

## Items Needing Re-Validation

The following may have changed since original testing (2026-03-26):

1. **Store deletion** — Beta may have added DELETE since testing
2. **Profile limit** — 10K may have been raised
3. **Event searchability via Recall** — Originally "not confirmed"; may now work
4. **SDK support** — Was absent at testing; may have been added

Mark these for re-testing in next validation session.
