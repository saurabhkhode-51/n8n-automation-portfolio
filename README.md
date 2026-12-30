# n8n Automation Portfolio

Hi, I am **Saurabh Khode**, founder of **INDUVYAKAT** (Data - AI - Robots). I am learning Data Analytics with GenAI and building practical n8n automations for small businesses.

> **Industry rule used in every project:** rules first, AI second. Code calculates and validates; AI only reads, extracts or explains. Numbers are never guessed by AI.

## Projects

### 1. Finance Report Agent + Invoice Photo Reader

**Problem:** Small shops receive paper invoices. Typing every bill into a sheet is slow, duplicate entries creep in, and GST totals are calculated by hand — slow and error-prone.

**Framework:**

```
Invoice photo (Google Drive)
  -> AI vision reads the bill (company, invoice number, date, total, GST %, due days, confidence)
  -> Confidence gate: confidence >= 85 only
  -> Google Sheets (Append or Update on invoice_number = duplicate guard)
  -> Code node dedupes and calculates (total, GST, base amount, biggest bill)
  -> AI explains the report in simple language (numbers unchanged)
  -> Gmail delivers the Finance Report
```

**Verified result (30 Dec 2026, sample data):**

| Metric | Value |
|---|---|
| Bills after dedupe | 15 |
| Total payable | 580960 |
| GST amount | 67630 |
| Base amount | 513330 |
| Biggest bill | Joshi Jewellers - 150000 |

- Duplicate guard verified: re-running the same 13 invoice photos created **no new rows** (batch dedupe by company + invoice number, sheet guard by Append or Update on `invoice_number`).
- Confidence gate: only extractions with `confidence >= 85` enter the sheet.
- GST formula in code: `GST = total x gst_percent / (100 + gst_percent)` for GST-inclusive totals.
- Report email delivered and verified in Gmail (SENT + INBOX).

**Workflow files (sanitized, no keys or credentials):**

- [`workflows/invoice-photo-reader.json`](workflows/invoice-photo-reader.json)
- [`workflows/finance-report.json`](workflows/finance-report.json)

**Setup steps:**

1. Run n8n locally (Docker) or on n8n Cloud.
2. Import both workflow JSON files.
3. Create your own credentials in n8n: Google Drive, Google Sheets, Gmail (OAuth) and a Gemini API key. Nothing secret is included in this repo.
4. Create a Drive folder for invoice photos and a Google Sheet with headers: `company, invoice_number, date, total, gst_percent, payment_due_days, confidence`.
5. Point the Drive search node to your folder and the Sheets nodes to your sheet.
6. Run Invoice Photo Reader, then Finance Report. Check the report email in your inbox.

**Honest limitations:**

- Eval dataset, accuracy number and per-run cost are not measured yet. They will be recorded when Anthropic Claude API is connected; learning currently runs on Gemini free tier (cost 0).
- Low-confidence extractions are stopped by the gate, but the human Review queue branch is still pending.
- Start is a Manual Trigger + Drive search; an automatic Drive trigger is pending.
- Sheet duplicate matching uses `invoice_number` only; two companies with the same invoice number could collide.
- Tested on clean sample invoice images; messy real-world photos and PDF invoices are not tested yet.

### 2. Daily Sales Email

Every morning at 9:00 AM, n8n reads sales orders from Google Sheets, calculates total revenue, total orders and the top region in a Code node, and sends a clean HTML report email automatically.

- Tools: n8n Schedule Trigger, Google Sheets, JavaScript Code node, Gmail
- Result on sample data: total revenue 260000, 8 orders, top region North
- Workflow: [`workflows/daily-sales-email.json`](workflows/daily-sales-email.json)

### 3. Lead Form System

A customer fills a simple form (name, phone, work needed). The lead is saved to Google Sheets and an instant email alert is sent, so no enquiry is missed.

- Tools: n8n Form Trigger, Google Sheets Append Row, Gmail
- Verified: one test lead created exactly one sheet row and one alert email
- Workflow: [`workflows/lead-system.json`](workflows/lead-system.json)

### 4. Region Report

Sales orders are grouped by region in a JavaScript Code node to calculate region-wise totals, with yesterday's date added for daily reporting.

- Tools: n8n, Google Sheets, JavaScript
- Result: North 80000, East 80000, South 50000, West 50000 (total 260000)
- Same logic as Excel SUMIF and SQL GROUP BY
- Workflow: [`workflows/region-report.json`](workflows/region-report.json)

## Skills shown

- n8n triggers: Schedule, Form, Manual; Webhook concepts
- AI Agent + LLM in n8n: structured JSON extraction, vision invoice reading, confidence gate
- Google Drive, Sheets and Gmail automation with OAuth credentials
- JavaScript in Code nodes: dedupe, grouping, totals, GST calculation, date logic
- Duplicate guards and idempotent re-runs (Append or Update)
- Error handling, retries and publishing workflows
- Secret safety: sanitized exports, keys kept in a password manager, never in Git
- Business-first thinking: finance reports, leads and sales for small businesses

## About INDUVYAKAT

INDUVYAKAT - Technology for Everyone. Data, AI and Robots, explained simply for India.
