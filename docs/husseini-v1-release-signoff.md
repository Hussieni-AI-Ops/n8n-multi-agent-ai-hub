# v1 Production Release Sign-Off & Handoff Note

- **Workspace:** `husseini.app.n8n.cloud`
- **Sign-Off Date:** December 23, 2026 (Africa/Cairo)
- **Status:** `5 / 5 PASSED` (entering 24–48 hour observation window; `#5 Outbound` held for a later release)
- **Authentication:** `POST`, `Content-Type: application/json`, `Header Auth account` (`X-api-key`)
- **Error Workflow:** `Global Error Alert Handler-Husseini`
- **Baseline Reference:** `Multi-Agent Front-Door Router - Husseini` version `a8f4f744`
- **Plan Quota at Sign-Off:** `394/1000 Executions` used (`606` remaining; `11 days left` in cycle)

## Verified Production Endpoints

- **Base Host:** `husseini.app.n8n.cloud` (method: `POST`, header: `X-api-key`)

| Workflow | Production Webhook Path |
| :--- | :--- |
| `Multi-Agent Front-Door Router - Husseini` | `/webhook/8cdb66f2-8528-4003-b905-64ac2ffb5a74` |
| `AI Lead Pipeline - Husseini` | `/webhook/ea51ee42-16e2-40b8-9381-6d0314be6da2` |
| `AI Customer Support & Order Ops Agent - Husseini` | `/webhook/4ce99d70-b717-446f-a231-fb0e0b09cf41` |
| `AI Knowledge-Base RAG Agent - Husseini` | `/webhook/b9b7f5f6-e88a-42d6-9489-9f1dd32af898` |

## 5-Item Sign-Off Results

| # | Check | Result | Key Evidence |
| :--- | :--- | :--- | :--- |
| 1 | Idempotency & Deduplication | PASS | Duplicate CRM replay (`sarah.connor@example.com`) returned `200 OK` (`status: "duplicate"`) in `890 ms` and reused Airtable record `recJcnCaGsv6NXPPJ`. Intake is webhook-driven (no active 5-minute Gmail polling trigger on live canvases). |
| 2 | Latency & Timeout Guardrails | PASS | Front-Door end-to-end call completed in `9931 ms` (`200 OK`). `read_website` in `AI Lead Pipeline - Husseini` is locked to `Timeout: 12000` (`12 s`) with fallback expression `company_website \|\| website`. |
| 3 | Safety & Fallback Behavior | PASS | Grounded RAG query returned `200 OK` in `13071 ms`; missing-policy fallback returned `200 OK` in `6358 ms`. `Return RAG Answer` emits both `answer` and `output`. Both `Test Mode Gate - Outreach` and `Test Mode Gate - Polite` use `const TEST_MODE = true;`, routing test sends to `hussieni.aiops@gmail.com` (`ie` matches the Supabase org owner). |
| 4 | Error Routing & Rollback Hygiene | PASS | Controlled validation returned `400 Bad Request` on RAG (`1511 ms`, empty `{}`) and Support Intake (`1223 ms`, missing `customer_email`). Both `OpenAI Chat Model` nodes in `AI Lead Pipeline - Husseini` are actively wired (`Qualify & Score Lead (AI)` and `Parse Lead Score JSON`). `Global Error Alert Handler-Husseini` is assigned across live workflows. |
| 5 | Quota & Smoke-Test Proof | PASS | `394/1000 Executions` used (`606` remaining, `11 days left` = `303` two-step routed calls or `606` direct calls). Support Intake smoke test (`customer_email` + `message`) returned `200 OK` in `7514 ms` with a clean unavailable-order-system fallback reply. |

## Operating & Re-Index Runbook

- **Supabase RAG Re-Index (`husseini-knowledge-base`, `eu-west-2`):** Delete old rows in the `documents` table before re-ingesting an updated FAQ document so stale chunks are not returned alongside updated text. Keep `hussieni.aiops@gmail.com` unchanged.
- **24–48 Hour Observation Window:** Keep `TEST_MODE = true` active during observation, keep `Eval & Regression Test Runner (v1.0) - Husseini` manual-only to protect monthly quota, and verify `lookup_order` table/credential access if live order lookups are expected instead of the fallback message.
- **Deferred Scope:** Hold `#5 Outbound` for a later release once v1 remains green across the observation window.
