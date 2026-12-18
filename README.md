# Multi-Agent AI Operations Hub (n8n + OpenAI + Airtable + RAG)

A production-hardened, multi-agent AI operations system built in **n8n** that classifies incoming customer inquiries at a unified webhook front door and routes them to specialized autonomous agents for **Speed-to-Lead Sales Qualification**, **Customer Support & Order Operations**, and **SOP / Document Knowledge Retrieval (RAG)**—complete with automated regression testing, Airtable executive dashboards, and global error alerting.

🔗 **Live Interactive Demo Console:** [https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/](https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/) *(Supports instant no-API-key Preview Mode and Live Webhook Mode)*

---

## System Architecture

```mermaid
flowchart TD
    Client["Web Console / API Client<br/>POST /webhook/front-door-router"] -->|Header Auth: x-api-key| Router["Multi-Agent Front-Door Router<br/>(Intent Classification & Guardrails)"]
    
    Router -->|intent: sales| Sales["AI Lead Pipeline (Blocks 1–4)<br/>Qualification, Scoring & CRM Sync"]
    Router -->|intent: support| Support["AI Customer Support & Order Ops Agent<br/>Order Lookup, Policy & Human Escalation"]
    Router -->|intent: knowledge_base| RAG["AI Knowledge-Base RAG Agent<br/>Vector Search over Company PDFs"]
    
    Sales --> Airtable[("Airtable Operations Hub<br/>Leads, Traces, Dashboards & Eval Logs")]
    Support --> Airtable
    RAG --> Airtable
    Router --> Airtable
    
    Sales -->|48h No-Reply| FollowUp["AI Lead Pipeline - 48h Follow-Up<br/>Automated Re-Engagement"]
    Router -.->|Any Workflow Failure| ErrorAlert["Global Error Alert Handler<br/>Automated Incident Notification"]
    Eval["Eval & Regression Test Runner (v1.0)<br/>6/6 Automated Benchmark Suite"] -->|Sequential Webhook Tests| Router
```

---

## Built For

* **B2B & E-Commerce Operations Teams:** Eliminate slow lead response times and repetitive order-status tickets with 24/7 autonomous routing.
* **Agencies & Service Businesses:** Give staff and clients instant, grounded answers from internal SOPs, onboarding guides, and policy PDFs without hallucinations.
* **AI Engineering & RevOps Leaders:** Deploy modular, observable workflows with built-in authentication, retry policies, and automated regression testing before every release.

---

## Live Interactive Console & Execution Proof

### 1. Interactive Web Demo Console
Test routing logic and agent responses directly in the browser using one-click presets (`Sales`, `Support`, `RAG`, `General`) in **Preview Mode** or against the live **n8n Cloud Webhook**.

![Interactive Web Demo Console](01-demo-console-preview.jpg)

### 2. Multi-Agent Front-Door Router (`v1.6.1`)
Validates `x-api-key` authentication, classifies user intent with structured outputs, logs routing traces to Airtable, and dispatches requests to downstream specialist agents.

![Front-Door Router Execution](02-front-door-router-rag-execution.jpg)

### 3. AI Knowledge-Base RAG Agent (`v1.1.0`)
Ingests company PDFs via a dedicated form pipeline into a vector store (`text-embedding-3-small`) and enforces mandatory retrieval before answering policy or SOP queries (~9.89s avg latency).

![RAG Knowledge Agent Execution](03-rag-knowledge-agent-execution.jpg)

### 4. API Security & Routing Verification
Verified against unauthorized requests (`403 Forbidden` without valid `x-api-key`) and validated end-to-end intent routing across all branches (`200 OK`).

![API Security and Routing Tests](04-api-security-and-routing-tests.jpg)

### 5. AI Customer Support & Order Ops Agent (`v1.2.0`)
Extracts customer email and order context, checks live order records, applies support policies, and triggers explicit human escalation when requested (~13.25s avg latency).

![Customer Support Agent Execution](05-customer-support-agent-execution.jpg)

### 6. AI Lead Pipeline — Qualification & CRM Sync (`v1.0`)
Captures inbound leads, enriches and scores buyer intent, logs structured records in Airtable, and triggers a 48-hour automated follow-up sequence (~21.08s avg latency).

![Sales Lead Pipeline Execution](06-sales-lead-pipeline-execution.jpg)

---

## Automated Evaluation & Regression Suite (`v1.4.0`)

Every prompt or routing update is validated using [`Eval & Regression Test Runner (v1.0).json`](Eval%20%26%20Regression%20Test%20Runner%20(v1.0).json), which executes **6 end-to-end benchmark test cases (`TC-01` through `TC-06`)** sequentially against the live `/webhook/front-door-router` endpoint and writes pass/fail assertions back to Airtable.

* **Test Coverage (`6/6 Passing`):**
  * `TC-01` & `TC-02`: Sales Lead Qualification & High-Intent Routing
  * `TC-03` & `TC-04`: Customer Support Order Lookup & Implicit Support Route Inference
  * `TC-05`: Knowledge-Base RAG Document Retrieval & Grounding
  * `TC-06`: General Inquiry Fallback & Response Formatting

### n8n Evaluation Runner Execution (`6/6 Passed`)
![Evaluation Regression Runner](07-eval-regression-runner.jpg)

### Airtable Evaluation Trace & Pass/Fail Results
![Airtable Evaluation Results](08-airtable-eval-results.jpg)

---

## Airtable Executive Operations Dashboards

Real-time KPI interfaces monitoring inbound lead qualification (`43` total leads, `12` automated follow-ups sent), intent routing distribution (`77` logged requests at `0.99` average confidence), and status breakdowns—with zero PII exposed.

### Intent Router Logs & Confidence Metrics
![Airtable Router Logs Dashboard](09-airtable-leads-dashboard.jpg)

### Client Leads & Qualification Breakdown
![Airtable Client Leads Dashboard](10-airtable-router-logs-dashboard.jpg)

---

## Workflow Inventory

| Workflow File | Role | Key Capabilities |
| :--- | :--- | :--- |
| [`Multi-Agent Front-Door Router (4).json`](Multi-Agent%20Front-Door%20Router%20(4).json) | **Orchestrator** | `x-api-key` Header Auth, LLM intent classification, Airtable trace logging, downstream HTTP sub-agent dispatch |
| [`AI Lead Pipeline - Lego Blocks 1-4 (1).json`](AI%20Lead%20Pipeline%20-%20Lego%20Blocks%201-4%20(1).json) | **Sales Agent** | Lead intake, AI qualification & scoring, CRM record creation |
| [`AI Lead Pipeline - 48h Follow-Up (1).json`](AI%20Lead%20Pipeline%20-%2048h%20Follow-Up%20(1).json) | **Nurture Agent** | Scheduled 48-hour check on unresponded leads and automated follow-up drafting |
| [`AI Customer Support & Order Ops Agent.json`](AI%20Customer%20Support%20%26%20Order%20Ops%20Agent.json) | **Support Agent** | Customer email extraction, order status lookup, policy resolution, human escalation rules |
| [`AI Knowledge-Base RAG Agent.json`](AI%20Knowledge-Base%20RAG%20Agent.json) | **RAG Agent** | PDF ingestion pipeline + vector-grounded Q&A agent |
| [`Eval & Regression Test Runner (v1.0).json`](Eval%20%26%20Regression%20Test%20Runner%20(v1.0).json) | **QA & Eval Runner** | Sequential 6-case regression test suite with automated Airtable pass/fail reporting |
| [`Global Error Alert Handler.json`](Global%20Error%20Alert%20Handler.json) | **Observability** | Centralized error trigger capturing execution IDs, failing node details, and instant alerts |

---

## Production Guardrails & Reliability

* **Zero-Trust Webhook Security:** Every entry and internal sub-workflow webhook requires `Header Auth` (`x-api-key`), blocking unauthenticated requests with `403 Forbidden`.
* **Resilient HTTP & LLM Calls:** Configured with `45,000ms` timeouts and automatic **Retry On Fail** (`3` attempts, `2,000ms` backoff) across sub-agent calls and OpenAI nodes.
* **24/7 Health Monitoring:** Continuous external uptime monitoring (`GET /webhook/health`) via UptimeRobot maintaining **100% availability**.
* **Centralized Error Catching:** Connected to `Global Error Alert Handler.json` so any runtime exception immediately logs context and alerts the operator.
* **Sanitized Public Exports:** All repository `.json` blueprints are stripped of API keys, credentials, and private tenant secrets for safe one-click import into n8n.

---

## Tech Stack

* **Orchestration & Agents:** n8n Cloud
* **LLMs & Embeddings:** OpenAI (`GPT-4o` / `GPT-4o-mini`, `text-embedding-3-small`)
* **Database & Dashboards:** Airtable (Tables & Executive Interfaces)
* **Frontend Demo Console:** HTML5 / JavaScript hosted on GitHub Pages
* **Monitoring & API Testing:** UptimeRobot, Hoppscotch

---

## Quick Start (Import into n8n)

1. Download the `.json` workflow files from this repository.
2. In your n8n workspace, create a new workflow and select **Import from File...** for each blueprint.
3. Configure your credentials in n8n:
   * **OpenAI API** (for chat models and embeddings)
   * **Airtable Personal Access Token / OAuth2** (pointing to your Leads, Traces, and Eval tables)
   * **Header Auth** (`Name: x-api-key`, `Value: <your-secret-key>`)
4. Update the internal HTTP Request URLs in `Multi-Agent Front-Door Router` and `Eval & Regression Test Runner` to match your n8n instance's production webhook URLs, then toggle all workflows to **Active**.




