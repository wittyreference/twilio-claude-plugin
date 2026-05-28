---
name: "conversational-intelligence"
description: "Twilio development skill: conversational-intelligence"
---

---
name: conversational-intelligence
description: Twilio Conversational Intelligence v3 development guide. Use when building real-time or post-call conversation analysis with Language Operators, creating custom operators, or choosing between Intelligence v2 and v3. Do NOT use for recording-based transcription (use Voice Intelligence v2 via /recordings skill).
allowed-tools: mcp__twilio__*, Read, Grep, Glob
---

# Twilio Conversational Intelligence v3

Real-time and post-conversation GenAI analysis engine. Processes conversations captured by Conversations Orchestrator (v2) using Language Operators — Twilio-authored or custom. Produces structured results (sentiment, summaries, classifications, extractions) delivered via webhook or queryable via API.

**Generally available** — HTTP-only (no SDK). Requires Conversations Orchestrator for conversation capture. AI model: OpenAI GPT-4o.

Evidence: Claims sourced from live testing (2026-03-26). MCP tool implementations verified in `intelligence-v3.ts` of the Twilio MCP server.

## Scope

### CAN

- Run Language Operators per-message (COMMUNICATION trigger) for real-time analysis (~4s latency)
- Run Language Operators post-conversation (CONVERSATION_END trigger) for full-context analysis
- Run Language Operators on inactivity (CONVERSATION_INACTIVE trigger)
- Use 4 Twilio-authored operators: Sentiment, Summary, Next Best Response, Script Adherence
- Create custom Language Operators with free-form prompts and structured output (TEXT, JSON, CLASSIFICATION, EXTRACTION)
- Deliver results via webhook (POST) with full execution context
- Query results via REST API (filter by configuration or conversation)
- Link up to 5 Intelligence Configurations per Conversation Configuration
- Define up to 5 rules per configuration, each with up to 5 operators and 2 webhook actions
- Use Enterprise Knowledge context (knowledge bases) in operator rules
- Access Intelligence-processed conversations read-only via v3 Conversations endpoint

### CANNOT

1. **No standalone operation** — Requires Conversations Orchestrator (v2) for conversation capture. Cannot feed raw messages, recordings, or external data into v3. [Live-tested: T9 in conversations test-results]
2. **No recording ingestion** — v3 processes real-time communications from Conversations, not recording files. For recording-based analysis, use Voice Intelligence v2.
3. **No per-message sentiment** — Sentiment is conversation-level, accumulating across all messages. `+positive` `+negative` = `mixed`, not separate per-message scores. [Live-tested]
4. **No Customer Memory context in operators (beta)** — `context.customer_memory.enabled` field exists in rules but is non-functional. Enterprise Knowledge context works. [conversations skill CANNOT #4]
5. **No SDK support** — All operations require raw HTTP with `Content-Type: application/json` and Basic auth.
6. **No operator parameter templating at runtime** — Parameters are set at configuration time, not per-invocation.
7. **Never PUT to update operators** — PUT creates an inactive version with no activation API. The operator silently stops producing results. Delete + POST to recreate. [conversations-invariants.md]
8. **Cross-config result pollution** — `intelligenceConfiguration` query parameter does server-side filtering, but built-in Twilio operators from OTHER configs still appear. Filter by specific `operator.id` in code. [conversations-invariants.md]

## Quick Decision

| Need | Use | Why |
|------|-----|-----|
| Real-time conversation analysis (per-message) | **Intelligence v3 + COMMUNICATION trigger** | ~4s latency, webhook delivery |
| Post-call summary and QA | **Intelligence v3 + CONVERSATION_END trigger** | Full conversation context |
| Recording transcription + operators | **Voice Intelligence v2** | v3 cannot ingest recordings |
| Simple call recording without analysis | **Recording API** | No Intelligence needed |
| Sentiment during a live call | **Intelligence v3** | But note: conversation-level only, not per-message |
| Custom scoring with structured output | **Custom operator (JSON output format)** | Define schema, get typed results |

## Decision Frameworks

### Voice Intelligence v2 vs Conversational Intelligence v3

| Criterion | v2 (Voice Intelligence) | v3 (Conversational Intelligence) |
|-----------|------------------------|----------------------------------|
| Input source | Recordings (via `source_sid`) | Live conversations (via Conversations Orchestrator) |
| Analysis timing | Post-call only (after recording complete) | Real-time (per-message) + post-conversation |
| Channels | Voice only (recordings) | All 6 (SMS, Voice, WhatsApp, RCS, Chat, Email) |
| API style | Twilio SDK (`client.intelligence.v2`) | Raw HTTP (no SDK) |
| ID format | Traditional SIDs (`GT...`, `GA...`) | `intelligence_configuration_*`, `intelligence_operator_*` |
| Operator execution | Auto-runs on all transcripts per service | Configurable per-rule with triggers |
| Status | GA (Generally Available) | GA (Generally Available) |
| Setup complexity | Low (one service, attach to recording) | Higher (requires Conv Orchestrator + Memory Store) |
| Best for | Post-call QA, recording archives | Real-time agent assist, omnichannel analytics |

**Migration path**: v2 and v3 coexist independently. v3 does NOT replace v2 — they serve different input sources. Use v2 for recordings, v3 for live conversations.

### Real-Time vs Post-Conversation Triggers

| Criterion | COMMUNICATION | CONVERSATION_END | CONVERSATION_INACTIVE |
|-----------|--------------|------------------|----------------------|
| Fires when | Each message (configurable count threshold) | Conversation explicitly closed | No activity for timeout period |
| Context available | Messages up to trigger point | Full conversation | Messages up to inactivity |
| Latency | ~4s from message to webhook | Depends on close event | Depends on timeout config |
| Use case | Live agent assist, real-time scoring | Post-call summary, QA | Abandoned conversation analysis |
| Count parameter | `{"count": N}` — fire every N messages | N/A | N/A |

### Custom Operators: Output Format Selection

| Format | JSON Shape | Best For |
|--------|-----------|----------|
| TEXT | `{"result": "free text string"}` | Summaries, explanations, agent responses |
| JSON | `{"result": {custom schema}}` | Structured extraction, scoring, multi-field analysis |
| CLASSIFICATION | `{"result": {"label": "category"}}` | Intent detection, sentiment override, routing |
| EXTRACTION | `{"result": {"entities": [...]}}` | Named entity extraction, key-value pairs |

## Creating Custom Operators

```javascript
// Create a custom operator
const response = await fetch('https://intelligence.twilio.com/v3/ControlPlane/Operators', {
  method: 'POST',
  headers: {
    'Authorization': `Basic ${btoa(`${accountSid}:${authToken}`)}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    displayName: 'intent-classifier',
    description: 'Classifies customer intent from conversation',
    prompt: 'Analyze the conversation and classify the customer intent. Categories: billing, technical_support, sales, general_inquiry, complaint.',
    outputFormat: 'CLASSIFICATION',
    parameters: {}  // Optional: define {{parameters.X}} placeholders
  }),
});
// Returns: intelligence_operator_* ID
```

## Creating Intelligence Configurations

```javascript
// Create a configuration with rules
const config = await fetch('https://intelligence.twilio.com/v3/ControlPlane/Configurations', {
  method: 'POST',
  headers: {
    'Authorization': `Basic ${btoa(`${accountSid}:${authToken}`)}`,
    'Content-Type': 'application/json',
  },
  body: JSON.stringify({
    displayName: 'my-analytics',  // No spaces! ^[a-zA-Z0-9-_]+$
    description: 'Real-time conversation analytics',
    rules: [{
      displayName: 'real-time-sentiment',
      operators: [{ id: 'intelligence_operator_01kcrvw16kfa88qvgrfmr7y151' }],  // Twilio Sentiment
      triggers: [{ on: 'COMMUNICATION', parameters: { count: 1 } }],
      actions: [{ type: 'WEBHOOK', method: 'POST', url: 'https://your-server.com/intel-results' }],
      context: {
        customer_memory: { enabled: false },  // Non-functional in beta
        knowledge: { bases: [] }
      }
    }]
  }),
});
// Returns: intelligence_configuration_* ID
```

**Then link to Conversation Configuration** (PUT replaces entire resource):
```javascript
await fetch(`https://conversations.twilio.com/v2/ControlPlane/Configurations/${convConfigId}`, {
  method: 'PUT',
  headers: { 'Authorization': `Basic ${auth}`, 'Content-Type': 'application/json' },
  body: JSON.stringify({
    // Must include ALL existing fields (PUT = full replace)
    displayName: existingConfig.displayName,
    memoryStoreId: existingConfig.memoryStoreId,
    intelligenceConfigurationIds: ['intelligence_configuration_...'],  // Add here
    // ... all other fields
  }),
});
```

## Consuming Results

### Webhook Handler

```javascript
// POST handler for Intelligence webhook
app.post('/intel-results', (req, res) => {
  const { conversationId, operatorResults, intelligenceConfiguration } = req.body;

  for (const result of operatorResults) {
    // Filter out cross-config pollution (gotcha #8)
    if (result.operator.id === 'intelligence_operator_01kcrvw16kfa88qvgrfmr7y151'
        && result.executionDetails.trigger.on === 'COMMUNICATION') {
      // This is OUR Sentiment result from OUR config
      console.log(`Sentiment: ${JSON.stringify(result.result)}`);
    }
  }

  res.sendStatus(200);
});
```

### Querying Results via API

```javascript
// List results for a specific conversation
const results = await fetch(
  `https://intelligence.twilio.com/v3/OperatorResults?conversationId=${convId}`,
  { headers: { 'Authorization': `Basic ${auth}` } }
);
```

## Gotchas

### Configuration

1. **displayName must be alphanumeric + hyphens/underscores only**: No spaces. Regex: `^(?![Dd][Ee][Ff][Aa][Uu][Ll][Tt])[a-zA-Z0-9-_]+$`. "default" is reserved. Conversation v2 displayName allows spaces — this is an inconsistency. [Live-tested: T7 in conversations test-results]
2. **PUT replaces ALL rules in configuration**: Adding a rule requires sending all existing rules plus the new one. Omitting existing rules deletes them silently.
3. **Max 5 rules per configuration**: API rejects additional rules.
4. **Max 5 operators per rule, max 2 actions per rule**: Hard limits.
5. **Max 5 Intelligence Configurations per Conversation Configuration**: At the linkage level.

### Operators

6. **Never PUT to update operators**: Creates inactive version. Delete + POST to recreate. [conversations-invariants.md]
7. **Twilio-authored operators return `prompt: null`**: Cannot see their implementation. Only custom operators expose the prompt.
8. **Cannot delete Twilio-authored operators**: Returns 404, not 403.
9. **Twilio-authored operator IDs**: Sentiment `01kcrvw16kfa88qvgrfmr7y151`, Summary `01kcv35pnkeysaf6z6cqtbpegn`, Script Adherence `01kf34tcyefpyb1t4m0nbd8rxg`, Next Best Response `01kea27sy7ffsafmtsfp17nzx4`.

### Results & Webhooks

10. **Cross-config result pollution**: Built-in Sentiment from OTHER configs appears in your results. Filter by `intelligenceConfiguration.id` or specific `operator.id`. The most common pollutant is a Sentiment result with `inputCharacters: 0` and result always "neutral". [conversations-invariants.md]
11. **~4s end-to-end latency for COMMUNICATION trigger**: SMS sent → operator result webhook received. Acceptable for async agent assist, tight for real-time UX.
12. **Webhook payload includes full execution context**: `participants[].profileId`, `communications.first/last`, channel types. Useful for routing results to the right customer profile.
13. **Customer Memory context non-functional**: `context.customer_memory.enabled: true` is accepted but memory data is not injected into operator execution. Enterprise Knowledge (`context.knowledge.bases`) works.

### Integration

14. **Cannot operate without Conversations Orchestrator**: Intelligence v3 has no independent ingestion path. A conversation must exist via Conv v2 for analysis to run.
15. **Dual capture rules produce duplicate results**: If a Conversation Configuration captures both directions (FROM→TO and TO→FROM) as separate communications, operators fire twice per message exchange. Expected behavior, not a bug.
16. **OperatorResults omit displayName post-GA**: `/v3/OperatorResults` returns `operator: { id, parameters, version }` without `name` or `displayName`. Must resolve via `/v3/ControlPlane/Operators` and join by ID. Dashboard code must maintain an ID→displayName map. [Live-tested: 2026-05-18]
17. **TAC SDK CintelParticipantSchema rejects null profileId**: CI v3 webhooks send `profileId: null` for participants without Memory profiles (synthetic callers, uncaptured numbers). Zod schema `z.string().optional()` rejects null — needs `.nullable().optional()`. Error: "No memory store ID in event" is a downstream symptom. [Live-tested: twilio-agent-connect dist line 656]

## MCP Tools

14 tools available via `mcp__twilio__*`:

| Operation | Tool |
|-----------|------|
| Create Configuration | `create_intelligence_v3_configuration` |
| List Configurations | `list_intelligence_v3_configurations` |
| Get Configuration | `get_intelligence_v3_configuration` |
| Update Configuration | `update_intelligence_v3_configuration` |
| Delete Configuration | `delete_intelligence_v3_configuration` |
| List Operators | `list_intelligence_v3_operators` |
| Get Operator | `get_intelligence_v3_operator` |
| Create Custom Operator | `create_intelligence_v3_operator` |
| Update Operator | `update_intelligence_v3_operator` |
| Delete Operator | `delete_intelligence_v3_operator` |
| List Results | `list_intelligence_v3_operator_results` |
| Get Result | `get_intelligence_v3_operator_result` |
| List Conversations | `list_intelligence_v3_conversations` |
| Get Conversation | `get_intelligence_v3_conversation` |

## Data Processing & Sub-Processors

**Custom operators may use OpenAI.** CLASSIFICATION and EXTRACTION Language Operators route transcript data to OpenAI for processing. Built-in operators (sentiment, summarization) use Twilio's own models and do not involve external sub-processors.

**Data flow.** Call audio → Twilio transcription → Operator processing (may route to OpenAI for custom operators) → Results stored in Twilio's region. Document this sub-processor chain in your Data Processing Agreement (DPA).

**Data residency.** Transcripts and operator results are stored in the Twilio region where the account is configured.

## Related Resources

- Conversations skill ([Twilio Conversations documentation](https://www.twilio.com/docs/conversations)) — Full pipeline setup with all three products
- Customer Memory skill (`/customer-memory`) — Profile context for operators
- ConversationRelay skill (`/conversationrelay`) — Voice AI that feeds conversations
- Recordings skill (`/recordings`) — For v2 Intelligence (recording-based)
- API surface reference (`../conversations/references/api-surface.md`) — Full endpoint catalog
- Conversations invariants (`/conversations-v2` and `/conversational-intelligence` skills) — Cross-product gotchas

## Reference Files

| Topic | File | When to read |
|-------|------|-------------|
| Full API surface | `../conversations/references/api-surface.md` | Making any v3 API call (shared reference) |
| Webhook payload shapes | `../conversations/references/api-surface.md` §Intelligence v3 | Parsing webhook results |
| Test evidence | `../conversations/references/test-results.md` | Verifying behavioral claims with SIDs (T7-T12) |
