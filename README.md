# Multi-Agent AI Operations Hub (n8n + OpenAI + Airtable)

> **Live Interactive Demo Console:** [Launch 4-Way Intent Router Demo](https://github.io) — **Instant Preview Mode enabled (no API key required)** to test `sales`, `support`, `knowledge_base`, and `general` routing immediately, or enter your `x-api-key` for live webhook execution.

![Multi-Agent AI Operations Hub Live Demo Console](01-demo-console-preview.jpg)

Turn slow inbound replies, repetitive support tickets, and internal SOP lookups into a 24/7 automated revenue and operations engine—cutting lead response time to under 5 seconds and resolving routine inquiries without human intervention.

Built in **n8n**, this production-grade multi-agent architecture classifies incoming webhooks by intent (`sales`, `support`, `knowledge_base`, or `general`), enforces input validation and API security guardrails, logs real-time observability traces to **Airtable**, and routes requests to specialized downstream AI agents for lead qualification, automated follow-ups, order support, and document-grounded RAG retrieval.

---

## Live Demo Console Modes

The interactive web console hosted on GitHub Pages supports two modes out of the box:

* **Preview Mode (Default — No API Key Required):** Visitors and prospects can click any of the four one-click test scenarios (`1. Sales Lead Inquiry`, `2. Order Support (ORD-101)`, `3. Policy / SOP (RAG)`, `4. Off-Topic Triage`) or enter custom prompts to inspect realistic `HTTP 200` routing payloads, classification tags, and response structures with zero setup.
* **Live Webhook Mode (`x-api-key` Authenticated):** Entering a valid `x-api-key` switches the console from simulated preview to live production execution against the n8n Front-Door Router webhook, writing live records to Airtable and triggering real OpenAI agent runs.

---

## System Architecture

```mermaid
flowchart TD
    A[Inbound Webhook / Web Console] --> B{Header Auth & Input Guardrails}
    B -- Invalid Key / Empty Payload --> C[401 / 400 Error Response]
    B -- Valid Request --> D[Front-Door Intent Classifier]
    D --> E[Log Router Trace to Airtable]
    D --> F{Route by Intent}
    F -- sales --> G[Sales Lead Qualification & 48h Follow-Up Pipeline]
    F -- support --> H[Customer Support & Order Ops Agent]
    F -- knowledge_base --> I[AI Knowledge-Base RAG Agent]
    F -- general --> J[General Triage & Safe Fallback Responder]
    G & H & I & J --> K[Return Standardized JSON Response]
    G & H & I & J -. On Failure .-> L[Global Error Alert Handler]
```

---

## Workflow Inventory

| Workflow File | Purpose | Core Integrations |
| :--- | :--- | :--- |
| `Multi-Agent Front-Door Router (4).json` | Primary entry point (`POST /webhook/front-door-router`); validates payloads, classifies intent into 4 routes, logs traces, and dispatches sub-agent calls. | n8n Webhooks, OpenAI, Airtable, Header Auth |
| `AI Lead Pipeline - Lego Blocks 1-4 (1).json` | Scores inbound leads (`0–100`), assigns tiers (`Hot`, `Warm`, `Cold`), logs prospects to Airtable, and triggers instant outreach. | OpenAI, Airtable, Gmail / Alerts |
| `AI Lead Pipeline - 48h Follow-Up (1).json` | Scheduled follow-up engine that checks uncontacted qualified leads after 48 hours and dispatches automated nurture messages. | n8n Schedule, Airtable, OpenAI |
| `AI Customer Support & Order Ops Agent.json` | Extracts customer email and order IDs (`ORD-XXX`), queries live order records, and drafts accurate status replies. | OpenAI, Airtable, Header Auth |
| `AI Knowledge-Base RAG Agent.json` | Dual-pipeline RAG system: ingests company PDFs via Form Trigger into a vector store and answers policy/SOP questions strictly grounded in uploaded docs. | n8n Form Trigger, OpenAI Embeddings, Vector Store |
| `Global Error Alert Handler.json` | Centralized error workflow capturing node failures, execution IDs, and stack traces for real-time operational alerting. | n8n Error Trigger, Email / Messaging Alerts |

---

## Production Guardrails & Observability

* **Zero-Trust Webhook Security:** All production endpoints enforce `Header Auth` (`x-api-key`) validation, rejecting unauthorized calls with `403 Forbidden`.
* **Input & Schema Validation:** Malformed or empty message bodies are intercepted before LLM execution (`400 Bad Request`), preventing wasted token spend.
* **Grounded RAG Enforcement:** The Knowledge-Base RAG Agent mandates vector store retrieval prior to answering, eliminating hallucinations on company policies and SOPs.
* **End-to-End Audit Trail:** Every routed request logs timestamp, raw input, classified intent, confidence/tier metadata, and downstream agent response in **Airtable**.
* **Automated Fault Monitoring:** Paired with **Global Error Alert Handler** and external uptime checks to detect webhook downtime or execution errors immediately.

---

## High-Demand Client Use Cases

* **Speed-to-Lead Sales & Follow-Up:** Qualifies inbound inquiries in under 5 seconds, prioritizes high-intent buyers, and automates 48-hour follow-up sequences.
* **E-Commerce & SaaS Order Support:** Resolves routine `"Where is my order?"` and account status tickets automatically using live database lookups.
* **Internal SOP & Policy Assistant (RAG):** Lets teams and customers query PDF manuals, return policies, and onboarding docs with instant, source-grounded answers.

---

## Tech Stack

* **Orchestration & Agents:** n8n Cloud (Webhooks, AI Agent Nodes, Switch Routing, Sub-Workflows, Error Triggers)
* **LLMs & Embeddings:** OpenAI (`gpt-4o-mini` / `gpt-4o`, `text-embedding-3-small`)
* **Database & CRM:** Airtable (Router Traces, Client Leads, Orders)
* **Frontend Demo Console:** HTML5, CSS3, Vanilla JavaScript (GitHub Pages)
* **Testing & QA:** Hoppscotch API Test Suite

---

## Execution & Observability Verification

### 1. Front-Door 4-Way Intent Router (with RAG Routing)
![Front-Door 4-Way Intent Router Execution](02-front-door-router-rag-execution.jpg)

### 2. AI Knowledge-Base RAG Agent
![AI Knowledge-Base RAG Agent Execution](03-rag-knowledge-agent-execution.jpg)

### 3. API Security & Routing Verification Suite
![API Security and Routing Tests](04-api-security-and-routing-tests.jpg)

### 4. Customer Support & Order Ops Agent
![Customer Support and Order Ops Agent Execution](05-customer-support-agent-execution.jpg)

### 5. Sales Lead Qualification & Alert Pipeline
![Sales Lead Qualification Pipeline Execution](06-sales-lead-pipeline-execution.jpg)

### 6. Real-Time Router Observability Dashboard (Airtable)
![Real-Time Router Observability Dashboard](Screenshot_20261217_204149.jpg)

### 7. AI Lead Pipeline & CRM Scoring Dashboard (Airtable)
![AI Lead Pipeline and CRM Scoring Dashboard](Screenshot_20261217_204235_com.huawei.browser_edit_2993417938209649.jpg)

