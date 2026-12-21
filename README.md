# Multi-Agent AI Operations Hub

**n8n v1.0** · **OpenAI** · **Supabase `pgvector`** · **6 / 6 Regression Verified**

A production AI operations workspace on `husseini.app.n8n.cloud` that classifies incoming requests at a single webhook front door and routes them to specialized agents for sales qualification, support operations, and knowledge-base retrieval—paired with live intake forms, automated regression grading, and global error alerting.

**Interactive Demo Console:** [hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub](https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/)

---

## 1. Interactive Front-Door Console

Visitors and operators can test intent classification without touching n8n or exposing credentials. Preview Mode simulates all four routing scenarios in one click, while Live Webhook Mode posts directly to the router with `x-api-key` authentication (kept redacted in public documentation and shared privately at handover).

<img src="01-demo-console-preview.jpg" alt="Multi-Agent AI Operations Hub Console" width="90%" />

---

## 2. Intent Routing & Knowledge-Base Retrieval

`Multi-Agent Front-Door Router - Husseini` (`QGbIK5VyPo9K1dS6`) validates incoming payloads, classifies intent, and normalizes branch outputs through `Edit Fields1` (`a8ae2a`: `sales` / `sales_lead_agent`), `Edit Fields2` (`a008fd`: `support` / `support_ops_agent`), and `Edit Fields3` (`739830`: `rag` / `knowledge_base_rag`). Each branch stamps `status: success` with `Include Other Input Fields` enabled and feeds `Return Routed Response` (`First Incoming Item`). Knowledge retrieval runs on Supabase `pgvector` (`documents` table, `match_documents` RPC function, OpenAI `text-embedding-3-small`, `1536` dimensions).

<img src="02-front-door-router-rag-execution.jpg" alt="Front-Door Router and RAG Execution" width="90%" />

---

## 3. Automated Sales Lead Qualification

Qualified sales inquiries flow into `AI Lead Pipeline - Husseini` (`AI Lead Pipeline - Husseini_115834.json`), which checks for duplicate emails, scores company fit and urgency, updates the CRM record, triggers alerts for high-priority leads, and queues follow-up communication.

<img src="06-sales-lead-pipeline-execution.jpg" alt="Sales Lead Pipeline Execution" width="90%" />

---

## 4. Automated Regression Suite (`6 / 6 PASS` — `44,147 ms`)

`Eval & Regression Test Runner (v1.0) - Husseini` (`uuSZKYJCDtCe8MR3`) generates dynamic timestamped emails in `Prepare Dynamic Inputs`, records per-request timing in `Stamp Start` before each HTTP call, and grades explicit route priority inside `Assert & Grade`.

<img src="07-eval-regression-runner.jpg" alt="Eval and Regression Test Runner" width="90%" />

---

## 5. Graded Test Cases & Latency Benchmarks

Every route—including empty-payload validation, general triage, FAQ retrieval, anti-hallucination fallback, support triage, and new sales lead creation—passed end to end in `44,147 ms` total: `TC-01-VALIDATION` (`327 ms`), `TC-02-GENERAL` (`2,674 ms`), `TC-03-RAG-FAQ` (`8,420 ms`), `TC-04-RAG-FALLBACK` (`8,973 ms`), `TC-05-SUPPORT` (`8,546 ms`), and `TC-06-SALES-NEW` (`15,207 ms`).

<img src="08-airtable-eval-results.jpg" alt="Airtable Test Cases — 6 of 6 PASS" width="90%" />

---

## 6. Router Telemetry & Confidence Monitoring

Operations leads can track route volume and classifier confidence from a single executive view. The snapshot below captures `77` routed requests across Sales, Support, Knowledge Base, and General triage with an average classifier confidence of `0.99`.

<img src="09-airtable-leads-dashboard.jpg" alt="Executive Operations Router Logs Dashboard" width="90%" />

---

## 7. Client Lead Pipeline Overview

Sales managers get real-time visibility into lead status distribution, priority tiers, and follow-up activity—showing `43` total leads, `4` hot leads, and `12` automated follow-ups sent in the captured run.

<img src="10-airtable-router-logs-dashboard.jpg" alt="Executive Operations Client Leads Dashboard" width="90%" />

---

## Live Production Forms & Exported Workflows

Public intake forms do not require `x-api-key`:

- **Smart Invoice Processing & Approval:** https://husseini.app.n8n.cloud/form/bd85174e-a428-4c96-a65c-be04ca4e89a4
 - **AI Meeting Notes & Action-Item Extractor:** https://husseini.app.n8n.cloud/form/abe74bf3-ead6-41bf-868d-5130921e12f5
- **Knowledge-Base FAQ PDF Upload:** https://husseini.app.n8n.cloud/form/f096c867-f955-4d07-acce-cdbe133b6697

- **Knowledge-Base RAG Query Webhook (`POST`, requires `x-api-key` header):** `https://husseini.app.n8n.cloud/webhook/b9b7f5f6-e88a-42d6-9489-9f1dd32af898`

- **Multi-Agent Front-Door Router Webhook (`POST`, requires `x-api-key` header):** `https://husseini.app.n8n.cloud/webhook/8cdb66f2-8528-4003-b905-64ac2ffb5a74`

| Workflow | Exported File | ID / Role |
| :--- | :--- | :--- |
| Multi-Agent Front-Door Router - Husseini | `Multi-Agent Front-Door Router - Husseini_115854.json` | `QGbIK5VyPo9K1dS6` — Unified intent router & response normalizer |
| Eval & Regression Test Runner (v1.0) - Husseini | `Eval & Regression Test Runner (v1.0) - Husseini_115657.json` | `uuSZKYJCDtCe8MR3` — Automated 6-case regression & latency runner |
| Global Error Alert Handler-Husseini | `Global Error Alert Handler_030501.json` | `xt1DDX75McJR5JBh` — Runtime failure capture across live workflows |
| Smart Invoice Processing & Approval | `Smart Invoice Processing & Approval System-Hussieni.json` | `Y4PxTtis6kqGVr5k` | Invoice/receipt extraction & approval routing |
| AI Meeting Notes & Action-Item Extractor | `AI Meeting Notes & Action-Item Extractor-Husseini.json` | `WWMCTcKYANOnPQv3` | Meeting notes to structured action items |
| AI Knowledge-Base RAG Agent - Husseini | `AI Knowledge-Base RAG Agent - Husseini_115817.json` | Supabase `pgvector` retrieval (`documents` / `match_documents`) |
| AI Customer Support & Order Ops Agent - Husseini | `AI Customer Support & Order Ops Agent - Husseini.json` | Downstream handler for `support` / `support_ops_agent` |
| AI Lead Pipeline - Husseini | `AI Lead Pipeline - Husseini.json` | Downstream handler for `sales` / `sales_lead_agent` |


### Hardening Updates (2026-12-21)

- **Smart Invoice (`Y4PxTtis6kqGVr5k`)**: Safe number/string parsing, `invoice_number` duplicate guard, and `3 x 5000 ms` retries.
- **AI Lead Pipeline (`skfakNpWw67vLO4P`)**: `.test` domain redirect to `hussieni.aiops@gmail.com` on both gate nodes and `3 x 5000 ms` retries.
- **AI Meeting Notes (`WWMCTcKYANOnPQv3`)**: `3 x 5000 ms` retries (`Execute Once` off on `Insert row`, on for `Send a message`).
- **AI Customer Support & Order Ops Agent (`QxFpQull7UWVObsC`)**: `3 x 5000 ms` retries (`On Error: Stop Workflow`) on the AI Agent, `Get row(s)`, `Log Escalation Ticket`, and `Email Support Escalation Alert`; `order_id` + `reason` duplicate-escalation guard (`Escalations` `Get row(s)` with `Always Output Data: ON` + `OR` `If` check routing duplicates straight to `Respond Escalated`).
- **Multi-Agent Front-Door Router (`QGbIK5VyPo9K1dS6`)**: `3 x 5000 ms` retries on `Classify Intent`, `Log Router Trace` (`On Error: Continue`), `Call Sales Agent`, `Call Support Agent`, and `Call RAG Knowledge Agent` (`On Error: Stop Workflow`).
- **AI Knowledge-Base RAG Agent (`cGjKhbcEY8XdQHmv`)**: `3 x 5000 ms` retries (`On Error: Stop Workflow`) on `Knowledge Base RAG Agent`.
- **Eval & Regression Test Runner (v1.0) (`uuSZKYJCDtCe8MR3`)**: Kept manual-only; `3 x 5000 ms` retries (`On Error: Stop Workflow`) on `Search records`, `HTTP Request` (saved `Header Auth account`), and `Airtable Update1`.
- **Global Error Alert Handler (`xt1DDX75McJR5JBh`)**: `3 x 5000 ms` retries with `On Error: Continue` on `Send a message` (Gmail) and `Send a text message` (Telegram) so a Gmail outage never blocks Telegram alerts.
- All 7 link to `Global Error Alert Handler-Husseini`.
- - Post-hardening manual regression run (`2026-12-21`): `6/6 PASS` (`TC-01-VALIDATION` through `TC-06-SALES-NEW`, `59,265 ms` total latency); synthetic rows cleared from `Escalations`.

![Customer Support escalation deduplication path (ID #307; lookup_order tool error handled gracefully by the agent)](11-customer-support-escalation-dedupe.jpg)

![Post-hardening eval regression run — all nodes green (ID #297)](12-eval-regression-post-hardening.jpg)



## v1.1 Upgrades (Completed — 2026-12-21)

- Centralized `env`, `base_url`, and agent webhook paths inside a single `Config` node in `Multi-Agent Front-Door Router - Husseini` (`QGbIK5VyPo9K1dS6`).
- Replaced downstream HTTP self-calls (`Call Sales Agent`, `Call Support Agent`, and `Call RAG Knowledge Agent`) with native `Execute Sub-workflow` nodes backed by `When Executed by Another Workflow` triggers and input normalization across all three child agents while keeping webhook endpoints live.
- Added `Retry On Fail` (`3 x 5000 ms`) on `Qualify & Score Lead (AI)` and `Auto-Fix Format` (`gpt-4.1-mini`) on `Parse Lead Score JSON` inside `AI Lead Pipeline - Husseini` (`skfakNpWw67vLO4P`).
- Post-upgrade manual regression run (`2026-12-21`): `8/8 PASS` with zero error alerts (`20,905 ms` total latency, down from `69,702 ms` over HTTP self-calls); `Escalations` table verified empty (`0` rows).






