# Multi-Agent AI Operations Hub (n8n + OpenAI + Airtable)

**Turn slow inbound replies and repetitive support tickets into a 24/7 automated revenue engine—cutting lead response time to under 5 seconds and resolving routine order inquiries without human intervention.**

Built in **n8n**, this production-grade multi-agent architecture classifies incoming webhooks by intent (`sales`, `support`, or `general`), enforces input validation and API security guardrails, logs real-time observability traces to **Airtable**, and routes requests to specialized downstream AI agents for lead qualification, automated follow-ups, and order support.

---

## System Architecture

The system follows an **Orchestrator + Specialized Sub-Agents** pattern separated into modular workflows with active 24/7 health monitoring:

```text
[Client / Web Form / API]
          │  (POST + x-api-key Header Auth)
          ▼
┌───────────────────────────────────────────────────────────┐
│  1. Multi-Agent Front-Door Router (v1.4.0)                │
│     • Header Auth Gate (403 on missing/invalid key)       │
│     • Empty-Message Guardrail (400 on blank payload)      │
│     • LLM Intent Classifier ("sales" | "support" | "general")
│     • Parallel Observability Trace -> Airtable Router Logs│
└───────────┬─────────────────────┬───────────────────┬─────┘
            │                     │                   │
       route: sales          route: support      route: general
            │                     │                   │
            ▼                     ▼                   ▼
┌───────────────────────┐ ┌───────────────────┐ ┌───────────────┐
│ 2. AI Lead Pipeline   │ │ 4. AI Customer    │ │ Immediate 200 │
│    Lego Blocks 1-4    │ │    Support &      │ │ Triage Reply  │
│    (v1.8.0)           │ │    Order Ops      │ │ (No CRM/LLM   │
│    • Airtable Dedup   │ │    Agent (v1.2)   │ │  overhead)    │
│    • Lead Scoring AI  │ │    • Order Lookup │ └───────────────┘
│    • Tier Routing     │ │    • Ticket Log   │
│    • Test Email Gate  │ │    • Escalation   │
└───────────┬───────────┘ └───────────────────┘
            │
     48h scheduled check
            ▼
┌───────────────────────┐
│ 3. AI Lead Pipeline   │
│    48h Follow-Up      │
│    (v1.2.0)           │
│    • Test Email Gate  │
└───────────────────────┘

[5. Global Error Alert Handler] ──► Monitors execution failures across all workflows
[6. Health Check + UptimeRobot] ──► GET /webhook/health (100% uptime, 5-min checks)
```

### Live Production Execution Previews

#### 1. Multi-Agent Front-Door Router (`v1.4.0`)
![Multi-Agent Front-Door Router](Screenshot_20261217_183952.jpg)

#### 2. AI Lead Qualification & Outreach Pipeline (`v1.8.0`)
![AI Lead Pipeline](Screenshot_20261217_181940.jpg)

#### 3. AI Customer Support & Order Ops Agent (`v1.2.0`)
![AI Customer Support Agent](Screenshot_20261217_184308_com.huawei.browser_edit_2986672929898715.jpg)

#### 4. 24/7 UptimeRobot Health Monitoring (`100%` Uptime / `543ms` Avg)
![UptimeRobot Health Monitoring](Screenshot_20261217_192305_com.huawei.browser_edit_2989032809691684.jpg)

#### 5. Real-Time Router Observability Dashboard (Airtable)
![Router Observability Dashboard](Screenshot_20261217_204149.jpg)

#### 6. AI Lead Pipeline & CRM Scoring Dashboard (Airtable)
![AI Lead Pipeline Dashboard](Screenshot_20261217_204235_com.huawei.browser_edit_2993417938209649.jpg)

---

## Workflow Inventory

| Workflow File | Version | Role & Core Responsibilities |
| :--- | :--- | :--- |
| **`Multi-Agent Front-Door Router (1).json`** | `v1.4.0` | Entry webhook (`POST /webhook/front-door-router`), Header Auth verification, payload validation, LLM intent classification, Airtable observability logging, and sub-agent HTTP orchestration. |
| **`AI Lead Pipeline - Lego Blocks 1-4 (1).json`** | `v1.8.0` | Sales agent: checks Airtable for duplicate emails, enriches/scores leads via LLM, updates CRM records, triggers hot-lead alerts, and sends personalized outreach protected by a Test Mode email gate. |
| **`AI Lead Pipeline - 48h Follow-Up (1).json`** | `v1.2.0` | Scheduled follow-up agent: queries uncontacted warm/cold leads after 48 hours and sends automated check-ins through a Test Mode email gate. |
| **`AI Customer Support & Order Ops Agent.json`** | `v1.2.0` | Support agent: looks up customer order records in Airtable, resolves routine order status questions, logs support tickets, and dispatches escalation alerts. |
| **`Global Error Alert Handler.json`** | `v1.0.0` | Centralized error trigger workflow that captures execution failures across all production workflows and alerts the operator immediately. |

---

## Production Engineering & Guardrails

To move beyond a basic prototype into a reliable production system, the following guardrails were engineered and verified:

1. **Perimeter Security (`Header Auth`):** Every public and internal webhook enforces `x-api-key` authentication, rejecting unauthorized requests with `403 Forbidden` before executing downstream nodes.
2. **Pre-LLM Input Validation (`400 Bad Request`):** An `If` guardrail trims incoming `message` strings immediately after webhook ingestion, blocking empty or whitespace-only payloads before spending LLM tokens.
3. **Database Idempotency (Airtable Deduplication):** Before running AI qualification or creating CRM entries, the Sales agent queries `Client Leads` by email and short-circuits duplicate submissions with a clean `200 OK` duplicate response.
4. **Off-Topic Fallback Triage (`general` Route):** Non-business or off-topic queries are classified as `general` and routed to a dedicated Switch fallback branch, returning a `200 OK` triage response without polluting CRM tables or support queues.
5. **Observability & Audit Trail (`Router Logs`):** Every valid classification writes an execution trace (`Execution ID`, `Input Payload`, `Route Decision`, `Confidence`, `Reason`, `Timestamp`) to Airtable in parallel with agent routing.
6. **Outbound Email Bounce Protection (`Test Mode Gate`):** JavaScript `Code` nodes sit directly before every customer-facing Gmail node, redirecting test runs (`TEST_MODE = true`) and dummy domains (`@example.com`, `@test.com`, `@acmecorp.com`) to a safe internal inbox to protect domain sender reputation.
7. **24/7 Synthetic Uptime Monitoring (`UptimeRobot`):** External keyword monitoring checks `GET /webhook/health` every 5 minutes, maintaining **100% uptime** (~543ms average response time).

---

## End-to-End Verification & Edge-Case Test Suite

All endpoints and failure modes were tested via **Hoppscotch** against live n8n Cloud webhooks:

| Test Case | Scenario / Input | HTTP Status | Verified Outcome |
| :--- | :--- | :--- | :--- |
| **Test #1: Sales Routing** | Valid B2B inquiry with company details | `200 OK` | Classified as `sales`, logged in `Router Logs`, scored lead in Airtable, returned JSON summary + score. |
| **Test #2: Support Routing** | Order status inquiry (`ORD-101`) | `200 OK` | Classified as `support`, queried Airtable order records, returned support resolution. |
| **Test #3: Observability** | Inspect Airtable `Router Logs` post-run | Verified | Recorded `Execution ID`, raw payload, `Route Decision`, `Confidence`, and ISO timestamp. |
| **Test #4: Idempotency** | Duplicate lead email submission | `200 OK` | Caught existing Airtable record and returned `duplicate` status without creating a second row or burning LLM tokens. |
| **Test #5: Empty Payload** | Whitespace-only `"message": "   "` | `400 Bad Request` | Blocked at `Validate Message` `If` node before hitting `Classify Intent`. |
| **Test #6: Unauthorized** | Missing or invalid `x-api-key` header | `403 Forbidden` | Rejected at webhook Header Auth gate with zero workflow executions consumed. |
| **Test #7: Fallback Triage** | Off-topic trivia (`"What time is it in Tokyo?"`) | `200 OK` | Classified as `general`, deflected via Switch fallback branch (`status: "ignored"`) without touching CRM/Support. |

---

## Tech Stack

* **Orchestration & Webhooks:** n8n Cloud
* **AI / LLM Classification & Scoring:** OpenAI (`gpt-4o-mini` + Structured Output Parsers)
* **Database, CRM & Observability:** Airtable (`Client Leads`, `Orders`, `Support Tickets`, `Router Logs`)
* **Email & Notifications:** Gmail API + JavaScript `Code` Bounce-Protection Gates
* **Monitoring & API Testing:** UptimeRobot + Hoppscotch

---

## Built For

* **E-Commerce Brands, Agencies & Coaches:** Stop losing high-intent deals to slow replies or burning 15+ hours a week on repetitive order lookups—this system qualifies inbound leads in under 5 seconds and resolves routine customer tickets 24/7 before a human ever steps in.

---

## Packages & Async Deployment

* **Starter ($2.5k) — Automated Speed-to-Lead OR Order Support:** Stop losing hot leads to slow follow-ups (or free your team from repetitive order lookups). Includes 1 specialized AI agent, CRM logging, and security guardrails. *Live in 3–5 days.*
* **Growth ($8k) — Full Sales & Support AI Operations Hub:** Capture, score, and follow up with every lead automatically while resolving routine customer tickets 24/7. Includes all 5 production workflows, 48h follow-up engine, custom CRM/Slack integrations, and live observability dashboards. *Live in 7–14 days.*
* **Scale ($15k) — Multi-Channel Enterprise Automation:** Expand automated routing across Web, WhatsApp, and Voice with custom SLAs, multi-workspace deployment, and dedicated uptime monitoring. *Live in 14–21 days.*

*No meetings required—email your current CRM/tools and bottleneck to **`Hussieni.aiops@gmail.com`** for a custom Loom audit & scope within 24 hours.*

---

## Setup & Deployment

1. **Import Workflows:** Import all five `.json` files into your n8n workspace.
2. **Configure Credentials:** Attach your **OpenAI API**, **Airtable Personal Access Token**, **Gmail OAuth2**, and **Header Auth (`x-api-key`)** credentials in n8n.

