# Resume Screener Assistant

A screening tool for HR teams that pairs a Job Description (JD) with a Candidate Resume to generate structured, schema-validated match dossiers—complete with an overall compatibility score (0–100), top 5 matching skills, top 3 skill gaps, and 3 targeted interview questions tailored to those gaps.



---

## Table of Contents

- [Key Capabilities](#key-capabilities)
- [System Architecture](#system-architecture)
- [Repository Structure](#repository-structure)
- [Prerequisites](#prerequisites)
- [Local Setup & Running](#local-setup--running)
  - [1. Backend Setup (FastAPI)](#1-backend-setup-fastapi)
  - [2. Frontend Setup (React + Vite)](#2-frontend-setup-react--vite)
- [Running Automated Tests](#running-automated-tests)
- [Token Budget & Groq Rate Limits](#token-budget--groq-rate-limits)
- [Defensive Engineering & Privacy](#defensive-engineering--privacy)
  - [1. Strict Schema Enforcement & Self-Healing Retries](#1-strict-schema-enforcement--self-healing-retries)
  - [2. Candidate Privacy & In-Memory Processing](#2-candidate-privacy--in-memory-processing)
  - [3. Prompt Injection Defense](#3-prompt-injection-defense)
  - [4. Safe File Uploads](#4-safe-file-uploads)
- [Evaluation Deliverables & Associated Docs](#evaluation-deliverables--associated-docs)

---

## Key Capabilities

- **Dual Input Screening Workbench:** Recruiter can either paste plain text or upload resumes in **PDF (`.pdf`)**, **Word (`.docx`)**, or **Plain Text (`.txt`)** formats.
- **LLM Inference:** Powered by Groq inference (`openai/gpt-oss-120b` or Llama 3) with token-level strict JSON Schema constraints.
- **Strict Pydantic Validation:** Strict integer match score (0–100), exactly 5 skills, 3 gaps, and 3 interview questions with one-click clipboard copying.
- **Live Input Safeguards & Truncation:** Real-time character counting with automatic 4,000-character document clipping to guarantee safe token margins within Groq's 8,000 TPM limit.
- **Screening History Dashboard:** Filter and search past candidates by name (with SQL wildcard protection) and score tiers (High, Medium, Low match).
- **Zero Raw Resume Persistence:** Raw candidate resumes are processed strictly in volatile RAM and **never written to disk or the SQLite database**.
- **Mocked Pytest Suite:** 30 comprehensive tests running in ~1.2s with an autouse safety net ensuring 0 network calls and 0 token usage.

---

## System Architecture

```text
[ Browser / React (Vite + Tailwind) ]
                |
                |  (HTTP REST JSON / Multipart Form-Data)
                v
[ FastAPI Application (backend/app/main.py) ]
    ├── CORS Middleware (Exposes X-Input-Truncated)
    ├── /api/analyses (POST screening, GET history, DELETE)
    └── /api/analyses/upload-resume (Safe in-memory document parsing)
                |
    +-----------+-----------+
    |                       |
    v                       v
[ In-Memory Processing ]   [ Database Engine (SQLAlchemy 2.0) ]
  • Dynamic UUID Delimiters  • SQLite: resume_screener.db
  • 4,000 Char Truncation    • Analysis Model (JSON Report, Score, Name)
  • Zero PII Disk Writing    • RAW RESUME IS NEVER SAVED
    |
    v
[ LLM Client Boundary (Groq SDK) ]
  • Token-Level JSON Schema (`strict: true`)
  • Self-Healing Malformed JSON Retry
  • 429 Backoff & Retry-After Header Propagation
```

---

## Repository Structure

```text
SW HR/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   │   └── analyses.py         # REST endpoints (screening, history, upload, deletion)
│   │   ├── core/
│   │   │   └── config.py           # Pydantic-settings config (env validation, limits)
│   │   ├── db/
│   │   │   └── database.py         # SQLAlchemy engine, session maker, get_db dependency
│   │   ├── models/
│   │   │   └── analysis.py         # ORM model (stores validated report, candidate name, score)
│   │   ├── prompts/
│   │   │   └── screening.py        # System prompt + dynamic delimited user prompt
│   │   ├── schemas/
│   │   │   └── analysis.py         # Pydantic schemas (MatchReport, Request/Response contracts)
│   │   ├── services/
│   │   │   ├── analysis_service.py # Core orchestration (truncation, retries, persistence)
│   │   │   ├── document_parser.py  # Safe 64KB chunked stream parser (.pdf, .docx, .txt)
│   │   │   ├── history_service.py  # Filtered queries with SQL LIKE wildcard escaping
│   │   │   └── llm_client.py       # Groq API client with error mapping and retry handling
│   │   └── main.py                 # FastAPI ASGI entrypoint, CORS configuration
│   ├── tests/
│   │   ├── conftest.py             # In-memory SQLite (StaticPool), TestClient, FakeLLM, safety net
│   │   ├── test_schemas_and_prompts.py # Pydantic schema validation & delimiter tests
│   │   ├── test_api_reliability.py     # End-to-end API lifecycle, retry, and limit tests
│   │   └── test_privacy.py             # Zero-leakage, log sanitization, and injection tests
│   ├── .env.example                # Template with dummy keys
│   └── requirements.txt            # Pinned dependency manifest
├── frontend/
│   ├── src/
│   │   ├── components/
│   │   │   ├── DetailModal.tsx     # Full candidate dossier view with in-app delete guard
│   │   │   ├── ReportCard.tsx      # Match score bar, skills chips, gaps, copyable Qs
│   │   │   └── Sidebar.tsx         # Navigation & live candidate count badge
│   │   ├── pages/
│   │   │   ├── AnalyzePage.tsx     # Screening workbench, dual input, demo sample loader
│   │   │   └── HistoryPage.tsx     # Analytics KPI cards, score tier filters, search table
│   │   ├── api.ts                  # Axios client with error normalization
│   │   └── App.tsx                 # Tab shell & live candidate state sync
│   └── package.json
├── docs/
│   └── DECISIONS.md                # 17 detailed architectural decisions and token math
├── AI_USAGE.md                     # AI tools used, 3 key prompts, and 3 debugging case studies
└── README.md                       # This document
```

---

## Prerequisites

- **Python:** 3.11 or higher
- **Node.js:** v18 or higher (v20+ recommended)
- **Groq API Key:** Free API key from [Groq Console](https://console.groq.com)

---

## Local Setup & Running

### 1. Backend Setup (FastAPI)

1. Open a terminal and navigate to the `backend/` folder:
   ```bash
   cd backend
   ```

2. Create and activate a Python virtual environment:
   - **PowerShell (Windows):**
     ```powershell
     python -m venv venv
     Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
     .\venv\Scripts\Activate.ps1
     ```
   - **Command Prompt (Windows):**
     ```cmd
     python -m venv venv
     venv\Scripts\activate.bat
     ```
   - **macOS / Linux:**
     ```bash
     python3 -m venv venv
     source venv/bin/activate
     ```

3. Install the pinned dependencies:
   ```bash
   pip install -r requirements.txt
   ```

4. Create your `.env` configuration:
   ```bash
   cp .env.example .env
   ```
   Open `.env` and fill in your Groq API key:
   ```ini
   GROQ_API_KEY=gsk_your_actual_key_here
   GROQ_MODEL=openai/gpt-oss-120b
   DATABASE_URL=sqlite:///./resume_screener.db
   ```

5. Start the backend development server:
   ```bash
   uvicorn app.main:app --reload --port 8000
   ```
   The backend API will be live at `http://localhost:8000`. You can inspect the auto-generated Swagger documentation at `http://localhost:8000/docs`.

---

### 2. Frontend Setup (React + Vite)

1. Open a new terminal window and navigate to the `frontend/` folder:
   ```bash
   cd frontend
   ```

2. Install dependencies:
   ```bash
   npm install
   ```

3. Start the Vite development server:
   ```bash
   npm run dev
   ```
   Open your browser to `http://localhost:5173`. The Vite server automatically proxies requests or connects to `http://localhost:8000` via CORS.

---

## Running Automated Tests

The backend test suite contains **30 tests** covering schema enforcement, API reliability, SQL filtering, file upload guards, prompt injection isolation, and zero-PII retention.

To run the suite with full verbose reporting:

```bash
cd backend
pytest -v
```

:** 2–3 minute video presentation covering the live screening flow, schema validation, history search, and engineering tradeoffs.
