# Intelligent Document Processing (IDP) & Math Validator API

**Period:** May 2026 – August 2026  
**Repository:** [catvansy/intelligent-document-processing](https://github.com/catvansy/intelligent-document-processing) *(private repo — source available upon request)*  
**Focus:** Document parsing, structured JSON extraction, deterministic math/date validation, V2 Zalo Bot + Web Review Dashboard + Excel export  
**Stack:** Python, FastAPI, Pydantic, PyPDF, Pillow, SQLAlchemy, Alembic, PostgreSQL / SQLite, React 19, Vite, TypeScript, Tailwind CSS, `openpyxl`, Docker Compose

## Problem

Unstructured invoices and quotations (PDFs, Markdown text, and receipt images from chat groups) require manual accounting entry and are vulnerable to silent LLM extraction mistakes, duplicate submissions, or arithmetic typos on the source document. The goal is to convert messy documents into validated JSON schemas, verify every line-item and total calculation deterministically, flag defective documents for human review, and streamline accounting approval.

## System & data context

- **Multi-Format Input:** Supports plain text, Markdown, digital PDFs (`pypdf`), scanned PDFs, and images (`.png`, `.jpg`, `.jpeg`, `.webp` preprocessed via Pillow with EXIF transpose and magic-byte sniffing).
- **LLM Provider Adapter:** Uniform interface supporting Google Gemini (`gemini-3.5-flash-lite` with `503` fallback and Interactions API support), OpenAI-compatible endpoints (including local Ollama), and a deterministic offline `demo` mode for CI/CD testing.
- **V2 Persistence & Channel Workflow:** Integrates a Zalo Group Bot (webhook + CLI polling, sender traceability, and 3-tier duplicate detection using SHA-256 file hashing, perceptual 64-bit dHash, and invoice-field matching), PostgreSQL/SQLite storage via SQLAlchemy + Alembic migrations, and a React/Vite/Tailwind review dashboard.

## Architecture & workflow

1. **Ingestion & Deduplication:** Accepts uploads via FastAPI (`/extract/text`, `/extract/file`) or Zalo Group Bot messages; deduplicates identical, re-compressed, and duplicate business invoices using SHA-256, perceptual dHash (Hamming distance), and vendor/invoice-field checks.
2. **Verbatim LLM Extraction:** Prompts the model at `temperature=0` to transcribe printed numbers verbatim into strict Pydantic schemas rather than silently altering totals.
3. **Deterministic Math & Date Validator:** Checks required fields, strict `YYYY-MM-DD` dates, line-item math (`quantity * unit_price == line_total`), subtotal consistency, and grand total (`base + tax == total`) with currency-aware tolerances (`1.0` for `VND`/`JPY`/`KRW`; `0.02` for decimal currencies).
4. **Targeted Self-Correction & Escalation:** On validation failure, runs at most 1 targeted LLM re-check with exact error details; persistent discrepancies are flagged `needs_human_review = true`.
5. **Accounting Review & Excel Export:** Side-by-side web dashboard (image zoom/rotate ↔ field editing & approval) and 3-sheet `.xlsx` export (`Tong_Hop` with live `COUNTIF`/`SUMIF`/`SUM` formulas, `Danh_Sach_Hoa_Don`, and `Chi_Tiet_Hang_Hoa`).

## Verification & Benchmark Results

### Automated Test Suite
- **102 tests passing** via `uv run pytest -v`, covering parser edge cases, currency-aware arithmetic/date validation, single-pass self-correction, FastAPI HTTP error mapping (`400 / 413 / 422 / 502`), Zalo webhook handling & dHash deduplication, DB repositories, Excel analytics export, and V2 E2E flows.

### 18-Sample Extraction & Anomaly Benchmark (`provider=demo`, `model=offline-demo-regex`, `n=18`)
Dataset: 12 valid VN/EN invoices (with & without VAT across VND, USD, EUR, JPY) + 6 intentionally defective invoices (line-item mismatch, subtotal mismatch, USD cent mismatch, invalid date `2026/99/10`, missing vendor, missing total).

| Mode | Samples | Vendor Acc | InvoiceNo Acc | Date Acc | Total Acc | Anomaly / Review Detection Acc | Avg Latency (ms) |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| `baseline_extract_only` | 18 | 100.0% | 100.0% | 100.0% | 100.0% | **66.7%** | 0.06 |
| `extract_plus_validator` | 18 | 100.0% | 100.0% | 100.0% | 100.0% | **100.0%** | 0.15 |

> Takeaway: Without deterministic cross-checks, baseline extraction passes all 6 defective invoices downstream (`66.7%` review detection). Adding the deterministic validator raises anomaly detection to **100.0%** in the offline harness with negligible overhead (`+0.09 ms`).

## What I learned

- Why verbatim extraction paired with deterministic Python validation catches billing typos and subtle currency-rounding errors that prompting alone misses.
- How to evolve a clean V1 AI API into a full-stack V2 workflow (Zalo bot traceability, perceptual image deduplication, Alembic-migrated storage, React review UI, and formula-driven Excel reporting) while keeping `102` automated tests green.
