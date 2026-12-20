## Live Production Forms & Exported Workflows

Public intake forms do not require `x-api-key`:

- **Smart Invoice Processing & Approval:** https://n8n.cloud
- **AI Meeting Notes & Action-Item Extractor:** https://n8n.cloud
- **Knowledge-Base FAQ PDF Upload:** https://n8n.cloud

| Workflow | Exported File | ID / Role |
| :--- | :--- | :--- |
| Multi-Agent Front-Door Router - Husseini | `Multi-Agent Front-Door Router - Husseini_115854.json` | `QGbIK5VyPo9K1dS6` — Unified intent router & response normalizer |
| Eval & Regression Test Runner (v1.0) - Husseini | `Eval & Regression Test Runner (v1.0) - Husseini_115657.json` | `uuSZKYJCDtCe8MR3` — Automated 6-case regression & latency runner |
| Global Error Alert Handler-Husseini | `Global Error Alert Handler_030501.json` | `xt1DDX75McJR5JBh` — Runtime failure capture across live workflows |
| Smart Invoice Processing & Approval | `Smart Invoice Processing & Approval System - Husseini_012102.json` | `Y4PxTtis6kqGVr5k` — Invoice/receipt extraction & approval routing |
| AI Meeting Notes & Action-Item Extractor | `AI Meeting Notes & Action-Item Extractor_030442.json` | `WWMCTcKYANOnPQv3` — Meeting notes to structured action items |
| AI Knowledge-Base RAG Agent - Husseini | `AI Knowledge-Base RAG Agent - Husseini_115817.json` | Supabase `pgvector` retrieval (`documents` / `match_documents`) |
| AI Customer Support & Order Ops Agent - Husseini | `AI Customer Support & Order Ops Agent - Husseini_115759.json` | Downstream handler for `support` / `support_ops_agent` |
| AI Lead Pipeline - Husseini | `AI Lead Pipeline - Husseini_115834.json` | Downstream handler for `sales` / `sales_lead_agent` |

## Optional v1.1 Upgrades

- Unwrap nested `sales` `data` JSON string into structured top-level fields
- Replace HTTP self-calls with native `Execute Sub-Workflow` nodes
- Route `Classify Intent` to a smaller, lower-latency model
- Add negative auth and malformed-JSON regression test rows
- Centralize URLs and environment settings inside a single config node
-
