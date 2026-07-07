# Subcontractor Sourcing Agent — Federal Past-Performance Prospecting

A weekly n8n workflow that builds a subcontractor pipeline from public federal contracting data. Every Monday at 8 AM (or on demand), it queries USASpending.gov for small businesses with **proven federal past performance** in two NAICS codes — 561210 (Facilities Support) and 541611 (Management Consulting) — dedupes them against the existing Airtable CRM, inserts only genuinely new prospects, and emails a categorized run summary.

## The idea

If a company has already won and performed on federal contracts, they've cleared the hardest vetting bar that exists. Instead of cold-searching directories, this workflow mines award records: who won, for what work, from which agency, at what dollar value. Each imported prospect carries that provenance in its CRM notes.

## Architecture

```
Schedule (weekly Mon 8 AM) or Manual trigger
  → Airtable: fetch existing CRM (Company Name + Website)
  → Parallel: USASpending.gov POST /search/spending_by_award
      ├─ NAICS 561210, PA place-of-performance, small business, sorted by award amount
      └─ NAICS 541611, small business, sorted by award amount
  → Merge results
  → Code node: normalize + dedupe
      - drop junk recipients (MULTIPLE RECIPIENTS, REDACTED, etc.)
      - dedupe within the run AND against existing CRM
        (normalized company name + normalized website)
      - build provenance notes: NAICS, awarding agency, sample award ID
  → IF new prospects exist
      ├─ YES → Airtable: create records (Status = Prospect)
      └─ NO  → pass through
  → Build HTML summary grouped by specialty → Gmail: email the run report
```

## Design decisions

- **No fabricated data — enforced in code.** USASpending doesn't provide contact emails or phones, so those fields stay blank and every record's notes say exactly that: *"No contact details available from this source — verify before outreach."* The summary email repeats the disclaimer. An enrichment step can fill contacts later; the sourcing layer never guesses.
- **Two-key dedupe.** Prospects are matched against the CRM on both normalized company name and normalized website (protocol and trailing slash stripped), so the same company can't sneak in twice under slightly different formatting.
- **Provenance in every record.** Each prospect's notes include the NAICS description, awarding agency, a sample Award ID, and the import date — so any record in the CRM can be traced back to its source.
- **Graceful empty runs.** If everything found is already in the CRM, the workflow doesn't error or insert junk — it reports "no new prospects this run" in the summary email.
- **Manual + scheduled triggers** on the same graph, so it can be re-run on demand without duplicating logic.

## Stack

n8n · USASpending.gov API (POST spending_by_award) · Airtable API · Gmail API · JavaScript (Code nodes)

> `workflow.json` is sanitized: Airtable base/table IDs and the notification email are placeholders.
