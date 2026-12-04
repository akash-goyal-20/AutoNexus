<div align="center">
  <img src="frontend/public/autonexus-logo.png" alt="AutoNexus Logo" width="72" />
  <h1>AutoNexus</h1>
  <p><strong>Tabular ML Pipeline Synthesis via Deterministic Profiling and Constrained LLM Reasoning</strong></p>
  <p>Upload a CSV, inspect deterministically computed dataset facts, and receive an explainable ML strategy plus statically validated <code>scikit-learn</code> code - without sending raw rows to an LLM or fabricating accuracy scores.</p>

  <p>
    <a href="https://github.com/akash-goyal-20/Tabular-Pipeline-Synthesis-main/actions/workflows/ci.yml">
      <img src="https://github.com/akash-goyal-20/Tabular-Pipeline-Synthesis-main/actions/workflows/ci.yml/badge.svg" alt="CI" />
    </a>
    <img src="https://img.shields.io/badge/Python-3.12%2B-3776AB?logo=python&logoColor=white" alt="Python 3.12+" />
    <img src="https://img.shields.io/badge/FastAPI-0.115%2B-009688?logo=fastapi&logoColor=white" alt="FastAPI" />
    <img src="https://img.shields.io/badge/React-18.3-61DAFB?logo=react&logoColor=black" alt="React 18" />
    <img src="https://img.shields.io/badge/TypeScript-5.6-3178C6?logo=typescript&logoColor=white" alt="TypeScript" />
    <img src="https://img.shields.io/badge/Docker-Compose-2496ED?logo=docker&logoColor=white" alt="Docker Compose" />
  </p>
</div>

---

**Quick Start (Docker Compose):**

```bash
cp backend/.env.example backend/.env     # Set GOOGLE_API_KEY
docker compose up --build                # Open http://localhost:8080
```

Or run locally without Docker - see [Installation](#installation) and [Running Locally](#running-locally).

| | |
|---|---|
| **Core Rule** | Python computes facts, the LLM reasons over facts, the LLM never sees raw rows |
| **Workflow** | Upload CSV -> Pick target -> Deterministic profile -> Gemini strategy + code -> 13 static checks (+ 1 repair round) -> Optional sandboxed sample run |
| **Implementation Status** | All 8 stages of [`IMPLEMENTATION_PLAN.md`](IMPLEMENTATION_PLAN.md) + Phase 2 hardening complete |
| **Automated Tests** | 362 backend tests (`pytest`, `ruff` clean) + 27 frontend tests (`Vitest`), verified in CI including live Docker-sandbox tests |
| **Real-World Evaluation** | Verified end-to-end on `titanic.csv`, `penguins.csv`, and `taxis.csv` against live Gemini - see [`docs/stage7-real-world-run.md`](docs/stage7-real-world-run.md) |

---

## Table of Contents

- [What is AutoNexus?](#what-is-autonexus)
- [Why AutoNexus?](#why-autonexus)
- [Key Features](#key-features)
- [System Architecture](#system-architecture)
- [Tech Stack](#tech-stack)
- [Project Structure](#project-structure)
- [Getting Started](#getting-started)
  - [Requirements](#requirements)
  - [Installation](#installation)
  - [Environment Variables](#environment-variables)
  - [Running Locally](#running-locally)
- [Deploying with Docker](#deploying-with-docker)
- [How to Use & UI Walkthrough](#how-to-use--ui-walkthrough)
- [Technical Deep Dive](#technical-deep-dive)
  - [Deterministic Profiling](#deterministic-profiling)
  - [LLM Architecture](#llm-architecture)
  - [Static Validation (13 Checks)](#static-validation-13-checks)
  - [Optional Sandboxed Execution (MVP-1.5)](#optional-sandboxed-execution-mvp-15)
- [API Reference](#api-reference)
- [Testing & CI](#testing--ci)
- [Project Status & Known Limitations](#project-status--known-limitations)
- [Security Notes](#security-notes)
- [Roadmap](#roadmap)
- [Contributing & License](#contributing--license)

---

## What is AutoNexus?

**AutoNexus** is a full-stack web application built for transparent, auditable supervised machine learning pipeline synthesis on tabular CSV datasets. You upload a CSV, pick the column you want to predict, and walk through five stages:

```text
Upload  ->  Pick target  ->  Profile  ->  Strategy  ->  Pipeline
 CSV        the column       Python       the plan      the code
            to predict       measures     + reasons     + checks
```

1. **Deterministic Profiling:** After upload, pure Python (`pandas` and `numpy` - no AI call) inspects every column, infers data types, flags quality issues and target leakage, selects an imbalance-appropriate evaluation metric, and builds distribution charts.
2. **Constrained LLM Synthesis:** Only at **Strategy** does Google Gemini (`gemini-3.1-flash-lite`) get involved. It never receives raw dataset rows - only a bounded JSON `ProfileCard` summary. It commits to a structured modelling plan (`dropped_columns`, `preprocessing`, `candidate_models`, `validation_strategy`, `risks`) before writing the `scikit-learn` Python code.
3. **Static Verification:** Before you see it, the generated script is statically checked via Python's AST (never executed) against 13 rules: syntax compilation, import allowlist, dangerous calls, removed `scikit-learn` APIs, hallucinated column names, target usage, and strategy-profile consistency.

**By default, generated code is never executed, and no model accuracy score is ever shown.** That is a deliberate architectural guarantee, not a missing feature. On your own machine or in a container, you can optionally switch on sample execution (`ENABLE_LOCAL_EXECUTION=true`), which runs only server-stored code on a 500-row sample inside an isolated subprocess or locked-down Docker container and displays `stdout`/`stderr` verbatim.

---

## Why AutoNexus?

Most AutoML tools train models behind the scenes and hand you a headline number ("94% accurate"). That number is only trustworthy if every upstream preprocessing, leakage, and metric decision was sound. AutoNexus takes the opposite approach:

- **Facts are computed, never guessed:** Every statistic on the Profile screen is computed deterministically by Python on your actual CSV.
- **Raw rows never leave the server:** The LLM receives only a JSON `ProfileCard` (column names, types, missingness, counts, and up to 5 truncated labels for low-cardinality categoricals) - never your data rows.
- **Reasoning precedes code:** `GenResult` declares all strategy fields before `code`, forcing the model to commit to its plan before generating Python.
- **Code is auditable and verified visibly:** You receive clean, readable `scikit-learn` code alongside the 13-check validation report. A failing check never hides the code; it surfaces directly above it so you can inspect and decide.
- **Zero fabricated metrics:** `GenResult` has no field capable of holding a performance score, enforced in both backend Pydantic schemas and frontend TypeScript types.

---

## Key Features

- **Streaming CSV Ingest & Structural Checks:** 50 MB streaming size limit, 500 MB in-memory cap, 1,000-column limit, C-engine parsing (`engine="c"`), and pre-`pandas` duplicate-header rejection (`DUPLICATE_COLUMNS`) before `pandas` can mangle names to `col.1`.
- **7-Rung Deterministic Dtype Ladder:** Classifies columns into `boolean`, `datetime`, `numeric_discrete`, `numeric_continuous`, `categorical`, `text`, or `unknown`, including currency/separator coercion (`numeric_as_string`).
- **Automated Leakage & Quality Flags:** Computes per-column target association in `[0, 1]` using Spearman rank correlation, correlation ratio (eta), or normalized class purity, flagging `potential_leakage` above `0.98`, alongside `all_missing`, `high_missing`, `constant`, `quasi_constant`, `id_like`, and `high_cardinality`.
- **Imbalance-Aware Metric Selection:** Selects `accuracy`, `f1`, or `pr_auc` by binary class-balance bands (`<=1.5:1`, `<=10:1`, `>10:1`), `f1_macro` for multiclass, and `rmse` for regression - always showing secondary metrics (`roc_auc` only as a binary secondary).
- **Interactive Refinement & Distribution Charts:** Override ambiguous discrete-numeric targets to regression, exclude specific feature columns before generation, and inspect 20-bin histograms or top-12 level charts (`GET /distributions`, strictly off-prompt).
- **Resilient Gemini Synthesis & Repair:** Round-robin key rotation across up to 4 keys (`GOOGLE_API_KEY` + `1/2/3`) on 429, 1 schema-repair retry on malformed JSON, and 1 automatic static-check repair round (`CHECK_REPAIR_ROUNDS = 1`) when an error-severity check fails.
- **Session Recovery & Usage Tracking:** SQLite WAL persistence with an hourly 24-hour TTL sweeper, full browser refresh recovery via `GET /datasets/{id}`, and token/latency tracking via `GET /datasets/{id}/usage`.
- **Optional Sandboxed Execution (MVP-1.5):** `LocalSubprocessSandbox` (`.venv-runner`) and `DockerSandbox` (`--network none`, `--read-only`, non-root UID `65534`, `--cap-drop ALL`, cgroup limits) running on a fixed-seed 500-row sample with per-class minimum guarantees.
- **Production Auth, Rate Limiting & Container Stack:** Shared bearer tokens (`API_TOKENS`, mandatory for `DEPLOYMENT_ENV=hosted`), per-client sliding-window rate limits, single-flight concurrency locks, and `nginx` reverse proxy.

---

## System Architecture

```mermaid
flowchart TD
    UI["React + Vite Frontend\n(5 Workflow Screens, Single useReducer)"] -->|"JSON over HTTP\n(nginx /api proxy in Compose)"| SEC
    SEC["security.py\nBearer Token Auth + Sliding Rate Limits"] --> ING
    ING["ingest.py\n50MB Stream Cap, Header Check, C-Engine"] --> PROF
    PROF["profiler.py + dtypes.py + leakage.py + metrics.py\nDeterministic Facts (No LLM)"] --> CARD
    PROF --> DIST["distributions.py\nHistograms & Level Counts (Off-Prompt)"]
    CARD[["ProfileCard JSON\n(Max 200 Cols - Only Thing LLM Sees)"]] --> LLM
    LLM["llm.py + prompts.py\nGemini Structured Output, Key Rotation, Repair"] --> GEN
    GEN[["GenResult\nStrategy Fields BEFORE Code"]] --> VAL
    VAL["validation.py\n13 Static AST & Consistency Checks"] -->|"ERROR Check Failed (Max 1 Round)"| REP["Check-Repair Round\nFailing Checks Sent Back"]
    REP --> LLM
    VAL --> STORE[("SQLite WAL\n24h TTL Sweeper")]
    STORE -->|"Optional: ENABLE_LOCAL_EXECUTION=true"| EXE
    EXE["execution.py\nAST Preflight + 500-Row Sample"] --> SUB["LocalSubprocessSandbox\n(.venv-runner, Local Only)"]
    EXE --> DOCK["DockerSandbox\n(--network none, Read-Only, Non-Root)"]
    DIST --> UI
    STORE --> UI
```

| Stage | Module(s) | Architectural Guarantee |
|---|---|---|
| **Upload** | `ingest.py` | Size refused while streaming; duplicate headers refused before `pandas` can mangle them |
| **Profile** | `profiler.py`, `dtypes.py`, `leakage.py`, `metrics.py` | Pure deterministic Python; every threshold is a named constant in `heuristics.py` |
| **Generate** | `llm.py`, `prompts.py` | Accepts a `ProfileCard`, never a `DataFrame`; strategy fields precede `code` |
| **Validate** | `validation.py` | Static AST/compile only; failures render alongside the code, never instead of it |
| **Execute (Optional)** | `execution.py` | Off by default; runs only server-generated code on <=500 sample rows; killed on timeout |

---

## Tech Stack

| Layer | Technology | Notes |
|---|---|---|
| **Backend** | Python (`>=3.12`), FastAPI (`>=0.115`), Uvicorn (`>=0.32`), Pydantic v2 (`>=2.9`), `pydantic-settings` | Single-worker ASGI server; strict schema contracts |
| **Data & Profiling** | `pandas >=2.2,<3`, `numpy >=2.1` | `pandas` pinned `<3.0` so string columns stay `object` dtype; C engine enforced globally |
| **LLM Integration** | `google-genai >=1.0` (`gemini-3.1-flash-lite`), `httpx >=0.27` | Unified Gemini SDK (not deprecated `google-generativeai`) |
| **Persistence** | SQLite (`sqlite3` stdlib), WAL mode | 4 tables (`datasets`, `generations`, `pipelines`, `runs`), no ORM |
| **Runner (Optional)** | `scikit-learn >=1.5`, `pandas >=2.2,<3`, `numpy >=2.1` | Isolated in `.venv-runner` or `runner.Dockerfile` (API never imports `scikit-learn`) |
| **Frontend** | React 18.3, TypeScript 5.6 (strict), Vite 5.4, Tailwind CSS v4 | `@theme` tokens in `src/index.css`; hand-rolled History API routing (`src/routes.ts`) |
| **Frontend Libraries** | `react-dropzone`, `shiki` (`shiki/core` Python-only), `framer-motion`, `lucide-react` | No UI component library, no `recharts`, no `react-router` |
| **Quality & CI** | `pytest`, `pytest-asyncio`, `ruff`, `Vitest 2`, Testing Library, `jsdom`, Docker, `nginx:1.27-alpine` | Offline cassette tests + 4-job GitHub Actions CI |

Explicitly **not** used anywhere in this repository (by rule in [`CLAUDE.md`](CLAUDE.md)): `LangChain`, `LangGraph`, `Instructor`, `ydata-profiling`, `Redis`, `Celery`, `SQLAlchemy`, `pyarrow`.

---

## Project Structure

```text
Tabular-Pipeline-Synthesis-main/
├── .github/workflows/ci.yml              # Backend, Docker-sandbox, deploy-smoke, and frontend CI jobs
├── CLAUDE.md                             # Binding engineering rules and invariants
├── IMPLEMENTATION_PLAN.md                # Frozen architecture and 8-stage build order
├── information.md                        # Comprehensive 7-chapter technical knowledge base for final report
├── docker-compose.yml                    # Production stack: api + web (nginx) on port 8080
├── backend/
│   ├── app/
│   │   ├── main.py                       # FastAPI app factory, CORS, lifespan TTL sweeper, error envelope
│   │   ├── config.py                     # Environment settings + hosted/execution boot guards
│   │   ├── models.py                     # Pydantic v2 schemas (prompt surface vs human comments)
│   │   ├── errors.py                     # ErrorCode enum (24 codes) + HTTP status/retryability table
│   │   ├── heuristics.py                 # All 38 named threshold/policy constants with rationale
│   │   ├── heuristics.md                 # Cross-cutting interactions between constants
│   │   ├── ingest.py                     # Streaming size cap, duplicate header rejection, C-engine parse
│   │   ├── dtypes.py                     # 7-rung dtype classification ladder
│   │   ├── profiler.py                   # ProfileCard builder, task inference/override, 200k sampling
│   │   ├── leakage.py                    # Target association (Spearman, Eta, normalized Purity)
│   │   ├── metrics.py                    # Deterministic metric selection from class balance
│   │   ├── distributions.py              # 20-bin histogram / top-12 level data (off-prompt)
│   │   ├── prompts.py                    # SYSTEM_PROMPT + bounded ProfileCard JSON serializer
│   │   ├── llm.py                        # LLMProvider protocol, GeminiProvider, key rotation, repair loops
│   │   ├── validation.py                 # 13 static AST & consistency checks
│   │   ├── execution.py                  # MVP-1.5: AST preflight, 500-row sampler, Subprocess & Docker sandboxes
│   │   ├── security.py                   # Bearer-token constant-time check & sliding-window rate limits
│   │   ├── storage.py                    # SQLite WAL persistence and hourly TTL sweeper
│   │   └── api/
│   │       ├── health.py                 # GET /api/health
│   │       └── datasets.py               # /api/datasets/* endpoints + single-flight concurrency locks
│   ├── tests/                            # 12 pytest suites, 3 Gemini cassettes, 21+ fixtures, contract test
│   ├── pyproject.toml                    # Backend dependencies, ruff & pytest configuration
│   ├── runner-requirements.txt           # Isolated runner dependencies
│   ├── Dockerfile                        # Non-root single-worker API container
│   ├── runner.Dockerfile                 # Locked-down Docker execution sandbox image
│   └── .env.example
├── frontend/
│   ├── src/
│   │   ├── App.tsx                       # Single useReducer state + History API routing
│   │   ├── routes.ts                     # URL <-> Screen mapping
│   │   ├── state.ts                      # Pure reducer invariants
│   │   ├── api.ts                        # Fetch wrapper, auth header, error unwrapping, click-event guard
│   │   ├── types.ts                      # Hand-written TypeScript mirror of backend/app/models.py
│   │   ├── index.css                     # Tailwind v4 @theme design tokens
│   │   ├── screens/                      # LandingScreen, UploadScreen, TargetScreen, ProfileScreen, StrategyScreen, CodeScreen
│   │   └── components/                   # layout/, upload/, target/, profile/, strategy/, pipeline/, shared/
│   ├── Dockerfile                        # Multi-stage Node 22 build -> nginx:1.27-alpine
│   ├── nginx.conf                        # SPA fallback, /api proxy, security headers
│   ├── package.json
│   └── .env.example
└── docs/
    ├── adr/                              # ADR 0001 (facts vs reasoning) & ADR 0002 (execution boundary)
    ├── Agentic_AutoML_Apple_HIG_Design_System.md
    ├── development.md                    # Local dev traps & cassette rules
    ├── not-building.md                   # Explicit scope exclusions
    ├── spike-01-gemini-structured-output.md
    ├── srs-status.md                     # Feature status & backlog
    ├── stage7-real-world-run.md          # End-to-end results on titanic, penguins, taxis
    └── what-is-autonexus.md
```

---

## Getting Started

### Requirements

- **Python 3.12+** (`backend/pyproject.toml` requires `>=3.12`)
- **Node.js 18+** and **npm**
- **Google Gemini API Key** from [Google AI Studio](https://aistudio.google.com/) (free tier works; required only for `POST /api/datasets/{id}/generate`)
- **Optional:** Docker Engine / Docker Desktop (for `docker compose` deployment or `EXECUTION_BACKEND=docker`)

> **OS Portability Note:** Virtual environments and `node_modules` are not portable across operating systems. If cloning or copying from another OS, delete `backend/.venv`, `backend/.venv-runner`, and `frontend/node_modules` and reinstall cleanly.

### Installation

```bash
git clone https://github.com/akash-goyal-20/Tabular-Pipeline-Synthesis-main.git
cd Tabular-Pipeline-Synthesis-main
```

#### 1. Backend Environment

**macOS / Linux:**

```bash
cd backend
python3 -m venv .venv
.venv/bin/python -m pip install -e ".[dev]"
cp .env.example .env
```

**Windows (PowerShell):**

```powershell
cd backend
py -3.13 -m venv .venv
.venv\Scripts\python -m pip install -e ".[dev]"
copy .env.example .env
```

Open `backend/.env` and set `GOOGLE_API_KEY` to your Gemini API key.

#### 2. Runner Virtual Environment (Optional - Only for Local Sample Execution)

Skip this unless you enable `ENABLE_LOCAL_EXECUTION=true`. The API environment intentionally never installs `scikit-learn`.

```bash
cd backend
python3 -m venv .venv-runner
.venv-runner/bin/python -m pip install -r runner-requirements.txt
# On Windows: .venv-runner\Scripts\python -m pip install -r runner-requirements.txt
```

#### 3. Frontend Dependencies

```bash
cd frontend
npm install
```

### Environment Variables

#### Backend (`backend/.env`, copied from `backend/.env.example`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `GOOGLE_API_KEY` | Yes (for `/generate`) | `""` | Primary Gemini API key |
| `GOOGLE_API_KEY1`..`3` | No | `""` | Optional extra keys for round-robin rotation and 429 failover |
| `LLM_MODEL` | No | `gemini-3.1-flash-lite` | Pinned Gemini model identifier |
| `LLM_TIMEOUT_S` | No | `60` | Request timeout in seconds (Gemini enforces ~10s floor) |
| `DEPLOYMENT_ENV` | No | `local` | `local` or `hosted` (governs auth and execution boot guards) |
| `ENABLE_LOCAL_EXECUTION` | No | `false` | Enables `POST /datasets/{id}/execute` and UI Run button |
| `EXECUTION_BACKEND` | No | `subprocess` | `subprocess` (local only) or `docker` (required outside `local`) |
| `EXECUTION_DOCKER_IMAGE` | No | `autonexus-runner:latest` | Runner image for `DockerSandbox` |
| `EXECUTION_TIMEOUT_S` | No | `60` | Wall-clock timeout per execution before process-group / container kill |
| `EXECUTION_SAMPLE_ROWS` | No | `500` | Maximum sample rows passed to executed pipeline |
| `RUNNER_PYTHON` | No | `.venv-runner/bin/python` | Runner interpreter path (auto-translated on Windows) |
| `UPLOAD_DIR` | No | `./data/uploads` | Directory for UUID-named CSV uploads |
| `DB_PATH` | No | `./data/app.db` | SQLite database path |
| `DATASET_TTL_HOURS` | No | `24` | Retention window before hourly TTL cleanup |
| `MAX_FILE_MB` | No | `50` | Streaming upload size limit (MB) |
| `MAX_COLS` | No | `1000` | Maximum accepted column count |
| `CORS_ORIGINS` | No | `http://localhost:5173` | Comma-separated allowed browser origins |
| `API_TOKENS` | Yes (if `hosted`) | `""` | Comma-separated bearer tokens (`Authorization: Bearer <token>`) |
| `RATE_LIMIT_GENERATIONS_PER_HOUR` | No | `10` | Per-client hourly budget for `/generate` |
| `RATE_LIMIT_UPLOADS_PER_HOUR` | No | `30` | Per-client hourly budget for uploads |
| `RATE_LIMIT_EXECUTIONS_PER_HOUR` | No | `30` | Per-client hourly budget for `/execute` |
| `RATE_LIMIT_REQUESTS_PER_MINUTE` | No | `120` | Per-client per-minute budget for general dataset routes |

#### Frontend (`frontend/.env.local`, see `frontend/.env.example`)

| Variable | Required | Default | Description |
|---|---|---|---|
| `VITE_API_BASE` | No | `http://localhost:8000/api` | Backend API base URL (override if port 8000 is taken) |

### Running Locally

Run backend and frontend in two terminals:

**Terminal 1 (Backend, from `backend/`):**

```bash
.venv/bin/python -m uvicorn app.main:app --reload --port 8000
```

**Terminal 2 (Frontend, from `frontend/`):**

```bash
npm run dev
```

Open **`http://localhost:5173`** (use `localhost`, not `127.0.0.1`, to match `CORS_ORIGINS`).
Verify health: `curl http://localhost:8000/api/health`.

---

## Deploying with Docker

The repository includes a two-container production stack (`docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`):

```bash
cp backend/.env.example backend/.env    # Set GOOGLE_API_KEY (and API_TOKENS if hosted)
docker compose up --build -d
docker compose ps                        # Both api and web report (healthy)
```

Open **`http://localhost:8080`** (configurable via `AUTONEXUS_PORT`).

- **Single Origin:** `nginx` serves the built React SPA and proxies `/api/` to the internal `api` container (no CORS needed; API port is not published).
- **Persistent Volume:** `autonexus-data` stores `app.db` and `uploads/`, swept on the 24-hour TTL.
- **Hardened Proxy & Process:** Non-root API container (UID 10001), single Uvicorn worker (`--workers 1`), `X-Forwarded-For` overwritten by `nginx`, and security headers (`nosniff`, `DENY`, `no-referrer`).
- **Exposing Beyond Localhost:** Set `DEPLOYMENT_ENV=hosted` and `API_TOKENS` in `backend/.env`, place a TLS-terminating reverse proxy (Caddy, Traefik, or cloud LB) in front of port 8080, and keep `ENABLE_LOCAL_EXECUTION=false` unless you deliberately configure `EXECUTION_BACKEND=docker` with a runner image.

---

## How to Use & UI Walkthrough

1. **Landing (`/`):** Introduces the privacy-preserving workflow and opens the workspace.
2. **Stage 1 - Upload (`/upload`):** Drag-and-drop or browse a CSV (max 50 MB, 1,000 columns). Invalid files are rejected immediately with actionable error codes.
3. **Stage 2 - Target Selection (`/target`):** Search and pick the single prediction target column.
4. **Stage 3 - Data Profile (`/profile`):** Review deterministic dataset stats, class-balance bar, rule-selected primary/secondary metrics, per-column flags, and expandable distribution charts (`MiniDistribution` / `DistributionDetail`). Override discrete-numeric ambiguity to regression if needed, and optionally exclude feature columns.
5. **Stage 4 - ML Strategy (`/strategy`):** Review the Gemini-authored plan: `analysis_summary`, numbered preprocessing steps, dropped columns with profile-backed reasons, validation scheme, 2-4 candidate models (`In code` badge on rank 0), and dataset-specific risks.
6. **Stage 5 - Pipeline & Validation (`/pipeline`):** Review the persistent `"This pipeline has not been executed. Static checks only."` notice (or `ExecutedNotice` after a sample run), LLM token/latency usage, the 13-check `ValidationChecklist` positioned above the code, and syntax-highlighted `pipeline.py` with Copy and Download actions.

*(Capstone Report Tip: Capture screenshots of all 6 screens above from the running app and place them in `docs/screenshots/` before final submission.)*

---

## Technical Deep Dive

### Deterministic Profiling

Computed entirely in Python (`profiler.py`, `dtypes.py`, `leakage.py`, `metrics.py`) with every threshold documented in `backend/app/heuristics.py`:

- **7-Rung Dtype Ladder (`dtypes.py`):** `UNKNOWN` (all null) -> `BOOLEAN` (native bool or `{true/false, 1/0, yes/no, y/n, t/f}`) -> `DATETIME` (random 1,000-row sample parse rate `>= 0.90`) -> `NUMERIC_DISCRETE` (`<= 20` unique) / `NUMERIC_CONTINUOUS` (native or coerced `[,$£€¥%\s]` strings `>= 0.90`) -> `TEXT` (`unique_pct >= 0.99`) -> `CATEGORICAL`.
- **Leakage Association (`leakage.py`):** Computes unsigned `[0, 1]` association using Spearman rank correlation (numeric vs regression), correlation ratio $\eta$ (numeric vs classification or categorical vs regression), or normalized level purity (categorical vs classification). Scores `> 0.98` set `potential_leakage`.
- **Sampling (`SAMPLE_THRESHOLD = 200_000`):** Cardinality and missingness always run on the full DataFrame; only the $O(\text{rows} \times \text{cols})$ leakage pass samples 200,000 rows (`profiled_on_sample = true`).
- **Metric Rules (`metrics.py`):** Binary classification picks `accuracy` (`<=1.5:1`), `f1` (`<=10:1`), or `pr_auc` (`>10:1`), with `roc_auc` restricted to secondaries; multiclass picks `f1_macro`; regression picks `rmse`.

### LLM Architecture

- **Strict Boundary:** `llm.py` accepts `ProfileCard` (capped at `PROMPT_MAX_COLUMNS = 200`), never a `DataFrame`. Prompt-injection instructions in `prompts.py` mark column names and truncated (`<= 40` chars, max 5) low-cardinality category labels as inert data.
- **Load-Bearing Schema Order:** `GenResult` declares `problem_type`, `target_column`, `primary_metric`, `dropped_columns`, `preprocessing`, `candidate_models`, `validation_strategy`, `analysis_summary`, and `risks` before `code` (verified 9/9 in [`docs/spike-01-gemini-structured-output.md`](docs/spike-01-gemini-structured-output.md)).
- **Self-Correction:** One schema-repair attempt (`MAX_ATTEMPTS = 2`) for unparseable JSON, and one check-repair attempt (`CHECK_REPAIR_ROUNDS = 1`) when an `ERROR`-severity static check fails (keeping the result with fewer errors).

### Static Validation (13 Checks)

| Check ID | Severity | What It Verifies |
|---|---|---|
| `syntax_compile` | Error | `compile()` and `ast.parse()` succeed |
| `ast_import_allowlist` | Error | Imports restricted to `pandas`, `numpy`, `sklearn` |
| `dangerous_calls` | Error | Blocks `eval`, `exec`, `compile`, `__import__`, `os.system`, `subprocess`, `socket`, `requests`, `urllib` |
| `removed_sklearn_api` | Error | Catches removed `scikit-learn` APIs (`squared=`, `sparse=`, `base_estimator=`, `max_features="auto"`, `plot_*` helpers) with exact replacements |
| `hallucinated_columns` | Error | Flags near-miss column literals (`SequenceMatcher >= 0.85`) not in profile or self-defined (`df["new"] = ...`) |
| `target_column_referenced` | Error | Target column name appears in code |
| `gen_result_self_consistency` | Error | `problem_type`, `target_column`, `primary_metric` match `ProfileCard` |
| `pipeline_or_column_transformer` | Warning | Uses `Pipeline` or `ColumnTransformer` |
| `random_state_set` | Warning | Sets `random_state` for reproducibility |
| `split_or_cross_validation` | Warning | Evaluates via `train_test_split` or CV |
| `primary_metric_computed` | Warning | Computes the chosen primary metric |
| `declared_columns_exist` | Warning | Strategy's `dropped_columns` and `preprocessing` reference real columns |
| `dropped_columns_not_referenced` | Warning | Dropped and user-excluded columns are not used as features |

### Optional Sandboxed Execution (MVP-1.5)

Off by default (`ENABLE_LOCAL_EXECUTION=false`). When enabled:
1. Re-runs the 3 safety checks + an AST preflight banning `open()`, `globals()`, dunder attributes, OS-reaching attributes (`pd.io.common.os`), URLs, and absolute paths.
2. Draws a deterministic 500-row sample (`EXECUTION_SAMPLE_SEED = 42`) guaranteeing up to 10 rows per class for classification.
3. Executes `python -I -X utf8 pipeline.py` in a clean temp directory with scrubbed env vars and capped threads (`EXECUTION_THREAD_CAP = 2`), killing the process group (`os.killpg` / `taskkill /T`) on timeout.
4. For `EXECUTION_BACKEND=docker`, build the runner image first:
   ```bash
   cd backend && docker build -f runner.Dockerfile -t autonexus-runner:latest .
   ```
   Each run uses `--network none`, `--read-only`, `--tmpfs /tmp:rw,size=64m`, read-only bind mount, `--user 65534:65534`, `--cap-drop ALL`, `no-new-privileges`, and memory (`1024m`), CPU (`2`), and PID (`256`) limits.

---

## API Reference

Base path: `/api`. Non-2xx responses return `{"error": {"code": str, "message": str, "retryable": bool, "details": {}}}`.

| Method & Endpoint | Purpose | Success Response | Key Error Codes |
|---|---|---|---|
| `GET /health` | Liveness + `execution_enabled`, `execution_sample_rows`, `auth_required` | `200 HealthResponse` | - |
| `POST /datasets` | Upload CSV (`multipart/form-data`, field `file`) | `201 DatasetUploadResponse` | `FILE_TOO_LARGE` (413), `DATASET_TOO_LARGE_IN_MEMORY` (413), `UNPARSEABLE_CSV`, `EMPTY_DATASET`, `HEADER_ONLY`, `SINGLE_COLUMN`, `TOO_MANY_COLUMNS`, `DUPLICATE_COLUMNS` (422) |
| `GET /datasets/{id}` | Full dataset record, profile, stored pipeline (recomputed validation), and latest run | `200 DatasetDetail` | `DATASET_EXPIRED` (410) |
| `POST /datasets/{id}/profile` | Profile dataset against `target_column` (+ optional `problem_type_override`) | `200 ProfileResponse` | `DATASET_EXPIRED` (410), `TARGET_NOT_FOUND`, `TARGET_ALL_NULL`, `TARGET_SINGLE_VALUE`, `TARGET_TYPE_UNSUPPORTED` (422) |
| `GET /datasets/{id}/distributions` | 20-bin histogram or top-12 level counts per column (off-prompt) | `200 DistributionsResponse` | `DATASET_EXPIRED` (410) |
| `POST /datasets/{id}/generate` | Generate strategy + code from stored profile (`excluded_columns` only) | `200 GenerateResponse` | `DATASET_EXPIRED` (410), `TARGET_NOT_FOUND` (422), `LLM_RATE_LIMITED` (429), `LLM_TIMEOUT` (504), `LLM_UNAVAILABLE` (503), `LLM_INVALID_OUTPUT` (502) |
| `GET /datasets/{id}/usage` | Recorded LLM attempts, token counts, and latency | `200 UsageResponse` | `DATASET_EXPIRED` (410) |
| `POST /datasets/{id}/execute` | Run stored pipeline on 500-row sample (no request body) | `200 ExecuteResponse` | `EXECUTION_DISABLED` (403), `EXECUTION_UNAVAILABLE` (503), `PIPELINE_NOT_FOUND` (409), `VALIDATION_FAILED` (422), `EXECUTION_IN_PROGRESS` (409) |

---

## Testing & CI

### Backend (`backend/`)

```bash
.venv/bin/python -m pytest        # 362 tests with Docker running (357 + 5 skipped without Docker)
.venv/bin/ruff check app tests    # Lint check
```

- LLM tests run completely offline using SHA-256 prompt-keyed cassettes (`backend/tests/cassettes/`) and `StubProvider`.
- `tests/test_types_contract.py` enforces exact field and enum parity between `backend/app/models.py` and `frontend/src/types.ts`.

### Frontend (`frontend/`)

```bash
npm test          # Vitest: 27 tests (jsdom, all fetch calls stubbed)
npx tsc -b        # Strict TypeScript typecheck
npm run build     # Production Vite bundle
```

### Continuous Integration (`.github/workflows/ci.yml`)

Runs 4 jobs on every push/PR to `main`: `backend` (`ruff` + `pytest`), `docker-sandbox` (builds `runner.Dockerfile` and runs container isolation tests), `deploy-smoke` (builds `docker compose` stack and tests upload/profile/distributions through `nginx`), and `frontend` (`npm test` + `npm run build`).

---

## Project Status & Known Limitations

- **CSV only:** No Excel, Parquet, JSON, or database connections (`docs/not-building.md`).
- **Single-target supervised learning only:** No multi-target prediction, clustering, or anomaly detection.
- **Sample-only execution (off by default):** Runs see at most 500 rows to verify executability, never full-dataset accuracy.
- **Shared bearer tokens & single worker:** `API_TOKENS` gates access without per-user accounts; rate-limit windows and concurrency locks live in process memory (`--workers 1` required).
- **Gemini free-tier quota:** 20 RPD per Google Cloud project per model; multiple keys from the same project provide 429 failover, not extra daily quota.
- **Dev-only npm advisory:** `npm audit` reports a moderate Vite 5 `esbuild` advisory (`GHSA-67mh-4wv8-2f99`) affecting `npm run dev` only, not production builds.

See [`docs/srs-status.md`](docs/srs-status.md) and [`docs/not-building.md`](docs/not-building.md) for the complete status breakdown.

---

## Security Notes

- Generated code is never executed by default (`ENABLE_LOCAL_EXECUTION=false`).
- `LocalSubprocessSandbox` is a local developer convenience, not a security boundary; `config.py` refuses it outside `DEPLOYMENT_ENV=local`.
- `DockerSandbox` provides container isolation (`--network none`, `--read-only`, `65534:65534`, `--cap-drop ALL`, cgroup limits).
- `DEPLOYMENT_ENV=hosted` refuses to boot without `API_TOKENS`, and requires a TLS-terminating reverse proxy in front of port 8080.

---

## Roadmap

1. **User accounts and per-user dataset ownership** (replacing shared `API_TOKENS`).
2. **Shared rate-limit store** (if scaling beyond a single Uvicorn worker).
3. **Explicit prompt note for removed `scikit-learn` APIs** (if repair rounds trigger frequently on regression tasks).

---

## Contributing & License

- **Contributor Guidelines:** Read [`docs/development.md`](docs/development.md) before modifying schemas, prompts, or thresholds.
- **License:** No license file is currently present in this repository; treat the code as all-rights-reserved by default unless a license is added.
