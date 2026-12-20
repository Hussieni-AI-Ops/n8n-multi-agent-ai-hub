<div align="center">

<h1>Multi-Agent AI Operations Hub</h1>

<p>Unified intent routing, sales qualification, support operations, and Supabase <code>pgvector</code> retrieval—built in <strong>n8n v1.0</strong>.</p>

<p>
  <img src="https://shields.io" alt="v1.0" />
  <img src="https://shields.io" alt="6/6 PASS" />
  <img src="https://shields.io" alt="Supabase pgvector" />
  <img src="https://shields.io" alt="x-api-key" />
</p>

<p>
  <a href="https://hussieni-ai-ops.github.io/n8n-multi-agent-ai-hub/"><strong>Launch Interactive Demo</strong></a>
  &nbsp;&middot;&nbsp;
  <a href="#live-production-forms">Intake Forms</a>
  &nbsp;&middot;&nbsp;
  <a href="#workflow-inventory">Workflows</a>
  &nbsp;&middot;&nbsp;
  <a href="#verification">Verification</a>
</p>

<br />

<img src="01-demo-console-preview.jpg" alt="Multi-Agent AI Operations Hub Console" width="90%" />

</div>

<br />

| Metric | Value | Note |
| :--- | :--- | :--- |
| Regression Suite | **6 / 6 PASS** | `44,147 ms` total across all routes |
| Vector Store | **Supabase `pgvector`** | `documents` / `match_documents` (`1536` dims) |
| Embeddings | **`text-embedding-3-small`** | OpenAI retrieval pipeline |
| Live Workflows | **8 exports (`v1.0`)** | Router, RAG, Sales, Support, Forms, Alerts |

---

## Live Production Forms

- **Smart Invoice Processing & Approval** — https://n8n.cloud
- **AI Meeting Notes & Action-Item Extractor** — https://n8n.cloud
- **Knowledge-Base FAQ PDF Upload** — https://n8n.cloud

---

## Executive Dashboards

<table>
  <tr>
    <td align="center" width="50%">
      <img src="09-airtable-leads-dashboard.jpg" alt="Router Logs Dashboard" width="100%" />
      <br />
      <sub><strong>Router Logs</strong> &mdash; 77 requests, 0.99 avg confidence</sub>
    </td>
    <td align="center" width="50%">
      <img src="10-airtable-router-logs-dashboard.jpg" alt="Client Leads Dashboard" width="100%" />
      <br />
      <sub><strong>Client Leads</strong> &mdash; 43 total, 4 hot, 12 follow-ups sent</sub>
    </td>
  </tr>
</table>

---

## Workflow Inventory

| Workflow | File | ID / Responsibility |
| :--- | :--- | :--- |
| Multi-Agent Front-Door Router | `Multi-Agent Front-Door Router - Husseini_115854.json` | `QGbIK5VyPo9K1dS6` &mdash; `Edit Fields1`–`3` (`status: success`), returns `First Incoming Item` |
| Eval & Regression Test Runner | `Eval & Regression Test Runner (v1.0) - Husseini_115657.json` | `uuSZKYJCDtCe8MR3` &mdash; `Prepare Dynamic Inputs`, `Stamp Start`, `Assert & Grade` |
| Global Error Alert Handler | `Global Error Alert Handler_030501.json` | `xt1DDX75McJR5JBh` &mdash; Runtime failure capture across live workflows |
| Smart Invoice Processing & Approval | `Smart Invoice Processing & Approval System - Husseini_012102.json` | `Y4PxTtis6kqGVr5k` &mdash; Invoice extraction and department approval routing |
| AI Meeting Notes Extractor | `AI Meeting Notes & Action-Item Extractor_030442.json` | `WWMCTcKYANOnPQv3` &mdash; Structured action items from meeting notes |
| AI Knowledge-Base RAG Agent | `AI Knowledge-Base RAG Agent - Husseini_115817.json` | Supabase `pgvector` (`documents` / `match_documents`, `1536` dims) |
| AI Customer Support & Order Ops | `AI Customer Support & Order Ops Agent - Husseini_115759.json` | Handler for `support` / `support_ops_agent` |
| AI Lead Pipeline | `AI Lead Pipeline - Husseini_115834.json` | Handler for `sales` / `sales_lead_agent` |

<details>
<summary><strong>Inspect Execution Canvases (Router &amp; Sales Pipeline)</strong></summary>
<br />
<table>
  <tr>
    <td align="center" width="50%">
      <img src="02-front-door-router-rag-execution.jpg" alt="Front-Door Router and RAG Canvas" width="100%" />
      <br />
      <sub>Front-Door Router &amp; RAG Execution</sub>
    </td>
    <td align="center" width="50%">
      <img src="06-sales-lead-pipeline-execution.jpg" alt="Sales Lead Pipeline Canvas" width="100%" />
      <br />
      <sub>Sales Lead Pipeline Execution</sub>
    </td>
  </tr>
</table>
</details>

---

## Verification

| Test Case | Latency | Status |
| :--- | ---: | :--- |
| `TC-01-VALIDATION` | 327 ms | PASS |
| `TC-02-GENERAL` | 2,674 ms | PASS |
| `TC-03-RAG-FAQ` | 8,420 ms | PASS |
| `TC-04-RAG-FALLBACK` | 8,973 ms | PASS |
| `TC-05-SUPPORT` | 8,546 ms | PASS |
| `TC-06-SALES-NEW` | 15,207 ms | PASS |

<details>
<summary><strong>Inspect Regression Runner &amp; Test Suite Records</strong></summary>
<br />
<table>
  <tr>
    <td align="center" width="50%">
      <img src="07-eval-regression-runner.jpg" alt="Eval and Regression Runner" width="100%" />
      <br />
      <sub>Eval &amp; Regression Test Runner</sub>
    </td>
    <td align="center" width="50%">
      <img src="08-airtable-eval-results.jpg" alt="Airtable Test Suite Records" width="100%" />
      <br />
      <sub>Airtable Test Cases (6 / 6 PASS)</sub>
    </td>
  </tr>
</table>
</details>

---

<details>
<summary><strong>Planned v1.1 Upgrades &amp; Security Notes</strong></summary>
<br />

- Unwrap nested `sales` `data` JSON string into structured top-level fields
- Replace HTTP self-calls with native `Execute Sub-Workflow` nodes
- Route `Classify Intent` to a smaller, lower-latency model
- Add negative auth and malformed-JSON regression test rows
- Centralize URLs and environment settings inside a single config node
- Webhook authentication requires `x-api-key` (redacted; shared separately in private handover). Public intake forms do not require an API key.

</details>


