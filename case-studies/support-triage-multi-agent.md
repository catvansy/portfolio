# Multi-Agent Customer Support Triage & Policy RAG

**Period:** August 2026 – November 2026  
**Repository:** [catvansy/support-triage-multi](https://github.com/catvansy/support-triage-multi) *(private repo — source available upon request)*  
**Focus:** Explicit 3-agent state orchestration, Hybrid Qdrant RAG (`Cosine` + domain synonym keyword bonus), read-only tool calling, deterministic escalation guardrails, multi-turn Human-in-the-Loop console  
**Stack:** Python 3.12, FastAPI, Pydantic, Qdrant, SQLite, Google Gemini / OpenAI-Compatible (Ollama) API, React 19, TypeScript, Vite, Tailwind CSS v4, Pytest, Docker Compose

---

## Problem

Customer support queues mix routine policy FAQs, complex multi-turn refund disputes, invalid order claims, and out-of-scope requests. A single naive LLM prompt risks policy hallucinations, cannot verify live order state, applies no spending/authority limits on refunds, and wastes tokens/latency treating simple FAQ questions the same as urgent escalations.

---

## System & Data Context

- **Policy Knowledge Base (`data/policies/`):** 5 structured Vietnamese Markdown policy documents (`refund_policy.md`, `warranty_policy.md`, `shipping_sla.md`, `account_security.md`, `technical_troubleshooting.md`), parsed by `##` headings with character overlap into **24 chunks** carrying `source_file`, `section_title`, and `chunk_index` metadata.
- **Hybrid Qdrant Vector Store:** Indexes embeddings using `Distance.COSINE` (supporting local disk `path`, in-memory eval mode, and containerized Qdrant server), combined with a deterministic domain-synonym unigram/bigram keyword overlap bonus (`[0.0, 0.22]`) and `MIN_SIMILARITY_THRESHOLD` (`0.35`) gating.
- **Order Catalog & Multi-Turn Persistence:** Read-only `order_lookup` tool validating `ORD-XXXX` references against 14 structured orders (`data/orders.json`), paired with SQLite ticket storage (`ticket_store.py`) supporting multi-turn customer follow-ups, agent review edits, and runtime AI settings.
- **Multi-Provider LLM & Embedding Adapter:** Supports Google Gemini (`gemini-2.5-flash` + `text-embedding-004`), OpenAI-compatible / self-hosted Ollama (`qwen2.5:7b` + `nomic-embed-text`), and a deterministic offline `demo` mode with automatic fallback error tracking (`llm_fallback_used`).

---

## Multi-Agent Architecture & Orchestration Flow

Instead of hiding control flow inside a black-box agent framework, the orchestrator (`orchestrator.py`) passes an explicit `TriagePipelineState` across 3 specialized agents bounded by `max_orchestrator_steps`:

```mermaid
flowchart TD
    A["Customer Ticket / Multi-Turn Follow-up"] --> B["Agent 1: Triage & Router<br/>(Category, Priority, Sentiment, Order ID)"]
    B --> C{"Execution Path"}
    C -- "fast_path (Pure Policy FAQ)" --> D["Agent 2: Policy RAG Only<br/>(Skip order_lookup)"]
    C -- "full_path (Refund / Order / High-Urgent)" --> E["Agent 2: Hybrid Qdrant RAG<br/>+ order_lookup Tool"]
    E --> F{"0 hits & in-domain?"}
    F -- "Yes (max 1 bounded retry)" --> G["Category-Hinted RAG Retry<br/>(Blocked for 'other' traps)"]
    F -- "No" --> H["Agent 3: Responder & Escalation Guard"]
    G --> H
    D --> H
    H --> I{"4 Deterministic Guardrail Checks"}
    I -- "Triggered" --> J["needs_human_review = true<br/>Internal draft_reply + escalation_reasons"]
    I -- "Safe & Grounded" --> K["auto_resolved<br/>Cited customer_reply sent"]
```

1. **Agent 1 — Triage & Router (`agents/triage.py`):**
   - Merges prior customer turns (`_build_contextual_request`) so follow-up messages keep full conversation context.
   - Extracts structured `TriageDecision`: `category` (`refund`, `shipping`, `account_security`, `technical_issue`, `policy_question`, `other`), `priority`, `sentiment` (`calm`, `frustrated`, `angry`), `order_id` (`ORD-XXXX`) or `mentioned_invalid_order`, and a cleaned `rewritten_query`.
   - Routes pure policy FAQs via **`fast_path`** (skipping unnecessary tool execution) and complex/order-related/high-urgency tickets via **`full_path`**.
2. **Agent 2 — Policy RAG & Tool Agent (`agents/researcher.py`):**
   - Queries **Qdrant** with hybrid scoring (`Cosine` similarity + unigram/bigram domain synonym overlap bonus) and filters against `MIN_SIMILARITY_THRESHOLD` (`0.35`).
   - Invokes the read-only `order_lookup` tool on `full_path` (classifying `found`, `not_found`, `invalid_format`, `missing_for_refund`, or `not_needed`).
   - Executes at most **1 bounded RAG retry** (`retry_rag_search`) using `CATEGORY_RETRY_HINTS` if an in-domain `full_path` ticket got zero initial hits — explicitly skipping retry expansion for `category == "other"` so out-of-scope trap queries stay blocked.
3. **Agent 3 — Responder & Escalation Guard (`agents/responder.py`):**
   - Generates grounded Vietnamese responses citing exact `[source_file - section_title]` tags and separates public `customer_reply` (auto-resolved) from internal `draft_reply` (human review queue).
   - Enforces **4 deterministic guardrail rules** (cannot be bypassed by LLM prompting):
     - `HIGH_VALUE_REFUND`: Refund orders exceeding `2,000,000 VND`.
     - `MISSING_ORDER_ID` / `ORDER_NOT_FOUND`: Refund missing an order ID, or non-existent/malformed order IDs (`ORD-9999`, `ABC-9988`).
     - `ANGRY_URGENT`: `angry` sentiment combined with `urgent` priority.
     - `LOW_RAG_SIMILARITY`: Zero policy chunks above `0.35` (**No-Hallucination Rule**).
4. **Full-Stack API & Human-in-the-Loop Operations Console (`main.py`, `web/`):**
   - **27 FastAPI JSON endpoints** (plus built-in `/` quick-test page): ticket triage, multi-turn customer replies, agent re-runs, human approval/edit (`PATCH /api/tickets/{id}/review`), analytics summary, live Policy & Order CRUD, Qdrant `search-debug` scoring inspector, runtime `.env` AI provider settings, and built-in evaluation endpoints (`/api/eval/run`, `/api/eval/report`).
   - **5-Tab React 19 + TypeScript + Tailwind v4 Console:** `TicketsTab` (with Split-View `TicketDetailDrawer` inspecting per-agent `trace`, latency, tokens, and RAG chunks), `OverviewTab`, `KnowledgeTab`, `EvalTab`, and `AISettingsTab`.

---

## Verification & Benchmark Results

### Automated Test Suite
- **16 tests passing** via `uv run pytest -v`:
  - `tests/test_chunker_and_rag.py`: heading-aware Markdown chunking, overlap bounds, Qdrant ingestion, hybrid keyword bonus, threshold filtering.
  - `tests/test_tools_and_guardrails.py`: regex order validation, lookup statuses, and all 4 deterministic escalation guardrail rules.
  - `tests/test_orchestrator_and_api.py`: `fast_path` vs `full_path`, bounded RAG retry, multi-turn follow-ups, FastAPI triage/review/eval endpoints.

### 28-Ticket Evaluation Harness (`eval/run_eval.py`, deterministic test pipeline + in-memory Qdrant)
Dataset: 28 realistic support tickets across all 6 categories, including **5 adversarial trap cases** (out-of-scope crypto/travel/weather queries and invalid order IDs `ORD-9999`, `ABC-9988`).

| Metric | Single-Prompt Baseline | Multi-Agent + Policy RAG + Guardrails | Delta |
| :--- | :---: | :---: | :---: |
| **Classification Accuracy (%)** | 75.0% | **100.0%** | +25.0% |
| **RAG Recall@3 (%)** | 0.0% | **100.0%** | +100.0% |
| **Guardrail Accuracy (%)** | 60.7% | **100.0%** | +39.3% |
| **Guardrail Precision (%)** | 50.0% | **100.0%** | +50.0% |
| **Guardrail Recall (%)** | 18.2% | **100.0%** | +81.8% |
| **Guardrail F1 (%)** | 26.7% | **100.0%** | +73.3% |
| **Trap Rejection Rate (%)** | 0.0% | **100.0%** | +100.0% |
| **Fast Path Optimization (%)** | 0.0% | **17.9%** | +17.9% |
| **Avg Latency** | 0.02 ms | **2.69 ms** | +2.67 ms |

> Full per-ticket comparison results are exported to `eval/report.csv` and `eval/latest_report.json` (`28/28` Multi-Agent cases matched expected category, RAG Recall@3, and escalation outcomes).

---

## What I learned

- Why explicit Python state orchestration (`TriagePipelineState` with `max_orchestrator_steps` and bounded retries) makes multi-agent debugging, latency/token tracing, and fallback handling transparent compared to opaque frameworks.
- How hybrid scoring (Qdrant cosine similarity + domain synonym unigram/bigram overlap bonus) improves Vietnamese policy retrieval while strict similarity gating and `other`-category retry blocking keep out-of-scope hallucinations at zero.
- How splitting public `customer_reply` from internal `draft_reply` behind deterministic financial/safety guardrails enables safe Human-in-the-Loop operations.
