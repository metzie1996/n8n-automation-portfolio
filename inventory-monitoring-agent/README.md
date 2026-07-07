# Inventory Monitoring Agent — Threshold Alerts with AI Summaries

A scheduled n8n workflow that watches inventory levels and sends a single, clean low-stock alert email listing every item below its reorder threshold — with per-item reorder recommendations including the supplier to reorder from.

## Architecture

```
Schedule (weekly, Monday 9 AM)
  → Google Sheets: read inventory (Item, Stock, Threshold, Supplier)
  → Filter: Stock < Threshold  (numeric comparison per row)
  → Aggregate all low-stock items into one payload
  → LLM agent (Gemini) with Gmail as a TOOL:
      formats one alert email and sends it
      "- [Item]: [Stock] left (need [Threshold]). Reorder from [Supplier]."
      zero-stock items flagged as "Out of stock"
```

## Design decisions

- **Deterministic logic decides, AI formats.** The threshold comparison happens in a Filter node — plain numeric logic, no model involved. The LLM only formats the alert. An AI should never be the thing deciding whether stock is low; it's the thing making the alert readable.
- **Aggregate before alerting.** All low-stock items are collapsed into one email per run instead of one email per item — alert fatigue kills monitoring systems faster than missed alerts do.
- **Gmail as an agent tool.** The send step is exposed to the agent as a tool (`$fromAI` message injection), demonstrating the n8n agent-tool pattern where the model composes and dispatches through a governed channel.
- **Tight output contract.** The prompt pins the exact line format and forbids summaries or closing filler, so the alert reads the same every week.

## Stack

n8n · Google Sheets API · Google Gemini (LangChain agent node) · Gmail (as agent tool)

> `workflow.json` is sanitized: sheet ID and recipient email are placeholders.
