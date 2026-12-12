# Multi-Agent Customer Support Triage & Policy RAG

**Period:** December 2026  
**Repository:** [catvansy/support-triage-multi](https://github.com/catvansy/support-triage-multi) *(private repo — source available upon request)*  
**Focus:** 3-agent orchestration, Qdrant vector search, read-only tool calling, deterministic escalation guardrails, Human-in-the-Loop Web Operations Console  
**Stack:** Python, FastAPI, Pydantic, Qdrant, SQLite, Gemini / OpenAI-compatible (Ollama) API, React 19, Vite, TypeScript, Tailwind CSS v4, Pytest, Docker Compose

## Problem

Customer support teams receive mixed tickets ranging from simple policy FAQs to urgent refund disputes. A single naive LLM prompt risks policy hallucinations, lacks live order context, and either delays simple queries or sends unverified responses on high-risk refund requests without human oversight.

## System & data context

- **Policy Knowledge Base:** 5 structured Markdown policy documents (`refund_policy.md`, `warranty_policy.md`, `shipping_sla.md`, `account_security.md`, `technical_troubleshooting.md`) chunked by heading (`##`) with overlap into **24 chunks** indexed in **Qdrant** (`Distance.COSINE` + keyword overlap bonus).
- **LLM & Embedding Adapter:** Supports Google Gemini (`gemini-2.5-flash` + `text-embedding-004`), OpenAI-compatible / local Ollama (`qwen2.5:7b` + `nomic-embed-text`), and a deterministic offline `demo` provider for reproducible CI testing.
- **Order Catalog & Persistence:** Read-only `order_lookup` tool validating `ORD-XXXX` order IDs against 14 sample orders (`data/orders.json`), paired with SQLite ticket persistence and a React 19 Human-in-the-Loop Operations Console.

## Multi-Agent architecture

1. **Agent 1 — Triage & Router (`triage.py`):** Classifies `category`, `priority`, and `sentiment`, extracts `order_id`, rewrites concise RAG search queries, and routes simple FAQs through `fast_path` (skipping order lookup) vs. `full_path` for disputes, refunds, and urgent tickets.
2. **Agent 2 — Policy RAG & Tool Agent (`researcher.py`):** Queries Qdrant top-K policy chunks filtered by `MIN_SIMILARITY_THRESHOLD` (`0.35`) and invokes `order_lookup` when relevant, with at most 1 bounded RAG retry if an in-domain query returns zero hits.
3. **Agent 3 — Responder & Escalation Guard (`responder.py`):** Drafts grounded replies citing exact `[source_file - section_title]` passages and enforces **5 deterministic escalation guardrails** (`needs_human_review = true`):
   - `HIGH_VALUE_REFUND` (`amount_vnd > 2,000,000 VND`)
   - `MISSING_ORDER_ID` (refund requested without a valid order reference)
   - `ORDER_NOT_FOUND` (missing or malformed order ID like `ORD-9999` / `ABC-9988`)
   - `ANGRY_URGENT` (`angry` sentiment paired with `urgent` priority)
   - `LOW_RAG_SIMILARITY` (no policy chunks above threshold — **No-Hallucination Rule**)
4. **Backend & Operations Console:** 13 FastAPI endpoints (`/triage`, `/policies/ingest`, `/api/tickets`, `/api/tickets/{id}/review`, `/api/analytics/summary`, `/api/policies/search-debug`, `/api/settings/ai`) plus a 4-tab React/Vite console with a Split-View Review Drawer and full per-agent reasoning trace.

## Verification & Benchmark Results

### Automated Test Suite
- **16 tests passing** via `uv run pytest -v` (`test_chunker_and_rag.py`, `test_tools_and_guardrails.py`, `test_orchestrator_and_api.py`).

### 28-Ticket Evaluation Harness (`eval/run_eval.py`, `llm_provider=demo`, `qdrant_mode=memory`)
Dataset: 28 realistic support tickets, including 5 adversarial trap cases (out-of-scope finance/travel/weather queries and invalid order IDs `ORD-9999`, `ABC-9988`).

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

> Results exported automatically to `eval/report.csv` (`28/28` Multi-Agent evaluation cases matched expected category, RAG Recall@3, and Guardrail outcomes).

## What I learned

- How separating routing, vector retrieval + tool execution, and deterministic safety guardrails prevents policy hallucinations and provides transparent per-agent traces.
- Why fast-path routing optimizes latency/token spend on routine FAQs without sacrificing strict escalation checks on high-risk refunds.
- How to measure Retrieval (`Recall@3`), Classification, and Escalation Guardrail F1 independently on adversarial trap cases.
