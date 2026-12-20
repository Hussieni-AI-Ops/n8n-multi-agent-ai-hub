# Multi-Agent AI Operations Hub (n8n + OpenAI + Supabase pgvector + RAG)

A production-hardened, multi-agent AI operations system built in **n8n** (`husseini.app.n8n.cloud`, **v1.0**) that classifies incoming requests at a unified webhook front door and routes them to specialized agents for Speed-to-Lead Sales Qualification, Customer Support & Order Operations, and Knowledge-Base Document Retrieval (RAG)—paired with live intake forms, automated regression testing, and global error alerting.

**Live Interactive Demo Console:** https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/ *(Supports instant no-API-key Preview Mode and Live Webhook Mode)*

![Demo Console Preview](01-demo-console-preview.jpg)

## Live Workflows & Exported Files (v1.0)

| Workflow | Exported File | ID / Role |
| :--- | :--- | :--- |
| Multi-Agent Front-Door Router - Husseini | `Multi-Agent Front-Door Router - Husseini_115854.json` | `QGbIK5VyPo9K1dS6` — Normalizes outputs via `Edit Fields1`–`3` (`status: success`) and returns `First Incoming Item` |
| Eval & Regression Test Runner (v1.0) - Husseini | `Eval & Regression Test Runner (v1.0) - Husseini_115657.json` | `uuSZKYJCDtCe8MR3` — `Prepare Dynamic Inputs`, `Stamp Start`, and `Assert & Grade` (`6/6 PASS`, `44,147 ms`) |
| Global Error Alert Handler-Husseini | `Global Error Alert Handler_030501.json` | `xt1DDX75McJR5JBh` — Captures runtime failures across live workflows |
| Smart Invoice Processing & Approval | `Smart Invoice Processing & Approval System - Husseini_012102.json` | `Y4PxTtis6kqGVr5k` — Extracts invoice/receipt fields and routes department approvals |
| AI Meeting Notes & Action-Item Extractor | `AI Meeting Notes & Action-Item Extractor_030442.json` | `WWMCTcKYANOnPQv3` — Turns submitted meeting notes into structured action items |
| AI Knowledge-Base RAG Agent - Husseini | `AI Knowledge-Base RAG Agent - Husseini_115817.json` | Supabase `pgvector` retrieval (`documents` / `match_documents`, `text-embedding-3-small`, `1536` dimensions) |
| AI Customer Support & Order Ops Agent - Husseini | `AI Customer Support & Order Ops Agent - Husseini_115759.json` | Downstream handler for `support` / `support_ops_agent` |
| AI Lead Pipeline - Husseini | `AI Lead Pipeline - Husseini_115834.json` | Downstream handler for `sales` / `sales_lead_agent` |

### Execution Canvases

| Front-Door Router & RAG | Sales Lead Pipeline |
| :---: | :---: |
| ![Front-Door Router RAG Execution](02-front-door-router-rag-execution.jpg) | ![Sales Lead Pipeline Execution](06-sales-lead-pipeline-execution.jpg) |

## Live Production Forms

- **Smart Invoice Processing & Approval:** https://n8n.cloud
- **AI Meeting Notes & Action-Item Extractor:** https://n8n.cloud
- **Knowledge-Base FAQ PDF Upload:** https://n8n.cloud

## RAG Vector Store

- **Provider:** Supabase `pgvector` (migrated off Simple Vector Store after pausing Pinecone)
- **Table & Function:** `documents` table with `match_documents` RPC function
- **Embeddings:** OpenAI `text-embedding-3-small` (`1536` dimensions)

## Automated Regression Suite (`6/6 PASS` — `44,147 ms` Total)

| Test Case | Latency | Result |
| :--- | ---: | :--- |
| `TC-01-VALIDATION` | 327 ms | PASS |
| `TC-02-GENERAL` | 2,674 ms | PASS |
| `TC-03-RAG-FAQ` | 8,420 ms | PASS |
| `TC-04-RAG-FALLBACK` | 8,973 ms | PASS |
| `TC-05-SUPPORT` | 8,546 ms | PASS |
| `TC-06-SALES-NEW` | 15,207 ms | PASS |

<details>
<summary><strong>View Regression Runner & Airtable Test Proof</strong></summary>

| Eval & Regression Runner | Airtable Test Cases (6/6 PASS) |
| :---: | :---: |
| ![Eval & Regression Runner](07-eval-regression-runner.jpg) | ![Airtable Eval Results](08-airtable-eval-results.jpg) |

</details>

## Executive Operations Dashboards

| Router Logs (`77` Requests, `0.99` Avg Confidence) | Client Leads (`43` Total, `4` Hot, `12` Follow-Ups) |
| :---: | :---: |
| ![Executive Operations Router Logs Dashboard](09-airtable-leads-dashboard.jpg) | ![Executive Operations Client Leads Dashboard](10-airtable-router-logs-dashboard.jpg) |

## Optional v1.1 Upgrades

- Unwrap nested `sales` `data` JSON string into structured top-level fields
- Replace HTTP self-calls with native `Execute Sub-Workflow` nodes
- Route `Classify Intent` to a smaller, lower-latency model
- Add negative auth and malformed-JSON regression test rows
- Centralize URLs and environment settings inside a single config node

## Authentication

Webhook calls require the `x-api-key` header (redacted; shared separately in private handover). The three public intake forms do not require an API key.
