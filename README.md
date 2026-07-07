# n8n Automation Portfolio — Justin Metz

Production n8n workflows I designed and built. Each folder contains the exported workflow JSON (sanitized — no API keys or account IDs) and a README explaining the architecture and the design decisions behind it.

I come from operations management (fleet operations, commercial construction PM) and build automation to remove the manual work I used to do by hand. These aren't tutorials — they're systems I run.

## Workflows

| Workflow | What it does | Notable design choices |
|---|---|---|
| [Outreach Agent](./outreach-agent/) | Daily agent that researches prospects, writes personalized cold emails with an LLM, and stages them as Gmail drafts | Human-in-the-loop by design — nothing sends without review; API rate limiting; structured LLM output parsing |
| [Prospecting Agent](./prospecting-agent/) | Sources decision-maker leads from Apollo.io across four niches, scores each 1–10 with Claude, adds qualified leads to Airtable with a personalization line, and emails a daily digest | AI scores inside guardrails — the qualification gate (score ≥ 7 + verified email) is workflow logic, not model output; defensive JSON parsing |
| [Subcontractor Sourcing](./subcontractor-sourcing/) | Weekly agent that mines USASpending.gov for companies with proven federal past performance and syncs new prospects to an Airtable CRM | Dedupe against existing CRM before insert; strict no-fabricated-data rule; automated run summaries by email |
| [SAM.gov Contract Scraper](./samgov-contract-scraper/) | Daily scan of federal contract opportunities across three NAICS codes, scored by win probability and pushed to a pipeline | Custom 100-point scoring model (set-aside type, contract size, response window); root-cause API debugging documented |
| [AutoRes Booking Agent](./autores-booking-agent/) | Conversational chat agent that takes reservations in natural language, checks for conflicts, and books only free slots | Read-before-write protocol; agent has append-only capability — it can never overwrite or cancel an existing booking |
| [Feedback Analysis Agent](./feedback-analysis-agent/) | Classifies incoming customer feedback by category and business area, writes labels back to the sheet, and routes notifications to the responsible team | Closed label vocabul