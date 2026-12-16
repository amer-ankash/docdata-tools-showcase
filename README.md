# DocData Tools: sample inputs and outputs

Example inputs and outputs for the [DocData Tools](https://apify.com/docdata-tools) Actors on Apify Store. Use them to see the exact data shape before you run a tool, or to build an integration (Make, Zapier, n8n, API, MCP) against it.

This repository contains **sample data only, no source code**. All people, companies and documents in it are fictional.

| Tool | Input | Output |
|---|---|---|
| [CRM Lead List Auditor & Deduplicator](https://apify.com/docdata-tools/lead-list-auditor) | [`input.json`](lead-list-auditor/input.json), [`input-leads.csv`](lead-list-auditor/input-leads.csv) | [`output-clean.csv`](lead-list-auditor/output-clean.csv), [`output-rejected.csv`](lead-list-auditor/output-rejected.csv), [`output-summary.json`](lead-list-auditor/output-summary.json) |
| [PDF & Image to Structured JSON (OCR + Tables)](https://apify.com/docdata-tools/pdf-to-json) | [`input.json`](pdf-to-json/input.json), [`invoice-2026-001.pdf`](pdf-to-json/invoice-2026-001.pdf) | [`output.json`](pdf-to-json/output.json) |
| [Website Screenshot & PDF](https://apify.com/docdata-tools/website-screenshot) | [`input.json`](website-screenshot/input.json) | [`output.json`](website-screenshot/output.json) |

## CRM Lead List Auditor & Deduplicator

`input-leads.csv` has 14 leads that trigger every rule. With the settings in `input.json` (targets CEO, Founder, Head of Marketing, Marketing Director; max 3 contacts per company) the run keeps **5 of 14 rows** from **3 companies**:

| Reject reason | Example in the sample |
|---|---|
| `duplicate_email` | `Anna.Schmidt@…` repeats an earlier address in a different case |
| `role_email` | `info@`, `support@` |
| `invalid_email` | `gina.koch@contoso` (no top-level domain) |
| `missing_email` | row without an address |
| `excluded_title` | Marketing Assistant |
| `title_not_matched` | Software Engineer, VP Sales, Sr. Marketing Manager |

Every rejected row keeps its original columns plus `rowNumber`, `rejectReason` and `rejectDetail`, so you can fix and re-import it. Clean rows get `matchedTitle` and `companyKey` (website domain, else business email domain, else company name).

## PDF & Image to Structured JSON

One dataset item per file. Page 1 is read from the PDF text layer and its table is returned both as `rows` and as key/value `records`. Page 2 is a scanned page, so it went through OCR (`method: "ocr"`). Billing follows the same split: text pages and OCR pages are separate events.

## Website Screenshot & PDF

One dataset item per URL × device. The image or PDF is stored in the run's key-value store under `key`, with a direct `screenshotUrl`. Pages that return HTTP 400 or higher get an `error` and are not charged. The outputs in this folder are illustrative: byte sizes and store IDs differ per run.

---

Questions or feature requests: use the **Issues** tab on the tool's Apify Store page.
