# Multi-Agent AI Operations Hub (n8n + OpenAI + Airtable)

**Turn slow inbound replies, repetitive support tickets, and internal SOP lookups into a 24/7 automated revenue and operations engine—cutting lead response time to under 5 seconds and resolving routine inquiries without human intervention.**

Built in **n8n**, this production-grade multi-agent architecture classifies incoming webhooks by intent (`sales`, `support`, `knowledge_base`, or `general`), enforces input validation and API security guardrails, logs real-time observability traces to **Airtable**, and routes requests to specialized downstream AI agents for lead qualification, automated follow-ups, order support, and document-grounded RAG retrieval.

---

## System Architecture

The system follows an **Orchestrator + Specialized Sub-Agents** pattern separated into modular workflows with active 24/7 health monitoring:

```text
[Client / Web Form / API]
           │  (POST + x-api-key Header Auth)
           ▼
┌─────────────────────────────────────────────────────────────────────────┐
│ 1. Multi-Agent Front-Door Router (v1.5.0)                               │
│    • Header Auth Gate (403 on missing/invalid key)                      │
│    • Empty-Message Guardrail (400 on blank payload)                     │
│    • LLM Intent Classifier ("sales" | "support" | "knowledge_base" | "general")
│    • Parallel Observability Trace -> Airtable Router Logs               │
└──────┬───────────────────┬─────────────────────┬──────────────────┬─────┘
       │                   │                     │                  │
 route: sales        route: support      route: knowledge_base  route: general
       │                   │                     │                  │
       ▼                   ▼                     ▼                  ▼
┌──────────────┐   ┌───────────────┐   ┌──────────────────┐  ┌─────────────┐
│ 2. AI Lead   │   │ 4. AI Customer│   │ 5. AI Knowledge- │  │ Immediate   │
│ Pipeline     │   │ Support &     │   │ Base RAG Agent   │  │ 200 Triage  │
│ Lego 1-4     │   │ Order Ops     │   │ (v1.0.2)         │  │ Reply (No   │
│ (v1.8.0)     │   │ Agent (v1.2)  │   │ • PDF Form Ingest│  │ CRM/LLM     │
│ • Airtable   │   │ • Order Lookup│   │ • Vector Store   │  │ overhead)   │
│   Dedup      │   │ • Ticket Log  │   │ • Mandatory RAG  │  └─────────────┘
│ • Lead Score │   │ • Escalation  │   │   Retrieval      │
│ • Tier Route │   └───────────────┘   └──────────────────┘
│ • Email Gate │
└──────┬───────┘
       │ 48h scheduled check
       ▼
┌──────────────┐
│ 3. AI Lead   │
│ Pipeline     │
│ 48h Follow-Up│
│ (v1.2.0)     │
└──────────────┘

[6. Global Error Alert Handler] ──► Monitors execution failures across all workflows
[7. Health Check + UptimeRobot] ──► GET /webhook/health (100% uptime, 5-min checks)
```

### Live Production Execution Previews

#### 1. Multi-Agent Front-Door Router (`v1.5.0` — 4-Way Intent Routing)
![Multi-Agent Front-Door Router](Screenshot_20261218_004905_com.huawei.browser_edit_REPLACE_WITH_EXACT_FILENAME.jpg)

#### 2. AI Lead Qualification & Outreach Pipeline (`v1.8.0`)
![AI Lead Pipeline](Screenshot_20261217_181940.jpg)

#### 3. AI Customer Support & Order Ops Agent (`v1.2.0`)
![AI Customer Support Agent](Screenshot_20261217_184308_com.huawei.browser_edit_2986672929898715.jpg)

#### 4. AI Knowledge-Base RAG Agent (`v1.0.2` — PDF Ingestion & Vector Retrieval)
![AI Knowledge-Base RAG Agent](Screenshot_20261218_005348_com.huawei.browser_edit_REPLACE_WITH_EXACT_FILENAME.jpg)

#### 5. 24/7 UptimeRobot Health Monitoring (`100%` Uptime / `543ms` Avg)
![UptimeRobot Health Monitoring](Screenshot_20261217_192305_com.huawei.browser_edit_2989032809691684.jpg)

#### 6. Real-Time Router Observability Dashboard (Airtable)
![Router Observability Dashboard](Screenshot_20261217_204149.jpg)

#### 7. AI Lead Pipeline & CRM Scoring Dashboard (Airtable)
![AI Lead Pipeline Dashboard](Screenshot_20261217_204235_com.huawei.browser_edit_2993417938209649.jpg)

---

## Workflow Inventory

| Workflow File | Version | Role & Core Responsibilities |
| :--- | :--- | :--- |
| **`Multi-Agent Front-Door Router (3).json`** | `v1.5.0` | Entry webhook (`POST /webhook/front-door-router`), Header Auth verification, payload validation, 4-way LLM intent classification, Airtable observability logging, and sub-agent HTTP orchestration. |
| **`AI Lead Pipeline - Lego Blocks 1-4 (1).json`** | `v1.8.0` | Sales agent: checks Airtable for duplicate emails, enriches/scores leads via LLM, updates CRM records, triggers hot-lead alerts, and sends personalized outreach protected by a Test Mode email gate. |
| **`AI Lead Pipeline - 48h Follow-Up (1).json`** | `v1.2.0` | Scheduled follow-up agent: queries uncontacted warm/cold leads after 48 hours and sends automated check-ins through a Test Mode email gate. |
| **`AI Customer Support & Order Ops Agent.json`** | `v1.2.0` | Support agent: looks up customer order records in Airtable, resolves routine order status questions, logs support tickets, and dispatches escalation alerts. |
| **`AI Knowledge-Base RAG Agent.json`** | `v1.0.2` | Knowledge agent: dual-pipeline RAG system with a PDF Form Trigger ingestion pipeline (`text-embedding-3-small` -> Simple Vector Store) and a Header-Auth query webhook enforcing mandatory vector retrieval. |
| **`Global Error Alert Handler.json`** | `v1.0.0` | Centralized error trigger workflow that captures execution failures across all production workflows and alerts the operator immediately. |

---

## Production Engineering & Guardrails

To move beyond a basic prototype into a reliable production system, the following guardrails were engineered and verified:

1. **Perimeter Security (`Header Auth`):** Every public and internal webhook enforces `x-api-key` authentication, rejecting unauthorized requests with `403 Forbidden` before executing downstream nodes.
2. **Pre-LLM Input Validation (`400 Bad Request`):** `If` guardrails trim incoming `message` and `query` strings immediately after webhook ingestion on both the Front-Door Router and RAG Knowledge Agent, blocking empty or whitespace-only payloads before spending LLM tokens.
3. **Mandatory Vector Retrieval Grounding (`RAG Agent`):** The Knowledge-Base RAG Agent enforces a system-level tool-use rule requiring vector store retrieval on every query, grounding policy, pricing, and SOP answers strictly in uploaded PDF documents.
4. **Database Idempotency (Airtable Deduplication):** Before running AI qualification or creating CRM entries, the Sales agent queries `Client Leads` by email and short-circuits duplicate submissions with a clean `200 OK` duplicate response.
5. **Off-Topic Fallback Triage (`general` Route):** Non-business or off-topic queries are classified as `general` and routed to a dedicated Switch fallback branch, returning a `200 OK` triage response without polluting CRM tables or support queues.
6. **Observability & Audit Trail (`Router Logs`):** Every valid classification writes an execution trace (`Execution ID`, `Input Payload`, `Route Decision`, `Confidence`, `Reason`, `Timestamp`) to Airtable in parallel with agent routing.
7. **Outbound Email Bounce Protection (`Test Mode Gate`):** JavaScript `Code` nodes sit directly before every customer-facing Gmail node, redirecting test runs (`TEST_MODE = true`) and dummy domains (`@example.com`, `@test.com`, `@acmecorp.com`) to a safe internal inbox to protect domain sender reputation.
8. **24/7 Synthetic Uptime Monitoring (`UptimeRobot`):** External keyword monitoring checks `GET /webhook/health` every 5 minutes, maintaining **100% uptime** (~543ms average response time).

---

## End-to-End Verification & Edge-Case Test Suite

All endpoints and failure modes were tested via **Hoppscotch** against live n8n Cloud webhooks:

| Test Case | Scenario / Input | HTTP Status | Verified Outcome |
| :--- | :--- | :--- | :--- |
| **Test #1: Sales Routing** | Valid B2B inquiry with company details | `200 OK` | Classified as `sales`, logged in `Router Logs`, scored lead in Airtable, returned JSON summary + score. |
| **Test #2: Support Routing** | Order status inquiry (`ORD-101`) | `200 OK` | Classified as `support`, queried Airtable order records, returned support resolution. |
| **Test #3: RAG Knowledge Routing** | Company policy / SOP question (`knowledge_base`) | `200 OK` | Classified as `knowledge_base`, routed to RAG Agent, retrieved embedded PDF chunks, returned grounded answer. |
| **Test #4: Observability** | Inspect Airtable `Router Logs` post-run | Verified | Recorded `Execution ID`, raw payload, `Route Decision`, `Confidence`, and ISO timestamp. |
| **Test #5: Idempotency** | Duplicate lead email submission | `200 OK` | Caught existing Airtable record and returned `duplicate` status without creating a second row or burning LLM tokens. |
| **Test #6: Empty Payload** | Whitespace-only `"message": " "` | `400 Bad Request` | Blocked at input validation `If` node before hitting `Classify Intent` or RAG retrieval. |
| **Test #7: Unauthorized** | Missing or invalid `x-api-key` header | `403 Forbidden` | Rejected at webhook Header Auth gate with zero workflow executions consumed. |
| **Test #8: Fallback Triage** | Off-topic trivia (`"What time is it in Tokyo?"`) | `200 OK` | Classified as `general`, deflected via Switch fallback branch (`status: "ignored"`) without touching CRM/Support. |

---

## Tech Stack

* **Orchestration & Webhooks:** n8n Cloud
* **AI / LLM Classification, Scoring & RAG:** OpenAI (`gpt-4o-mini`, `text-embedding-3-small`, Structured Output Parsers)
* **Vector Storage & Document Ingestion:** n8n Simple Vector Store + PDF Form Trigger Pipeline
* **Database, CRM & Observability:** Airtable (`Client Leads`, `Orders`, `Support Tickets`, `Router Logs`)
* **Email & Notifications:** Gmail API + JavaScript `Code` Bounce-Protection Gates
* **Monitoring & API Testing:** UptimeRobot + Hoppscotch

---

## Built For

