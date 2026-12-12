# Multi-Agent Customer Support Triage & Policy RAG

**Status:** In Progress — Architecture & Engineering Specification Ready  
**Repository:** [catvansy/support-triage-multi](https://github.com/catvansy/support-triage-multi)  
**Focus:** Multi-agent orchestration, Qdrant vector search, tool calling, escalation guardrails, evaluation  
**Planned Stack:** Python, FastAPI, Pydantic, Qdrant, Embeddings, Gemini / Ollama API, Pytest, Docker Compose

## Problem

Customer support teams receive mixed tickets ranging from simple policy FAQs to urgent refund disputes. A single naive LLM prompt risks policy hallucinations, lacks live order context, and either slows down simple queries or answers high-risk refund requests without human oversight.

## Planned Architecture (3-Agent Pipeline)

1. **Triage & Router Agent:** Classifies ticket category, priority, and customer sentiment, extracts `order_id`, and selects a **Fast Path** (simple FAQ) or **Full Multi-Agent Path** (disputes, refunds, urgent complaints) to optimize latency and token cost.
2. **Policy RAG & Tool Agent:** Retrieves top-K policy chunks from **Qdrant** using cosine similarity (gated by `MIN_SIMILARITY_THRESHOLD`) and invokes a read-only `order_lookup` tool when an order ID is referenced.
3. **Responder & Escalation Guard Agent:** Drafts a grounded response citing exact policy sections and enforces deterministic escalation rules (`needs_human_review = true`) for high-value refunds, missing/invalid order IDs, angry + urgent tickets, or low RAG confidence.

## Planned Evaluation Scope

| System Variant | Tickets | Triage Category Acc | RAG Recall@3 | Escalation Guard Acc | Avg Latency (ms) |
| --- | :---: | :---: | :---: | :---: | :---: |
| Single-Prompt Baseline | *Pending* | *Pending* | — | *Pending* | *Pending* |
| Multi-Agent + Policy RAG | *Pending* | *Pending* | *Pending* | *Pending* | *Pending* |

> Note: Implementation and benchmark results will be added here upon completing the 6-milestone build in `support-triage-multi`.
