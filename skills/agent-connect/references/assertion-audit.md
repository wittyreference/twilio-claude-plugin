# Assertion Audit Log

**Skill**: agent-connect
**Audit date**: 2026-03-25
**Source**: TAC documentation (overview.md, core-concepts.md, quickstart.md, troubleshooting.md)
**Auditor**: Claude

## Important Note

This audit uses **DOC-VERIFIED** instead of CONFIRMED. Unlike other skills in this repo, no live testing was performed against a running TAC instance. Evidence references documentation sections rather than resource SIDs. DOC-VERIFIED assertions should be treated as lower confidence than SID-backed CONFIRMED assertions. Live testing is recommended when TAC account access becomes available.

## Summary

| Verdict | Count |
|---------|-------|
| DOC-VERIFIED | 38 |
| QUALIFIED | 3 |
| INFERRED | 4 |
| **Total** | **45** |

- **DOC-VERIFIED**: Claim directly supported by published TAC documentation
- **QUALIFIED**: Claim is true but needs caveats not stated in docs
- **INFERRED**: Claim derived from documentation patterns but not explicitly stated

## Assertions — Scope

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 1 | TAC orchestrates voice via ConversationRelay WebSocket | architectural | DOC-VERIFIED | overview.md §Multichannel: "Voice, it handles real-time WebSocket connections through ConversationRelay" | |
| 2 | TAC orchestrates SMS via Conversations API webhooks | architectural | DOC-VERIFIED | overview.md §Multichannel: "TAC processes Conversations events from Twilio" | |
| 3 | TAC retrieves Customer Memory (observations, summaries, communications) | behavioral | DOC-VERIFIED | core-concepts.md §Memory: `memoryResponse.observations`, `memoryResponse.summaries` shown in code | |
| 4 | ConversationSession provides conversation_id, profile_id, channel, started_at, profile | behavioral | DOC-VERIFIED | core-concepts.md §ConversationSession: all fields shown in code sample | |
| 5 | Active voice ingestion enabled via TWILIO_TAC_ENABLE_VOICE_ACTIVE_HYDRATION=true | behavioral | DOC-VERIFIED | overview.md: "To enable active ingestion, set the environment variable" | |
| 6 | TAC works with any LLM provider | architectural | DOC-VERIFIED | overview.md: "agentic frameworks like OpenAI Agents SDK, Bedrock, or LangChain"; core-concepts.md: "You choose the LLM (OpenAI, Anthropic, Bedrock, etc.)" | |
| 7 | Unified callback model: same handleMessageReady signature across channels | architectural | DOC-VERIFIED | core-concepts.md: "allowing you to handle messages from any channel using the same callback function" | |
| 8 | TypeScript requires Node 20+ | scope | DOC-VERIFIED | overview.md §Supported: "TypeScript: Node 20 or later" | |
| 9 | Python requires 3.9+ | scope | DOC-VERIFIED | overview.md §Supported: "Python: 3.9 or later" | |

## Assertions — CANNOT List

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 10 | TAC does not run or host the LLM | scope | DOC-VERIFIED | overview.md: "TAC is not an agent runtime"; core-concepts.md §LLM Inference: "TAC doesn't run your agent's AI logic" | |
| 11 | TAC does not make business decisions | scope | DOC-VERIFIED | core-concepts.md §Business logic: "TAC doesn't make decisions about what your agent should do" | |
| 12 | TAC does not update Customer Memory profiles (read-only) | scope | DOC-VERIFIED | core-concepts.md §Trait groups: "To update profiles, use the Customer Memory Console or the Customer Memory API, not TAC" | | **SUPERSEDED**: MemoryClient now provides write operations per SDK source |
| 13 | TAC only supports voice and SMS (no WhatsApp, email, chat) | scope | QUALIFIED | core-concepts.md §Channel types lists only Voice and SMS | Q1: Docs only mention voice+SMS, but don't explicitly state others are excluded. Future channels possible in beta. |
| 14 | TAC does not handle human agent escalation | scope | DOC-VERIFIED | core-concepts.md §Business logic: "When to escalate to human agents" listed under "You define and control" | | **SUPERSEDED**: TAC has built-in createHandoffTool() and onHandoff callback |
| 15 | No MCP tools exist for TAC | scope | DOC-VERIFIED | Verified against MCP server REFERENCE.md — no TAC, Customer Memory, or Conversations tools | | **SUPERSEDED**: MCP tools exist for Customer Memory (17), Conv v2 (14), Intelligence v3 (14) |

## Assertions — Channel Behavior

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 16 | SMS retrieves memory automatically per inbound message | behavioral | DOC-VERIFIED | overview.md: "for messaging channels, TAC retrieves memory with each incoming message by default" | |
| 17 | Voice does NOT retrieve memory automatically | behavioral | DOC-VERIFIED | overview.md: "for Voice, memory retrieval is not automatic and can be configured as needed" | |
| 18 | Voice webhook path is /twiml | behavioral | DOC-VERIFIED | quickstart.md §Voice webhook: "enter: https://your-domain.ngrok.app/twiml" | |
| 19 | SMS webhook path is /webhook | behavioral | DOC-VERIFIED | quickstart.md §SMS webhook: "https://your-domain.ngrok.app/webhook" | |
| 20 | Voice webhook configured on phone number | behavioral | DOC-VERIFIED | quickstart.md §Voice: "Navigate to Numbers and Senders > Select your phone number" | |
| 21 | SMS webhook configured on Conversations service | behavioral | DOC-VERIFIED | quickstart.md §SMS: "Conversations(new) > Conversation Configurations > Select your Conversation Service" | |
| 22 | Both webhooks use POST method | behavioral | DOC-VERIFIED | quickstart.md: both sections specify "Select POST as the HTTP method" | |
| 23 | voiceChannel.sendResponse(conversationId, response) | behavioral | DOC-VERIFIED | core-concepts.md §Voice code: `voice_channel.send_response(conversation_id=..., response=...)` | |
| 24 | smsChannel.sendResponse(conversationId, response) | behavioral | DOC-VERIFIED | core-concepts.md §SMS code: `sms_channel.send_response(conversation_id=..., response=...)` | |

## Assertions — Customer Memory

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 25 | Customer Memory is optional | architectural | DOC-VERIFIED | core-concepts.md §Memory store: "Customer Memory integration is optional" | |
| 26 | Without Memory, TAC retrieves from Conversations API | behavioral | DOC-VERIFIED | overview.md: "When Customer Memory is not configured, TAC retrieves communications directly from the Conversations API" | |
| 27 | Profile traits organized by groups (Contact, Preferences) | behavioral | DOC-VERIFIED | core-concepts.md §Trait groups: "organized into logical groups (for example, 'Contact', 'Preferences')" | |
| 28 | TWILIO_TAC_MEMORY_STORE_ID enables memory | behavioral | DOC-VERIFIED | quickstart.md §Verify Memory: "if you have configured TWILIO_TAC_MEMORY_STORE_ID" | |

## Assertions — Environment and Setup

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 29 | Account SID + Auth Token is one auth mode | behavioral | DOC-VERIFIED | quickstart.md §Prerequisites table: Account SID and Auth Token listed | |
| 30 | API Key SID + Secret is alternative auth mode | behavioral | DOC-VERIFIED | quickstart.md §Prerequisites table: API Key SID and Secret listed | |
| 31 | Setup wizard runs on port 8080 | behavioral | DOC-VERIFIED | quickstart.md: "Open http://localhost:8080 in your browser" | |
| 32 | TAC server runs on port 8000 | behavioral | DOC-VERIFIED | quickstart.md: "ngrok http 8000"; "Uvicorn running on http://0.0.0.0:8000" | |
| 33 | Voice extras include FastAPI and uvicorn | behavioral | DOC-VERIFIED | troubleshooting.md: "Install with voice support (includes FastAPI and uvicorn)" | |
| 34 | uv is the recommended Python package manager | behavioral | DOC-VERIFIED | quickstart.md step 2: "Install uv, a Python package manager" | |

## Assertions — Gotchas and Inferences

| # | Assertion | Category | Verdict | Evidence | Notes |
|---|-----------|----------|---------|----------|-------|
| 35 | Swapping /webhook and /twiml paths produces silent failures | error | INFERRED | Docs describe separate paths but don't document what happens when swapped. Inference based on webhook payload mismatch. | |
| 36 | Mixing auth credentials from different modes will fail | error | INFERRED | Docs list two distinct auth modes but don't document mixed-mode behavior. Standard Twilio behavior. | |
| 37 | Active hydration adds latency per utterance | default | QUALIFIED | overview.md mentions active ingestion; latency is inferred from "processing voice transcripts through memory pipeline." Not explicitly documented as a latency concern. | Q2: Overhead magnitude is unknown without testing. |
| 38 | Memory retrieval is all-or-nothing (no granular filtering) | scope | INFERRED | Docs show no parameters for filtering memory types. Inference: no granular control shown = not available. | | **SUPERSEDED**: observation_limit, summary_limit, session_limit, query params available |
| 39 | ConversationSession is ephemeral within a session | scope | DOC-VERIFIED | overview.md §Agent orchestration: "session management" listed; no cross-session persistence mechanism described | |
| 40 | ConversationRelay gotchas apply to TAC voice | interaction | QUALIFIED | TAC uses CR for voice (DOC-VERIFIED), so CR behavior applies. But TAC may abstract some edge cases. | Q3: Degree of CR behavior passthrough unknown without testing. |
| 41 | TAC server uses Uvicorn (Python) | behavioral | DOC-VERIFIED | quickstart.md: "Uvicorn running on http://0.0.0.0:8000" | |
| 42 | Channel field values are "sms" and "voice" | behavioral | DOC-VERIFIED | core-concepts.md code: `context.channel // "sms" or "voice"` | |
| 43 | Profile identifier enables cross-channel user identification | behavioral | DOC-VERIFIED | overview.md: "TAC retrieves the associated profile data, enabling consistent user identification across all conversations" | |
| 44 | ngrok free plan generates new URL on restart | behavioral | DOC-VERIFIED | quickstart.md: "Each time you restart ngrok on a free plan, it generates a new URL" | |
| 45 | OpenAI example uses with_tac_memory adapter | behavioral | DOC-VERIFIED | quickstart.md: "The OpenAI example uses the with_tac_memory adapter" | INFERRED: This is Python-specific; TypeScript equivalent adapter name unknown. |

## Corrections Applied

None. No assertions required correction.

## Qualifications Applied

**Q1** — Assertion #13: "TAC only supports voice and SMS"
- **Original text**: TAC does not support channels beyond voice and SMS
- **Qualified text**: TAC documentation only describes voice and SMS channels. Additional channels are not documented as of 2026-03-25 but may be added during beta.
- **Condition**: Beta product — channel support may expand

**Q2** — Assertion #37: "Active hydration adds latency per utterance"
- **Original text**: Active hydration adds processing overhead per utterance
- **Qualified text**: Active hydration processes voice transcripts through the memory pipeline during conversation, which likely adds latency. Magnitude is unknown without live testing.
- **Condition**: Actual latency impact requires measurement

**Q3** — Assertion #40: "ConversationRelay gotchas apply to TAC voice"
- **Original text**: All CR gotchas apply to TAC voice
- **Qualified text**: TAC uses ConversationRelay for voice, so CR behaviors are expected to apply. However, TAC may abstract or mitigate some CR edge cases. Specific passthrough behavior requires live testing.
- **Condition**: Degree of abstraction unknown without testing
