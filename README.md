# Cat Van Sy — Portfolio

Information Technology / Computer Science student focused on backend engineering, LLM applications, RAG pipelines, and Multi-Agent workflows. I enjoy building reliable AI services with FastAPI, deterministic validation guardrails, automated evaluation harnesses, and containerized deployment.

## Documents

- [Download CV (PDF)](assets/CV_AI_Engineer_Intern.pdf)

## Featured work

| Project | Period | Focus | Selected result |
| --- | --- | --- | --- |
| [Intelligent Document Processing (IDP) & Math Validator API](case-studies/document-idp-validator.md) | Dec 2026 | FastAPI, Pydantic, Gemini/Ollama, deterministic validation, Zalo Bot + Web Dashboard, PostgreSQL/SQLite, Docker | **102** automated tests passing; **100.0%** anomaly detection vs. **66.7%** baseline on 18-sample offline eval; V2 accounting dashboard & 3-sheet Excel export |
| [Multi-Agent Customer Support Triage & Policy RAG](case-studies/support-triage-multi-agent.md) | Dec 2026 | 3-agent orchestration, Qdrant RAG (`Cosine` + keyword bonus), `order_lookup` tool, 5 escalation guardrails, React console, Docker Compose | **16** tests passing; **100.0%** classification, **RAG Recall@3**, and **Guardrail F1** vs. **75.0% / 0.0% / 26.7%** baseline on 28-ticket `demo + Qdrant` eval |

## Technical focus

- **Backend & APIs:** Python, FastAPI, Pydantic, SQLAlchemy, Alembic, PostgreSQL / SQLite, REST APIs, Structured JSON Logging
- **AI & LLM Systems:** Google Gemini API, OpenAI-compatible / Ollama integration, Structured JSON extraction, Qdrant Vector Search, Multi-Agent orchestration, Guardrails
- **Quality & Evaluation:** Automated validation & escalation guardrails, `pytest` (102 + 16 tests), CSV evaluation harnesses, Excel reporting (`openpyxl`)
- **Frontend & Deployment:** React 19, TypeScript, Vite, Tailwind CSS, Docker Compose, Linux, Git / GitHub PR workflows

## About me

I am currently studying at **Ho Chi Minh City University of Transport** (expected graduation **[2027]**). I am seeking an **AI Engineer Intern** role where I can contribute to RAG pipelines, Multi-Agent systems, FastAPI backend services, evaluation tooling, and containerized deployment.

## Contact

- Email: [catvansy@gmail.com](mailto:catvansy@gmail.com)
- GitHub: [catvansy](https://github.com/catvansy)
- Location: Ho Chi Minh City, Vietnam

> Scope note: Benchmark metrics distinguish between the 18-sample offline harness (`LLM_PROVIDER=demo`) for IDP and the 28-ticket `demo + in-memory Qdrant` harness for Support Triage, alongside full-stack `pytest` suites (`102` and `16` passing tests).
