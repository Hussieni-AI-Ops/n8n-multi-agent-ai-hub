# Multi-Agent AI Operations Hub (n8n + OpenAI + Supabase pgvector + RAG)

A production-hardened, multi-agent AI operations system built in **n8n** (`husseini.app.n8n.cloud`, **v1.0**) that classifies incoming requests at a unified webhook front door and routes them to specialized agents for Speed-to-Lead Sales Qualification, Customer Support & Order Operations, and Knowledge-Base Document Retrieval (RAG)—paired with live intake forms, automated regression testing, and global error alerting.

**Live Interactive Demo Console:** https://github.io *(Supports instant no-API-key Preview Mode and Live Webhook Mode)*

## System Architecture

```mermaid
flowchart TD
    A[Web Console / API Client<br/>POST webhook with x-api-key] --> R[Multi-Agent Front-Door Router<br/>QGbIK5VyPo9K1dS6]
    E[Eval & Regression Test Runner v1.0<br/>uuSZKYJCDtCe8MR3<br/>6/6 PASS - 44,147 ms] --> R
    R --> S[Sales Lead Agent<br/>Edit Fields1: sales / sales_lead_agent]
    R --> U[Support Ops Agent<br/>Edit Fields2: support / support_ops_agent]
    R --> K[Knowledge-Base RAG<br/>Edit Fields3: rag / knowledge_base_rag]
    K --> V[(Supabase pgvector<br/>documents / match_documents)]
    S & U & K --> O[Return Routed Response<br/>First Incoming Item, status: success]
```

## Live Workflows & Exported Files (v1.0)

| Workflow | Exported File | ID / Role |
| :--- | :--- | :--- |
| Multi-Agent Front-Door Router - Husseini | `Multi-Agent Front-Door Router - Husseini_115854.json` | `QGbIK5VyPo9K1dS6` — Routes requests via `Edit Fields1` (`a8ae2a`: `sales` / `sales_lead_agent`), `Edit Fields2` (`a008fd`: `support` / `support_ops_agent`), and `Edit Fields3` (`739830`: `rag` / `knowledge_base_rag`), each stamping `status: success` with `Include Other Input Fields` On and feeding `Return Routed Response` (`First Incoming Item`) |
| Eval & Regression Test Runner (v1.0) - Husseini | `Eval & Regression Test Runner (v1.0) - Husseini_115657.json` | `uuSZKYJCDtCe8MR3` — `Prepare Dynamic Inputs` timestamped email replacement, `Stamp Start` per-request timing before HTTP Request, and `Assert & Grade` explicit route priority (`6/6 PASS`, `44,147 ms` total) |
| Global Error Alert Handler-Husseini | `Global Error Alert Handler_030501.json` | `xt1DDX75McJR5JBh` — Captures runtime failures across live workflows |
| Smart Invoice Processing & Approval | `Smart Invoice Processing & Approval System - Husseini_012102.json` | `Y4PxTtis6kqGVr5k` — Extracts invoice/receipt fields and routes department approvals |
| AI Meeting Notes & Action-Item Extractor | `AI Meeting Notes & Action-Item Extractor_030442.json` | `WWMCTcKYANOnPQv3` — Turns submitted meeting notes into structured action items |
| AI Knowledge-Base RAG Agent - Husseini | `AI Knowledge-Base RAG Agent - Husseini_115817.json` | Supabase `pgvector` retrieval (`documents` / `match_documents`, OpenAI `text-embedding-3-small`, `1536` dimensions) |
| AI Customer Support & Order Ops Agent - Husseini | `AI Customer Support & Order Ops Agent - Husseini_115759.json` | Downstream handler for `support` / `support_ops_agent` |
| AI Lead Pipeline - Husseini | `AI Lead Pipeline - Husseini_115834.json` | Downstream handler for `sales` / `sales_lead_agent` |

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

## Optional v1.1 Upgrades

- Unwrap nested `sales` `data` JSON string into structured top-level fields
- Replace HTTP self-calls with native `Execute Sub-Workflow` nodes
- Route `Classify Intent` to a smaller, lower-latency model
- Add negative auth and malformed-JSON regression test rows
- Centralize URLs and environment settings inside a single config node

## Authentication

Webhook calls require the `x-api-key` header (`<REDACTED>`—shared separately in private handover). The three public intake forms do not require an API key.
