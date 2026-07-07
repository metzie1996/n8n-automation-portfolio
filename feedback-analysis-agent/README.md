# Feedback Analysis Agent — AI Triage with Strict Label Guardrails

An n8n workflow that turns a raw customer-feedback stream into routed, categorized operational signal. When a new feedback row lands in Google Sheets, an LLM classifies it on two axes — **category** (question / problem / suggestion / other / unknown) and **business area** (kitchen / delivery / service / other / unknown) — writes the labels back to the sheet, and routes an email notification to the team responsible for that area.

## Architecture

```
Google Sheets trigger (new row)
  → Extract fields (name, contact, feedback, timestamp)
  → LLM classification (Gemini + structured output parser)
      strict label sets; "unknown" fallback for uninterpretable input
  → Normalize labels (lowercase)
  → Write Category + Area back to the sheet (matched on row ID)
  → IF either label is "unknown" → stop (no noisy routing on garbage input)
  → ELSE Switch: route by area → email the responsible team
      (kitchen / delivery / service / fallback)
```

## Design decisions

- **Closed label vocabulary, enforced twice.** The prompt forbids inventing new labels ("NEVER create new labels — if unsure, set 'other'") and a structured output parser validates the JSON shape. Classification drift is the failure mode of most AI triage systems; this one can only ever emit known labels.
- **Explicit garbage handling.** The model must first validate that the feedback is meaningful. Empty, too-short, or nonsense input gets labeled `unknown` — and unknowns are filtered out before routing, so no team gets paged over an empty form submission.
- **The sheet stays the source of truth.** Labels are written back to the same row (matched on ID), so the feedback log doubles as a growing labeled dataset for trend analysis.
- **Routing = accountability.** Each area's notification goes to that area's owner. Feedback stops being a bucket nobody reads and becomes a work queue.

## Stack

n8n · Google Sheets API (trigger + write-back) · Google Gemini (LangChain agent node) · Structured output parsing · Gmail API

> `workflow.json` is sanitized: sheet IDs and notification emails are placeholders.
