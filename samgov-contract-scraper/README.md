# SAM.gov Contract Scraper — Scored Opportunity Pipeline

A weekday-morning n8n workflow that scans SAM.gov for new federal contract opportunities across three NAICS codes, scores each one with a custom 100-point win-probability model, and pushes qualifying opportunities into an Airtable contract pipeline with estimated margin, set-aside classification, and a direct SAM.gov link.

## Architecture

```
Schedule (weekdays 7 AM, cron)
  → Parallel: SAM.gov GET /opportunities/v2/search (last 7 days, active only)
      ├─ NAICS 541611 — Management Consulting
      ├─ NAICS 561110 — Office Administrative Services
      └─ NAICS 561210 — Facilities Support Services
  → Merge all results
  → Code node: score + filter + dedupe
  → IF qualifying contracts exist
      ├─ YES → Airtable: create pipeline records (Status = Identified)
      └─ NO  → log "no qualifying contracts today"
```

## The scoring model (0–100)

Each opportunity is scored on four factors that predict whether a small business can realistically win it:

| Factor | Logic |
|---|---|
| **Set-aside type** (up to 30) | Total small-business set-asides score highest; 8(a) and full-and-open score lower |
| **NAICS fit** (up to 25) | Weighted by how well each code matches core capabilities |
| **Contract size** (up to 20) | Sweet spot ≤ $250K; very large contracts score lower for a small prime |
| **Response window** (up to 15) | 21+ days to respond scores full points; under 7 days nearly none |

Scores map to a High / Medium / Low win-probability label, and each record gets an estimated margin using NAICS-specific margin assumptions (35% consulting, 25% admin services, 20% facilities). Results are deduped by solicitation number before insert.

## The debugging story (why this is v4)

The first three versions returned results that ignored the NAICS filter — the API returned everything and filtering appeared broken. Root cause, found by comparing raw requests against responses: **SAM.gov's request parameter is `ncode`, not `naicsCode`** — `naicsCode` is only the *response* field name, and the API silently ignores unknown query parameters instead of erroring. v4 fixes the parameter and moves filtering server-side, with a defensive client-side NAICS check kept in the Code node as a belt-and-suspenders guard.

I kept this note in the repo because silent API parameter mismatches are a classic integration failure mode, and the fix demonstrates the debugging process: isolate, compare raw payloads, read the response schema separately from the request schema.

## Stack

n8n · SAM.gov Opportunities API v2 · Airtable API · JavaScript scoring model (Code node) · Cron scheduling

> `workflow.json` is sanitized: the SAM.gov API key and Airtable IDs are placeholders. Get a free API key at sam.gov and store it as an n8n credential — don't hardcode it.
