# Outreach Agent — Personalized Cold Email Drafts (Human-in-the-Loop)

An agentic n8n workflow that runs every morning at 7 AM: pulls new prospects from an Airtable CRM, reads each prospect's live website, writes a personalized cold email in my voice using an LLM, and stages it as a **Gmail draft**. Nothing sends automatically — I review every draft and hit send myself.

## Why drafts, not sends

Cold outreach lives or dies on deliverability and reputation. An agent that auto-sends can burn a domain in a week. This design keeps the agent doing the repetitive 90% (research, personalization, writing) while a human keeps final judgment on the 10% that matters (should this email go out at all?). The Airtable record tracks the full lifecycle: `New → Draft Ready → Sent`.

## Architecture

```
Schedule (daily 7 AM)
  → Airtable: fetch prospects WHERE Status='New' AND Email present (max 10/run)
  → Loop one at a time:
      → HTTP: fetch prospect's website (10s timeout, fail-soft)
      → LLM Agent (Gemini 2.5 Flash + structured output parser):
          writes subject + body + personalization notes
      → Gmail: create draft addressed to prospect
      → Airtable: update record → Status='Draft Ready',
          store draft subject/body/notes + Gmail draft ID
      → Wait 15s (LLM API rate limiting)
  → Run summary
```

## Design decisions

- **Prompt engineering for voice control.** The system prompt enforces hard rules: under 110 words, open with something specific observed on the prospect's website, no marketing buzzwords, one CTA. Generic flattery is explicitly banned — if the website fetch fails, the prompt falls back to personalizing from company name, niche, and location rather than faking specifics.
- **Structured output.** The LLM returns validated JSON (`subject`, `body`, `personalization_notes`) via an output parser, not free text — so downstream nodes never break on a malformed response.
- **Personalization audit trail.** Every draft stores *what the AI referenced* in the Airtable record. When I review a draft, I can verify the personalization is real before sending.
- **Rate limiting and batching.** One prospect at a time with a 15-second wait between LLM calls; capped at 10 prospects per run.
- **Fail-soft website fetch.** `neverError` + 10s timeout: a dead website doesn't kill the run, it just changes the personalization strategy.

## Stack

n8n · Airtable API · Gmail API · Google Gemini 2.5 Flash (LangChain agent node) · Structured output parsing

> `workflow.json` is sanitized: Airtable base/table IDs replaced with placeholders. Connect your own credentials and IDs to run it.
