# AI-Powered Purchase Order Matching & Invoice Validation

An n8n automation that ingests supplier invoices from email, extracts structured data with Google Gemini, matches them against Purchase Orders in Airtable, detects discrepancies, routes them for payment or review, and maintains a full approval audit trail.

---

## Table of Contents

1. [Overview](#overview)
2. [Architecture](#architecture)
3. [Setup Instructions](#setup-instructions)
4. [Required Environment Variables](#required-environment-variables)
5. [Airtable Database Schema](#airtable-database-schema)
6. [Workflow Explanation](#workflow-explanation)
7. [AI Prompt Used for Extraction](#ai-prompt-used-for-extraction)
8. [Business / Validation Rules](#business--validation-rules)
9. [Bonus Features Implemented](#bonus-features-implemented)
10. [Assumptions Made](#assumptions-made)
11. [Testing With Sample Data](#testing-with-sample-data)
12. [Known Limitations & Future Improvements](#known-limitations--future-improvements)

---

## Overview

Suppliers email invoices as PDF attachments to a procurement inbox. Before payment, every invoice must be checked against its corresponding Purchase Order (PO). This project automates that entire process end‑to‑end:

**Email → PDF text extraction → AI structured extraction (Gemini) → PO lookup (Airtable) → field-by-field matching → discrepancy detection → routing (Ready for Payment / Procurement Review / Rejected) → database write → Slack notification → human approval (Airtable trigger) → audit trail → centralized error logging.**

The system is built as **three independent n8n workflows** so that ingestion, human review, and error handling can each evolve and fail without taking the others down.

---

## Architecture

```
┌─────────────────────────┐      ┌──────────────────────────┐      ┌───────────────────────┐
│   Workflow 1: MAIN       │      │  Workflow 2: APPROVAL     │      │ Workflow 3: ERROR      │
│   (Gmail Trigger)        │      │           WORKFLOW         │      │ HANDLER (Error Trigger)│
│                          │      │                            │      │                        │
│ 1. Monitor inbox         │      │ 1. Receive decision        │      │ 1. Catch any exception │
│ 2. Filter PDF-only       │      │ 2. Validate payload        │      │    from Workflow 1/2   │
│ 3. Capture metadata      │      │ 3. Approve → update record │      │ 2. Log to Errors table │
│ 4. Extract PDF text      │      │    OR Reject → update      │      │ 3. Slack alert         │
│ 5. Gemini extraction     │      │    record + reason         │      │                        │
│ 6. Parse & validate AI   │      │ 4. Append Audit Log entry  │      │                        │
│ 7. Retrieve PO           │      │ 5. END                     │      │                        │
│ 8. Fetch PO line items   │      └──────────────┬─────────────┘      └────────────▲───────────┘
│ 9. Matching logic        │                     │                                 │
│ 10. Discrepancy detection│                     │ (Airtable trigger call          │
│                          │                     │           from Airtable         │ (on unhandled
│ 11. Validation routing   │                     │  button / review UI)            │  exception)
│ 12. Store invoice record │                     │                                 │
│ 13. Upload PDF attachment│─────────────────────┘                                 │
│ 14. Notify Procurement   │────────────────────────────────────────────────────────┘
│    (Slack, if Review)    │
└─────────────────────────┘
              │
              ▼
      ┌───────────────┐
      │   Airtable     │
      │ - Purchase     │
      │   Orders       │
      │ - Line Items   │
      │ - Invoices     │
      │ - Errors       │
      │ - Audit Log    │
      └───────────────┘
```

---

## Setup Instructions

### 1. Prerequisites
- An n8n instance (cloud or self-hosted, v1.x+)
- A Gmail account dedicated to receiving supplier invoices
- A Google AI Studio API key (Gemini)
- An Airtable account + Personal Access Token
- A Slack workspace with a bot token

### 2. Create the Airtable Base
Create one base with the five tables described in [Airtable Database Schema](#airtable-database-schema) below. Field names must match exactly (Title Case with spaces, e.g. `Net Amount`, `Vendor Name`) — the workflow's data-normalization Code node expects these exact names.

### 3. Set Up Credentials in n8n
Go to **n8n → Credentials → New** and create:

| Credential Name | Type | Notes |
|---|---|---|
| `Procurement Gmail` | Gmail OAuth2 API | Authorize against the invoice inbox mailbox; `gmail.readonly` scope is sufficient |
| `Gemini API Key` | HTTP Header Auth | Header name `x-goog-api-key`, value = your Google AI Studio key |
| `Airtable PAT` | Airtable Personal Access Token | Scopes: `data.records:read`, `data.records:write`, `schema.bases:read` |
| `Slack Bot Token` | Slack API (OAuth) | Needs `chat:write` scope |

> **Why header auth for Gemini instead of `?key=` in the URL?** Query-string keys get written to n8n's execution logs in plaintext on every run. Header auth keeps the key out of logs.

### 4. Import the Workflows
Import all three workflow JSON exports into n8n:
1. `Main Ingestion & Validation Workflow`
2. `Approval Workflow`
3. `Error Handler Workflow`

Attach each imported node to the matching credential from Step 3.

### 5. Wire Up the Error Workflow
In **Workflow 1 → Settings → Error Workflow**, select `Error Handler Workflow`. Repeat for Workflow 2 if desired. This is a workflow-level setting, not a canvas node — it's what triggers the Error Handler's `Error Trigger` node on any unhandled exception.

### 6. Set n8n Variables
Under **n8n → Settings → Variables**, add the variable listed in [Required Environment Variables](#required-environment-variables).

### 7. Configure the Approval Trigger
The Approval Workflow uses an Airtable trigger node that watches the `Reviewer Approved` and `Reviewer Rejected` fields. It fires when either field changes, using the `Last Updated` field scope for those fields, and then starts the approval workflow in n8n.

### 8. Activate & Test
Activate all three workflows, then send a test invoice PDF to the monitored inbox (see [Testing With Sample Data](#testing-with-sample-data)).

---

## Required Environment Variables

| Variable | Where It's Used | Example |
|---|---|---|
| `AIRTABLE_BASE_ID` | Attachment-upload HTTP node (builds the Airtable Content API URL) | `appXXXXXXXXXXXXXX` |

All secrets (Gmail OAuth2, Gemini API key, Airtable PAT, Slack bot token) live in **n8n Credentials**, not as plain environment variables — they are never inlined into node parameters or expressions.

---

## Airtable Database Schema

Five tables. The last two (`Errors`, `Audit Log`) are required by the functional spec but weren't listed in the original 3-table brief — see [Assumptions Made](#assumptions-made).

### `Purchase Orders`
| Field | Type |
|---|---|
| PO Number | Single line text (Primary) |
| Vendor Name | Single line text |
| Vendor ID | Single line text |
| Currency | Single select |
| Approval Status | Single select (Approved / Pending / Cancelled) |
| Total Amount | Currency |
| Line Items | Link to `Line Items` |

### `Line Items`
| Field | Type |
|---|---|
| PO Number | Link to `Purchase Orders` |
| Item Description | Single line text |
| Quantity | Number |
| Unit Price | Currency |
| Line Total | Formula (`{Quantity} * {Unit Price}`) |

### `Invoices`
| Field | Type |
|---|---|
| Invoice Number | Single line text (Primary) |
| Vendor Name | Single line text |
| Vendor ID | Single line text |
| Purchase Order Number | Link to `Purchase Orders` |
| Invoice Date | Date |
| Due Date | Date |
| Currency | Single select |
| Net Amount | Currency |
| Tax Amount | Currency |
| Gross Amount | Currency |
| Line Items (JSON) | Long text |
| Purchase Order Match | Single select (Matched / Partial / No PO Found) |
| Discrepancy Summary | Long text |
| Confidence Score | Number |
| Validation Status | Single select (Ready for Payment / Procurement Review / Rejected) |
| Reviewer Comments | Long text |
| Invoice Attachment | Attachment |
| Sender Email | Email |
| Email Subject | Single line text |
| Received At | Date/time |
| Approved At | Date/time |
| Rejection Reason | Long text |
| Last Updated | Date/time |

### `Errors` 🔧
| Field | Type |
|---|---|
| Error ID | Autonumber (Primary) |
| Workflow Name | Single line text |
| Node Name | Single line text |
| Error Message | Long text |
| Execution ID | Single line text |
| Related Email Subject | Single line text |
| Occurred At | Date/time |

### `Audit Log` 🔧
| Field | Type |
|---|---|
| Log ID | Autonumber (Primary) |
| Invoice | Link to `Invoices` |
| Action | Single select (Approved / Rejected) |
| Reviewer Comments | Long text |
| Rejection Reason | Long text |
| Performed At | Date/time |

---

## Workflow Explanation

### Workflow 1 — Main Ingestion & Validation
1. **Monitor Procurement Inbox** (Gmail Trigger) polls every minute, pre-filtered with `has:attachment filename:pdf`.
2. **Has PDF Attachment?** (IF) is a hard code-level gate confirming a real `application/pdf` binary exists, since the Gmail search filter is only a soft filter.
3. **Capture Email Metadata** (Set) extracts sender name/email, subject, and received timestamp from Gmail's raw header array, and records which binary key holds the PDF.
4. **Extract PDF Text** (Extract From File) converts the PDF binary to plain text.
5. **Gemini – Extract Invoice Data** (HTTP Request) sends the invoice text to Gemini with a strict `responseSchema`, forcing structured JSON output.
6. **Parse & Validate AI Output** (Code) defensively parses Gemini's response, flags missing required fields or confidence below 0.7 for manual review.
7. **Retrieve PO** (Airtable Search) looks up the PO by number; `Always Output Data` ensures a "not found" case still produces an item instead of vanishing.
8. **PO Found?** (IF) branches on whether an Airtable record ID came back.
9. **Fetch PO Line Items** (Airtable Search) pulls every approved line item for that PO.
10. **Matching Logic** (Code, run once for all items) does a deterministic, auditable field-by-field comparison of vendor, currency, amounts, and line items — no AI involved in the actual matching decision.
11. **Discrepancy Detection** (Code) classifies every mismatch (missing PO, vendor mismatch, quantity/unit-price mismatch, additional/missing line items, incorrect tax, invoice-exceeds-PO) with a severity of `major` or `minor`, applying a ±2% tolerance band on amount fields.
12. **Validation Routing** (Switch) sends the item down one of three branches based on `validationStatus` — purely for visual/structural clarity, since the status was already computed in step 11.
13. **Store Invoice Record** (Airtable Create) writes the full invoice record: extracted data, PO match status, discrepancy summary, confidence score, validation status.
14. **Upload PDF to Airtable Attachment** (HTTP Request) uploads the original PDF via Airtable's direct-upload Content API, since the standard Airtable node can't attach raw binaries.
15. **Needs Procurement Review?** (IF) checks if `validationStatus === 'Procurement Review'`.
16. **Notify Procurement Team** (Slack) posts an alert with the invoice number, vendor, and discrepancy summary — only fired for the Review branch.

### Workflow 2 — Approval Workflow
Kept as a **separate workflow** so a human review step never blocks the ingestion pipeline.

1. **Airtable Trigger** watches the `Reviewer Approved` and `Reviewer Rejected` fields and fires when either field is updated in the `Last Updated` scope.
2. **Detect Decision Change** (Code) reads the changed record and determines whether the reviewer approved or rejected the invoice.
3. **Decision = Approved?** (IF) branches into:
   - **Approve Invoice** → sets `Validation Status = Ready for Payment`, stamps `Approved At`.
   - **Reject Invoice** → sets `Validation Status = Rejected`, records `Rejection Reason`.
4. **Append Audit Log Entry** (Airtable Create) writes an immutable record of who decided what and when, independent of the mutable Invoice record.
5. **Update Invoice Record** (Airtable Update) persists the final approval status and reviewer feedback back to the invoice row.

### Workflow 3 — Error Handler
A dedicated workflow, referenced from Workflow 1/2's **Settings → Error Workflow**, so any unhandled exception anywhere in the pipeline is centrally caught.

1. **On Error** (Error Trigger) automatically fires with the failing workflow name, node name, error message, and execution ID.
2. **Log Error to Airtable** (Airtable Create) writes those details to the `Errors` table.
3. **Alert – Workflow Failure** (Slack) posts an immediate alert so a failed invoice is never silently dropped.

---

## AI Prompt Used for Extraction

**System/user prompt sent to Gemini** (static instructions + the extracted PDF text appended at runtime):

```
You are an AI document-extraction engine for a procurement invoice-processing system. You will be given the raw text extracted from a supplier invoice PDF. Extract the following fields and return ONLY a single valid JSON object matching the required schema — no markdown formatting, no code fences, no commentary before or after the JSON.

Rules:
1. If a field is not present in the text, return null for that field. Never guess or fabricate a value.
2. Normalize all dates to ISO 8601 format (YYYY-MM-DD).
3. Normalize currency to a 3-letter ISO code (e.g., USD, EUR, INR) if determinable; otherwise return null.
4. For every line item, extract description, quantity, unitPrice, and lineTotal.
5. Compute an overall confidenceScore between 0 and 1 reflecting your confidence in the extraction as a whole.
6. Populate extractionWarnings with short strings describing anything ambiguous — poor scan quality, handwritten annotations, unclear currency symbol, multiple possible PO numbers, missing signature, etc. Return an empty array if there are none.

Invoice text follows between the triple-quote markers:
'''
<PDF_TEXT_INSERTED_HERE>
'''
```

Gemini's `generationConfig.responseSchema` constrains the output to a fixed JSON shape (`vendorName`, `vendorId`, `poNumber`, `invoiceNumber`, `invoiceDate`, `dueDate`, `currency`, `netAmount`, `taxAmount`, `grossAmount`, `lineItems[]`, `confidenceScore`, `extractionWarnings[]`) with `temperature: 0` for deterministic extraction. The full schema is in the [build spec, Section 3](./n8n-PO-Matching-Workflow-Spec.md#gemini-prompt).

---

## Business / Validation Rules

| Condition | Outcome |
|---|---|
| No PO found for the extracted PO number | `Rejected` (major — "Missing Purchase Order") |
| Any `major` discrepancy present | `Rejected` |
| Only `minor` discrepancies present, no majors | `Procurement Review` |
| Zero discrepancies | `Ready for Payment` |

**Severity rules:**
- Vendor mismatch, currency mismatch, additional/missing line items, quantity mismatch, unit-price mismatch, invoice total exceeding PO value → always `major`.
- Amount-field mismatches (net/tax/gross) within **±2% tolerance** of the PO value → `minor`; beyond that → `major`.

---

## Bonus Features Implemented

- ✅ **Tolerance-based validation** — ±2% variance band on amount fields (configurable `TOLERANCE` constant in the Discrepancy Detection node).
- ✅ **Slack notifications** — automatic alert to Procurement on any invoice requiring review, plus a separate Slack channel alert on unrecoverable workflow errors.
- ✅ **Retry and failure handling** — retry-on-fail (2–3 attempts) enabled on the Gemini call and both Airtable write nodes; a dedicated Error Handler workflow catches anything that still fails.
- ✅ **Comprehensive logging** — every unhandled exception is written to a dedicated `Errors` table with workflow, node, message, and execution ID for traceability.

Not implemented (documented as future work below): three-way matching against Goods Receipt Notes, configurable per-vendor approval thresholds, duplicate invoice detection, multi-currency conversion (currency *mismatch* is detected, but no FX conversion is performed), and OCR for scanned/image-only invoices.

---

## Assumptions Made

1. **`Errors` table** — added to the Airtable schema; required by the "log to a dedicated Errors table" requirement but absent from the original 3-table brief.
2. **`Audit Log` table** — added; required by the "maintain an audit trail" requirement but likewise absent from the original schema.
3. **Confidence threshold of 0.7** — the spec doesn't define a numeric "low confidence" cutoff; this is a documented, configurable constant in the Parse & Validate node.
4. **±2% tolerance for amount discrepancies** — implements the optional bonus "tolerance-based validation" requirement; adjustable via the `TOLERANCE` constant.
5. **Airtable attachment upload uses a separate HTTP Request node** — n8n's built-in Airtable node only accepts a public URL for attachment fields, not raw binary; Airtable's direct-upload Content API is called instead.
6. **Approval trigger source** — the spec doesn't define the exact review UI; this implementation assumes Airtable fields (`Reviewer Approved` / `Reviewer Rejected`) are updated and the Airtable trigger node watches those changes using the `Last Updated` scope.
7. **No public approval endpoint** — the approval workflow is started by Airtable field changes, so there is no exposed approval endpoint to secure for this step.
8. **Gmail search filter `has:attachment filename:pdf`** is a soft pre-filter for efficiency; the actual gate is the code-level MIME-type check, since Gmail's search syntax can't guarantee attachment content type.
9. **Single PO per invoice** — the matching logic assumes one PO number per invoice (no split-PO / multi-PO invoices).
10. **Line items matched by description string** — since no shared line-item ID exists between AI-extracted invoice data and PO records, matching is done via case-insensitive, trimmed description comparison; this can misfire if a vendor renames an item between the PO and the invoice.

---

## Testing With Sample Data

Sample Purchase Orders and supplier invoice PDFs used for testing are included under `/samples`:
- `samples/purchase-orders.csv` — seed data for the `Purchase Orders` and `Line Items` tables.
- `samples/invoices/` — supplier invoice PDFs covering: an exact match, a minor amount variance (within tolerance), a major vendor/quantity mismatch, and an invoice with no matching PO.

To test end-to-end: import the seed POs into Airtable, then email each sample invoice PDF to the monitored inbox and watch the `Invoices` table populate with the corresponding `Validation Status`.

---

## Known Limitations & Future Improvements

- No OCR fallback for scanned/image-only invoice PDFs (text extraction assumes a text layer is present).
- No duplicate-invoice detection (the same invoice number/PDF could be processed twice if emailed twice).
- No multi-currency conversion — a currency mismatch is flagged as a discrepancy rather than reconciled via an FX rate.
- Approval decisions currently come from Airtable field updates; there's no built-in reviewer identity/authentication beyond whatever process updates the Airtable record.
- Three-way matching against a Goods Receipt Note is not implemented.
