# Multi-Agent AI Operations Hub

**n8n v1.1** · **OpenAI** · **Supabase `pgvector`** · **8 / 8 Regression Verified (`20,905 ms`)**

A production AI operations workspace on `husseini.app.n8n.cloud` that classifies incoming requests at a single webhook front door and routes them to specialized agents for sales qualification, support operations, and knowledge-base retrieval—paired with live intake forms, automated regression grading, and global error alerting.

**Interactive Demo Console:** `https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/`

---

## 1. Interactive Front-Door Console

Visitors and operators can test intent classification without touching n8n or exposing credentials. Preview Mode simulates all four routing scenarios in one click, while Live Webhook Mode posts directly to the router with API-key authentication (kept redacted in public documentation and shared privately at handover).

<img src="01-demo-console-preview.jpg" alt="Multi-Agent AI Operations Hub Console" width="90%" />

---

## 2. Intent Routing & Knowledge-Base Retrieval

`Multi-Agent Front-Door Router - Husseini` validates incoming payloads, reads environment settings (`env`, `base_url`, and webhook paths) from a centralized `Config` node, classifies intent with `gpt-4.1-mini` (`temp 0`), dispatches child agents over native `Execute Sub-workflow` nodes (`Source: Database`), and normalizes branch outputs through `Edit Fields1` (`sales` / `sales_lead_agent`), `Edit Fields2` (`support` / `support_ops_agent`), and `Edit Fields3` (`rag` / `knowledge_base_rag`). Each branch stamps `status: success` with `Include Other Input Fields` enabled and feeds `Return Routed Response` (`First Incoming Item`). Knowledge retrieval runs on Supabase `pgvector` (`documents` table, `match_documents` RPC function, OpenAI `text-embedding-3-small`, `1536` dimensions) and returns `status`, `agent`, and `answer` via `Format RAG Output`.

<img src="02-front-door-router-rag-execution.jpg" alt="Front-Door Router and RAG Execution" width="90%" />

---

## 3. Automated Sales Lead Qualification

Qualified sales inquiries flow into `AI Lead Pipeline - Husseini`, which normalizes both webhook and sub-workflow payloads through `Normalize Lead Input` (`$json.body ?? $json`), checks for duplicate emails, scores company fit and urgency with `Retry On Fail` (`3 x 5000 ms`) and `Auto-Fix Format` (`gpt-4.1-mini`, temperature `0`) on `Parse Lead Score JSON`, updates the CRM record, triggers alerts for high-priority leads, and queues follow-up communication.

<img src="06-sales-lead-pipeline-execution.jpg" alt="Sales Lead Pipeline Execution" width="90%" />

---

## 4. Automated Regression Suite (`8 / 8 PASS` · `20,905 ms`)

`Eval & Regression Test Runner (v1.0) - Husseini, generates dynamic timestamped emails in `Prepare Dynamic Inputs`, records per-request timing in `Stamp Start` before each HTTP call, and grades explicit route priority inside `Assert & Grade`.

<img src="07-eval-regression-runner.jpg" alt="Eval and Regression Test Runner" width="90%" />

---

## 5. Graded Test Cases & Latency Benchmarks

Every route—including empty-payload validation, general triage, FAQ retrieval, anti-hallucination fallback, support triage, new sales lead creation, invalid API-key rejection, and malformed JSON handling—passed end to end in `20,905 ms` total: `TC-01-VALIDATION` (`239 ms`), `TC-02-GENERAL` (`3,213 ms`), `TC-03-RAG-FAQ` (`4,117 ms`), `TC-04-RAG-FALLBACK` (`3,564 ms`), `TC-05-SUPPORT` (`3,355 ms`), `TC-06-SALES-NEW` (`6,119 ms`), `TC-07-AUTH-INVALID` (`77 ms`), and `TC-08-BAD-JSON` (`221 ms`).

| Milestone | Classifier Model | Agent Transport | Total Latency (8 Cases) | Result |
| :--- | :--- | :--- | ---: | :--- |
| Baseline router | `gpt-6.1-terra` | HTTP self-calls | `53,494 ms` | `8 / 8 PASS` |
| Classifier swap | `gpt-4.1-mini` (`temp 0`) | HTTP self-calls | `49,894 ms` | `8 / 8 PASS` |
| Centralized `Config` node | `gpt-4.1-mini` (`temp 0`) | HTTP self-calls (`Config` URLs) | `69,702 ms` | `8 / 8 PASS` |
| **v1.1 Native Sub-Workflows** | **`gpt-4.1-mini` (`temp 0`)** | **Native `Execute Sub-workflow`** | **`20,905 ms`** | **`8 / 8 PASS` (`0` error emails)** |

| Test Case | Latency | Status |
| :--- | ---: | :--- |
| `TC-01-VALIDATION` | `239 ms` | `PASS` |
| `TC-02-GENERAL` | `3,213 ms` | `PASS` |
| `TC-03-RAG-FAQ` | `4,117 ms` | `PASS` |
| `TC-04-RAG-FALLBACK` | `3,564 ms` | `PASS` |
| `TC-05-SUPPORT` | `3,355 ms` | `PASS` |
| `TC-06-SALES-NEW` | `6,119 ms` | `PASS` |
| `TC-07-AUTH-INVALID` | `77 ms` | `PASS` |
| `TC-08-BAD-JSON` | `221 ms` | `PASS` |
| **Total (`Sum`)** | **`20,905 ms`** | **`8 / 8 PASS`** |

<img src="08-airtable-eval-results.jpg" alt="Airtable Test Cases - 8 of 8 PASS" width="90%" />

---

## 6. Router Telemetry & Confidence Monitoring

Operations leads can track route volume and classifier confidence from a single executive view. The snapshot below captures `77` routed requests across Sales, Support, Knowledge Base, and General triage with an average classifier confidence of `0.99`.

<img src="09-airtable-leads-dashboard.jpg" alt="Executive Operations Router Logs Dashboard" width="90%" />

---

## 7. Client Lead Pipeline Overview

Sales managers get real-time visibility into lead status distribution, priority tiers, and follow-up activity—showing `43` total leads, `4` hot leads, and `12` automated follow-ups sent in the captured run.

<img src="10-airtable-router-logs-dashboard.jpg" alt="Executive Operations Client Leads Dashboard" width="90%" />

---


## Production Forms & Exported Workflows

All three public forms open directly in any browser and do not require `x-api-key`:

- **Smart Invoice Processing & Approval:** https://husseini.app.n8n.cloud/form/bd85174e-a428-4c96-a65c-be04ca4e89a4
- **AI Meeting Notes & Action-Item Extractor:** https://husseini.app.n8n.cloud/form/abe74bf3-ead6-41bf-868d-5130921e12f5
- **Knowledge-Base FAQ PDF Upload:** https://husseini.app.n8n.cloud/form/f096c867-f955-4d07-acce-cdbe133b6697

Webhook endpoints (for `POST` clients and Live Webhook Mode; `x-api-key` header required):

- **Knowledge-Base RAG Query Webhook (`POST`, requires `x-api-key` header):** `https://husseini.app.n8n.cloud/webhook/b9b7f5f6-e88a-42d6-9489-9f1dd32af898`
- **Multi-Agent Front-Door Router Webhook (`POST`, requires `x-api-key` header):** `https://husseini.app.n8n.cloud/webhook/8cdb66f2-8528-4003-b905-64ac2ffb5a74`


| Workflow | Exported File | Role |
| --- | --- | --- |
| `Multi-Agent Front-Door Router - Husseini` | `Multi-Agent Front-Door Router - Husseini.json` | Unified intent router, `Config` node, native `Execute Sub-workflow` dispatch & response normalizer |
| `Eval & Regression Test Runner (v1.0) - Husseini` | `Eval & Regression Test Runner (v1.0) - Husseini.json` | Automated 8-case regression & latency runner |
| `Global Error Alert Handler-Husseini` | `Global Error Alert Handler-Husseini.json` | Runtime failure capture across live workflows |
| `Smart Invoice Processing & Approval` | `Smart Invoice Processing & Approval System-Husseini.json` | Invoice/receipt extraction & approval routing |
| `AI Meeting Notes & Action-Item Extractor` | `AI Meeting Notes & Action-Item Extractor-Husseini.json` | Meeting notes to structured action items |
| `AI Knowledge-Base RAG Agent - Husseini` | `AI Knowledge-Base RAG Agent - Husseini.json` | Supabase `pgvector` retrieval (`documents` / `match_documents`) & `Format RAG Output` |
| `AI Customer Support & Order Ops Agent - Husseini` | `AI Customer Support & Order Ops Agent - Husseini.json` | `Normalize Support Input` & downstream handler for `support` / `support_ops_agent` |
| `AI Lead Pipeline - Husseini` | `AI Lead Pipeline - Husseini.json` | `Normalize Lead Input` & downstream handler for `sales` / `sales_lead_agent` |
| `Human-in-the-Loop Approvals - Husseini` | `Human-in-the-Loop Approvals - Husseini.json` | Reusable Gmail approval sub-workflow pausing outreach for Approve/Decline clicks and updating lead `Status` in `Client Leads Tracker - Husseini` |

### Hardening Updates (2026-12-24)

- Hardened AI Lead Pipeline - Husseini.json: skips free email domains via Prepare Target URL, caps read_website at 6000 ms, and limits Qualify & Score Lead (AI) to 3 iterations with strict JSON output.
- Wired AI Knowledge-Base RAG Agent - Husseini.json and Human-in-the-Loop Approvals - Husseini.json on Hot and Warm leads before Send AI Outreach Email.
- Removed the Schedule Trigger from Eval & Regression Test Runner (v1.0) - Husseini.json so it stays strictly manual-only and unpublished.

## Built-In n8n Data Table Schemas

Workflow .json exports do not include built-in n8n Data Table definitions or rows. Clean header-only CSV files (exported without system columns id, createdAt, or updatedAt) are stored in the repository root for fast workspace recovery:
• Store Orders.csv (3 columns) — order lookup records for AI Customer Support & Order Ops Agent - Husseini.json
• Escalations.csv (5 columns) — support escalation tracking
• Expenses & Invoices AI.csv (13 columns) — invoice and expense extraction records
• Meeting Action Items AI.csv (6 columns) — extracted meeting tasks for AI Meeting Notes & Action-Item Extractor-Hussieni.json

### Restoring on a Fresh n8n Workspace

- Open Data Tables in n8n, create each table with its matching name above, and use Import CSV with the corresponding .csv file from this repository.
- Import each workflow .json via Import from File.
- Reconnect credentials (OpenAI, Airtable, Gmail, Telegram, and Header Auth), since .json exports intentionally omit secret keys and tokens.
- Confirm Error Workflow points to Global Error Alert Handler-Husseini in each active workflow's Settings, and leave Eval & Regression Test Runner (v1.0) - Husseini.json manual-only.

### Hardening Updates (2026-12-21)

- AI Knowledge-Base RAG Agent (AI Knowledge-Base RAG Agent - Husseini.json, 10.83 KB): Accepts {"message": "..."} on its live webhook endpoint and escapes newlines/quotes in Return RAG Answer via JSON.stringify($json.output ?? $json.answer ?? "") (200 OK verified in 7,167 ms).
- Smart Invoice Processing & Approval (Smart Invoice Processing & Approval System-Husseini.json, 31.39 KB): Supports both PDF uploads (via If1 MIME check + Extract from PDF + text chain) and PNG/JPG images, with binary re-attachment (Invoice_File) before Gmail delivery.
- AI Meeting Notes & Action-Item Extractor (AI Meeting Notes & Action-Item Extractor-Husseini.json, 10.45 KB): Outputs exact "TBD" when owner or deadline is omitted and bare "Low"/"Medium"/"High" (default "Medium") for priority across both Meeting Action Items AI rows and the HTML recap email.
- Smart Invoice: Safe number/string parsing, invoice_number duplicate guard, and 3 x 5000 ms retries on Qualify & Score Lead (AI) and Auto-Fix Format (gpt-4.1-mini, temperature: 0) on Parse Lead Score JSON.
- AI Lead Pipeline: Test domain redirect to a placeholder test address on both gate nodes, 3 x 5000 ms retries on Qualify & Score Lead (AI), and Auto-Fix Format (gpt-4.1-mini, temperature: 0) on Parse Lead Score JSON.
- AI Meeting Notes: 3 x 5000 ms retries; Execute once off on Insert row; On for Send a message.
- AI Customer Support & Order Ops Agent: 3 x 5000 ms retries (On Error: Stop Workflow) on the AI Agent, Get row(s), Log Escalation Ticket, and Email Support Alert; order_id + reason duplicate-escalation guard (Escalations Get row(s) with Always Output Data: ON -> If check routing duplicates straight to Respond Escalated).
- Multi-Agent Front-Door Router: 3 x 5000 ms retries on Classify Intent and Log Router Trace (On Error: Continue), plus native Execute Sub-workflow calls for Call Sales Agent, Call Support Agent, and Call RAG Knowledge Base Agent (On Error: Stop Workflow).
- AI Knowledge-Base RAG Agent: 3 x 5000 ms retries (On Error: Stop Workflow) on Search records, HTTP Request (saved Header Auth account), and Airtable Update1.
- Eval & Regression Test Runner (v1.0): Kept manual-only; 3 x 5000 ms retries.
- Global Error Alert Handler: 3 x 5000 ms retries with On Error: Continue on Send a message (Gmail) and Send a text message (Telegram) so a Gmail outage never blocks Telegram alerts. All live workflows link to Global Error Alert Handler-Husseini.

### Messaging Front-Door Adapter & RAG Bridge (2026-12-22)

• Messaging Front-Door Adapter (Messaging Front-Door Adapter - Husseini.json, 3.95 KB): Added a 4-node Telegram wrapper (Telegram Trigger -> Edit Fields -> Execute Sub-workflow -> Send a text message) that packs incoming messages into requestBody (channel, sender, message), calls Multi-Agent Front-Door Router - Husseini, attaches Global Error Alert Handler-Husseini, and sends replies back with Append n8n Attribution disabled.
• Multi-Agent Front-Door Router (Multi-Agent Front-Door Router - Husseini.json, 26.62 KB): Added an Edit Fields bridge node (Include Other Input Fields enabled) on the knowledge-base branch before Call RAG Knowledge Agent to restore message and query from the initial Edit Fields node after Classify Intent runs; verified live end-to-end refund-policy Q&A in Telegram (Husseini Lead Alerts) without editing child RAG, Sales, or Support workflows.

Email & CRM Front-Door Adapters (2026-12-23)

• Published Email Front-Door Adapter (Email Front-Door Adapter.json, 5.08 KB): 4-node Gmail wrapper (Gmail Trigger polling every 5 minutes, Max Emails per Poll: 1, Simplify off, loop/platform search filter -> Edit Fields normalizing requestBody { channel, sender, message } and collapsing quoted/whitespace text -> Execute Sub-workflow calling Multi-Agent Front-Door Router - Husseini -> Gmail Draft -> Create threaded reply), wired to Global Error Alert Handler-Husseini.
• Published CRM Webhook Front-Door Adapter - Husseini: 4-node authenticated webhook wrapper (Webhook POST at /webhook/crm-front-door guarded by Header Auth x-api-key -> Edit Fields mapping crm_source, contact_email/contact_id, and subject/note/message into requestBody { channel, sender, message } -> Execute Sub-workflow calling Multi-Agent Front-Door Router - Husseini -> Respond to Webhook returning { ok: true, channel, sender, reply } with nullish fallback across RAG text replies and structured Sales/Support objects), wired to Global Error Alert Handler-Husseini.
• Verified authenticated POST (200 OK, 17577 ms, route: "sales", agent: "sales_lead_agent") and unauthenticated rejection (403 Forbidden, 1151 ms) in Hoppscotch without modifying child workflows, and removed the synthetic Airtable test record afterward.

Cross-Channel Routing & Lead Pipeline Polish (2026-12-23)

• Added a bridge step before Call Sales Agent inside Multi-Agent Front-Door Router - Husseini so channel, sender, and message carry through across sub-workflow adapters and direct webhook intake alike, and added execution checks on the knowledge-base bridge step.
• Updated AI Lead Pipeline - Husseini to unwrap nested payload fields in Normalize Lead Input, match score updates by the created Airtable record ID instead of email, and fill Name, Email, and Message fallbacks on non-form channels.
• Bound Telegram Hot Lead Alert, Email Hot Lead Alert, Test Mode Gate - Outreach, and Test Mode Gate - Polite to the updated Airtable record and normalized input, fixed the blocked-domain regex, stripped stray leading equals signs on email fields, and turned off default attribution footers.
• Verified with an 8/8 regression pass (30,915 ms total latency, zero error alerts), a live grounded refund-policy reply in Telegram, and a fresh CRM Webhook smoke test populating the recipient tag and derived lead name cleanly.

### Production Hardening Pass (2026-12-25)

Refreshed all 12 core workflow exports in the repository with tighter input guards, retry settings, and error isolation:

- **Front-Door Adapters:** Updated **Email Front-Door Adapter** (5-minute mail polling on **Stop Workflow**, normalized reply text, and continue-on-error draft creation), **Messaging Front-Door Adapter - Husseini** (message-only Telegram updates with file downloads off, 3,500-character input cap with caption fallback, per-item router calls with retry and error-branch fallback, and 4,000-character plain-text replies), and **CRM Webhook Front-Door Adapter - Husseini** (authenticated POST requests, blank-subject filtering, 3,500-character message cap, per-item router calls with retry and error-branch fallback, and capped plain-text JSON responses).
- **Approvals & Error Handling:** Updated **Human-in-the-Loop Approvals - Husseini** (sanitized approval emails with a 72-hour wait limit, strict boolean approval checks, retry-protected updates to **Client Leads** inside **Client Leads Tracker - Husseini**, and a matching `approved`, `record_id`, and `draft_message` return shape on both branches) and **Global Error Alert Handler-Husseini** (`Bearer` and `sk-` token redaction, newline-stripped subjects, plain-text Gmail and Telegram alerts with retry and continue-on-error guards, and no self-referencing error workflow).
- **Core Agents & Evaluation:** Synced hardened exports for **Multi-Agent Front-Door Router - Husseini**, **AI Lead Pipeline - Husseini**, **AI Knowledge-Base RAG Agent - Husseini**, **AI Customer Support & Order Ops Agent - Husseini**, **AI Meeting Notes & Action-Item Extractor-Husseini** (`gpt-4.1-mini` at temperature `0.0`), **Smart Invoice Processing & Approval System-Hussieni**, and **Eval & Regression Test Runner (v1.0) - Husseini** (kept unpublished and manual-only).
