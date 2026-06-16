# Enquiry to Lead (GraftAI)

One customer enquiry email arrives, one Claude call reads it and drafts a reply,
then three things happen: a Gmail **draft** is created (never sent), a row is
appended to a Google Sheet acting as the CRM, and a Google Calendar follow-up is
booked two business days out at 9am. Target is about 15 seconds. The owner stays
in control by reviewing the draft.

Import `enquiry-to-lead.json` into n8n (**Workflows → Import from File**).

## Build decisions (tree of thought)

- **Claude step:** chose a generic **HTTP Request** node to the Anthropic
  Messages API over the native Anthropic/LangChain node or an AI Agent node. It
  is the most import-portable across n8n versions, gives the tightest grip on
  strict-JSON output via the system prompt, and has the fewest moving parts.
- **Parsing:** a single **Code** node that runs `JSON.parse`, then falls back to
  the first `{...}` block, then to safe defaults, so a stray sentence from the
  model can never break the run.
- **Three actions:** wired in parallel from the parse node (one node fan-out),
  so the draft, the sheet row, and the calendar event all run from the same
  clean, parsed item.

## The six nodes

1. **Gmail Trigger** — fires on a received message.
2. **Claude (HTTP)** — one call to `https://api.anthropic.com/v1/messages`,
   model `claude-sonnet-4-6`, `max_tokens` 1024, header
   `anthropic-version: 2023-06-01`. The key is read from
   `{{ $env.ANTHROPIC_API_KEY }}` (never hardcoded). Returns strict JSON.
3. **Parse Lead** — Code node: parses the JSON defensively and computes
   `Date Received` (now) and `Follow-up Date` (now + 2 business days, skipping
   Saturday and Sunday).
4. **Gmail Create Draft** — `resource: draft`, `operation: create`. Draft only,
   never sent. Subject `Re: <original subject>`, body is `draft_reply`.
5. **Google Sheets Append** — appends one row to the `Leads` sheet, mapping every
   field in the exact column order below. `Status = New`, `Draft Created = true`.
6. **Google Calendar Create Event** — title `Follow up: <Name> (<Service>)`,
   start = follow-up date at 9:00, 15 minutes long.

## Credentials to set before running

| Node | Credential type | What to set |
| --- | --- | --- |
| Gmail Trigger, Gmail Create Draft | `gmailOAuth2` | Connect your Gmail account |
| Google Sheets Append | `googleSheetsOAuth2Api` | Connect Google Sheets; set `documentId` to your Sheet ID and pick the `Leads` tab |
| Google Calendar Create Event | `googleCalendarOAuth2Api` | Connect Google Calendar; pick the target calendar (defaults to `primary`) |
| Claude (HTTP) | none | Set the `ANTHROPIC_API_KEY` environment variable on the n8n host |

The credential entries in the JSON are name placeholders
(`REPLACE_WITH_..._CREDENTIAL_ID`). On import, open each Google/Gmail node and
re-select your own credential from the dropdown. No secrets are stored in the
file.

## Running a demo instantly

The Gmail Trigger normally polls every minute. To fire it on demand in a demo,
open the workflow and click **Execute Workflow** (or **Execute Node** on the
Gmail Trigger) — n8n runs the trigger immediately and pulls the latest matching
message, then the rest of the workflow runs end to end. Check the Gmail
**Drafts** folder, the `Leads` sheet, and the calendar to confirm all three
outputs.

## Google Sheet header row (row 1, exact order)

```
Date Received	Name	Email	Phone	Service	Suburb	Urgency	Summary	Status	Follow-up Date	Draft Created
```

(Tab-separated; paste into A1 so each header lands in its own column.)

## Sample enquiry

```
From: Sarah Mitchell <sarah.mitchell@example.com>
Subject: Office fit-out enquiry

Hi there,

A colleague referred me to you. We are looking at an office fit-out for our
Richmond space and would like to get a quote. No rush, sometime in the next few
weeks works for us. You can reach me on 0412 345 678.

Thanks,
Sarah Mitchell
```

Expected strict JSON from Claude for this enquiry:

```json
{
  "name": "Sarah Mitchell",
  "email": "sarah.mitchell@example.com",
  "phone": "0412 345 678",
  "service": "Office fit-out",
  "suburb": "Richmond",
  "urgency": "Next few weeks",
  "summary": "Referred by a colleague, wants a quote for an office fit-out in Richmond, no rush.",
  "draft_reply": "Hi Sarah, thank you for reaching out and for the referral. We would be glad to help with your Richmond office fit-out and can put a quote together for you. I will follow up shortly to learn a little more about the space and your timing.\n\nKindly,"
}
```

## Assumptions and notes

- **Gmail Trigger fields:** the workflow reads `From`, `Subject`, and the body
  via `text` then `snippet` (the simplified trigger output). If your trigger
  output uses different field names, adjust the expressions in the **Claude
  (HTTP)** node and the **Parse Lead** node accordingly.
- **Gmail draft recipient:** set through the draft node's `options.sendTo` using
  the extracted email, falling back to the original `From` address.
- **Sheet tab:** `sheetName` uses list mode with cached name `Leads`; after
  import, re-pick the tab from the dropdown so n8n resolves its gid.
- **Calendar times** are computed in the n8n host timezone (9:00 local start,
  15 minutes). Set the n8n / node timezone to your business timezone.
- **Dates** are ISO 8601 strings; the two-business-day follow-up skips Saturday
  and Sunday.
- If any node's exact parameter key differs in your n8n version, the simplest
  documented form is used here; re-confirm the field in the node UI after import.

## Guardrails honoured

- The Gmail operation is **create draft**, never send.
- The model is instructed to return JSON only, and the Code node parses
  defensively with safe fallbacks.
- No API keys or credential IDs are hardcoded.
- Exactly six nodes, mapped to the columns in the exact given order.
