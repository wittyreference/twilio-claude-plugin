# TAC Architecture and Callbacks

## Component Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                     Your Application                         │
│  ┌─────────────┐  ┌──────────────────────────────────────┐  │
│  │  Your LLM   │  │  handleMessageReady() callback       │  │
│  │  (OpenAI,   │◄─┤  - userMessage: string               │  │
│  │  Anthropic, │  │  - context: ConversationSession       │  │
│  │  Bedrock)   │  │  - memoryResponse?: MemoryResponse    │  │
│  └──────┬──────┘  └──────────────────┬───────────────────┘  │
│         │ response                   │                       │
│         ▼                            │                       │
│  voiceChannel.sendResponse()    smsChannel.sendResponse()   │
│  ────────────────────────────────────────────────────────── │
│                         TAC Core                             │
│  ┌─────────────┐  ┌──────────────┐  ┌───────────────────┐  │
│  │   Channels   │  │ Conversations │  │ Customer Memory   │  │
│  │ Voice | SMS  │  │  Orchestrator │  │ (optional)        │  │
│  └──────┬───────┘  └──────┬───────┘  └───────┬───────────┘  │
└─────────┼─────────────────┼──────────────────┼──────────────┘
          │                 │                  │
          ▼                 ▼                  ▼
  ┌───────────────┐ ┌──────────────┐  ┌───────────────────┐
  │ Twilio Voice  │ │   Twilio     │  │  Twilio Customer  │
  │ Conversation  │ │ Conversations│  │  Memory Service   │
  │ Relay (WS)    │ │  API (HTTP)  │  │  (HTTP)           │
  └───────────────┘ └──────────────┘  └───────────────────┘
```

**TAC Core** is the central orchestration layer. It:
- Coordinates channel handlers (voice WebSocket, SMS webhooks)
- Manages Conversations API integration for session tracking
- Retrieves Customer Memory data when configured
- Invokes your callback with enriched context

## ConversationSession Object

The context object passed to every callback invocation:

| Field | Type | Description |
|-------|------|-------------|
| `conversationId` | `string` | Unique identifier for this conversation |
| `profileId` | `string` | Customer Memory profile ID (if memory enabled) |
| `channel` | `"voice" \| "sms"` | Which channel this message arrived on |
| `startedAt` | `string` (ISO 8601) | When the conversation started |
| `profile` | `Profile \| undefined` | Customer Memory profile data (if memory enabled) |

### Profile Object

When Customer Memory is enabled and a profile is found:

```typescript
interface Profile {
    traits: Record<string, Record<string, any>>;
    // Traits organized by group name
    // Example: { "Contact": { "email": "...", "phone": "..." },
    //            "Preferences": { "language": "en" } }
}
```

### MemoryRetrievalResponse

When Customer Memory is configured:

```typescript
interface MemoryRetrievalResponse {
    observations: Array<{ content: string }>;
    summaries: Array<{ content: string }>;
    communications: Array<{ content: string }>;
}
```

- **Observations**: Raw data points stored about the customer
- **Summaries**: AI-generated summaries of past interactions
- **Communications**: History of previous conversations

## Callback Signature

```typescript
async function handleMessageReady(
    userMessage: string,
    context: ConversationSession,
    memoryResponse?: MemoryRetrievalResponse,
): Promise<void>
```

| Parameter | Always present | Description |
|-----------|---------------|-------------|
| `userMessage` | Yes | Transcribed speech (voice) or message body (SMS) |
| `context` | Yes | ConversationSession with channel metadata and profile |
| `memoryResponse` | Only if Memory configured AND retrieval occurred | Observations, summaries, communications |

The callback is invoked once per inbound message (SMS) or per transcribed utterance (voice).

## Channel Lifecycles

### Voice Lifecycle

```
Caller dials Twilio number
    │
    ▼
Twilio fetches TwiML from /twiml endpoint
    │
    ▼
TwiML returns <Connect><ConversationRelay> config
    │
    ▼
Twilio opens WebSocket to TAC voice handler
    │
    ▼
TAC receives speech transcription via WebSocket
    │
    ▼
TAC creates ConversationSession
    │
    ▼
TAC retrieves Customer Memory (if configured + active hydration or manual call)
    │
    ▼
TAC invokes handleMessageReady(transcribedText, session, memory?)
    │
    ▼
Your code calls LLM, gets response
    │
    ▼
voiceChannel.sendResponse(conversationId, response)
    │
    ▼
TAC sends response via WebSocket → Twilio TTS → caller hears response
    │
    ▼
(Repeat for each utterance until call ends)
```

### SMS Lifecycle

```
User sends SMS to Twilio number
    │
    ▼
Twilio routes through Conversations Service
    │
    ▼
Conversations Service sends webhook to /webhook endpoint
    │
    ▼
TAC receives webhook payload
    │
    ▼
TAC creates ConversationSession
    │
    ▼
TAC retrieves Customer Memory (automatic per message if configured)
    │
    ▼
TAC invokes handleMessageReady(messageBody, session, memory?)
    │
    ▼
Your code calls LLM, gets response
    │
    ▼
smsChannel.sendResponse(conversationId, response)
    │
    ▼
TAC sends response via Conversations API → user receives SMS
```

## What TAC Abstracts vs Exposes

| Layer | Abstracted (hidden) | Exposed (available) |
|-------|-------------------|---------------------|
| **Voice** | WebSocket management, TTS/STT selection, ConversationRelay protocol events (setup, interrupt, dtmf) | Transcribed text, ConversationSession, send response |
| **SMS** | Conversations API message routing, webhook parsing | Message body, ConversationSession, send response |
| **Memory** | API calls to Customer Memory service, profile lookup | Profile traits, observations, summaries, communications |
| **Auth** | Credential handling, API authentication | Environment variable configuration |

**What is NOT exposed through TAC**:
- Raw audio stream (use Media Streams if you need this)
- Intermediate STT confidence scores
- ConversationRelay protocol events (setup, interrupt, dtmf)
- Conversations API message metadata
- Customer Memory write operations — now available via MemoryClient (see SKILL.md CAN #4)
- Rate limit status or backpressure signals
