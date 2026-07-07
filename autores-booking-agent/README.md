# AutoRes — Conversational Booking Agent with Conflict Protection

A chat-based n8n agent that takes table reservations in natural language. Customers type their booking in any order ("table for 4 Friday at 7, name's Sam") and the agent extracts the details, checks existing bookings for conflicts, and either confirms the reservation or offers an alternative — while being hard-blocked from ever overwriting an existing booking.

## Architecture

```
Chat trigger (public chat widget)
  → LLM Agent (Gemini) with:
      ├─ Conversation memory (20-message window — handles multi-turn booking)
      ├─ TOOL: Read Bookings  (Google Sheets — all existing reservations)
      └─ TOOL: Add Booking    (Google Sheets append — $fromAI field mapping)
```

The agent's system prompt encodes the booking protocol:

1. Extract name, date, time, party size from the conversation
2. **Read existing bookings first** — always
3. If the slot is taken: do NOT book; tell the customer and offer another time
4. If free: book it and confirm
5. **NEVER cancel or overwrite an existing booking** — hard rule

## Design decisions

- **Read-before-write, enforced in the tool descriptions too.** The Add Booking tool's own description says "Only use this after checking availability with the Read Bookings Tool" — so the constraint exists in both the system prompt and the tool layer. Defense in depth for agent behavior.
- **The agent can add but never delete.** The only write tool exposed is *append*. Even if the model misbehaves, the worst case is a duplicate row — never a destroyed reservation. Capability restriction beats prompt instruction.
- **Multi-turn by default.** Windowed conversation memory means the customer can supply details across several messages and correct themselves ("actually make it 8pm") without starting over.
- **Structured field extraction via `$fromAI`.** The sheet columns are populated by named, described AI parameters (name, date, time, party size) rather than free-text parsing.

## Stack

n8n · Chat trigger (embeddable widget) · Google Gemini (LangChain agent) · Google Sheets as booking store · Agent tools with `$fromAI` parameter injection

> `workflow.json` is sanitized: the bookings sheet ID is a placeholder.
