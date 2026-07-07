# Prospecting Agent — Daily Lead Gen with AI Scoring

A daily n8n workflow that sources decision-maker leads from Apollo.io across four target niches (roofing, HVAC, med spas, real estate), scores every lead 1–10 with Claude, and adds only qualified leads (score ≥ 7 AND verified email) to an Airtable CRM — then emails a morning digest with the top 5 leads and a ready-to-use personalization line for each.

## Architecture

```
Schedule (daily 8 AM)
  → Parallel: Apollo.io people search × 4 niches
      (decision-maker titles only: owner, president, CEO, GM, founder)
  → Merge → normalize lead fields (name, email, title, company, size, location, LinkedIn)
  → Claude (LLM agent): score each lead 1–10
      returns JSON: { score, reason, personalization }
  → Defensive JSON parse (strips markdown fences, fallback on parse error)
  → Filter: score ≥ 7 AND email present
  → Airtable: create lead records (AI score + reason + personalization stored per lead)
  → Daily digest email: total added, breakdown by industry, top 5 with openers
```

## The scoring rubric (encoded in the system prompt)

Score higher: decision-maker title, 5–50 employees (small enough to need help, big enough to pay), email available, growth industry. Score lower: no email, 500+ employees, non-buyer title. The LLM applies judgment inside guardrails — the hard gate (score ≥ 7 + email) is enforced by workflow logic, not by the model.

## Design decisions

- **Score-then-filter, not filter-then-hope.** Every lead gets an auditable score and one-sentence reason stored in the CRM, so "why is this lead here?" always has an answer.
- **Personalization generated at sourcing time.** Each qualified lead lands in Airtable with a cold-email opener referencing something specific about their business — outreach prep is done before outreach starts.
- **Defensive LLM output handling.** The parser strips markdown fences and falls back to a zero score on malformed JSON — one bad model response can't break the run or sneak an unscored lead through.
- **Volume control.** 25 leads per niche per day keeps API usage and review load predictable.

## Stack

n8n · Apollo.io API · Anthropic Claude (LangChain agent node) · Airtable API · Gmail API

> `workflow.json` is sanitized: Apollo API key and Airtable IDs are placeholders. Move the API key into an n8n credential rather than the request body.
