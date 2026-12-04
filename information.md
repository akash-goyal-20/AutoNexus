# AutoNexus (Tabular Pipeline Synthesis) - Complete Technical Knowledge Base for B.E. CSE Project Report

> **Document Purpose:** Primary technical and academic reference compiled directly from the AutoNexus (`Tabular-Pipeline-Synthesis`) repository (`version 0.1.0`). Every file path, symbol name, schema, threshold, API contract, test count, and empirical observation cited here is derived from actual project source files and committed documentation. Items requiring team input or not determinable from the codebase are explicitly marked.

---

## Preliminary Pages

### 1. Abstract

Traditional Automated Machine Learning (AutoML) platforms typically operate as opaque training engines: a user supplies a tabular dataset, and the system searches over model families behind the scenes before presenting a headline accuracy score. When preprocessing decisions, leakage checks, or metric choices occur invisibly, users—particularly non-specialists or teams working with sensitive data—have little basis for judging whether the resulting score is trustworthy or the pipeline is safe to run.

**AutoNexus** (`agentic-automl-backend` / `agentic-automl-frontend`, v0.1.0) addresses this trust and transparency gap through a five-stage web application built around a strict architectural boundary: **Python computes facts, the Large Language Model (LLM) reasons over facts, and the LLM never sees raw dataset rows.** Users upload a CSV dataset through a React and TypeScript interface, select a prediction target column, and inspect a deterministic statistical profile computed solely by `pandas` and `numpy` on the backend (`FastAPI`). The profiler classifies every column through a seven-rung data-type ladder, flags data-quality anomalies (all-missing, high-missing, constant, quasi-constant, ID-like, high-cardinality, numeric-as-string, and potential target leakage via Spearman rank correlation, correlation ratio $\eta$, or normalized class purity), infers the supervised learning task (`binary_classification`, `multiclass_classification`, or `regression`) with a confidence score, and deterministically selects primary and secondary evaluation metrics based on class-balance bands.

Only the serialized `ProfileCard` JSON summary—never raw row records—is transmitted to Google Gemini (`gemini-3.1-flash-lite` via the `google-genai` SDK) using constrained structured output (`GenResult`). By enforcing a load-bearing schema field order in which strategy fields (`dropped_columns`, `preprocessing`, `candidate_models`, `validation_strategy`, `analysis_summary`, `risks`) precede `code`, the model commits to an auditable plan before generating executable `scikit-learn` Python code. Every generated pipeline is verified statically—without execution—against 13 Abstract Syntax Tree (AST) and consistency rules (`validation.py`), with one automatic repair round when error-severity checks fail. By default, generated code is never executed and no fabricated performance score is ever displayed (`GenResult` contains no score field). An optional, gated execution capability (`ENABLE_LOCAL_EXECUTION`, off by default) runs only server-generated code on a fixed-seed 500-row stratified sample inside an isolated subprocess (`.venv-runner`) or a locked-down, network-disabled Docker container (`DockerSandbox`), presenting stdout and stderr verbatim. The repository includes SQLite Write-Ahead Logging (WAL) persistence with a 24-hour Time-To-Live (TTL) sweeper, shared bearer-token authentication and sliding-window rate limiting for hosted deployments, Docker Compose orchestration with an `nginx` reverse proxy, and automated Continuous Integration (CI) covering 362 backend tests (357 unit/API/cassette/subprocess tests plus 5 live Docker sandbox tests) and 27 frontend tests documented in the repository.

---

### 2. Declaration (Template)

> *Note: Details in brackets `[...]` must be filled manually by the student/project team prior to report submission.*

```text
DECLARATION

We, [Student Name 1] ([USN / Roll No. 1]), [Student Name 2] ([USN / Roll No. 2]),
[Student Name 3] ([USN / Roll No. 3]), and [Student Name 4] ([USN / Roll No. 4]),
students of VIII Semester, Bachelor of Engineering in Computer Science and
Engineering, [Name of Institution / College], [City], hereby declare that the
project work entitled "AutoNexus: Transparent Tabular ML Pipeline Synthesis via
Deterministic Profiling and Constrained LLM Reasoning" has been carried out by us
under the guidance of [Guide Name], [Designation], Department of Computer Science
and Engineering, in partial fulfillment of the requirements for the award of the
degree of Bachelor of Engineering in Computer Science and Engineering of
[Affiliating University Name] during the academic year [20XX-20YY].

We further declare that the matter embodied in this report has not been submitted
earlier for the award of any degree or diploma to this or any other university.

Place: [City]                                       Signature(s) of the Student(s):
Date:  [DD/MM/YYYY]                                 1. ___________________________
                                                    2. ___________________________
                                                    3. ___________________________
                                                    4. ___________________________
```

---

### 3. Acknowledgement (Draft Template)

> *Note: Names, designations, and institutional details in brackets `[...]` require manual completion by the project team.*

```text
ACKNOWLEDGEMENT

We express our sincere gratitude to [Principal Name], Principal, [Institution Name],
and [HOD Name], Head of the Department of Computer Science and Engineering, for
providing the academic environment, infrastructure, and encouragement necessary to
complete this final-year project.

We extend our heartfelt thanks to our project guide, [Guide Name], [Designation],
Department of Computer Science and Engineering, for their continuous technical
guidance, critical reviews, and support throughout the design, implementation, and
testing of AutoNexus.

We also thank the project coordinators, faculty members, and laboratory staff of the
Department of Computer Science and Engineering for their valuable feedback during
project evaluations. Finally, we thank our families and peers for their constant
encouragement and support.

[Student Name(s)]
```

---

### 4. List of Figures

#### 4.1 Figures Available Directly in the Repository (Diagrams & Brand Assets)

| Figure ID | Title / Description | Source Location in Repository | Type |
|---|---|---|---|
| Fig. P.1 | AutoNexus High-Level System Architecture Flowchart | `README.md` (lines 207-225) | Mermaid `flowchart TD` |
| Fig. P.2 | Five-Stage User Workflow Overview (`Upload -> Pick target -> Profile -> Strategy -> Pipeline`) | `README.md` (lines 33-37); `docs/what-is-autonexus.md` (lines 38-42) | ASCII Flow Diagram |
| Fig. P.3 | AutoNexus Brand Logo Assets | `frontend/public/autonexus-logo.png`, `frontend/src/assets/autonexus-logo.png`, `frontend/src/assets/autonexus-logo-key.png` | PNG Image Assets |

#### 4.2 Recommended Diagrams & Screenshots to Include in the Final Report

*(Generated in Chapter 4 and Chapter 5 of this document, plus live UI captures recommended in Section 5.3.4)*

| Figure No. | Recommended Caption | Source / Section in `information.md` |
|---|---|---|
| Fig. 4.1 | End-to-End System Architecture of AutoNexus | Section 4.1 (Mermaid Architecture Diagram) |
| Fig. 4.2 | Use Case Diagram for User and Operator Actors | Section 4.2.1 (Mermaid Flowchart / Use Case) |
| Fig. 4.3 | Domain Schema & Core Data Contract Class Diagram (`ProfileCard`, `GenResult`, `ValidationReport`, `RunResult`) | Section 4.2.2 (Mermaid `classDiagram`) |
| Fig. 4.4 | SQLite Database Entity-Relationship Diagram (`datasets`, `generations`, `pipelines`, `runs`) | Section 4.2.3 (Mermaid `erDiagram`) |
| Fig. 4.5 | End-to-End Request Sequence Diagram (Upload, Profile, Generate + Repair, Optional Execute) | Section 4.2.4 (Mermaid `sequenceDiagram`) |
| Fig. 4.6 | Level-0 and Level-1 Data Flow Diagrams (Privacy Boundary Enforcement) | Section 4.2.5 (Mermaid `flowchart LR`) |
| Fig. 4.7 | Backend and Frontend Component Diagram | Section 4.2.6 (Mermaid `flowchart TD`) |
| Fig. 4.8 | Frontend State Machine and URL Navigation Activity Diagram | Section 4.2.7 (Mermaid `stateDiagram-v2`) |
| Fig. 5.1 | End-to-End Procedural Execution Workflow | Section 5.3.1 (Mermaid `flowchart TD`) |
| Fig. 5.2 | Containerized Production Deployment Architecture (`docker-compose.yml` + `DockerSandbox`) | Section 5.3.3 (Mermaid `flowchart LR`) |
| Fig. 5.3 - Fig. 5.9 | Live Application UI Screenshots (Landing, Upload, Target, Profile + Charts, Strategy, Pipeline + Checklist, Sample Execution Output) | To be captured by team (see Section 5.3.4) |

---

### 5. List of Tables

| Table No. | Title / Description | Location in `information.md` |
|---|---|---|
| Table 1.1 | Technical Terminology Glossary | Section 1.1.1 |
| Table 1.2 | Analysis of Research and Engineering Gaps Addressed by AutoNexus | Section 1.3 |
| Table 1.3 | Measurable Project Objectives | Section 1.7 |
| Table 1.4 | Actual Project Deliverables | Section 1.9 |
| Table 2.1 | Comparison of AutoNexus with Related AutoML and Profiling Systems | Section 2.1.1 |
| Table 2.2 | Survey of Tools, Frameworks, and Libraries Used (and Deliberate Exclusions) | Section 2.1.4 |
| Table 2.3 | Functional Requirements Specification | Section 2.3.2.2 |
| Table 2.4 | Non-Functional Requirements Specification | Section 2.3.4 |
| Table 2.5 | Development, Infrastructure, and Operational Cost Analysis | Section 2.4 |
| Table 2.6 | Risk Identification and Mitigation Matrix | Section 2.5 |
| Table 3.1 | Work Breakdown Structure (Stages 0-7 and Phase 2 Additions) | Section 3.3 |
| Table 3.2 | Backend Heuristic Thresholds (`backend/app/heuristics.py`) | Section 3.4 |
| Table 4.1 | Complete REST API Endpoint Reference | Section 4.1.4 |
| Table 4.2 | API Error Codes, HTTP Statuses, and Retryability Matrix (`errors.py`) | Section 4.1.5 |
| Table 4.3 | Frontend Screens, Routes, and Primary Components | Section 4.3 |
| Table 5.1 | Environment Variables Configuration (`backend/.env.example` & `frontend/.env.example`) | Section 5.1.5 |
| Table 5.2 | SQLite Database Schema (`datasets`, `generations`, `pipelines`, `runs`) | Section 5.2.1.2 |
| Table 5.3 | Backend Test Fixture Corpus (`backend/tests/fixtures/`) | Section 5.2.1.1 |
| Table 5.4 | Empirical Latency and Pipeline Length from Spike 01 (`docs/spike-01-gemini-structured-output.md`) | Section 5.2.2 |
| Table 5.5 | Algorithmic Time and Space Complexity Summary | Section 5.3.2 |
| Table 5.6 | Thirteen Static Validation Checks (`backend/app/validation.py`) | Section 5.3.2.5 |
| Table 5.7 | Structured Functional and Security Test Cases | Section 5.4.5 |
| Table 5.8 | Stage 7 End-to-End Real-World Dataset Results (`docs/stage7-real-world-run.md`) | Section 5.5 |
| Table 5.9 | Validation of Project Objectives against Implementation Evidence | Section 5.7 |
| Table 7.1 | Mapping of AutoNexus Concepts to B.E. CSE Curriculum Subjects | Section 7.2 |
| Table 7.2 | Peer Assessment Matrix (Template) | Section 7.4 |
| Table 7.3 | Role Allocation and Work Schedule Template | Section 7.5 |
| Table 7.4 | Student Outcomes (A-K / PO) Mapping and Performance Indicators | Section 7.6 |

---

### 6. List of Abbreviations

| Abbreviation | Full Form | Context in AutoNexus |
|---|---|---|
| ADR | Architecture Decision Record | `docs/adr/0001-*.md`, `docs/adr/0002-*.md` |
| API | Application Programming Interface | FastAPI REST endpoints under `/api` |
| AST | Abstract Syntax Tree | Python `ast` module used in `validation.py` and `execution.py` |
| AutoML | Automated Machine Learning | Target domain of pipeline synthesis |
| CD | Continuous Deployment | Noted as not configured in `docs/srs-status.md` |
| CI | Continuous Integration | `.github/workflows/ci.yml` |
| CORS | Cross-Origin Resource Sharing | FastAPI `CORSMiddleware` configured via `CORS_ORIGINS` |
| CPU | Central Processing Unit | Resource constraint for execution sandboxes |
| CSV | Comma-Separated Values | Exclusive supported input dataset format |
| CV | Cross-Validation | Stratified/K-Fold evaluation in generated `scikit-learn` pipelines |
| DDL | Data Definition Language | SQLite table schemas in `storage.py` |
| DFD | Data Flow Diagram | Chapter 4 design diagram |
| DOM | Document Object Model | React 18 / jsdom testing environment |
| DTO | Data Transfer Object | Pydantic schemas in `models.py` and TypeScript interfaces in `types.ts` |
| ERD | Entity-Relationship Diagram | Chapter 4 database diagram |
| GIL | Global Interpreter Lock | Reason pandas parsing runs in `asyncio.to_thread` in `datasets.py` |
| HIG | Human Interface Guidelines | Apple HIG reference in `docs/Agentic_AutoML_Apple_HIG_Design_System.md` |
| HTTP | Hypertext Transfer Protocol | REST JSON communication and `nginx` reverse proxy |
| JSON | JavaScript Object Notation | Structured API payloads, `ProfileCard`, and `GenResult` schema |
| LLM | Large Language Model | Google Gemini (`gemini-3.1-flash-lite`) via `google-genai` |
| MAE | Mean Absolute Error | Secondary regression metric in `metrics.py` |
| MKL | Math Kernel Library | Thread-capped via `MKL_NUM_THREADS` in `execution.py` |
| MVP | Minimum Viable Product | MVP-1 (static synthesis) and MVP-1.5 (optional sample execution) |
| OOM | Out of Memory | Container cgroup memory protection (`EXECUTION_DOCKER_MEMORY_MB = 1024`) |
| OpenBLAS | Open Basic Linear Algebra Subprograms | Thread-capped via `OPENBLAS_NUM_THREADS` in `execution.py` |
| OpenMP | Open Multi-Processing | Thread-capped via `OMP_NUM_THREADS` in `execution.py` |
| ORM | Object-Relational Mapping | Deliberately excluded (`sqlite3` used directly) |
| PID | Process Identifier | Process group termination and `--pids-limit 256` |
| PR-AUC | Precision-Recall Area Under Curve | Primary binary metric under severe imbalance (`class_balance_ratio > 10`) |
| R² ($R^2$) | Coefficient of Determination | Secondary regression metric in `metrics.py` |
| RMSE | Root Mean Squared Error | Primary regression metric in `metrics.py` |
| ROC-AUC | Receiver Operating Characteristic Area Under Curve | Secondary binary classification metric only (`metrics.py`) |
| RPD / RPM | Requests Per Day / Requests Per Minute | Gemini free-tier quota (`20 RPD`) and server rate limits |
| SDK | Software Development Kit | `google-genai` Python SDK |
| SPA | Single-Page Application | React + Vite frontend served by `nginx` |
| SQL | Structured Query Language | SQLite persistence queries in `storage.py` |
| SRS | Software Requirements Specification | Section 2.3 (derived from code, `IMPLEMENTATION_PLAN.md`, `docs/srs-status.md`) |
| TLS | Transport Layer Security | Host reverse-proxy responsibility outside container stack |
| TTL | Time-To-Live | 24-hour (`DATASET_TTL_HOURS`) dataset and file expiration sweep |
| UI | User Interface | React 18 + Tailwind CSS v4 frontend |
| URL | Uniform Resource Locator | History API routes (`/`, `/upload`, `/target`, `/profile`, `/strategy`, `/pipeline`) |
| UTF-8 | Unicode Transformation Format - 8-bit | Required CSV encoding (`utf-8-sig`) and runner flag (`-X utf8`) |
| UUID | Universally Unique Identifier | `uuid.uuid4()` keys for datasets, uploads, pipelines, and runs |
| WAL | Write-Ahead Logging | SQLite `PRAGMA journal_mode=WAL` in `storage.py` |
| WBS | Work Breakdown Structure | Section 3.3 |

---

## CHAPTER 1 – INTRODUCTION

### 1.1 Project Overview

**AutoNexus** (referred to internally in package manifests as `agentic-automl-backend` and `agentic-automl-frontend`) is a full-stack web application for transparent, auditable supervised machine learning pipeline synthesis on tabular CSV datasets. Rather than training models opaquely and reporting unverified accuracy numbers, AutoNexus separates deterministic statistical measurement from LLM-based modelling judgment and static code verification.

The application guides a user through a five-stage workflow inside a dark-mode analytical workspace (preceded by a landing screen):

1. **Upload CSV (`/upload`):** Streams the uploaded CSV file to disk with real-time size enforcement (`MAX_FILE_MB = 50`), rejects malformed UTF-8 or duplicate headers before `pandas` can mangle column names, parses using the `pandas` C engine, and validates row/column bounds and resident memory (`MAX_MEMORY_MB = 500`, `MAX_COLS = 1000`).
2. **Select Target (`/target`):** Presents the ingested column list with search filtering (for >12 columns) and position metadata so the user can choose the single supervised prediction target column.
3. **Inspect Data Profile (`/profile`):** Runs pure deterministic Python (`profiler.py`, `dtypes.py`, `leakage.py`, `metrics.py`, `distributions.py`) to classify each column via a 7-rung dtype ladder, detect quality flags, compute target association / leakage scores, infer the supervised learning task (`binary_classification`, `multiclass_classification`, or `regression`), select primary and secondary evaluation metrics via class-balance bands, and render per-column distribution histograms or level-count bar charts. Users may override an ambiguous discrete-numeric task to regression and may exclude specific feature columns from modelling.
4. **Review ML Strategy (`/strategy`):** Calls Google Gemini (`gemini-3.1-flash-lite`) with **only** the serialized `ProfileCard` JSON summary—never raw dataset rows—and obtains a structured `GenResult` JSON payload. Because `GenResult` declares all strategy fields before `code`, the model commits to `dropped_columns`, `preprocessing`, `candidate_models` (2-4 models), `validation_strategy`, `analysis_summary`, and `risks` prior to generating Python code.
5. **Inspect & Validate Pipeline (`/pipeline`):** Displays a persistent status banner (`"This pipeline has not been executed. Static checks only."` by default), measured LLM token/latency usage (`GET /api/datasets/{id}/usage`), a 13-check static AST/consistency validation report (`validation.py`) positioned **above** the code, and syntax-highlighted Python code (`shiki/core`) with Copy and `.py` Download actions. When `ENABLE_LOCAL_EXECUTION=true` (off by default), users can optionally trigger `Run on sample` (`POST /api/datasets/{id}/execute`), which executes the server-stored script on a deterministic 500-row sample inside either a stripped subprocess (`.venv-runner`) or a locked-down `DockerSandbox` container and displays `stdout` and `stderr` verbatim.

#### Background and Motivation

In modern data science and software engineering workflows, practitioners frequently spend significant initial effort inspecting raw CSV exports, checking missingness and formatting anomalies (e.g., currency strings stored as text), identifying post-outcome leakage columns, selecting an imbalance-appropriate metric, and assembling boilerplate `scikit-learn` `ColumnTransformer` + `Pipeline` code. Conventional AutoML tools automate model search by running black-box training loops and presenting a leaderboard score, whereas naive "chat with your CSV" LLM wrappers either transmit raw sensitive rows to external model APIs or hallucinate statistics and column names. AutoNexus was motivated by the need for an architecture where every numeric statistic shown to the user is computed deterministically by Python, raw data rows never leave the server, and generated code is inspectable and statically verified before execution.

#### Domain and Application Area

- **Domain:** Automated Machine Learning (AutoML), Tabular Data Profiling, Static Program Analysis, and Constrained LLM Code Synthesis.
- **Application Area:** Rapid exploratory baseline creation, data-quality auditing, educational machine learning engineering, and privacy-conscious initial pipeline prototyping for tabular business, healthcare, finance, or scientific CSV datasets.

#### Target Users

1. **Data Scientists and ML Engineers:** Seeking an auditable, reproducible `scikit-learn` baseline script tailored to a new CSV without manual boilerplate or hidden black-box choices.
2. **Data Analysts and Software Developers:** Familiar with tabular spreadsheets and basic Python who need guidance on leakage risks, class imbalance metrics, and preprocessing transformations.
3. **Students and Educators:** Learning structured ML engineering workflows (proper train/test separation, `ColumnTransformer` usage, imbalance-aware metric selection, and leakage detection).
4. **System Operators / Self-Hosters:** Deploying the Docker Compose stack locally or in a hosted environment with shared bearer tokens (`API_TOKENS`) and containerized sample execution (`EXECUTION_BACKEND=docker`).

#### 1.1.1 Technical Terminology

| Term | Definition in Context of AutoNexus |
|---|---|
| **`ProfileCard`** | The complete deterministic JSON summary (`models.ProfileCard`) computed by Python for a dataset and target column. It is the **only** dataset representation permitted to cross into the LLM prompt. |
| **`GenResult`** | The Pydantic v2 structured output schema (`models.GenResult`) returned by Gemini. Its field ordering is load-bearing (strategy fields precede `code`) and it intentionally contains no performance score field. |
| **Seven-Rung Dtype Ladder** | Deterministic column classification sequence in `dtypes.py`: `UNKNOWN` (all-null) → `BOOLEAN` → `DATETIME` → `NUMERIC_DISCRETE` / `NUMERIC_CONTINUOUS` → `TEXT` → `CATEGORICAL` → `UNKNOWN` guard. |
| **Target Association / Leakage Score** | An unsigned statistic in $[0, 1]$ computed per feature against the target using Spearman rank correlation (`spearman`), correlation ratio $\eta$ (`correlation_ratio`), or normalized class purity (`purity`). Scores $> 0.98$ trigger `potential_leakage`. |
| **Static AST Validation** | Non-executing inspection of generated Python code via `compile()`, Python's `ast` module, `difflib.SequenceMatcher`, and string checks in `validation.py` across 13 rules (7 error-severity, 6 warning-severity). |
| **Self-Correction / Repair Loop** | Two distinct one-round recovery mechanisms in `llm.py`: (1) schema repair (`MAX_ATTEMPTS = 2`) when JSON fails Pydantic validation, and (2) check repair (`CHECK_REPAIR_ROUNDS = 1`) when an error-severity static check fails. |
| **Cassette Replay** | Offline LLM testing mechanism (`backend/tests/cassette_provider.py`) that hashes `system_prompt + "\n---\n" + user_message` via SHA-256 (first 16 hex chars) to replay recorded Gemini responses without network calls or quota consumption. |
| **MVP-1 vs. MVP-1.5** | MVP-1 denotes static pipeline synthesis without code execution (default). MVP-1.5 denotes optional execution of server-stored code on a 500-row sample (`LocalSubprocessSandbox` or `DockerSandbox`). |
| **WAL Mode** | SQLite Write-Ahead Logging (`PRAGMA journal_mode=WAL`), allowing concurrent HTTP reads while the background TTL sweeper performs hourly deletes. |

#### 1.1.2 Problem Statement

Existing tabular AutoML platforms and general-purpose LLM coding assistants exhibit three compounding issues during initial model pipeline development:

1. **Opacity and Fabricated Confidence:** Black-box AutoML tools output headline performance numbers without exposing readable code or verifiable justifications, while unconstrained LLMs frequently invent dataset statistics, guess column spellings, emit deprecated `scikit-learn` APIs, or fabricate expected accuracy scores without executing any code.
2. **Data Privacy and Prompt Bloat:** Sending raw tabular rows to external LLM APIs exposes potentially sensitive records (PII, financial, or clinical data) to third-party servers and causes prompt token consumption to scale with row count rather than column count.
3. **Unsafe Code Generation:** Executing uninspected LLM-generated Python code directly inside an API process or host shell risks arbitrary file access, network exfiltration, environment-secret leakage (`GOOGLE_API_KEY`), and runaway resource consumption.

#### 1.1.3 Goal

The primary goal of AutoNexus is to design, implement, and verify an end-to-end web system that transforms any valid UTF-8 tabular CSV into an explainable ML modelling strategy and a statically validated, reproducible `scikit-learn` Python script—while guaranteeing that raw data rows never reach the LLM, all displayed statistics are deterministically computed, and any optional sample execution is strictly isolated.

#### 1.1.4 Solution

AutoNexus solves the problem through five interlocking engineering mechanisms implemented in the repository:

1. **Strict Fact/Reasoning Boundary (`ADR 0001`):** `profiler.py` computes all column statistics, flags, task types, and metrics deterministically in Python. `llm.generate()` accepts a `ProfileCard` (never a `pd.DataFrame`), and `/generate` refuses client-supplied profiles (`GenerateRequest` accepts only `excluded_columns`).
2. **Constrained Structured Output with Plan-Before-Code Ordering:** `GeminiProvider` enforces `response_schema=GenResult`, requiring strategy fields (`dropped_columns`, `preprocessing`, `candidate_models`, `validation_strategy`, `analysis_summary`, `risks`) before `code`, and explicitly prohibits performance score fields.
3. **Thirteen-Check Static Validator + Bounded Repair:** `validation.py` parses generated code via AST without executing it, catching syntax errors, non-allowlisted imports, dangerous builtins/modules, removed `scikit-learn` APIs, near-miss hallucinated columns (fuzzy ratio $\ge 0.85$), missing target usage, strategy-profile contradictions, and structural omissions—triggering at most one repair round for error-severity failures.
4. **Honest Presentation & UI Invariants:** The frontend (`CodeScreen.tsx`) renders `UnexecutedNotice` by default, places `ValidationChecklist` above `CodeBlock`, never parses execution logs into headline scores, and preserves the computed `ProfileCard` across failed generation retries via a centralized `useReducer` (`state.ts`).
5. **Isolated Optional Execution (`ADR 0002`):** When explicitly enabled (`ENABLE_LOCAL_EXECUTION=true`), `execution.py` applies an AST preflight screen, constructs a fixed-seed 500-row sample with per-class minimum guarantees, and runs only server-stored code under a scrubbed environment and hard process-group timeout in either `.venv-runner` (`LocalSubprocessSandbox`) or a network-disabled, read-only, non-root `DockerSandbox` container.

---

### 1.2 Need Analysis

Data practitioners and organizations adopting ML face a recurring gap between raw spreadsheet exploration and trustworthy baseline modelling:

- **Limitations of Manual Exploratory Workflows:** Writing repetitive pandas profiling scripts, checking for post-outcome target leakage, diagnosing class imbalance, and scaffolding `ColumnTransformer` pipelines consumes hours per dataset and is error-prone under deadlines.
- **Limitations of Black-Box AutoML:** Libraries such as auto-sklearn and AutoGluon prioritize leaderboard optimization through multi-model ensembling and automated search, producing complex artifacts that are difficult for beginners or domain auditors to inspect line-by-line before deployment.
- **Limitations of Raw LLM Chat Prompts:** Copy-pasting CSV snippets into conversational AI tools risks data leakage to external providers, triggers prompt-injection vulnerabilities from cell values, suffers from `pandas` column-mangling bugs (e.g., `col.1` on duplicate headers), and fails silently at runtime due to removed `scikit-learn` parameters (such as `mean_squared_error(..., squared=False)` observed in Stage 7 live testing).

AutoNexus is significant because it demonstrates a **verifiable, privacy-preserving agentic design pattern**: deterministic numerical engines handle measurement, LLMs synthesize domain-appropriate strategy and code strictly from metadata, and deterministic AST analysis gates delivery and execution.

*(Verifiable foundational references supporting these needs—such as data leakage pitfalls in Kaufman et al. [1], ROC vs. PR-AUC under class imbalance in Saito & Rehmsmeier [2], and automated pipeline search in Feurer et al. [3] and Olson et al. [4]—are cited in Section 2.1 and the References section.)*

---

### 1.3 Research Gaps

Table 1.2 distinguishes gaps documented in peer-reviewed ML/AutoML literature from engineering and feature gaps observed in typical LLM-based pipeline tools, detailing how AutoNexus addresses each.

| # | Gap Category | Identified Gap | How AutoNexus Addresses It |
|---|---|---|---|
| **1** | **Literature Gap** (Kaufman et al., 2012 [1]) | **Undetected Target Leakage in Automated Feature Ingestion:** Post-outcome features (e.g., `churn_date` or `alive` mirroring `survived`) inflate cross-validation scores if not detected prior to modelling. | `leakage.py` deterministically computes unsigned $[0, 1]$ target association via Spearman rank correlation, correlation ratio $\eta$, or normalized class purity (`LEAKAGE_R = 0.98`), flagging `potential_leakage` on the `ProfileCard` so the LLM strategy drops or justifies the feature. Additionally, live tests showed the LLM catches semantic leaks (`total` vs `tip` on `taxis.csv`) that univariate stats miss (`docs/stage7-real-world-run.md`). |
| **2** | **Literature Gap** (Saito & Rehmsmeier, 2015 [2]) | **Misleading Evaluation Metrics Under Class Imbalance:** Conventional tools or novice users default to Accuracy or ROC-AUC on skewed binary targets, masking minority-class precision collapse. | `metrics.py` enforces deterministic balance bands (`BALANCE_ACCURACY_MAX = 1.5`, `BALANCE_F1_MAX = 10`): Accuracy for $\le 1.5:1$, F1 for $(1.5, 10]:1$, and PR-AUC above $10:1$, while keeping `roc_auc` strictly as a secondary diagnostic and always displaying secondary metrics alongside the primary. |
| **3** | **Literature Gap / System Gap** (Feurer et al., 2015 [3]; Erickson et al., 2020 [5]) | **Opacity of Black-Box AutoML Output:** Traditional AutoML systems return fitted ensembles and leaderboard scores rather than a clean, human-editable `scikit-learn` script accompanied by per-column rationale. | AutoNexus outputs a transparent `GenResult` containing explicit `dropped_columns`, `preprocessing`, `candidate_models`, `validation_strategy`, `risks`, and a standalone single-file `scikit-learn` script (`pipeline.py`), verified by 13 static checks and rendered with `UnexecutedNotice` so no unverified score is claimed. |
| **4** | **Engineering Gap** (`docs/adr/0001-*.md`, `docs/spike-01-*.md`) | **Raw Data Exposure & Hallucinated Statistics in LLM Pipelines:** Sending raw CSV rows to LLM APIs leaks sensitive records, scales token cost with $O(\text{rows})$, and permits LLMs to hallucinate statistics or non-existent column names. | `llm.py` accepts only `ProfileCard` (bounded to `PROMPT_MAX_COLUMNS = 200`, never `DataFrame`). Only column names and $\le 5$ truncated level strings (`SAMPLE_VALUE_MAX_CHARS = 40`) for low-cardinality categorical/boolean columns cross the boundary. `validation.py` catches near-miss hallucinated columns (`SIMILARITY_CUTOFF = 0.85`). |
| **5** | **Engineering Gap** (`docs/stage7-real-world-run.md`, `IMPLEMENTATION_PLAN.md`) | **Silent Parser Mismatches, Stale Training Data APIs, and Unsafe Code Execution:** Mismatched CSV engines (`pyarrow` vs C), pandas duplicate-header mangling (`id.1`), deprecated `scikit-learn` kwargs (`squared=`, `sparse=`), and unsandboxed `exec()` cause runtime crashes or security exposure. | `ingest.py` uses `engine="c"` exclusively and rejects duplicate headers pre-parse; `validation.py` enforces `removed_sklearn_api` (Error severity, feeding 1 auto-repair round); `execution.py` runs only server-stored code past AST preflight in a separate `.venv-runner` or `--network none --read-only` `DockerSandbox`. |

---

### 1.4 Problem Definition and Scope

**Problem Definition:** Given an arbitrary tabular UTF-8 CSV file up to 50 MB and 1,000 columns, construct a web-based pipeline synthesis system that validates structural integrity, deterministically profiles every column and target-feature association without external AI calls, synthesizes a strategy and reproducible `scikit-learn` script using strictly computed metadata, statically verifies the code across syntactic, safety, API-compatibility, and consistency dimensions, and optionally executes the stored script on a bounded 500-row sample in an isolated sandbox.

**Scope (Included vs. Deliberately Excluded per `docs/not-building.md` and `docs/srs-status.md`):**
- **In Scope:** Single-target supervised learning (`binary_classification`, `multiclass_classification`, `regression`); CSV input via pandas C engine; deterministic profiling and distribution charts; user task override for discrete-numeric ambiguity and per-column feature exclusions; Gemini structured output generation with key rotation and bounded self-correction; 13 static checks; session recovery via SQLite WAL + 24h TTL; bearer-token authentication and in-process sliding-window rate limiting; optional sample execution via subprocess or Docker sandbox; Docker Compose deployment.
- **Explicitly Out of Scope:** Non-CSV formats (Excel, Parquet, JSON, SQL/BigQuery), multi-target prediction, unsupervised learning (clustering, dimensionality reduction, anomaly detection), user-selected ML algorithms/hyperparameters/preprocessing enums, accepting client-supplied `ProfileCard` objects, in-browser code editing, conversational/multi-turn chat refinement, user accounts/per-user ownership isolation, async job queues/WebSockets, and any fabricated or parsed model performance leaderboard scores.

---

### 1.5 Assumptions and Constraints

#### Assumptions
1. Uploaded datasets are well-formed UTF-8 (with optional BOM, `utf-8-sig`) tabular CSVs with a unique header row and at least two columns and one data row.
2. The target column represents a supervised classification (boolean/categorical/discrete numeric) or regression (continuous/discrete numeric) objective.
3. For AI strategy generation (`POST /api/datasets/{id}/generate`), the operator holds at least one valid Google Gemini API key (`GOOGLE_API_KEY`) with network reachability to Gemini endpoints.
4. Production/hosted deployments sit behind a TLS-terminating reverse proxy (e.g., Caddy, Traefik, or cloud load balancer) because the shipped `docker-compose.yml` serves plain HTTP on port 8080 (`README.md`).
5. Deployed API instances run as a **single Uvicorn worker** (`--workers 1`), because rate-limit sliding windows and in-flight generation/execution locks reside in process memory (`security.py`, `api/datasets.py`).

#### Hard Engineering Constraints (`CLAUDE.md`, `backend/pyproject.toml`, `docs/not-building.md`)
1. **No Raw Data to LLM:** `llm.py` signature accepts `ProfileCard`, never `pd.DataFrame`. `distributions.py` data never enters `ProfileCard`.
2. **No Score Field on `GenResult`:** `GenResult` cannot hold any accuracy/score metric; execution outputs stay verbatim inside `RunResult`.
3. **Locked Dependency Exclusions:** LangChain, LangGraph, Instructor, `ydata-profiling`, Redis, Celery, SQLAlchemy, and `pyarrow` are explicitly barred. `google-genai` must be used instead of deprecated `google-generativeai`.
4. **Pandas Version Pin (`>=2.2,<3`):** Capped below 3.0 in both `backend/pyproject.toml` and `backend/runner-requirements.txt` so string columns remain `object` dtype rather than pandas 3.0's `str` dtype, keeping the 7-rung classification ladder consistent with generated `scikit-learn`/pandas 2.x idioms.
5. **Single CSV Engine:** `engine="c"` everywhere (`ingest.py`, `prompts.py` constraints, generated code).
6. **Centralized Constants:** All numerical thresholds reside in `backend/app/heuristics.py` with documented justification; no magic numbers elsewhere.
7. **Load-Bearing Schema & Prompt Contracts:** `GenResult` field declaration order must not change; `models.py` `#` comments are for humans while docstrings/`Field(description=...)` are prompt surface; edits to `ColumnProfile`, `ProfileCard`, or `prompts.py` invalidate SHA-256 cassette hashes.
8. **Boot Guards (`config.py`):** Server refuses to start if `DEPLOYMENT_ENV=hosted` without `API_TOKENS`, or if `ENABLE_LOCAL_EXECUTION=true` outside `DEPLOYMENT_ENV=local` without `EXECUTION_BACKEND=docker`.

---

### 1.6 Standards

| Standard Category | Applicable Standards / Practices Observed in Project |
|---|---|
| **Software Engineering & Architecture** | Architecture Decision Records (`docs/adr/0001-*.md`, `docs/adr/0002-*.md`); Contract-first schema design (Pydantic v2 `models.py` mirrored in strict TypeScript `types.ts`, enforced by automated contract test `test_types_contract.py`); Separation of concerns across ingest, profiling, LLM, validation, storage, security, and execution modules. |
| **API & Data Interchange** | RESTful HTTP/JSON design over `/api` prefix; Uniform non-2xx error envelope (`ErrorResponse` with stable `ErrorCode`, `retryable` flag, and human-actionable `message`); OpenAPI schema generation via FastAPI. |
| **Security Protocols & Hardening** | Constant-time token verification (`hmac.compare_digest` across all tokens in `security.py`); SHA-256 token hashing for in-memory rate-limit keys; HTTP security headers in `nginx.conf` (`X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, `Referrer-Policy: no-referrer`); `X-Forwarded-For` overwrite in nginx; Non-root containers (`USER autonexus` UID 10001 for API, `USER 65534:65534` for runner); Docker sandbox isolation (`--network none`, `--read-only`, `--cap-drop ALL`, `no-new-privileges`, memory/CPU/PID cgroup limits); Prompt-injection mitigation rules in `prompts.py`. |
| **Code Quality & Linting** | Python 3.12+ type annotations (`from __future__ import annotations`), `ruff` linting (`E, F, I, N, UP, B, SIM, RUF`, line-length 100); TypeScript 5.6 strict mode (`strict: true`, `noUnusedLocals`, `noUnusedParameters`, `noFallthroughCasesInSwitch`); Automated CI checks on every push/PR (`.github/workflows/ci.yml`). |
| **UI / Accessibility Standards** | Apple HIG-inspired dark precision design system (`docs/Agentic_AutoML_Apple_HIG_Design_System.md`); ARIA roles/live regions (`role="alert"`, `role="status"`, `aria-live="polite"`, `role="radiogroup"`); `useReducedMotion` support (`framer-motion`); Text alternatives (`aria-label` + values table) on all SVG distribution and class-balance charts; Non-color-only status indicators (icon + text label). |
| **Documentation & Citation Standards** | Markdown specifications (`README.md`, `CLAUDE.md`, `IMPLEMENTATION_PLAN.md`, `heuristics.md`); No em-dash style rule (`CLAUDE.md`); IEEE citation format for external research references. |

---

### 1.7 Objectives

Table 1.3 lists measurable objectives derived directly from implemented modules and verification artifacts.

| Obj. ID | Measurable Project Objective | Verification Target |
|---|---|---|
| **O1** | Enforce streaming CSV ingestion with deterministic structural rejection before downstream processing. | Reject $>50\text{ MB}$ streams mid-upload (`FILE_TOO_LARGE`), $>500\text{ MB}$ in-memory frames (`DATASET_TOO_LARGE_IN_MEMORY`), $>1,000$ columns, empty/header-only/single-column files, and duplicate headers pre-parse (`ingest.py`). |
| **O2** | Compute deterministic, reproducible dataset profiles, quality flags, leakage associations, and evaluation metrics purely in Python without sending raw rows to an LLM. | 7-rung dtype ladder (`dtypes.py`), 8 `ColumnFlag` conditions (`heuristics.py`), 3 target-association formulas (`leakage.py`), deterministic metric bands (`metrics.py`), and `SAMPLE_THRESHOLD = 200,000` sampling for leakage (`profiler.py`). |
| **O3** | Synthesize auditable ML strategies and `scikit-learn` code from `ProfileCard` metadata with structured output ordering and bounded self-correction. | Constrained `GenResult` schema via `google-genai` (`llm.py`), API key rotation on HTTP 429, 1 schema-repair attempt, and 1 static-check repair round (`CHECK_REPAIR_ROUNDS = 1`). |
| **O4** | Statically validate every generated pipeline across syntax, safety, API currency, column existence, and strategy consistency without executing it. | 13 deterministic checks (7 ERROR, 6 WARNING) in `validation.py`, returned visibly alongside code even on failure. |
| **O5** | Deliver a five-stage responsive frontend with session recovery, distribution visualization, and persistent execution-status honesty. | 5 workflow screens + landing screen (`App.tsx`, `routes.ts`), `sessionStorage` + `GET /datasets/{id}` recovery, `UnexecutedNotice`, and SVG `DistributionChart` (`GET /distributions`). |
| **O6** | Provide optional, strictly isolated sample execution (MVP-1.5) and production containerization with access control. | Preflight AST screen + 500-row stratified sample (`execution.py`), `LocalSubprocessSandbox` / `DockerSandbox`, `API_TOKENS` + `RateLimiter` (`security.py`), and `docker-compose.yml` + CI pipeline. |

---

### 1.8 Methodology Used

The project followed a **Contract-First, Walking-Skeleton Incremental Methodology** combined with **Fixture-Corpus-Driven Development**, documented in `IMPLEMENTATION_PLAN.md`:

1. **Frozen Architectural Invariants First (`CLAUDE.md`, `ADR 0001`, `ADR 0002`):** Key system boundaries (single CSV C engine, no raw rows to LLM, no score field on `GenResult`, centralized thresholds in `heuristics.py`) were locked before coding.
2. **Stage 0 Walking Skeleton & Risk Spike (`docs/spike-01-gemini-structured-output.md`):** End-to-end schemas (`models.py` and mirrored `types.ts`) and stubbed routes/screens were built first, alongside an empirical spike verifying Gemini nested schema support, field ordering preservation, and `Field(description=...)` `$ref` behavior.
3. **Fixtures-Before-Implementation (`backend/tests/fixtures/`):** Sixteen CSV edge-case fixtures (for profiling) and a single-defect `validation_corpus.py` (for static checks) were authored before/alongside the profiler and validator implementations so every rule was tested against explicit failure modes.
4. **Staged Vertical Delivery (Stages 0-7 + Phase 2 Hardening):** Each stage (Ingest → Profiler → LLM + Cassettes → Validation → Frontend → MVP-1.5 Execution → Hardening/Stage 7 real-world run → Distribution charts, Auth/Rate limits, Docker Sandbox, CI/Compose) ended in a runnable, tested increment.
5. **Offline Deterministic Verification:** Cassette recording (`record_cassettes.py`) and `StubProvider` decoupled backend/API testing from live Gemini quota, while `test_types_contract.py` prevented Python-TypeScript schema drift.

---

### 1.9 Project Outcomes and Deliverables

| Deliverable | Repository Path / Artifact | Description |
|---|---|---|
| **Backend REST API Service** | `backend/app/` (`main.py`, `api/`, 18 Python modules) | FastAPI application handling ingest, deterministic profiling, distributions, Gemini synthesis, 13-check static validation, optional execution, SQLite persistence, and token/rate-limit security. |
| **Frontend Web Application** | `frontend/src/` (`App.tsx`, 6 screens, 24 components) | React 18 + TypeScript + Tailwind CSS v4 SPA with History API routing, `useReducer` state management, SVG charts, and `shiki/core` Python syntax highlighting. |
| **Isolated Execution Runner** | `backend/runner-requirements.txt`, `backend/runner.Dockerfile` | Separate scikit-learn/pandas/numpy runtime environment for `.venv-runner` or `autonexus-runner:latest` container. |
| **Automated Test Suites & Fixtures** | `backend/tests/`, `frontend/src/*.test.*` | 12 backend pytest files (362 documented test cases incl. 5 Docker sandbox tests), 3 recorded Gemini cassettes, 21+ CSV fixtures, and 3 frontend Vitest files (27 test cases). |
| **Container & CI/CD Configuration** | `docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`, `.github/workflows/ci.yml` | Production two-container compose stack (`api` + `web` nginx proxy) and 4-job GitHub Actions CI workflow. |
| **Technical & Architectural Documentation** | `README.md`, `CLAUDE.md`, `IMPLEMENTATION_PLAN.md`, `docs/` | Two ADRs, Spike 01 report, Stage 7 real-world evaluation on `titanic`/`penguins`/`taxis`, development traps guide, scope boundary (`not-building.md`), SRS status, and HIG design specification. |
| **Final Report Source Document** | `information.md` | This comprehensive technical knowledge base. |

---

### 1.10 Novelty of Work

Without making unverified research claims, the specific engineering contributions and distinctive design choices observed in AutoNexus are:

1. **Architectural Privacy Enforcement at the Type Signature Level:** Rather than relying on prompt instructions or middleware filtering alone, `llm.generate()` physically accepts only `ProfileCard` (never `pd.DataFrame`), guaranteeing by construction that raw dataset rows never leave the server (`ADR 0001`).
2. **Load-Bearing Schema Field Ordering (`Plan-Before-Code`):** Exploiting Gemini's `propertyOrdering` preservation (empirically verified 9/9 times in `docs/spike-01`), `GenResult` places all strategy decisions before `code`, forcing the LLM context to commit to drops, preprocessing, and model rationale before generating Python code.
3. **Honest Anti-Hallucination Design (`Zero Score Fabrication`):** Unlike AutoML systems that output unverified estimates, `GenResult` omits any performance score field entirely, `ValidationChecklist` renders visibly above the code even when failing, and optional `RunResult` logs remain unparsed verbatim stdout from a labelled 500-row sample.
4. **Closed-Loop AST Self-Correction Including Removed `scikit-learn` APIs:** Combining 13 static AST/consistency checks with one targeted repair round (`CHECK_REPAIR_ROUNDS = 1`) and a dedicated `removed_sklearn_api` detector (e.g., catching `mean_squared_error(..., squared=False)` and instructing `root_mean_squared_error`), verified end-to-end on real public datasets (`docs/stage7-real-world-run.md`).
5. **Dual-Engine Consistency Guarantee:** Enforcing `pandas>=2.2,<3` and `engine="c"` identically across upload validation, profiling, prompt constraints, and isolated runner execution prevents parser/dtype disagreement between measurement and generated code.

---

## CHAPTER 2 – REQUIREMENT ANALYSIS

### 2.1 Literature Survey

#### 2.1.1 Related Work

Existing automated tabular modelling and profiling approaches fall into three broad categories: classical search-based AutoML frameworks, automated EDA/profiling tools, and LLM-driven data-science agents. Table 2.1 compares representative verifiable systems with AutoNexus.

| System / Approach | Primary Mechanism | Code / Strategy Transparency | Raw Data Sent to External LLM? | Leakage & Metric Handling | Execution Model |
|---|---|---|---|---|---|
| **auto-sklearn** (Feurer et al., 2015 [3]) | Bayesian optimization + meta-learning + ensemble construction over `scikit-learn` pipelines | Low (returns fitted ensemble object; no readable standalone script with rationale) | N/A (local search) | User-specified metric; no automated post-outcome leakage audit | Always trains & evaluates models intensively during search |
| **TPOT** (Olson et al., 2016 [4]) | Genetic programming over pipeline trees (`scikit-learn` operators) | Medium (exports Python code, but without natural-language column/risk rationale) | N/A (local search) | User-specified scoring; no built-in leakage explanation | Always runs evolutionary fitness evaluations across CV folds |
| **AutoGluon-Tabular** (Erickson et al., 2020 [5]) | Multi-layer stack ensembling (trees + neural nets) with automatic preprocessing | Low (optimized for leaderboard accuracy over single-script readability) | N/A (local training) | Automatic problem inference; relies on user for leakage removal | Always executes full multi-model training |
| **Automated Profiling (`ydata-profiling`)** | Statistical summary & HTML report generation | High for EDA statistics, but produces **no** modelling strategy or ML pipeline code | N/A (local profiling) | Pairwise correlations, no supervised ML synthesis or AST check | Profiling only |
| **Naive Chat-with-CSV LLM Prompts** | Raw CSV sample/rows pasted into LLM chat | Medium (ad-hoc scripts, often inconsistent or missing CV/seed) | **Yes** (rows exposed in prompt; vulnerable to prompt injection) | Prone to hallucinated columns, stale sklearn APIs, and invented scores | Unvalidated code; user runs manually or in unsafe `exec()` |
| **AutoNexus (This Project)** | Deterministic Python profiling (`ProfileCard`) + Constrained Gemini structured synthesis (`GenResult`) + 13 AST checks | **High** (strategy rationale precedes code; 13-check report always visible) | **No** (only `ProfileCard` stats + $\le 5$ truncated category labels) | 3-method target association (`LEAKAGE_R = 0.98`) + balance-banded metric rules | **Never executed by default**; optional 500-row subprocess or Docker sandbox |

#### 2.1.2 Research Gaps of Existing Literature

Reviewing existing AutoML and data-mining literature reveals four persistent gaps that directly inform AutoNexus's design:

1. **Disconnect Between Automated Optimization and Human Auditability:** Frameworks such as auto-sklearn [3] and AutoGluon-Tabular [5] maximize predictive accuracy through multi-layer ensembles and hyperparameter search, leaving practitioners with minimal visibility into why specific columns were transformed or dropped.
2. **Prevalence of Subtle Data Leakage:** Kaufman et al. [1] demonstrated that leakage—whether through post-outcome variables or improper learn-predict separation—causes catastrophic discrepancy between cross-validation metrics and production reality. Standard AutoML optimizers optimize the target objective indiscriminately and readily exploit leaked features unless explicitly flagged or excluded beforehand.
3. **Evaluation Distortion Under Skewed Class Distributions:** Saito and Rehmsmeier [2] proved mathematically and empirically that ROC-AUC can remain optimistically high under severe class imbalance due to abundant true negatives, whereas Precision-Recall metrics (PR-AUC) expose minority-class precision collapse. Systems leaving metric choice to default accuracy or ROC-AUC mislead non-expert users.
4. **LLM Code Synthesis Reliability vs. Privacy Tradeoffs:** General LLM code generation suffers from schema drift, column-name typos, hallucinated data facts, and obsolete library APIs (stale training weights relative to `scikit-learn >= 1.5`), while passing raw rows to improve grounding violates data privacy and opens prompt-injection surfaces.

#### 2.1.3 Detailed Problem Analysis

Analyzing the end-to-end journey from an arbitrary CSV file to a safe, runnable ML pipeline exposes specific technical sub-problems solved in the codebase:

1. **Ingest & Parsing Divergence:** If the profiler uses `pyarrow` or tolerates duplicate headers (`id, id`), `pandas` silently renames columns (`id.1`) or parses nulls differently from `pd.read_csv(..., engine="c")`, causing generated scripts to crash on the user's real file (`IMPLEMENTATION_PLAN.md` Section 0). AutoNexus therefore locks `engine="c"` globally and rejects duplicate headers from the raw CSV header line before `pandas` loads the file (`ingest.py`).
2. **Ambiguous Tabular Column Semantics:** Native `pandas` `dtype` alone (`object`, `int64`, `float64`) cannot distinguish a currency-formatted numeric string (`"$1,200.50"`), an ISO timestamp string, a free-text comment, an ID key, or a 1-5 rating scale (`numeric_discrete` vs `numeric_continuous`). `dtypes.py` resolves this via a 7-rung deterministic ladder using fixed-seed random sampling (`DTYPE_SAMPLE_N = 1000`) for expensive date/numeric parsing.
3. **Sampling Distortion on Cardinality:** Sampling large datasets ($>200,000$ rows) speeds up correlation calculations, but subsampling distorts `unique_count` downward and inflates `unique_count / n_rows` (`heuristics.md`). AutoNexus resolves this by computing all cardinality and per-column statistics on the full DataFrame and bounding only the $O(\text{rows} \times \text{cols})$ leakage-association pass via `SAMPLE_THRESHOLD = 200_000`.
4. **Schema `$ref` Description Stripping in Gemini:** Empirical testing in `docs/spike-01` revealed that `google-genai` inlines `$ref` nodes for enum fields (`problem_type`, `primary_metric`), silently discarding `Field(description=...)` on those fields; steering text must therefore reside in `ProblemType` and `Metric` class docstrings (`models.py`).
5. **Runtime Breakage from Stale Model Weights & Execution Escapes:** Live validation (`docs/stage7-real-world-run.md`) caught Gemini emitting `mean_squared_error(..., squared=False)` (removed in `scikit-learn 1.6`). Furthermore, running model-authored scripts poses filesystem, secret-exposure, and orphan-process risks (`taskkill /T` / `os.killpg` + Docker `--network none`).

#### 2.1.4 Survey of Tools and Technologies Used

Table 2.2 documents every verified technology in `backend/pyproject.toml`, `backend/runner-requirements.txt`, `frontend/package.json`, `docker-compose.yml`, and `.github/workflows/ci.yml`, along with the reason for its selection.

| Layer | Technology / Library | Version / Constraint | Purpose & Engineering Rationale in AutoNexus |
|---|---|---|---|
| **Backend Language** | Python | `>=3.12` (verified on 3.13/3.14.2) | Ecosystem standard for data profiling (`pandas`/`numpy`) and AST static inspection (`ast`, `compile`, `difflib`). |
| **Web Framework** | FastAPI + Uvicorn | `fastapi>=0.115`, `uvicorn[standard]>=0.32` | Async HTTP routing, Pydantic v2 request/response validation, dependency injection (`Depends`), OpenAPI docs, single-worker ASGI serving. |
| **Schema & Config** | Pydantic v2 + `pydantic-settings` | `pydantic>=2.9`, `pydantic-settings>=2.6` | Strict data contracts (`models.py`), JSON schema generation for Gemini `response_schema`, typed `.env` loading with boot-time validators (`config.py`). |
| **Tabular Profiling** | pandas + NumPy | `pandas>=2.2,<3`, `numpy>=2.1` | Deterministic C-engine CSV parsing, column statistics, histograms (`np.histogram`), correlation calculations. Capped `<3` to preserve `object` dtype for strings (`pyproject.toml`). |
| **LLM SDK & Model** | `google-genai` | `google-genai>=1.0`, `gemini-3.1-flash-lite` | Official unified Google Gemini SDK (replacing deprecated `google-generativeai`). Supports `response_schema=GenResult` and `HttpOptions(timeout=...)`. |
| **HTTP Client** | `httpx` | `>=0.27` | Explicit runtime dependency imported by `llm.py` to catch `httpx.TimeoutException` and used by FastAPI `TestClient`. |
| **Multipart Uploads** | `python-multipart` | `>=0.0.12` | Required by FastAPI for `UploadFile` (`POST /api/datasets`). |
| **Database** | SQLite (`sqlite3` stdlib) | Python stdlib, WAL mode | Zero-configuration embedded persistence for ephemeral 24-hour datasets, profiles, generations, pipelines, and runs without ORM overhead. |
| **Runner Sandbox** | `scikit-learn` (in `.venv-runner` / `runner.Dockerfile`) | `scikit-learn>=1.5`, `pandas>=2.2,<3`, `numpy>=2.1` | Isolated from API environment so the API never imports `scikit-learn`, preserving clean separation for subprocess/container execution (`ADR 0002`). |
| **Frontend Core** | React + TypeScript + Vite | `react ^18.3.1`, `typescript ^5.6.3`, `vite ^5.4.10` | Component-based SPA with strict compile-time typing (`types.ts` mirrored against `models.py`) and fast bundling. |
| **Styling & UI** | Tailwind CSS v4 (`@tailwindcss/vite`) | `^4.0.0` | CSS-first `@theme` design tokens in `frontend/src/index.css` implementing Apple HIG-inspired dark precision palette without `tailwind.config.js`. |
| **UI Utilities** | `react-dropzone`, `shiki`, `framer-motion`, `lucide-react` | `14.2.3`, `1.22.0`, `13.1.0`, `1.31.0` | Accessible CSV drag-and-drop; tree-shaken Python-only highlighting (`shiki/core` + JS regex engine); reduced-motion-aware transitions; crisp vector icons. |
| **Testing & Linting** | `pytest`, `pytest-asyncio`, `ruff`; `vitest`, Testing Library, `jsdom` | `pytest>=8.3`, `ruff>=0.7`, `vitest ^2.1.9` | Offline fixture/cassette backend testing, ruff code linting, strict `tsc -b`, and stubbed-fetch frontend unit/rendering tests. |
| **Deployment & CI** | Docker, Docker Compose, `nginx:1.27-alpine`, GitHub Actions | `python:3.13-slim`, `node:22-slim` | Two-container production stack (`api` + `web` single-origin `/api` proxy), locked-down runner image (`runner.Dockerfile`), and 4-job CI workflow. |

**Deliberately Excluded Technologies (`CLAUDE.md`, `docs/development.md`):**
- `LangChain`, `LangGraph`, `Instructor`: Excluded to avoid abstraction bloat and retain direct control over Gemini `response_schema`, prompt hashes, and repair logic.
- `ydata-profiling`: Excluded in favor of lightweight, transparent `heuristics.py` constants and bounded `ProfileCard` JSON.
- `Redis`, `Celery`: Excluded because `/profile` and `/generate` are synchronous and single-worker in-memory rate limits/locks suffice.
- `SQLAlchemy`: Excluded as overkill for four tables with explicit SQL in `storage.py`.
- `pyarrow`: Excluded to prevent CSV parsing/null-semantics drift against `engine="c"`.
- `react-router`, `recharts`: Excluded—a 66-line History API wrapper (`routes.ts`) handles 6 flat routes, and custom accessible SVGs (`DistributionChart.tsx`, `ClassBalanceChart.tsx`) avoid bundle overhead (`recharts` was explicitly removed in cleanup).

#### 2.1.5 Summary

AutoNexus builds upon classical tabular ML tooling (`pandas`, `scikit-learn`) and structured LLM generation (`google-genai`), while resolving the core trust and privacy flaws of prior approaches. Instead of training opaque ensembles (auto-sklearn, AutoGluon) or exposing raw data rows to an LLM, it establishes a deterministic Python profiling core, restricts the LLM strictly to `ProfileCard` facts with plan-before-code schema ordering, enforces 13 static AST/consistency checks with one bounded repair pass, and isolates any optional code execution behind preflight screening and OS/container sandboxing.

---

### 2.3 Software Requirements Specification (SRS)

> *Note from Repository (`README.md`, `docs/srs-status.md`): No standalone external SRS PDF exists in this repository. The SRS below is synthesized directly from the implemented system, `IMPLEMENTATION_PLAN.md`, `docs/not-building.md`, and `docs/srs-status.md`.*

#### 2.3.1 Introduction

##### 2.3.1.1 Purpose
This SRS defines the functional, external interface, performance, safety, and security requirements implemented by AutoNexus v0.1.0 to synthesize, validate, and optionally sample-execute `scikit-learn` ML pipelines from tabular CSV uploads.

##### 2.3.1.2 Intended Audience and Reading Suggestions
- **Academic Evaluators & Reviewers:** Focus on Sections 2.3.2–2.3.4 for verifiable system requirements mapped to implementation modules.
- **Developers & Maintainers:** Cross-reference requirements with `backend/app/models.py`, `backend/app/heuristics.py`, and `docs/not-building.md`.
- **Deployment Operators:** Focus on Section 2.3.3.3 (Software Interfaces) and Section 2.3.4.3 (Security Requirements).

##### 2.3.1.3 Project Scope
AutoNexus covers single-file CSV ingestion (up to 50 MB / 1,000 columns), single-target supervised profiling, LLM strategy + Python script synthesis, static validation, browser session recovery within a 24-hour TTL, and optional 500-row sample execution. Out-of-scope boundaries are governed by `docs/not-building.md`.

#### 2.3.2 Overall Description

##### 2.3.2.1 Product Perspective
AutoNexus operates as a self-contained client-server web application:
- **Client Tier:** Browser-based React 18 SPA (`frontend/`) communicating via REST JSON over HTTP(S).
- **Application Tier:** Single-worker Python FastAPI server (`backend/`) managing file ingestion, profiling, static validation, security enforcement, and SQLite persistence.
- **External AI Service:** Google Gemini API (`gemini-3.1-flash-lite`) accessed server-side only over HTTPS via `google-genai`.
- **Execution Tier (Optional MVP-1.5):** Separate local Python environment (`.venv-runner`) or ephemeral `autonexus-runner:latest` Docker container invoked on demand.

##### 2.3.2.2 Product Features (Functional Requirements)

| Req. ID | Module / Stage | Requirement Description | Verification Source |
|---|---|---|---|
| **FR-01** | Ingest | System shall accept CSV uploads via `multipart/form-data`, stream to a UUID filename, enforce `MAX_FILE_MB` (50 MB) during streaming, reject duplicate headers pre-parse, parse with `engine="c"`, validate non-empty / $>1$ column / $\le 1,000$ columns, and enforce `MAX_MEMORY_MB` (500 MB). | `backend/app/ingest.py` |
| **FR-02** | Target Selection | System shall return column names, row count, and column count on upload and allow selection of one target column; optionally accept `problem_type_override` when resolving discrete-numeric ambiguity. | `backend/app/api/datasets.py`, `profiler.py` |
| **FR-03** | Deterministic Profiling | System shall classify columns via the 7-rung dtype ladder, compute missingness, cardinality, numeric summaries, duplicate row count, 8 `ColumnFlag` values, task type/confidence, class balance ratio, and 3-formula target association (`spearman`, `eta`, `purity`). | `backend/app/dtypes.py`, `profiler.py`, `leakage.py` |
| **FR-04** | Large-File Sampling | When `n_rows > 200,000` (`SAMPLE_THRESHOLD`), system shall compute target-association leakage on a deterministic 200,000-row sample (`_RNG_SEED = 42`) while keeping cardinality/missingness stats exact on the full frame, setting `profiled_on_sample = true`. | `backend/app/profiler.py`, `heuristics.md` |
| **FR-05** | Metric Selection | System shall deterministically assign primary and secondary metrics (`accuracy`/`f1`/`pr_auc` by balance bands for binary; `f1_macro` for multiclass; `rmse` for regression) and never allow user metric override or score suppression. | `backend/app/metrics.py` |
| **FR-06** | Distribution Charts | System shall provide `GET /api/datasets/{id}/distributions` returning 20-bin histograms or top-12 level counts (+ `other_count`, `missing_count`), strictly isolated from `ProfileCard` and LLM prompts. | `backend/app/distributions.py` |
| **FR-07** | Feature Exclusion | Users shall be able to exclude non-target columns via `excluded_columns`; exclusions omit those columns from the prompt payload (and list them under `columns_excluded_by_user`), validated against stored columns. | `api/datasets.py`, `prompts.py` |
| **FR-08** | Strategy & Code Synthesis | System shall generate structured `GenResult` JSON from the stored `ProfileCard` via Gemini (`response_schema=GenResult`), rotating API keys on HTTP 429 and performing at most 1 schema-repair attempt on invalid JSON. | `backend/app/llm.py`, `prompts.py` |
| **FR-09** | Static Validation & Repair | System shall run 13 static checks (`validation.py`) on `GenResult`, execute 1 automatic check-repair round if any ERROR check fails (keeping the better result), and always return the full `ValidationReport` alongside the code. | `backend/app/validation.py`, `llm.py` |
| **FR-10** | Usage & Session Recovery | System shall log every LLM attempt (tokens, latency, errors) to SQLite (`GET /usage`) and allow full browser refresh recovery via `GET /datasets/{id}` within `DATASET_TTL_HOURS` (24h). | `backend/app/storage.py`, `api/datasets.py` |
| **FR-11** | Optional Sample Execution | When `ENABLE_LOCAL_EXECUTION=true`, `POST /execute` shall run preflight AST checks, sample up to 500 rows with per-class minimum guarantees (10 rows/class), execute stored code in `LocalSubprocessSandbox` or `DockerSandbox`, and return verbatim stdout/stderr (`RunResult`). | `backend/app/execution.py` |
| **FR-12** | Access Control & Quotas | When `API_TOKENS` is set, all `/datasets` routes shall enforce bearer-token authentication and sliding-window rate limits per client; `/health` remains unauthenticated for boot capability discovery. | `backend/app/security.py`, `api/health.py` |

#### 2.3.3 External Interface Requirements

##### 2.3.3.1 User Interfaces
- **Framework & Design:** Responsive dark-mode SPA (`#000000` canvas, `#1c1c1e` surfaces, `#0a84ff` accent, SF Pro / system sans + monospace tabular numbers) built in React 18 and Tailwind CSS v4 following `docs/Agentic_AutoML_Apple_HIG_Design_System.md`.
- **Screens & Navigation:** Six routes (`/`, `/upload`, `/target`, `/profile`, `/strategy`, `/pipeline`) managed via `WorkflowShell` collapsible stage rail (collapses to horizontal scrollable stages below `840px`), `ActivityDialog` modal with elapsed timer during requests, and `ErrorPanel` with conditional `RetryButton` driven by `ErrorDetail.retryable`.
- **Interactive Controls:** Drag-and-drop CSV `Dropzone`, searchable target `ColumnTable` (`SEARCH_THRESHOLD = 12`), expandable `DistributionDetail` SVG charts + value tables, `TaskConfidenceToggle` + `"Treat as regression"` override button, feature exclusion checkboxes, `ValidationChecklist` expandable rows, `CodeBlock` copy/download toolbar, and optional `ExecutionPanel` / `AccessTokenPanel`.

##### 2.3.3.2 Hardware Interfaces
- No specialized hardware interfaces (e.g., GPUs, sensors, or serial devices) are required or referenced in the codebase.
- Standard x86_64 or ARM64 CPU and system RAM sufficient to hold parsed CSV frames (up to 500 MB resident, ~1.25 GB peak during profiling per `heuristics.py`), plus optional Docker engine support for `DockerSandbox` (`1024 MB` memory limit, `2` CPUs per container). Exact production host hardware specifications require confirmation from the deployment team.

##### 2.3.3.3 Software Interfaces
- **REST API (Client ↔ Server):** HTTP/1.1 JSON over `/api` (`VITE_API_BASE` locally, `nginx` `/api/` proxy in Docker Compose with 180s read/send timeout).
- **Google Gemini API (`google-genai`):** HTTPS JSON requests to `client.models.generate_content(...)` with `system_instruction`, `response_mime_type="application/json"`, `response_schema=GenResult`, and millisecond `HttpOptions(timeout=...)`.
- **SQLite Engine (`sqlite3`):** File-based database (`DB_PATH`, default `./data/app.db`) with `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON`.
- **OS Subprocess / Docker CLI (`execution.py`):** Spawns `[RUNNER_PYTHON, "-I", "-X", "utf8", "pipeline.py"]` or `docker run ... autonexus-runner:latest` via `subprocess.Popen`, capturing output via temp files (`stdout.txt`, `stderr.txt`).

#### 2.3.4 Other Non-functional Requirements

| Req. ID | Category | Requirement Description & Implementation Evidence |
|---|---|---|
| **NFR-01** | **Performance** | Blocking `pandas` CSV parsing, profiling, distribution binning, LLM network calls, and subprocess execution run in worker threads (`asyncio.to_thread`) so FastAPI's async event loop remains responsive. Profiling leakage is bounded by `SAMPLE_THRESHOLD = 200,000`; datetime/numeric coercion sampling is bounded by `DTYPE_SAMPLE_N = 1,000`; prompt size is bounded by `PROMPT_MAX_COLUMNS = 200`; runner numerical threads are capped at `EXECUTION_THREAD_CAP = 2`. |
| **NFR-02** | **Performance (Frontend)** | `shiki/core` statically imports only `python.mjs`, `github-dark.mjs`, and the pure-JS regex engine (avoiding multi-megabyte full-language bundles and WASM). `nginx.conf` caches `/assets/` for 1 year (`immutable`) and disables cache on `index.html`. |
| **NFR-03** | **Safety** | Generated code is never executed by default (`ENABLE_LOCAL_EXECUTION=false`) and never executed in the API process. When enabled, `execution.preflight()` blocks `open()`, `globals()`, dunder attributes, OS-reaching attributes, URLs, and absolute paths; timeouts kill the entire process group (`os.killpg` / `taskkill /T`) and named Docker container (`docker kill`), reaping in `finally`. |
| **NFR-04** | **Security (Auth & Privacy)** | Raw CSV rows never enter `ProfileCard` or `prompts.py`. Uploaded files use UUID paths on disk (`ingest.py`) preventing path traversal. In `hosted` mode, `API_TOKENS` is enforced at boot (`config.py`) and verified in constant time (`hmac.compare_digest`). `DATASET_EXPIRED` (410) masks unknown vs. expired IDs to prevent UUID enumeration. |
| **NFR-05** | **Security (Rate Limits & Headers)** | Per-client sliding windows (`security.py`) cap generations (`10/hr`), uploads (`30/hr`), executions (`30/hr`), and general reads (`120/min`), using SHA-256 token hashes or client IP (`nginx` overwrites `X-Forwarded-For`). Single-flight `asyncio.Lock` guards prevent duplicate concurrent `/generate` or `/execute` calls per dataset. |
| **NFR-06** | **Reliability & Availability** | Key rotation (`GOOGLE_API_KEY` + `1/2/3`) fails over on 429. Schema validation failures trigger 1 automatic repair; provider errors during check-repair preserve the already-paid first result. Hourly background `sweep_forever()` suppresses transient exceptions so the TTL sweeper cannot die silently. |
| **NFR-07** | **Maintainability & Portability** | Automated Pydantic ↔ TypeScript contract test (`test_types_contract.py`); centralized thresholds (`heuristics.py`); cross-platform Windows/POSIX runner path resolution (`runner_candidates()`); zero-network cassette replay tests. |

---

### 2.4 Cost Analysis

> *Distinction Note: Costs below clearly distinguish verifiable codebase/service pricing facts documented in the repository from deployment estimates requiring team confirmation.*

| Cost Category | Actual Evidence in Repository | Estimated / Variable Cost Notes |
|---|---|---|
| **Software Licenses & Libraries** | **$0 (Open-Source Stack):** Python, FastAPI, Pydantic, pandas, NumPy, scikit-learn, React, Vite, TypeScript, Tailwind CSS, SQLite, nginx, and Docker Engine (Community) incur zero software licensing fees. *(Note: repository itself has no LICENSE file; `README.md` notes all-rights-reserved by default).* | $0 |
| **LLM API Cost (Google Gemini)** | Documented in `README.md` and `IMPLEMENTATION_PLAN.md`: **Gemini API Free Tier** is sufficient to run and develop the app (`GenerateRequestsPerDayPerProjectPerModel-FreeTier`, capped at **20 requests/day per project per model**). Cassette tests consume **0 quota** during CI/test runs. | Paid tier / production volume costs depend on Google AI Studio / Vertex AI pricing per million input/output tokens and actual user volume (**Requires confirmation from project team** if upgrading beyond free tier). |
| **Development Effort** | `IMPLEMENTATION_PLAN.md` Section 4 provides a documented effort estimate of **~99 base hours + 20% contingency (~120 hours total)** across Stages 0-7 (or **95-105 hours** with AI coding assistance). Actual developer monetary cost is not recorded in the repo. | Student / academic team labor cost: $0 (academic project; **Requires confirmation** if commercial hourly rates are modeled). |
| **Infrastructure & Hosting** | Local development and Docker Compose execution run on developer hardware (`macOS`, `Linux`, or `Windows 11` verified). GitHub Actions CI runs on standard `ubuntu-latest` runners with zero secrets. | Cloud VM / VPS hosting (e.g., 2 vCPU, 2-4 GB RAM for `api` + `web` + `DockerSandbox` runs) and managed TLS domain: **Not deployed to cloud in repo; estimated cost requires confirmation from the project team**. |
| **Operational Costs** | Storage footprint is self-bounded by `DATASET_TTL_HOURS = 24`, `MAX_FILE_MB = 50`, and hourly orphan/expired sweeps (`storage.py`), preventing unbounded disk growth. | Minimal ongoing disk/bandwidth cost proportional to active daily dataset uploads. |

---

### 2.5 Risk Analysis

| Risk ID | Category | Risk Description (Observed / Documented) | Likelihood / Impact | Mitigation Strategy Implemented in AutoNexus |
|---|---|---|---|---|
| **R1** | **Technical / AI** | **Stale Training Data & Removed `scikit-learn` APIs:** Gemini emits deprecated kwargs (e.g., `mean_squared_error(..., squared=False)`), causing runtime `TypeError` (`docs/stage7-real-world-run.md`). | High / Medium | `validation.py` includes `removed_sklearn_api` (ERROR severity), naming exact replacements (`root_mean_squared_error`, `sparse_output=`, `estimator=`, etc.) and triggering 1 automatic repair round. |
| **R2** | **Technical / AI** | **Hallucinated Columns & Strategy-Code Contradiction:** LLM invents plausible column names, mangles casing, ignores user exclusions, or changes `problem_type`/`primary_metric`. | Medium / High | `validation.py` runs `hallucinated_columns` (`SequenceMatcher >= 0.85`, excluding self-defined engineered features), `gen_result_self_consistency`, `target_column_referenced`, and `dropped_columns_not_referenced`. |
| **R3** | **External Dependency** | **Gemini 503 Unavailability & 20/Day Free-Tier Quota Exhaustion:** Measured ~10%–45% 503 failure rate in Spike 01 / Stage 7 live runs and strict 20 RPD bucket (`docs/development.md`). | High / Medium | Key rotation + 429 failover across `GOOGLE_API_KEY[1-3]`; `LLM_UNAVAILABLE` (503) and `LLM_RATE_LIMITED` (429) marked `retryable: true`; single-flight `_IN_FLIGHT` lock stops double-clicks; `RATE_LIMIT_GENERATIONS_PER_HOUR = 10` protects quota; offline cassettes prevent test quota drain. |
| **R4** | **Security** | **Prompt Injection via Uploaded CSV Headers / Category Names:** Adversarial column names or categorical values attempt to hijack LLM instructions. | Medium / High | Only column names and $\le 5$ truncated ($\le 40$ chars) low-cardinality categorical values enter prompts; `_INJECTION` system prompt marks them as inert data; `validation.py` verifies `ast_import_allowlist` and `dangerous_calls`. |
| **R5** | **Security** | **Arbitrary Code Execution Escape (MVP-1.5):** Running LLM-authored Python code could access host files, API keys (`GOOGLE_API_KEY`), or network. | Medium / Critical | Off by default (`ENABLE_LOCAL_EXECUTION=false`); boot guard forbids `subprocess` outside `local`; preflight AST check blocks `open()`, dunders, OS attrs, URLs, absolute paths; empty child env; `DockerSandbox` enforces `--network none`, `--read-only`, `65534:65534`, `--cap-drop ALL`, cgroup limits, and name-based kill. |
| **R6** | **Security (Operational)** | **Docker Socket Mounting / Plain HTTP Token Sniffing:** Mounting `/var/run/docker.sock` into the API container grants root-equivalent host access; plain HTTP exposes bearer tokens. | Medium / High | Compose keeps `ENABLE_LOCAL_EXECUTION="false"` by default; README explicitly mandates TLS-terminating reverse proxy in front of port 8080 and `API_TOKENS` enforced by boot guard in `hosted` mode. |
| **R7** | **Operational / Memory** | **OOM on Wide String CSVs & Dev-Only Vite Advisory:** 50 MB of text expands ~10x in pandas; `npm audit` notes moderate esbuild dev-server advisory `GHSA-67mh-4wv8-2f99` (`README.md`). | Medium / Medium | `ingest.py` enforces 50 MB streaming cap and 500 MB `memory_usage(deep=True)` ceiling; `GHSA-67mh-4wv8-2f99` affects `npm run dev` only (not production `nginx` static build). |
| **R8** | **Operational** | **Single-Worker Rate Limiter & Shared Token Scope:** In-memory rate limits reset on restart and do not synchronize across multiple workers; shared `API_TOKENS` allow any token holder to access known dataset UUIDs. | Low-Med / Medium | API Dockerfile hardcodes `--workers 1`; dataset IDs are random UUIDv4 expiring in 24h (`DATASET_EXPIRED` masks existence); dataset IDs are stored in `sessionStorage` rather than URLs (`routes.ts`). |


---

## CHAPTER 3 – METHODOLOGY ADOPTED

### 3.1 Investigative Techniques

The engineering team analyzed and validated the problem space using five concrete investigative techniques documented in the repository:

1. **Architecture-First Boundary Definition (`docs/adr/`):** Before writing application logic, two Architecture Decision Records (`ADR 0001` and `ADR 0002`) locked the privacy boundary (computed `ProfileCard` vs. raw rows) and the execution boundary (off-by-default MVP-1 vs. separate-interpreter/container MVP-1.5).
2. **Empirical API & Schema Spike (`docs/spike-01-gemini-structured-output.md`):** Prior to Stage 1, a live spike against `google-genai` 2.17.0 empirically tested four assumptions:
   - Whether Gemini accepts `GenResult`'s nested models (`DroppedColumn`, `PreprocessingStep`, `CandidateModel`): verified **9/9** successes.
   - Whether `propertyOrdering` preserves Pydantic field order so strategy precedes `code`: verified **9/9** successes.
   - How `google-genai` serializes `Field(description=...)` on `$ref` fields: discovered enum fields silently drop `Field(description=...)`, motivating class-level docstrings on `ProblemType` and `Metric`.
   - Real model availability and latency: discovered `gemini-2.5-flash` 404s on newly issued keys even though `models.list()` includes it, and later verified `gemini-3.1-flash-lite` produces 39–50 line pipelines passing 12/12 checks in ~4.6–5.6 seconds once `prompts.py` was authored.
3. **Fixture-Corpus-Driven Profiling & Validation (`backend/tests/fixtures/`):** Sixteen edge-case CSVs (missing targets, mixed types, currency strings, 99.5% quasi-constants, 50:1 imbalance, leaking features, wide 1,000/1,001-column frames) and a dedicated `validation_corpus.py` (single-defect code snippets) were constructed to test rules before/alongside implementation.
4. **Live End-to-End Real-World Testing (`docs/stage7-real-world-run.md`):** Three public datasets with realistic traps (`titanic.csv`, `penguins.csv`, `taxis.csv`) were run end-to-end against live Gemini and the subprocess runner, uncovering the removed `scikit-learn` `squared=` API failure and confirming semantic vs. statistical leakage complementarity.
5. **Explicit Anti-Scope Governance (`docs/not-building.md`):** A formal 14-item exclusion list prevented feature creep toward black-box AutoML leaderboards, raw-data chat loops, or insecure client-supplied profiles.

---

### 3.2 Proposed Solution

AutoNexus implements a deterministic-first, privacy-preserving pipeline synthesis architecture across two decoupled tiers (`backend/` and `frontend/`) and an optional sandboxed runner:

1. **Deterministic Ingestion & Statistical Core:**
   - `ingest.py` guarantees identical C-engine parsing (`pd.read_csv(..., engine="c", encoding="utf-8-sig")`) across profiling and generated scripts, refusing oversized streams ($>50\text{ MB}$), duplicate headers, empty/single-column/over-wide ($>1000\text{ cols}$) shapes, and excessive resident memory ($>500\text{ MB}$).
   - `dtypes.py` + `profiler.py` + `leakage.py` + `metrics.py` measure every column deterministically, producing a `ProfileCard` that captures structural facts, 8 advisory flags, target association ($[0, 1]$), task type + confidence, and balance-band-selected primary/secondary metrics.
   - `distributions.py` computes 20-bin numeric histograms and top-12 level counts separately for UI visualization so near-raw frequencies never enter prompts.
2. **Constrained LLM Synthesis & Self-Correction:**
   - `prompts.py` builds a structured system prompt (role, authoritative facts rule, flag glossary, 9 explicit code constraints, no-fabricated-results rule, prompt-injection defense, quality bar, and one regression worked example) and serializes `ProfileCard` (capped at `PROMPT_MAX_COLUMNS = 200` with priority retention for target, flagged columns, and highest target associations).
   - `llm.py` calls Gemini with `response_schema=GenResult`, rotates across up to four keys (`GOOGLE_API_KEY` + `1/2/3`) on 429, attempts 1 schema repair on malformed JSON (`MAX_ATTEMPTS = 2`), and runs 1 check-repair pass (`CHECK_REPAIR_ROUNDS = 1`) if any error-severity static check fails.
3. **Non-Executing Static Verification:**
   - `validation.py` evaluates 13 static checks (7 `ERROR`, 6 `WARNING`) using `compile()`, Python `ast`, and `difflib.SequenceMatcher`. Failing reports are always displayed above the code rather than suppressed.
4. **Session Persistence & Access Control:**
   - `storage.py` stores datasets, serialized profiles, every LLM attempt (`generations`), active `pipelines`, and `runs` in SQLite WAL mode with hourly TTL cleanup (`DATASET_TTL_HOURS = 24`).
   - `security.py` enforces optional/hosted bearer-token authentication and per-client sliding-window rate budgets.
5. **Optional Isolated Sample Execution (MVP-1.5):**
   - Disabled by default (`ENABLE_LOCAL_EXECUTION=false`). When enabled, `execution.py` runs safety checks + AST `preflight()`, extracts a deterministic 500-row sample (`EXECUTION_SAMPLE_SEED = 42`, guaranteeing $\le 10$ rows/class), and runs only server-stored `pipeline.py` in `LocalSubprocessSandbox` (POSIX/Windows) or `DockerSandbox` (`--network none`, `--read-only`, `--user 65534:65534`, `--cap-drop ALL`, cgroup limits).

---

### 3.3 Work Breakdown Structure (WBS)

Table 3.1 maps the project's actual WBS across Stages 0–7 (from `IMPLEMENTATION_PLAN.md`) plus the subsequent Phase 2 production-hardening features verified in the codebase.

| Phase / Stage | Module(s) | Key Tasks & Deliverables | Estimated Effort (`IMPLEMENTATION_PLAN.md`) | Actual Status in Repo |
|---|---|---|---|---|
| **Stage 0: Walking Skeleton** | `models.py`, `types.ts`, `main.py`, `App.tsx`, `docs/spike-01` | Finalized Pydantic v2 schemas & TS mirrors; stubbed routes & initial screens; CORS; Gemini structured-output spike | 7 hrs | Complete |
| **Stage 1: Ingest & Persistence** | `ingest.py`, `storage.py`, `errors.py` | 1 MB chunked streaming size check; pre-pandas duplicate header rejection; C-engine parse; shape & memory limits; SQLite WAL + TTL sweeper; 24-code `ErrorCode` table | 6 hrs | Complete |
| **Stage 2: Deterministic Profiler** | `heuristics.py`, `dtypes.py`, `profiler.py`, `leakage.py`, `metrics.py` | 21+ named constants; 16 CSV fixtures; 7-rung dtype ladder; 8 column flags; task inference & discrete override; balance-band metrics; Spearman/Eta/Purity leakage; 200k sampling | 15 hrs | Complete |
| **Stage 3: LLM Integration** | `prompts.py`, `llm.py`, `tests/cassettes/` | System prompt + worked regression example; `LLMProvider` protocol & `GeminiProvider`; key rotation; schema-repair retry; `generations` logging; SHA-256 cassette replay | 11 hrs | Complete |
| **Stage 4: Static Validation** | `validation.py`, `validation_corpus.py` | `compile()` + AST import allowlist + dangerous calls + removed sklearn APIs + fuzzy near-miss column check + self-consistency + structural warnings; 1-round check repair | 7 hrs | Complete |
| **Stage 5: Frontend Workspace** | `frontend/src/screens/`, `components/`, `state.ts`, `routes.ts`, `api.ts` | Single `useReducer` state; hand-rolled History API routing; 6 screens (Landing + 5 stages); Apple HIG dark theme (`index.css`); `shiki/core` code block; `UnexecutedNotice`; Vitest suite | 22 hrs | Complete |
| **Stage 6: Execution (MVP-1.5)** | `execution.py`, `runner-requirements.txt`, `ExecutionPanel.tsx` | AST preflight; 500-row stratified sample; `LocalSubprocessSandbox`; scrubbed env; process-group timeout kill (`killpg`/`taskkill`); verbatim stdout/stderr UI | 6 hrs | Complete |
| **Stage 7: Hardening & Docs** | `test_api.py`, `docs/adr/`, `README.md`, `docs/stage7-real-world-run.md` | Stubbed-provider API tests; ADRs 0001 & 0002; prompt-injection defense; live validation on `titanic`, `penguins`, `taxis`; `removed_sklearn_api` 13th check | 10 hrs | Complete |
| **Phase 2 Additions** | `distributions.py`, `security.py`, `DockerSandbox`, `docker-compose.yml`, `nginx.conf`, `.github/workflows/ci.yml` | Distribution histograms/level charts (`/distributions`); bearer token auth & sliding-window rate limits; `DockerSandbox` + `runner.Dockerfile`; Compose stack & 4-job CI | Integrated (~15h debug + contingency ~20h in plan) | Complete |

---

### 3.4 Tools and Technologies Used (Codebase Inventory & Heuristics)

#### Complete Project Folder Structure

```text
Tabular-Pipeline-Synthesis-main/
├── .github/workflows/ci.yml          # 4-job CI: backend, docker-sandbox, deploy-smoke, frontend
├── CLAUDE.md                         # Binding engineering constraints & invariants
├── IMPLEMENTATION_PLAN.md            # Frozen architecture & 8-stage build plan
├── README.md                         # Primary project documentation
├── docker-compose.yml                # Production stack: api (uvicorn) + web (nginx) + volume
├── backend/
│   ├── .env.example                  # Backend environment variable names (no secrets)
│   ├── Dockerfile                    # API image (python:3.13-slim, non-root UID 10001, 1 worker)
│   ├── pyproject.toml                # Runtime/dev dependencies, ruff config, pytest config
│   ├── runner-requirements.txt       # Isolated runner packages (pandas<3, numpy, scikit-learn>=1.5)
│   ├── runner.Dockerfile             # Locked-down execution image (python:3.13-slim, USER 65534)
│   ├── app/
│   │   ├── __init__.py               # Package version (__version__ = "0.1.0")
│   │   ├── main.py                   # FastAPI factory, lifespan TTL sweeper, CORS, error handlers
│   │   ├── config.py                 # Pydantic-settings & boot guards (hosted auth, exec backend)
│   │   ├── models.py                 # All Pydantic v2 schemas (prompt surface vs human comments)
│   │   ├── errors.py                 # ErrorCode StrEnum (24 codes), ERROR_SPECS, AppError
│   │   ├── heuristics.py             # All 28 named threshold & policy constants
│   │   ├── heuristics.md             # Cross-cutting interactions between heuristics constants
│   │   ├── ingest.py                 # Streaming CSV size check, duplicate header check, C-engine parse
│   │   ├── dtypes.py                 # 7-rung dtype classification ladder + currency/date coercion
│   │   ├── profiler.py               # ProfileCard builder, task inference/override, sampling
│   │   ├── leakage.py                # Spearman, correlation ratio (eta), normalized purity
│   │   ├── metrics.py                # Class balance ratio & deterministic metric selection
│   │   ├── distributions.py          # 20-bin histogram & top-12 level chart data (off-prompt)
│   │   ├── prompts.py                # SYSTEM_PROMPT & bounded ProfileCard JSON serializer
│   │   ├── llm.py                    # LLMProvider, GeminiProvider, _KeyRing, StubProvider, repair loops
│   │   ├── validation.py             # 13 static AST/consistency checks (7 ERROR, 6 WARNING)
│   │   ├── execution.py              # Preflight AST, 500-row sampler, LocalSubprocessSandbox, DockerSandbox
│   │   ├── security.py               # Bearer token constant-time check & sliding-window RateLimiter
│   │   ├── storage.py                # SQLite WAL persistence (4 tables) & hourly TTL sweeper
│   │   └── api/
│   │       ├── __init__.py           # Exports health_router and datasets_router
│   │       ├── health.py             # GET /api/health
│   │       └── datasets.py           # /api/datasets routes + single-flight asyncio locks
│   └── tests/                        # 12 test modules, CassetteProvider, 3 cassettes, 21+ fixtures
├── frontend/
│   ├── .env.example                  # Frontend env example (VITE_API_BASE)
│   ├── Dockerfile                    # Multi-stage Node 22 build -> nginx:1.27-alpine
│   ├── nginx.conf                    # SPA fallback, /api proxy (180s timeout), security headers
│   ├── package.json                  # React 18, Vite 5.4, Tailwind v4, Shiki, Framer Motion, Vitest
│   ├── tsconfig.json                 # Strict TypeScript 5.6 config
│   ├── vite.config.ts                # Vite + Vitest (jsdom, restoreMocks) config
│   ├── index.html                    # HTML shell
│   ├── public/autonexus-logo.png     # Public favicon/logo
│   └── src/
│       ├── main.tsx                  # React DOM entry point
│       ├── App.tsx                   # Top-level useReducer, routing effects, request handlers
│       ├── routes.ts                 # Hand-rolled History API URL <-> Screen mapping
│       ├── state.ts                  # Pure reducer & AppState invariants
│       ├── api.ts                    # Fetch wrapper, bearer auth, error unwrapping, click-event guard
│       ├── types.ts                  # Hand-written TS mirror of backend/app/models.py
│       ├── index.css                 # Tailwind v4 @theme design tokens & custom animations
│       ├── screens/                  # LandingScreen, UploadScreen, TargetScreen, ProfileScreen, StrategyScreen, CodeScreen
│       ├── components/               # Modular UI components grouped by layout/upload/target/profile/strategy/pipeline/shared
│       ├── test/fixtures.ts          # Typed Vitest fixtures
│       └── *.test.ts(x)              # 3 Vitest suites (api, state, components)
└── docs/                             # ADRs, spike-01, stage7-real-world-run, development, not-building, srs-status, HIG spec
```

#### Table 3.2: Centralized Backend Threshold Constants (`backend/app/heuristics.py`)

| Constant | Value | Category | Purpose & Threshold Rationale |
|---|---|---|---|
| `HIGH_MISSING_P` | `0.5` | Missingness | Flags `high_missing` when $>50\%$ null (imputation invents more than half the column). |
| `ID_UNIQUENESS` | `0.99` | Cardinality | Flags `id_like` (and classifies object cols as `TEXT`) when `unique_count / n_rows >= 0.99`. |
| `HIGH_CARD_ABS` | `50` | Cardinality | Flags `high_cardinality` on categoricals with $>50$ unique levels (strict `>` allows 50 US states). |
| `HIGH_CARD_REL` | `0.5` | Cardinality | Flags `high_cardinality` when `unique_count / n_rows > 0.5` (handles small files). |
| `QUASI_CONSTANT_P` | `0.99` | Cardinality | Flags `quasi_constant` when top value share $\ge 0.99$ (never applied to target). |
| `PARSE_RATE` | `0.90` | Type Inference | Minimum parse success fraction on `DTYPE_SAMPLE_N` rows to reclassify strings as `DATETIME` or numeric. |
| `NUMERIC_DISCRETE_MAX_UNIQUE` | `20` | Type Inference | Numeric columns with $\le 20$ distinct values map to `NUMERIC_DISCRETE`; $>20$ map to `NUMERIC_CONTINUOUS`. |
| `SAMPLE_VALUES_MAX_UNIQUE` | `20` | Prompt Exposure | Max distinct values for populating `sample_values` (max 5 values) on categorical/boolean columns. |
| `SAMPLE_VALUE_MAX_CHARS` | `40` | Prompt Exposure | Character truncation limit per sample level string sent to prompt. |
| `DTYPE_SAMPLE_N` | `1000` | Type Inference | Random fixed-seed sample size for datetime and numeric-string parse-rate checks. |
| `LEAKAGE_R` | `0.98` | Leakage | Unsigned association threshold ($>0.98$) above which `potential_leakage` is flagged. |
| `SAMPLE_THRESHOLD` | `200_000` | Sampling | Row count above which leakage correlation runs on a shared 200k-row sample (`profiled_on_sample=True`). |
| `MAX_FILE_MB` | `50` | Ingest | Streaming CSV upload byte ceiling (50 MB). |
| `MAX_MEMORY_MB` | `500` | Ingest | Post-parse `df.memory_usage(deep=True).sum()` limit (10x string expansion factor). |
| `MAX_COLS` | `1000` | Ingest | Maximum accepted CSV column count. |
| `SIMILARITY_CUTOFF` | `0.85` | Validation | `difflib.SequenceMatcher` ratio for `hallucinated_columns` near-miss typo detection. |
| `BALANCE_ACCURACY_MAX` | `1.5` | Metric Bands | Upper `class_balance_ratio` for binary `accuracy` (60/40 split). |
| `BALANCE_F1_MAX` | `10` | Metric Bands | Upper `class_balance_ratio` for binary `f1` (~9% minority); above 10 selects `pr_auc`. |
| `TARGET_SKEW_THRESHOLD` | `2.0` | Metric Notes | Conventional threshold noted in `heuristics.py` (does not alter primary RMSE metric). |
| `ANALYSIS_SUMMARY_MAX_CHARS` | `2000` | Output Bounds | `max_length` constraint on `GenResult.analysis_summary`. |
| `PROMPT_MAX_COLUMNS` | `200` | Prompt Budget | Max `ColumnProfile` entries serialized into LLM prompt (~12k tokens). |
| `RISKS_MAX_ITEMS` | `8` | Output Bounds | `max_length` (item count) on `GenResult.risks`. |
| `TASK_CONFIDENCE_TYPE_MATCH` | `0.95` | Task Inference | Confidence when target is `BOOLEAN`, `CATEGORICAL`, or `NUMERIC_CONTINUOUS`. |
| `TASK_CONFIDENCE_DISCRETE_AMBIGUOUS` | `0.65` | Task Inference | Confidence when target is `NUMERIC_DISCRETE` (triggers UI override option). |
| `CHECK_REPAIR_ROUNDS` | `1` | Self-Correction | Maximum automatic LLM repair calls when static ERROR checks fail. |
| `EXECUTION_SAMPLE_SEED` | `42` | Execution | Fixed RNG seed for reproducible 500-row sample extraction. |
| `EXECUTION_MIN_ROWS_PER_CLASS` | `10` | Execution | Minimum rows guaranteed per class in classification samples before random fill. |
| `EXECUTION_OUTPUT_MAX_CHARS` | `20_000` | Execution | Max characters read back from `stdout.txt` and `stderr.txt`. |
| `EXECUTION_THREAD_CAP` | `2` | Execution | Caps `OMP_NUM_THREADS`, `OPENBLAS_NUM_THREADS`, `MKL_NUM_THREADS`, `LOKY_MAX_CPU_COUNT`. |
| `DISTRIBUTION_HISTOGRAM_BINS` | `20` | Distributions | Equal-width histogram bins for `NUMERIC_CONTINUOUS` charts. |
| `DISTRIBUTION_MAX_LEVELS` | `12` | Distributions | Top category levels shown before folding remainder into `other_count`. |
| `RATE_LIMIT_GENERATIONS_PER_HOUR` | `10` | Rate Limiting | Default per-client hourly cap on `POST /generate`. |
| `RATE_LIMIT_UPLOADS_PER_HOUR` | `30` | Rate Limiting | Default per-client hourly cap on `POST /datasets`. |
| `RATE_LIMIT_EXECUTIONS_PER_HOUR` | `30` | Rate Limiting | Default per-client hourly cap on `POST /execute`. |
| `RATE_LIMIT_REQUESTS_PER_MINUTE` | `120` | Rate Limiting | Default per-client per-minute cap across all dataset routes. |
| `EXECUTION_DOCKER_MEMORY_MB` | `1024` | Docker Sandbox | Container `--memory` ceiling (1024 MB). |
| `EXECUTION_DOCKER_PIDS_LIMIT` | `256` | Docker Sandbox | Container `--pids-limit` ceiling. |
| `EXECUTION_DOCKER_TMPFS_MB` | `64` | Docker Sandbox | Container writable `/tmp` tmpfs size (64 MB). |

---

## CHAPTER 4 – DESIGN SPECIFICATIONS

### 4.1 System Architecture

AutoNexus employs a layered client-server architecture with strict isolation between deterministic computation, external LLM reasoning, static verification, and optional sandboxed execution:

1. **Presentation Layer (`frontend/`):** React 18 SPA bundled by Vite 5.4. All application state resides in a single `useReducer` (`App.tsx` + `state.ts`), synchronized with browser URLs via `routes.ts` and persisted across refreshes via `sessionStorage` (`autonexus-dataset-id`) + `GET /api/datasets/{id}`. In production Docker Compose, `nginx:1.27-alpine` serves static assets and reverse-proxies `/api/` to the FastAPI container.
2. **Security & Gateway Layer (`backend/app/security.py`, `main.py`):** Applies `CORSMiddleware`, enforces constant-time bearer token validation (`require_token`) when `API_TOKENS` is configured, and enforces per-client sliding-window rate limits (`RateLimiter`). Uniform error serialization converts `AppError`, `HTTPException`, and `RequestValidationError` into `ErrorResponse`.
3. **Deterministic Data Engine (`ingest.py`, `dtypes.py`, `profiler.py`, `leakage.py`, `metrics.py`, `distributions.py`):** Handles streaming CSV ingestion, C-engine parsing, column classification, target association, metric selection, and separate off-prompt distribution binning.
4. **LLM Synthesis & Validation Layer (`prompts.py`, `llm.py`, `validation.py`):** Serializes bounded `ProfileCard` JSON to `GeminiProvider` (`google-genai`), manages round-robin key failover on 429 and 1 schema-repair retry, validates `GenResult` against 13 AST/consistency checks, and runs at most 1 targeted check-repair round.
5. **Persistence Layer (`storage.py`):** Manages SQLite (`app.db`) in WAL mode across four tables (`datasets`, `generations`, `pipelines`, `runs`), alongside hourly asyncio sweeps (`sweep_forever`) removing expired records and orphaned CSV uploads.
6. **Execution Sandbox Layer (`execution.py`, optional MVP-1.5):** Performs safety preflight AST scanning, builds a deterministic 500-row stratified sample, and executes server-stored code under `LocalSubprocessSandbox` (`.venv-runner`) or `DockerSandbox` (`autonexus-runner:latest`).

```mermaid
flowchart TD
    User["User Browser\n(React 18 + TypeScript SPA)"] -->|"HTTP/JSON over /api\n(nginx reverse proxy in Compose)"| Sec["security.py\nBearer Token + Sliding RateLimiter"]
    Sec --> Api["api/datasets.py & health.py\nFastAPI Single-Worker Routes"]
    Api --> Ing["ingest.py\n50MB Stream Cap, Header Check, C-Engine"]
    Ing --> Prof["profiler.py + dtypes.py + leakage.py + metrics.py\nDeterministic Facts (No LLM)"]
    Prof --> Dist["distributions.py\n20-Bin Histograms & Top-12 Levels"]
    Dist --> User
    Prof --> Card["ProfileCard JSON\n(Max 200 cols, No Raw Rows)"]
    Card --> Llm["llm.py + prompts.py\nGeminiProvider (Key Rotation + Schema Repair)"]
    Llm -->|"HTTPS (google-genai)"| Gemini["Google Gemini API\n(gemini-3.1-flash-lite)"]
    Gemini -->|"Structured GenResult JSON"| Val["validation.py\n13 Static AST & Consistency Checks"]
    Val -->|"ERROR Check Failed (Max 1 Round)"| Llm
    Val --> Db[("SQLite WAL\napp.db + UUID CSVs\n24h TTL Sweeper")]
    Db --> User
    Db -->|"Optional: ENABLE_LOCAL_EXECUTION=true"| Exec["execution.py\nAST Preflight + 500-Row Sample"]
    Exec --> Sub["LocalSubprocessSandbox\n(.venv-runner, Scrubbed Env)"]
    Exec --> Dock["DockerSandbox\n(--network none, --read-only, UID 65534)"]
```

#### Table 4.1: Complete REST API Endpoint Reference (Base Path: `/api`)

| Method & Path | Auth & Rate Bucket | Request Schema / Input | Response Schema (Success Status) | Error Codes Raised |
|---|---|---|---|---|
| `GET /api/health` | Open (no token, no rate limit) | None | `HealthResponse` (`200`): `status`, `version`, `execution_enabled`, `execution_sample_rows`, `auth_required` | None |
| `POST /api/datasets` | `require_token`, `default` + `upload` (30/hr) | `multipart/form-data` (`file`) | `DatasetUploadResponse` (`201`): `dataset_id`, `filename`, `n_rows`, `n_columns`, `columns`, `state="pending"` | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `FILE_TOO_LARGE` (413), `DATASET_TOO_LARGE_IN_MEMORY` (413), `UNPARSEABLE_CSV` (422), `EMPTY_DATASET` (422), `HEADER_ONLY` (422), `SINGLE_COLUMN` (422), `TOO_MANY_COLUMNS` (422), `DUPLICATE_COLUMNS` (422) |
| `GET /api/datasets/{dataset_id}` | `require_token`, `default` (120/min) | Path `dataset_id` | `DatasetDetail` (`200`): metadata, `state`, `task_was_overridden`, `profile` (`ProfileCard \| null`), `pipeline` (`StoredPipeline \| null` with recomputed `validation` & `latest_run`) | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `DATASET_EXPIRED` (410) |
| `POST /api/datasets/{dataset_id}/profile` | `require_token`, `default` (120/min) | `ProfileRequest`: `target_column`, optional `problem_type_override` | `ProfileResponse` (`200`): `state="complete"`, `profile` (`ProfileCard`). Discards prior `pipelines` and `runs`. | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `DATASET_EXPIRED` (410), `TARGET_NOT_FOUND` (422), `TARGET_ALL_NULL` (422), `TARGET_SINGLE_VALUE` (422), `TARGET_TYPE_UNSUPPORTED` (422) |
| `GET /api/datasets/{dataset_id}/distributions` | `require_token`, `default` (120/min) | Path `dataset_id` (requires profile) | `DistributionsResponse` (`200`): `dataset_id`, `n_rows`, `columns: ColumnDistribution[]` | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `DATASET_EXPIRED` (410) |
| `POST /api/datasets/{dataset_id}/generate` | `require_token`, `default` + `generate` (10/hr) | `GenerateRequest`: `excluded_columns: string[]` (no profile data) | `GenerateResponse` (`200`): `state="complete"`, `result` (`GenResult`), `validation` (`ValidationReport`). Runs 1 check-repair if ERROR check fails. | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `DATASET_EXPIRED` (410), `TARGET_NOT_FOUND` (422), `TARGET_SINGLE_VALUE` (422), `LLM_RATE_LIMITED` (429), `LLM_TIMEOUT` (504), `LLM_UNAVAILABLE` (503), `LLM_INVALID_OUTPUT` (502) |
| `GET /api/datasets/{dataset_id}/usage` | `require_token`, `default` (120/min) | Path `dataset_id` | `UsageResponse` (`200`): `attempts: GenerationAttempt[]`, `total_attempts`, `total_input_tokens`, `total_output_tokens` | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `DATASET_EXPIRED` (410) |
| `POST /api/datasets/{dataset_id}/execute` | `require_token`, `default` + `execute` (30/hr) | No request body | `ExecuteResponse` (`200`): `run` (`RunResult`). Note: pipeline crash/timeout returns `200` with `succeeded=false`. | `UNAUTHORIZED` (401), `RATE_LIMITED` (429), `EXECUTION_DISABLED` (403), `EXECUTION_UNAVAILABLE` (503), `DATASET_EXPIRED` (410), `PIPELINE_NOT_FOUND` (409), `VALIDATION_FAILED` (422), `EXECUTION_IN_PROGRESS` (409) |

#### Table 4.2: Complete Error Codes Matrix (`backend/app/errors.py`)

Every non-2xx API response uses the uniform envelope `{"error": {"code": str, "message": str, "retryable": bool, "details": dict}}`.

| `ErrorCode` | HTTP Status | `retryable` | Trigger / Meaning |
|---|---|---|---|
| `FILE_TOO_LARGE` | 413 | `false` | Streamed CSV exceeds `MAX_FILE_MB` (50 MB). |
| `DATASET_TOO_LARGE_IN_MEMORY` | 413 | `false` | Parsed DataFrame exceeds `MAX_MEMORY_MB` (500 MB `deep=True`). |
| `UNPARSEABLE_CSV` | 422 | `false` | Invalid UTF-8 or pandas C-engine `ParserError`. |
| `EMPTY_DATASET` | 422 | `false` | Zero bytes or zero columns. |
| `HEADER_ONLY` | 422 | `false` | Header row present with zero data rows. |
| `SINGLE_COLUMN` | 422 | `false` | Only 1 column present (no features + target). |
| `TOO_MANY_COLUMNS` | 422 | `false` | Column count $> 1,000$ (`MAX_COLS`). |
| `DUPLICATE_COLUMNS` | 422 | `false` | Duplicate names in raw CSV header row. |
| `TARGET_NOT_FOUND` | 422 | `false` | Target or excluded column absent from dataset. |
| `TARGET_ALL_NULL` | 422 | `false` | Target column contains zero non-null values. |
| `TARGET_SINGLE_VALUE` | 422 | `false` | Target has $<2$ unique non-null values, or user tried to exclude target. |
| `TARGET_TYPE_UNSUPPORTED` | 422 | `false` | Target classified as `TEXT`/`DATETIME`/`UNKNOWN`, or incoherent `problem_type_override`. |
| `DATASET_EXPIRED` | 410 | `false` | Unknown UUID, expired TTL, or not yet profiled (for `/generate` & `/distributions`). |
| `LLM_UNAVAILABLE` | 503 | `true` | Missing `GOOGLE_API_KEY`, Gemini 5xx (non-504), or non-429 4xx rejection. |
| `LLM_RATE_LIMITED` | 429 | `true` | All configured Gemini keys returned 429, or concurrent generation already in flight. |
| `LLM_TIMEOUT` | 504 | `true` | Gemini `ServerError(504)` or `httpx.TimeoutException`. |
| `LLM_INVALID_OUTPUT` | 502 | `true` | Empty text or Pydantic/JSON validation failed after `MAX_ATTEMPTS = 2`. |
| `VALIDATION_FAILED` | 422 | `false` | Raised only by `/execute` when safety check or `preflight()` fails. |
| `EXECUTION_DISABLED` | 403 | `false` | `ENABLE_LOCAL_EXECUTION` is `false`. |
| `EXECUTION_UNAVAILABLE` | 503 | `false` | Missing `.venv-runner` interpreter, Docker CLI, daemon, or `autonexus-runner` image. |
| `PIPELINE_NOT_FOUND` | 409 | `false` | No stored pipeline exists for the current profile. |
| `EXECUTION_IN_PROGRESS` | 409 | `false` | Concurrent `/execute` already running for this `dataset_id`. |
| `UNAUTHORIZED` | 401 | `false` | Missing or invalid bearer token when `API_TOKENS` is configured. |
| `RATE_LIMITED` | 429 | `true` | Per-client sliding window exceeded (`details.retry_after_s` populated). |

---

### 4.2 Design Level Diagrams

#### 4.2.1 Use Case Diagram

```mermaid
flowchart LR
    User(["Data Practitioner\n(Browser User)"])
    Op(["System Operator\n(Self-Hoster)"])

    subgraph AutoNexus["AutoNexus System"]
        UC1["UC1: Authenticate via Bearer Token\n(Hosted Mode)"]
        UC2["UC2: Upload & Validate CSV Dataset"]
        UC3["UC3: Select Target Column"]
        UC4["UC4: Inspect Profile & Distributions"]
        UC5["UC5: Override Ambiguous Discrete Task\n& Exclude Features"]
        UC6["UC6: Synthesize ML Strategy & Code"]
        UC7["UC7: Inspect Static Validation Report\n& Copy/Download Script"]
        UC8["UC8: Run Pipeline on 500-Row Sample\n(Optional MVP-1.5)"]
        UC9["UC9: Configure Env, Tokens & Sandbox\n(Compose / Docker)"]
    end

    User --> UC1
    User --> UC2
    User --> UC3
    User --> UC4
    User --> UC5
    User --> UC6
    User --> UC7
    User --> UC8
    Op --> UC9
```

#### 4.2.2 Class Diagram (Core Domain Contracts in `models.py`)

```mermaid
classDiagram
    class ProfileCard {
        +str dataset_id
        +str filename
        +int n_rows
        +int n_columns
        +str target_column
        +ProblemType problem_type
        +float task_confidence
        +Metric primary_metric
        +list~Metric~ secondary_metrics
        +float|None class_balance_ratio
        +int duplicate_row_count
        +bool profiled_on_sample
        +int|None sample_rows
        +list~ColumnProfile~ columns
    }

    class ColumnProfile {
        +str name
        +InferredType inferred_type
        +str pandas_dtype
        +int missing_count
        +float missing_pct
        +int unique_count
        +float unique_pct
        +float|None top_value_pct
        +list~str~|None sample_values
        +float|None min
        +float|None max
        +float|None mean
        +float|None std
        +float|None median
        +float|None parse_rate
        +float|None target_association
        +AssociationMethod association_method
        +list~ColumnFlag~ flags
    }

    class GenResult {
        +ProblemType problem_type
        +str target_column
        +Metric primary_metric
        +list~DroppedColumn~ dropped_columns
        +list~PreprocessingStep~ preprocessing
        +list~CandidateModel~ candidate_models
        +str validation_strategy
        +str analysis_summary
        +list~str~ risks
        +str code
    }

    class DroppedColumn {
        +str column
        +str reason
    }

    class PreprocessingStep {
        +str step
        +list~str~ columns
        +str rationale
    }

    class CandidateModel {
        +str name
        +str library
        +str rationale
    }

    class ValidationReport {
        +bool passed
        +int error_count
        +int warning_count
        +list~ValidationCheck~ checks
    }

    class ValidationCheck {
        +str check_id
        +str title
        +ValidationSeverity severity
        +bool passed
        +str message
        +list~str~ details
    }

    class RunResult {
        +str run_id
        +str executed_at
        +int sample_rows
        +int|None exit_code
        +bool timed_out
        +int duration_ms
        +str stdout
        +str stderr
        +bool stdout_truncated
        +bool stderr_truncated
        +bool succeeded
    }

    ProfileCard "1" *-- "2..1000" ColumnProfile
    GenResult "1" *-- "0..*" DroppedColumn
    GenResult "1" *-- "0..*" PreprocessingStep
    GenResult "1" *-- "2..4" CandidateModel
    ValidationReport "1" *-- "2..13" ValidationCheck
```

#### 4.2.3 Entity-Relationship Diagram (SQLite Schema in `storage.py`)

```mermaid
erDiagram
    DATASETS ||--o{ GENERATIONS : "logs attempts for"
    DATASETS ||--o| PIPELINES : "stores active"
    DATASETS ||--o{ RUNS : "records sample runs for"
    PIPELINES ||--o{ RUNS : "executed as (pipeline_id)"

    DATASETS {
        TEXT id PK "UUIDv4"
        TEXT filename "Original CSV name"
        TEXT stored_path "UUID CSV path on disk"
        INTEGER n_rows
        INTEGER n_columns
        TEXT columns_json "JSON string array"
        TEXT state "pending | complete"
        TEXT created_at "UTC ISO-8601"
        TEXT profile_json "Serialized ProfileCard (nullable)"
        INTEGER task_overridden "0 or 1"
    }

    GENERATIONS {
        TEXT id PK "UUIDv4"
        TEXT dataset_id FK "Indexed"
        INTEGER attempt "1 or 2"
        TEXT state "success | failed"
        TEXT provider "gemini | stub | cassette"
        TEXT model "e.g. gemini-3.1-flash-lite"
        TEXT profile_json "Full ProfileCard snapshot"
        TEXT result_json "Serialized GenResult (nullable)"
        INTEGER input_tokens
        INTEGER output_tokens
        INTEGER latency_ms
        TEXT error_code
        TEXT error_message
        TEXT created_at
    }

    PIPELINES {
        TEXT dataset_id PK "One active pipeline per dataset"
        TEXT pipeline_id "UUIDv4 tying runs to version"
        TEXT result_json "Serialized GenResult"
        TEXT excluded_json "JSON string array"
        TEXT created_at
    }

    RUNS {
        TEXT id PK "UUIDv4 (run_id)"
        TEXT dataset_id FK "Indexed"
        TEXT pipeline_id "Matches active pipeline_id"
        TEXT run_json "Serialized RunResult"
        TEXT created_at
    }
```

#### 4.2.4 Sequence Diagram (End-to-End Request Lifecycle)

```mermaid
sequenceDiagram
    actor U as User
    participant FE as React SPA (App.tsx)
    participant API as FastAPI (datasets.py)
    participant PR as Profiler & Distributions
    participant DB as SQLite WAL
    participant LLM as GeminiProvider
    participant VAL as Validator (13 Checks)
    participant SB as Sandbox (Optional)

    U->>FE: Drop CSV file
    FE->>API: POST /api/datasets (multipart)
    API->>API: Stream cap (50MB), header dup check, C-engine parse
    API->>DB: INSERT INTO datasets (state="pending")
    API-->>FE: 201 DatasetUploadResponse (dataset_id, columns)

    U->>FE: Select target_column & confirm
    FE->>API: POST /api/datasets/{id}/profile
    API->>PR: profiler.profile(frame, target_column)
    PR-->>API: ProfileCard
    API->>DB: UPDATE datasets SET profile_json, state="complete" (delete old pipelines/runs)
    API-->>FE: 200 ProfileResponse
    FE->>API: GET /api/datasets/{id}/distributions
    API->>PR: distributions.distributions(frame, profile)
    API-->>FE: 200 DistributionsResponse

    U->>FE: Optionally exclude columns & click Generate
    FE->>API: POST /api/datasets/{id}/generate {excluded_columns}
    API->>DB: Load stored ProfileCard (ignore client facts)
    API->>LLM: generate(ProfileCard, excluded_columns)
    LLM->>LLM: Call Gemini response_schema=GenResult (retry once if schema invalid)
    LLM->>DB: INSERT INTO generations (tokens, latency, status)
    API->>VAL: validate(GenResult, ProfileCard, excluded_columns)
    alt Any ERROR check failed
        API->>LLM: Repair round (CHECK_REPAIR_ROUNDS=1) with failed check titles/reasons
        LLM->>DB: INSERT INTO generations (attempt log)
        API->>VAL: Re-validate repaired GenResult (keep fewer errors)
    end
    API->>DB: INSERT OR REPLACE INTO pipelines
    API-->>FE: 200 GenerateResponse (GenResult + ValidationReport)

    opt ENABLE_LOCAL_EXECUTION=true & User clicks Run
        FE->>API: POST /api/datasets/{id}/execute (empty body)
        API->>SB: preflight() + 500-row stratified sample + run in subprocess/Docker
        SB-->>API: ProcessOutcome -> RunResult
        API->>DB: INSERT INTO runs
        API-->>FE: 200 ExecuteResponse (verbatim stdout/stderr)
    end
```

#### 4.2.5 Data Flow Diagram (Privacy & Data Boundary)

```mermaid
flowchart LR
    RawCSV["Raw Uploaded CSV\n(Up to 50 MB / 500 MB RAM)"] -->|"Local Server Only"| Ingest["Ingest & C-Engine Parse"]
    Ingest -->|"Full DataFrame"| Profiler["Deterministic Profiler"]
    Ingest -->|"Full DataFrame"| DistCalc["Distributions Calculator"]
    Profiler -->|"Derived Stats + <=5 Truncated Labels\n(Max 200 Columns)"| Prompt["Prompt Serializer\n(prompts.py)"]
    DistCalc -->|"20-Bin Counts / Top-12 Levels\n(Blocked from Prompt)"| Browser["User Browser UI"]
    Prompt -->|"No Raw Rows"| Gemini["External Gemini API"]
    Gemini -->|"GenResult (Strategy + Code)"| Validator["Static AST Validator"]
    Validator -->|"Report + Code"| Browser
    RawCSV -->|"Optional: <=500 Sample Rows Only"| Sandbox["Isolated Runner\n(No API Secrets, --network none)"]
```

#### 4.2.6 Component Diagram

```mermaid
flowchart TD
    subgraph Frontend["Frontend SPA (frontend/src/)"]
        FApp["App.tsx + state.ts + routes.ts"]
        FApi["api.ts + types.ts"]
        FScreens["6 Screens: Landing, Upload, Target, Profile, Strategy, Code"]
        FComps["Components: WorkflowShell, ActivityDialog, Dropzone, ColumnTable,\nDistributionChart, MetricPanel, ValidationChecklist, CodeBlock, ExecutionPanel"]
        FApp --> FApi
        FApp --> FScreens
        FScreens --> FComps
    end

    subgraph Backend["Backend API (backend/app/)"]
        BMain["main.py + config.py + security.py"]
        BRoutes["api/health.py + api/datasets.py"]
        BData["ingest.py + dtypes.py + profiler.py + leakage.py + metrics.py + distributions.py"]
        BSynth["prompts.py + llm.py + validation.py"]
        BExec["execution.py (LocalSubprocessSandbox / DockerSandbox)"]
        BStore["storage.py (SQLite WAL + TTL Sweeper) + errors.py + models.py + heuristics.py"]
        BMain --> BRoutes
        BRoutes --> BData
        BRoutes --> BSynth
        BRoutes --> BExec
        BRoutes --> BStore
    end

    FApi -->|"JSON / HTTP"| BMain
```

#### 4.2.7 Frontend State Machine & Activity Flow

```mermaid
stateDiagram-v2
    [*] --> landing: App boot (unless /upload or session restore)
    landing --> upload: Start CTA
    upload --> target: UPLOAD_SUCCEEDED (stores dataset_id in sessionStorage)
    target --> profile: PROFILE_SUCCEEDED (fetches /distributions)
    profile --> profile: Task override / Exclusions changed
    profile --> target: Navigate back (Change target)
    profile --> strategy: GENERATE_SUCCEEDED (failed generate keeps profile)
    strategy --> profile: Navigate back
    strategy --> code: View pipeline
    code --> code: EXECUTE_SUCCEEDED (RunResult stored, optional)
    code --> strategy: Navigate back
    code --> upload: RESET / Start over (clears sessionStorage)
```

---

### 4.3 User Interface Diagrams & Component Hierarchy

AutoNexus uses a dark-mode precision interface (`#000000` background, `#1c1c1e` cards, `#0a84ff` accent, `Hanken Grotesk`/system sans for prose, monospace `tabular-nums` for data values and code) configured via Tailwind CSS v4 `@theme` tokens in `frontend/src/index.css`.

#### Table 4.3: Frontend Screens, Routes, and Components

| Screen / Route | Title (`routes.ts`) | Core Component (`screens/`) | Key Child Components & User Interactions |
|---|---|---|---|
| **Landing (`/`)** | `AutoNexus` | `LandingScreen.tsx` | Animated `PipelinePreview` console card, 3 feature highlights, `"Analyze a dataset"` CTA (`onStart` -> `/upload`). |
| **Stage 1 (`/upload`)** | `Upload data - AutoNexus` | `UploadScreen.tsx` | `Dropzone` (`react-dropzone`, `.csv`, max 50 MB / 1,000 cols, indeterminate progress bar during upload) + `"Data requirements"` & `"Where your data goes"` privacy panel. |
| **Stage 2 (`/target`)** | `Choose target - AutoNexus` | `TargetScreen.tsx` | Dataset fact bar (`n_rows`, `n_columns`, `filename`), searchable `ColumnTable` (search input activates when $>12$ columns), `ColumnRow` radio selection, `"Confirm target"` button. |
| **Stage 3 (`/profile`)** | `Data profile - AutoNexus` | `ProfileScreen.tsx` | 4 `StatTile` cards (rows, cols, duplicates, avg missing); sample banner if `profiled_on_sample`; `TaskConfidenceToggle` + `"Treat as regression"` override button when `task_confidence < 0.85`; `ClassBalanceChart`; `QualityInsights` chips + `SystemWarnings` list; `MetricPanel` (solid blue emphasis); `"Feature scope"` exclusion checkboxes; full `Columns` table with expandable `MiniDistribution` / `DistributionDetail` SVG charts + exact value tables. |
| **Stage 4 (`/strategy`)** | `ML strategy - AutoNexus` | `StrategyScreen.tsx` | 3-fact header (`problem_type`, `target_column`, `primary_metric`); `analysis_summary` card; numbered `PreprocessingStep` timeline; `DroppedColumnsTable`; `Validation strategy` card; 2–4 `CandidateModelCard` items (`"In code"` badge on rank 0, zero score fields); `Risks` list; `"View pipeline"` CTA. |
| **Stage 5 (`/pipeline`)** | `Pipeline code - AutoNexus` | `CodeScreen.tsx` | `UnexecutedNotice` warning banner (replaced by `ExecutedNotice` after a sample run); optional `ExecutionPanel` (visible only when `/health` returns `execution_enabled=true`); `Generation record` usage card (`total_attempts`, tokens, provider latency); `ValidationChecklist` + expandable `ValidationCheckRow` details (rendered **before** code); `CodeBlock` (`shiki/core` Python highlighting, Copy & Download `pipeline.py` buttons); `"Start over"` reset. |
| **Persistent Shell & Overlays** | All Stages 1–5 | `WorkflowShell.tsx`, `ActivityDialog.tsx`, `ErrorPanel.tsx`, `AccessTokenPanel.tsx` | Collapsible left stage rail (`localStorage` persisted, horizontal bar `<840px`), live elapsed-second request dialog with 650ms handoff transition, conditional `RetryButton` when `detail.retryable === true`, password-masked bearer token prompt when `auth_required`. |


---

## CHAPTER 5 – IMPLEMENTATION AND EXPERIMENTAL RESULTS

### 5.1 Experimental Setup

#### Development Environment & Software Requirements
- **Operating Systems Verified (`README.md`, `docs/development.md`):** macOS, Linux (`ubuntu-latest` in GitHub Actions CI), and Windows 11.
- **Backend Runtime:** Python `>=3.12` (`backend/pyproject.toml`; verified on Python 3.13 in Docker/CI and Python 3.14.2 in README notes).
- **API Dependencies (`backend/pyproject.toml`):** `fastapi>=0.115`, `uvicorn[standard]>=0.32`, `pydantic>=2.9`, `pydantic-settings>=2.6`, `python-multipart>=0.0.12`, `pandas>=2.2,<3`, `numpy>=2.1`, `google-genai>=1.0`, `httpx>=0.27`. Dev extras: `pytest>=8.3`, `pytest-asyncio>=0.24`, `ruff>=0.7`.
- **Isolated Runner Environment (`backend/runner-requirements.txt`):** Separate `.venv-runner` or `autonexus-runner:latest` container containing `pandas>=2.2,<3`, `numpy>=2.1`, `scikit-learn>=1.5`.
- **Frontend Runtime & Tooling:** Node.js `>=18` (Node 21/22 verified in README/CI), `npm` (`package-lock.json`), React 18.3.1, Vite 5.4.10, TypeScript 5.6.3, Tailwind CSS 4.0.0, `react-dropzone`, `shiki`, `framer-motion`, `lucide-react`, Vitest 2.1.9 + `@testing-library/react` + `jsdom`.

#### Hardware Requirements
- **Not explicitly specified as a fixed hardware manifest in the project files.** Based on `backend/app/heuristics.py` (`MAX_MEMORY_MB = 500`, peak profiling memory ~2.5× resident frame $\approx 1.25\text{ GB}$) and `EXECUTION_DOCKER_MEMORY_MB = 1024`, a development or single-node host requires sufficient RAM to accommodate the OS, browser/Node toolchain, API worker (~1.25 GB peak on max-size CSVs), and optional runner container (~1 GB). Exact benchmarked hardware specs of the student team's machine(s) **require confirmation from the project team**.

#### Runtime Execution Setup (Local vs. Containerized)
1. **Local Two-Terminal Development:**
   - Backend: `cd backend && .venv/bin/python -m uvicorn app.main:app --reload --port 8000` (`.venv\Scripts\python` on Windows).
   - Frontend: `cd frontend && npm run dev` (served at `http://localhost:5173`; must use `localhost` rather than `127.0.0.1` to match default `CORS_ORIGINS`).
   - Optional Local Runner: `python3 -m venv .venv-runner && .venv-runner/bin/python -m pip install -r runner-requirements.txt`, with `ENABLE_LOCAL_EXECUTION=true` in `backend/.env`.
2. **Docker Compose Production Stack:**
   - `cp backend/.env.example backend/.env` (populate `GOOGLE_API_KEY`, and `API_TOKENS` if `DEPLOYMENT_ENV=hosted`), then `docker compose up --build -d` (accessible at `http://localhost:8080`).

#### Table 5.1: Environment Variables (`backend/.env.example` & `frontend/.env.example`)

*(Variable names, defaults, and purposes only; no secret values are stored or exposed.)*

| Variable | Default (`config.py` / `.env.example`) | Purpose & Operational Notes |
|---|---|---|
| `GOOGLE_API_KEY` | `""` | Primary Google Gemini API key (required only for `POST /generate`). |
| `GOOGLE_API_KEY1`..`3` | `""` | Optional extra keys; round-robin load-sharing and HTTP 429 failover. |
| `LLM_MODEL` | `gemini-3.1-flash-lite` | Pinned Gemini model ID (floating aliases discouraged to preserve cassette/prompt stability). |
| `LLM_TIMEOUT_S` | `60` | Provider HTTP timeout in seconds (sent in ms; Gemini enforces ~10s floor). |
| `DEPLOYMENT_ENV` | `local` | `local \| hosted`. Hosted mode refuses boot without `API_TOKENS` and forbids `subprocess` execution. |
| `ENABLE_LOCAL_EXECUTION` | `false` | Enables `POST /datasets/{id}/execute` and UI `Run on sample` button. |
| `EXECUTION_BACKEND` | `subprocess` | `subprocess \| docker`. Outside `local`, only `docker` is permitted by `config.py`. |
| `EXECUTION_DOCKER_IMAGE` | `autonexus-runner:latest` | Docker image used by `DockerSandbox`. |
| `EXECUTION_TIMEOUT_S` | `60` | Wall-clock timeout per execution before process-group / container kill. |
| `EXECUTION_SAMPLE_ROWS` | `500` | Maximum sample rows written to `data.csv` for execution. |
| `RUNNER_PYTHON` | `.venv-runner/bin/python` | Path to runner Python interpreter (POSIX path auto-mapped to `Scripts\python.exe` on Windows). |
| `UPLOAD_DIR` | `./data/uploads` | Directory for UUID-named CSV files (`/app/data/uploads` in Compose). |
| `DB_PATH` | `./data/app.db` | SQLite database file path (`/app/data/app.db` in Compose). |
| `DATASET_TTL_HOURS` | `24` | Retention window before hourly `sweep_expired()` / `sweep_orphan_files()` deletion. |
| `MAX_FILE_MB` | `50` | Declared upload cap in `config.py` *(note: `ingest.py` reads `heuristics.MAX_FILE_MB = 50` directly)*. |
| `MAX_COLS` | `1000` | Declared column cap in `config.py` *(note: `ingest.py` reads `heuristics.MAX_COLS = 1000` directly)*. |
| `CORS_ORIGINS` | `http://localhost:5173` | Comma-separated allowed browser origins (`http://localhost:8080` in `docker-compose.yml`). |
| `API_TOKENS` | `""` | Comma-separated bearer tokens; empty disables auth (permitted only in `local`). |
| `RATE_LIMIT_GENERATIONS_PER_HOUR` | `10` | Per-client hourly limit for `POST /generate`. |
| `RATE_LIMIT_UPLOADS_PER_HOUR` | `30` | Per-client hourly limit for `POST /datasets`. |
| `RATE_LIMIT_EXECUTIONS_PER_HOUR` | `30` | Per-client hourly limit for `POST /execute`. |
| `RATE_LIMIT_REQUESTS_PER_MINUTE` | `120` | Per-client per-minute limit across all `/datasets` routes. |
| `VITE_API_BASE` | `http://localhost:8000/api` | Frontend build/dev API base URL (`/api` in `frontend/Dockerfile`). |

---

### 5.2 Experimental Analysis

#### 5.2.1 Data

##### Data Sources & Test Fixture Corpus
AutoNexus operates on user-uploaded tabular CSVs and includes a comprehensive deterministic fixture corpus in `backend/tests/fixtures/` (Table 5.3) plus three public datasets evaluated in Stage 7 (`titanic.csv`, `penguins.csv`, `taxis.csv` from `seaborn-data`).

| Fixture Category | Files in `backend/tests/fixtures/` | Edge Case / Condition Tested |
|---|---|---|
| **Ingest Validation** | `empty.csv`, `header_only.csv`, `single_column.csv`, `duplicate_columns.csv`, `ragged_rows.csv`, `messy_headers.csv`, `good_small.csv`, `wide_1000_columns.csv`, `wide_1001_columns.csv` | Zero-byte rejection, 0 data rows, 1-column rejection, pre-pandas duplicate header check, C-engine parser error, max column boundary (1,000 accepted vs 1,001 rejected). |
| **Profiler Behavior** | `profiler/all_null_column.csv`, `balanced.csv`, `constant_column.csv`, `datetime_three_formats.csv`, `high_cardinality_categorical.csv`, `id_column.csv`, `leaking_feature.csv`, `mild_imbalance_2to1.csv`, `mixed_types.csv`, `null_target.csv`, `numeric_as_string.csv`, `quasi_constant_995.csv`, `severe_imbalance_50to1.csv`, `single_class_target.csv`, `skewed_regression.csv`, `unicode_and_padded_headers.csv` | 7-rung dtype ladder, mixed datetime parsing (`format="mixed"`), currency/separator coercion (`NUMERIC_AS_STRING`), 99.5% quasi-constant vs target immunity, 2:1 (F1) vs 50:1 (PR-AUC) metric selection, purity leakage detection, Unicode headers. |
| **LLM Cassettes** | `tests/cassettes/9c1c3e84d37ef609.json`, `af30b2daec62dd20.json`, `c659d5767b1c623a.json` | Offline replay of real Gemini responses for `leaking_feature.csv`, `skewed_regression.csv`, and `high_cardinality_categorical.csv`. |
| **Static Validator Corpus** | `tests/fixtures/validation_corpus.py` | Baseline clean `GenResult` + single-defect variants isolating each of the 13 validation checks. |

##### Database Structure (`backend/app/storage.py`)

| Table Name | Primary Key | Columns & Types | Indexes & Lifecycle Rules |
|---|---|---|---|
| `datasets` | `id` (`TEXT` UUIDv4) | `id`, `filename` (`TEXT`), `stored_path` (`TEXT`), `n_rows` (`INTEGER`), `n_columns` (`INTEGER`), `columns_json` (`TEXT`), `state` (`TEXT`: `pending\|complete`), `created_at` (`TEXT` UTC), `profile_json` (`TEXT` nullable), `task_overridden` (`INTEGER` 0/1) | `idx_datasets_created_at (created_at)`. `save_profile()` updates `profile_json`, sets `state="complete"`, and deletes dependent `pipelines`/`runs`. |
| `generations` | `id` (`TEXT` UUIDv4) | `id`, `dataset_id` (`TEXT`), `attempt` (`INTEGER`), `state` (`TEXT`: `success\|failed`), `provider`, `model`, `profile_json`, `result_json` (nullable), `input_tokens` (`INTEGER`), `output_tokens` (`INTEGER`), `latency_ms` (`INTEGER`), `error_code`, `error_message`, `created_at` | `idx_generations_dataset_id (dataset_id)`. Append-only log of all provider attempts (including failed attempts and repair rounds). |
| `pipelines` | `dataset_id` (`TEXT`) | `dataset_id`, `pipeline_id` (`TEXT` UUIDv4), `result_json` (`TEXT`), `excluded_json` (`TEXT`), `created_at` (`TEXT`) | At most one active pipeline per dataset (`INSERT OR REPLACE`). Deleted on re-profile; replaced on new `/generate` (deleting old `runs`). |
| `runs` | `id` (`TEXT` UUIDv4) | `id`, `dataset_id` (`TEXT`), `pipeline_id` (`TEXT`), `run_json` (`TEXT`), `created_at` (`TEXT`) | `idx_runs_dataset_id (dataset_id)`. `get_latest_run()` filters by both `dataset_id` and active `pipeline_id`. |

*Note on Constraints & Cleanup:* `storage.connect()` enables `PRAGMA journal_mode=WAL` and `PRAGMA foreign_keys=ON` on every connection (though schema DDL omits formal `FOREIGN KEY` clauses; cascading cleanup is enforced explicitly by `sweep_expired()` deleting rows in `generations`, `pipelines`, and `runs` where `dataset_id NOT IN (SELECT id FROM datasets)` after unlinking CSV files).

##### Data Preprocessing / Cleaning & Flow
- **Profiler Cleaning (`dtypes.py`):** Numeric-string columns matching `PARSE_RATE >= 0.90` strip `[,$£€¥%\s]` via regex and coerce via `pd.to_numeric(..., errors="coerce")` for computing `effective_values` statistics and `distributions.py` histograms, without mutating the stored CSV on disk.
- **Generated Pipeline Cleaning:** Delegated to the synthesized `scikit-learn` script (e.g., `SimpleImputer`, `OneHotEncoder(handle_unknown="ignore", min_frequency=...)`, `StandardScaler`, explicit numeric coercion for `numeric_as_string` columns).

#### 5.2.2 Performance Parameters

##### Measured Parameters Available in Repository Documentation
1. **LLM Synthesis Latency & Output Size (`docs/spike-01-gemini-structured-output.md`):**
   - Initial bare-schema test (`gemini-3.6-flash`: 17.4s / 57 lines; `gemini-3.5-flash`: 23.6s / 67 lines; `gemini-flash-latest`: 23.1s / 53 lines; `gemini-3.1-flash-lite` without prompt: 3.7s / 1 line).
   - Post-prompt measurement (`prompts.py` active) on `gemini-3.1-flash-lite`:

| Fixture / Dataset | Generated Code Lines | Latency (seconds) | Static Checks Passed |
|---|---|---|---|
| `leaking_feature.csv` | 39 | 5.6 s | 12/12, 0 errors *(prior to 13th check addition)* |
| `skewed_regression.csv` | 50 | 5.3 s | 12/12, 0 errors |
| `high_cardinality_categorical.csv` | 41 | 4.6 s | 12/12, 0 errors |
| 4,000-row Telco churn dataset | 46 | Not stated in `spike-01` | 12/12, first attempt |

2. **Large-Dataset Sampling Scale (`README.md`, `docs/srs-status.md`):** Verified in `test_profiler.py` on synthetic DataFrames exceeding `200,000` rows (`SAMPLE_THRESHOLD`), confirming full-column cardinality and sampled leakage completion.
3. **Unmeasured Parameters (`docs/srs-status.md`):** Formal **load/stress testing**, **p95/p99 API throughput benchmarks**, and **end-to-end memory profiling benchmarks** are marked **Not started** (`❌`) in `docs/srs-status.md`. No synthetic latency or throughput numbers are fabricated here.

##### Suggested Performance Experiments for Final Evaluation
- Measure `/api/datasets` and `/api/datasets/{id}/profile` wall-clock latency and peak RSS memory across CSV sizes of 1 MB, 10 MB, 25 MB, and 45 MB (both numeric-dense and string-heavy frames) and row counts spanning 10k, 200k, and 500k rows.
- Measure `LocalSubprocessSandbox` vs. `DockerSandbox` cold-start overhead and execution duration on 500-row samples across classification and regression datasets.
- Measure concurrent request behavior under `RATE_LIMIT_REQUESTS_PER_MINUTE = 120` and `_single_generation` lock contention.

---

### 5.3 Working of the Project

#### 5.3.1 Procedural Workflow

1. **Application Boot:** FastAPI executes `lifespan()` (`main.py`): initializes SQLite tables/columns (`init_db()`), runs startup `sweep_expired()` and `sweep_orphan_files()`, and spawns the hourly `sweep_forever()` asyncio task. Frontend calls `GET /api/health` to discover `execution_enabled`, `execution_sample_rows`, and `auth_required`, and checks `sessionStorage` (`autonexus-dataset-id`) to restore any active session via `GET /api/datasets/{id}`.
2. **CSV Upload (`POST /api/datasets`):** User drops a CSV onto `Dropzone`. Backend reads bytes, streams to `<UPLOAD_DIR>/<uuid>.csv` in 1 MB chunks (aborting above 50 MB), checks UTF-8 header uniqueness before `pandas`, parses with `engine="c"`, checks shape ($>0$ rows, $\ge 2$ cols, $\le 1000$ cols) and memory ($\le 500\text{ MB}$), inserts `datasets` row (`state="pending"`), and navigates to `/target`.
3. **Target Selection & Profiling (`POST /api/datasets/{id}/profile`):** User selects target column. Backend re-parses the stored CSV with `engine="c"`, validates the target (exists, non-null, $\ge 2$ unique values, modelable type), classifies all columns, computes flags, leakage scores, task confidence, and primary/secondary metrics, persists `profile_json` (`state="complete"`), clears any stale pipelines/runs, and returns `ProfileCard`. Frontend simultaneously fetches `GET /api/datasets/{id}/distributions` for column histograms/level charts.
4. **Task Refinement & Feature Exclusion:** If `task_confidence < 0.85` (discrete numeric), the user may click `"Treat as regression"` (re-invoking `/profile` with `problem_type_override="regression"`). Users may also toggle feature checkboxes in `Feature scope` (`excluded_columns`).
5. **Strategy & Pipeline Synthesis (`POST /api/datasets/{id}/generate`):** Under `_single_generation(dataset_id)` lock, backend loads stored `ProfileCard`, validates exclusions, builds `SYSTEM_PROMPT` + `user_message`, calls `GeminiProvider` (rotating keys on 429, 1 schema-repair retry on invalid JSON), logs every attempt to `generations`, runs 13 static checks (`validation.validate`), performs up to 1 check-repair round if any `ERROR` check fails, saves the winning pipeline to `pipelines`, and returns `GenResult` + `ValidationReport`. Frontend fetches `/usage` and opens `/strategy`, then `/pipeline`.
6. **Optional Sample Execution (`POST /api/datasets/{id}/execute`):** When `ENABLE_LOCAL_EXECUTION=true`, user clicks `"Run on sample"`. Backend verifies `execution_enabled`, loads stored `ProfileCard` and `pipelines` row, runs `execution.preflight()` (3 safety checks + strict AST preflight), extracts a 500-row sample (`build_sample`), executes `pipeline.py` in `LocalSubprocessSandbox` or `DockerSandbox`, records `RunResult` in `runs`, and renders stdout/stderr verbatim inside `ExecutionPanel`.

```mermaid
flowchart TD
    Start(["User Opens App"]) --> Health["GET /api/health + Check sessionStorage"]
    Health --> Upload["Stage 1: POST /api/datasets\n(50MB Stream, Header Dup Check, C-Engine, 500MB RAM)"]
    Upload -->|"Valid CSV"| Target["Stage 2: Select Target Column"]
    Upload -->|"413 / 422 Error"| Err1["Show Actionable ErrorPanel"]
    Target --> Profile["Stage 3: POST /profile + GET /distributions\n(7-Rung Ladder, Leakage, Metric Bands)"]
    Profile -->|"Ambiguous Discrete?"| Override["Optional Task Override / Exclude Features"]
    Profile --> Generate["Stage 4: POST /generate\n(ProfileCard Only -> Gemini GenResult)"]
    Override --> Generate
    Generate --> Validate["Run 13 Static AST & Consistency Checks"]
    Validate -->|"ERROR Check Failed"| Repair{"Check Repair\nRound < 1?"}
    Repair -->|"Yes"| Generate
    Repair -->|"No / Keep Fewer Errors"| Display["Stage 5: Render ValidationChecklist + CodeBlock\n(Persistent UnexecutedNotice)"]
    Validate -->|"Passed (0 Errors)"| Display
    Display -->|"Optional & Enabled"| Exec["POST /execute\n(Preflight AST -> 500-Row Sample -> Sandbox)"]
    Exec --> RunOut["Replace Notice with ExecutedNotice\nRender Verbatim stdout/stderr"]
```

#### 5.3.2 Algorithmic Approaches Used

##### 1. Streaming Ingest & Pre-Parse Duplicate Header Check (`ingest.py`)
- **Algorithm:** Reads upload stream in `CHUNK_BYTES` ($1\text{ MiB}$) increments into a UUID-named file, aborting and unlinking immediately if cumulative bytes exceed `50 MiB`. Opens the written file with `csv.reader` (`utf-8-sig`) to scan only row 0 for duplicate names before `pandas` runs (preventing `col.1` mangling). Then parses via `pd.read_csv(..., engine="c")`, validates shape ($n_{\text{rows}} \ge 1$, $2 \le n_{\text{cols}} \le 1000$), and checks `df.memory_usage(deep=True).sum() <= 500 MiB`.
- **Complexity:** Time $O(B + R \cdot C)$ where $B$ is file bytes and $R, C$ are rows and columns (`memory_usage(deep=True)` walks all Python string objects in $O(\text{total string chars})$). Space $O(M_{\text{resident}}) \le 500\text{ MiB}$.

##### 2. Seven-Rung Dtype Classification Ladder (`dtypes.py`)
```text
FUNCTION classify(series, rng):
  IF all values are NaN: RETURN UNKNOWN (ALL_MISSING)
  non_null <- series.dropna()
  unique_vals <- non_null.unique()
  IF is_bool_dtype(series) OR matches_boolean_vocab(unique_vals):   # {true/false, 1/0, yes/no, y/n, t/f}
      RETURN BOOLEAN
  IF is_numeric_dtype(series):
      RETURN NUMERIC_DISCRETE IF nunique(non_null) <= 20 ELSE NUMERIC_CONTINUOUS
  sample <- random_sample_without_replacement(non_null, min(len, 1000), rng)
  IF mean(notna(to_datetime(sample, format="mixed", errors="coerce"))) >= 0.90:
      RETURN DATETIME
  coerced_sample <- to_numeric(strip_regex(sample, "[,$£€¥%\\s]"), errors="coerce")
  IF mean(notna(coerced_sample)) >= 0.90:
      coerced_full <- coerce_numeric(non_null)
      kind <- NUMERIC_DISCRETE IF nunique(coerced_full) <= 20 ELSE NUMERIC_CONTINUOUS
      RETURN (kind, flag=NUMERIC_AS_STRING, effective_values=coerced_full)
  IF len(unique_vals) / len(series) >= 0.99:
      RETURN TEXT
  RETURN CATEGORICAL
```
- **Complexity:** Boolean/numeric checks run in $O(n)$ vectorized; datetime and numeric-string parsing run in $O(\min(n, 1000))$ on the sample (and $O(n)$ full regex cleaning only when a column qualifies as `NUMERIC_AS_STRING`).

##### 3. Three-Method Target Association & Leakage Detection (`leakage.py`)
For each feature column against the target (computed on a shared 200,000-row sample when $n_{\text{rows}} > 200,000$, or full frame otherwise):
- **Numeric Feature vs. Regression Target — Spearman Rank Correlation:**
  $$\rho_s = \left| \text{corr}\left(\text{rank}(f), \text{rank}(t)\right) \right| \in [0, 1]$$
  Computed directly via `pandas` `.rank()` + `.corr()` (avoiding a `scipy` dependency).
- **Numeric Feature vs. Classification Target (or Categorical Feature vs. Regression Target) — Correlation Ratio ($\eta$):**
  $$\eta = \sqrt{\frac{\sum_{g} n_g (\bar{y}_g - \bar{y})^2}{\sum_{i} (y_i - \bar{y})^2}} \in [0, 1]$$
  Reduces algebraically to $|\text{Pearson } r|$ for 2 groups (point-biserial) while generalizing to multiclass.
- **Categorical/Boolean Feature vs. Classification Target — Normalized Level Purity (`purity`):**
  $$\text{weighted\_purity} = \frac{1}{N} \sum_{c} n_c \cdot \max_{k} P(\text{class}=k \mid \text{cat}=c), \quad \text{association} = \max\left(0, \min\left(1, \frac{\text{weighted\_purity} - \text{baseline}}{1 - \text{baseline}}\right)\right)$$
  where $\text{baseline} = \max_k P(\text{class}=k)$. Values $> 0.98$ (`LEAKAGE_R`) set `potential_leakage`.
- **Complexity:** $O(\min(n, 200000) \log \min(n, 200000))$ per column for Spearman ranking and $O(\min(n, 200000))$ for `groupby` in $\eta$ and `purity`.

##### 4. Deterministic Metric Selection (`metrics.py`)
- `REGRESSION`: primary `rmse`; secondary `["mae", "r2"]`.
- `MULTICLASS_CLASSIFICATION`: primary `f1_macro`; secondary `["accuracy"]`.
- `BINARY_CLASSIFICATION`: $r = n_{\text{majority}} / n_{\text{minority}}$; if $r \le 1.5 \rightarrow \text{accuracy}$; elif $r \le 10 \rightarrow \text{f1}$; else $\text{pr\_auc}$. Secondary always contains the two unselected band metrics plus `roc_auc`.
- **Complexity:** $O(n)$ via `value_counts()`.

##### 5. Thirteen-Check Static Validator & Fuzzy Column Checker (`validation.py`)
```text
FUNCTION validate(result, profile, excluded_columns):
  (syntax_check, tree) <- check_syntax_compile(result.code)
  IF tree is NOT None:
      Run AST checks: import_allowlist, dangerous_calls, removed_sklearn_api,
                      hallucinated_columns, target_column_referenced
  Run schema check: gen_result_self_consistency(result, profile)
  IF tree is NOT None:
      Run warnings: pipeline_or_column_transformer, random_state_set,
                    split_or_cross_validation, primary_metric_computed
  Run schema warning: declared_columns_exist(result, profile)
  IF tree is NOT None:
      Run AST warning: dropped_columns_not_referenced(tree, result, excluded_columns)
  RETURN ValidationReport(passed=(error_count == 0), ...)
```

| # | `check_id` | Severity | Rule Verified |
|---|---|---|---|
| 1 | `syntax_compile` | `error` | `compile(code, "<generated>", "exec")` and `ast.parse(code)` succeed. |
| 2 | `ast_import_allowlist` | `error` | Every `import` / `from ... import` root is in `{"pandas", "numpy", "sklearn"}`. |
| 3 | `dangerous_calls` | `error` | Rejects `eval`, `exec`, `compile`, `__import__`, `os.system`, `subprocess.*`, `socket.*`, `requests.*`, `urllib.*`. |
| 4 | `removed_sklearn_api` | `error` | Rejects `mean_squared_error(..., squared=)`, `mean_squared_log_error(..., squared=)`, `OneHotEncoder(..., sparse=)`, `base_estimator=`, `max_features="auto"`, and `plot_confusion_matrix` / `plot_roc_curve` / `plot_precision_recall_curve`. |
| 5 | `hallucinated_columns` | `error` | Extracts subscript keys & column-list assignments (`COLUMN_LIST_VARS`), subtracts known columns, `_KNOWN_NON_COLUMN_LITERALS`, and self-defined assignments (`df["new"] = ...`), and flags any remaining literal with `SequenceMatcher` ratio $\ge 0.85$ against a real column. |
| 6 | `target_column_referenced` | `error` | Target column string appears among AST string constants. |
| 7 | `gen_result_self_consistency` | `error` | `GenResult.problem_type`, `target_column`, and `primary_metric` exactly equal `ProfileCard`. |
| 8 | `pipeline_or_column_transformer` | `warning` | `Pipeline(...)` or `ColumnTransformer(...)` is called. |
| 9 | `random_state_set` | `warning` | At least one call passes `random_state=...`. |
| 10 | `split_or_cross_validation` | `warning` | Calls at least one of 12 `sklearn.model_selection` split/CV helpers (`train_test_split`, `KFold`, `StratifiedKFold`, `cross_val_score`, etc.). |
| 11 | `primary_metric_computed` | `warning` | Code contains metric function/scoring keyword matching `profile.primary_metric`. |
| 12 | `declared_columns_exist` | `warning` | All names in `dropped_columns` and `preprocessing[*].columns` exist in `ProfileCard`. |
| 13 | `dropped_columns_not_referenced` | `warning` | No column in `dropped_columns` or `excluded_columns` is read via `feature_usage_literals(tree)`. |

##### 6. Stratified-Guarantee Sample Builder & Sandbox Execution (`execution.py`)
- `build_sample(frame, profile, n_rows=500)`: For classification targets, samples up to `min(len(group), 10)` rows per class (`EXECUTION_SAMPLE_SEED = 42`), fills remaining slots up to `n_rows` randomly from remaining indices, and sorts selected indices to preserve original file row ordering.
- `preflight()`: Re-runs the 3 safety checks (`syntax_compile`, `ast_import_allowlist`, `dangerous_calls`) plus AST screening banning `open`, `globals`, `locals`, `vars`, `setattr`, `delattr`, `breakpoint`, `memoryview`, dunder attributes/strings (except `"__main__"`), OS-reaching attributes (`os`, `sys`, `subprocess`, `shutil`, `builtins`, `importlib`, `ctypes`, `socket`, `pathlib`, `system`, `popen`), URLs, and absolute path literals.

##### 7. Sliding-Window Rate Limiter (`security.py`)
- Uses a `collections.deque[float]` per `(client_key, bucket)` protected by `threading.Lock`, popping expired timestamps (`<= now - window_s`) in amortized $O(1)$ time and $O(\text{limit})$ space per active client.

#### 5.3.3 Project Deployment

AutoNexus ships a complete multi-container production stack (`docker-compose.yml`, `backend/Dockerfile`, `frontend/Dockerfile`, `frontend/nginx.conf`) plus an optional runner container (`backend/runner.Dockerfile`):

- **`web` Service (`nginx:1.27-alpine`):** Built via Node 22 (`VITE_API_BASE=/api`). Listens on `${AUTONEXUS_PORT:-8080}:80`, serves SPA static files with `try_files $uri /index.html`, enforces `client_max_body_size 55m` (allowing API's 50 MB check to return `FILE_TOO_LARGE`), adds `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY`, and `Referrer-Policy: no-referrer`, overwrites `X-Forwarded-For` with `$remote_addr`, and proxies `/api/` to `http://api:8000` with 180s timeouts and `proxy_request_buffering off`.
- **`api` Service (`python:3.13-slim`):** Runs as non-root `autonexus` (UID 10001) on port 8000 (unpublished externally), single Uvicorn worker (`--workers 1 --proxy-headers --forwarded-allow-ips *`), persisting `/app/data` (`app.db` + `uploads/`) in named volume `autonexus-data`, with `ENABLE_LOCAL_EXECUTION="false"` by default.
- **Optional `DockerSandbox` (`backend/runner.Dockerfile`):** Runs `autonexus-runner:latest` as UID `65534:65534` (`nobody`) with `--network none`, `--read-only`, `--tmpfs /tmp:rw,size=64m`, `--mount type=bind,source=...,target=/work,readonly`, `--cap-drop ALL`, `--security-opt no-new-privileges`, `--memory 1024m`, `--cpus 2`, `--pids-limit 256`, and container kill by `--name` on timeout.
- **External TLS Proxy (Hosted):** As documented in `README.md`, a TLS-terminating reverse proxy (Caddy/Traefik/cloud LB) must front port 8080 when exposed beyond localhost.

```mermaid
flowchart LR
    Client(["Browser / Client"]) -->|"HTTPS (via Host TLS Proxy)"| Nginx["web container: nginx:1.27-alpine\nPort 8080 -> 80\nStatic SPA + /api proxy"]
    Nginx -->|"HTTP (Internal Docker Network)"| Api["api container: python:3.13-slim\nUvicorn --workers 1 (UID 10001)"]
    Api --> Vol[("Named Volume: autonexus-data\n/app/data/app.db + uploads/")]
    Api -->|"HTTPS (google-genai)"| Gemini["Google Gemini API"]
    Api -.->|"Optional if EXECUTION_BACKEND=docker\n(Requires mounted docker.sock)"| Runner["autonexus-runner:latest\n--network none, --read-only, UID 65534"]
```

#### 5.3.4 System Screenshots

- **Existing Visual Assets in Repository:** Brand logos (`frontend/public/autonexus-logo.png`, `frontend/src/assets/autonexus-logo.png`, `frontend/src/assets/autonexus-logo-key.png`). **No pre-captured application UI screenshots are stored in the repository.**
- **Recommended Screenshots to Capture for the Final Report:**
  1. **Landing Screen (`/`):** Shows Hero section, animated `PipelinePreview` workspace card, and privacy boundary statement.
  2. **Upload Screen (`/upload`):** Shows `Dropzone` (50 MB / 1,000 col constraints) and `"Where your data goes"` side panel (plus optional `AccessTokenPanel` if `API_TOKENS` is enabled).
  3. **Target Selection Screen (`/target`):** Shows dataset summary bar (`Rows`, `Columns`, `File`) and searchable `ColumnTable` with a selected target column.
  4. **Data Profile Screen (`/profile`):** Shows 4 `StatTile` summaries, `ClassBalanceChart`, `MetricPanel`, `QualityInsights` + `SystemWarnings`, `Feature scope` exclusions, and the `Columns` table with an expanded `DistributionDetail` histogram/level chart.
  5. **ML Strategy Screen (`/strategy`):** Shows `Analysis summary`, numbered `PreprocessingStep` list, `DroppedColumnsTable`, `Validation strategy`, ranked `CandidateModelCard` items (`"In code"` badge), and dataset-specific `Risks`.
  6. **Pipeline & Static Validation Screen (`/pipeline`):** Shows `UnexecutedNotice`, `Generation record` token/latency card, 13-check `ValidationChecklist` (including an expanded check detail), and syntax-highlighted `CodeBlock`.
  7. **Sample Execution Output (`/pipeline` with `ENABLE_LOCAL_EXECUTION=true`):** Shows `ExecutedNotice` (`"Executed on a 500-row sample"`) and `ExecutionPanel` with verbatim `stdout` and `stderr` panes.

---

### 5.4 Testing Process

#### 5.4.1 Test Plan
Verify functional correctness, data-contract integrity, security boundaries, error-envelope consistency, offline LLM repair behavior, sandbox containment, and frontend state/rendering invariants prior to deployment.

#### 5.4.2 Features to Be Tested
- Streaming CSV ingest, duplicate header refusal, C-engine parsing, shape/memory bounds (`test_ingest.py`).
- 7-rung dtype ladder, quality flags, sampling $>200,000$ rows, task overrides, metric bands, leakage formulas (`test_profiler.py`), and off-prompt distributions (`test_distributions.py`).
- System prompt constraints, no-em-dash check, column budget truncation, and zero raw-row leakage (`test_prompts.py`).
- Gemini key rotation, 429/503/504 mapping, schema-repair & check-repair loops, cassette replay (`test_llm.py`).
- All 13 static checks against `validation_corpus.py` (`test_validation.py`).
- Pydantic ↔ TypeScript exact schema parity (`test_types_contract.py`).
- SQLite WAL, `save_profile` invalidation, `sweep_expired`, `sweep_orphan_files` (`test_storage.py`).
- Constant-time bearer auth, sliding-window rate limits, boot guards (`test_security.py`).
- Preflight AST screen, stratified sample builder, subprocess timeout/env scrub, and Docker container isolation (`test_execution.py`).
- Full HTTP API lifecycle (`test_api.py`), frontend reducer, API client, and React component rendering (`state.test.ts`, `api.test.ts`, `components.test.tsx`).

#### 5.4.3 Test Strategy & 5.4.4 Test Techniques
- **Offline Determinism:** LLM tests run zero-network via `CassetteProvider` (3 SHA-256 prompt-keyed cassettes) and `StubProvider`; frontend tests stub global `fetch` in `jsdom`.
- **Fixture-Corpus & Single-Defect Isolation:** Each profiler edge case has a dedicated CSV; each validator rule has a single-mutation entry in `validation_corpus.py` asserting both expected failure and non-interference with the remaining 12 checks.
- **Black-Box API & White-Box Unit Testing:** FastAPI `TestClient` tests cover full HTTP status/envelope contracts; `ruff` and `tsc -b` enforce static lint/type invariants.
- **CI Automation (`.github/workflows/ci.yml`):** Four jobs run on every push/PR to `main`: `backend` (`ruff` + `pytest`), `docker-sandbox` (builds `runner.Dockerfile` + runs `test_execution.py`), `deploy-smoke` (`docker compose up --build` + live curl upload/profile/distributions through `nginx`), and `frontend` (`npm test` + `npm run build`).

#### 5.4.5 Test Cases

> *Status Note: Because project files may not be modified and local `.venv`/`node_modules` binaries copied across OSes lacked execution permissions during this read-only analysis session, live test execution was not performed in this session. Actual Results and Status below are therefore marked **Pending** per reporting rules.*

| Test Case ID | Feature / Module | Test Scenario | Preconditions | Test Steps | Expected Result | Actual Result | Status |
|---|---|---|---|---|---|---|---|
| **TC-01** | Ingest (`ingest.py`) | Reject duplicate CSV column headers | `duplicate_columns.csv` (`id, id`) | `POST /api/datasets` with file | HTTP 422 `DUPLICATE_COLUMNS`, message lists offending column name; no file left on disk. | Not executed in this session | Pending |
| **TC-02** | Ingest (`ingest.py`) | Enforce 50 MB streaming upload limit | Payload $>50\text{ MB}$ | Stream upload to `POST /api/datasets` | HTTP 413 `FILE_TOO_LARGE`, partial temp file deleted. | Not executed in this session | Pending |
| **TC-03** | Profiler (`profiler.py`) | Detect post-outcome leakage & imbalanced metric | `severe_imbalance_50to1.csv` & `leaking_feature.csv` | `POST /api/datasets/{id}/profile` | `potential_leakage` flag set on association $>0.98$; 50:1 binary target selects `pr_auc`. | Not executed in this session | Pending |
| **TC-04** | Profiler (`profiler.py`) | Large-dataset sampling $>200\text{k}$ rows | DataFrame $>200,000$ rows | Call `profiler.profile()` | `profiled_on_sample=True`, `sample_rows=200000`, full-column `unique_count` preserved. | Not executed in this session | Pending |
| **TC-05** | LLM & Repair (`llm.py`) | Key rotation on 429 & check-repair loop | `GOOGLE_API_KEY` + `KEY1`, failing ERROR check on attempt 1 | Trigger `generate_validated()` | Rotates key on 429; executes 1 repair round (`CHECK_REPAIR_ROUNDS=1`), returns fewer-error result. | Not executed in this session | Pending |
| **TC-06** | Validator (`validation.py`) | Catch removed `scikit-learn` API & typo column | Code with `squared=False` or `agex` typo | Run `validation.validate()` | Fails `removed_sklearn_api` and `hallucinated_columns` (`ERROR`), leaves other checks accurate. | Not executed in this session | Pending |
| **TC-07** | Contract (`test_types_contract.py`) | Verify Python/TypeScript schema parity | `models.py` and `types.ts` | Run `test_types_contract.py` | All 25 interfaces and 8 union types match field-for-field. | Not executed in this session | Pending |
| **TC-08** | Security (`security.py`) | Enforce hosted auth & per-client rate limits | `DEPLOYMENT_ENV=hosted`, `API_TOKENS=tok1` | Request `/datasets` without token; exceed `generate` limit | Missing token -> 401 `UNAUTHORIZED`; exceeded window -> 429 `RATE_LIMITED` with `retry_after_s`. | Not executed in this session | Pending |
| **TC-09** | Execution (`execution.py`) | Block unsafe preflight & isolate Docker run | `ENABLE_LOCAL_EXECUTION=true`, `EXECUTION_BACKEND=docker` | Submit code with `open()` or `socket`; run valid pipeline | Preflight raises 422 `VALIDATION_FAILED`; valid run executes on $\le 500$ rows with `--network none`. | Not executed in this session | Pending |
| **TC-10** | Frontend (`state.test.ts`, `components.test.tsx`) | Preserve profile on LLM error & enforce honest labels | Stubbed `fetch` in Vitest `jsdom` | Simulate `GENERATE` failure; render `CodeScreen` | `profile` retained on failure; `UnexecutedNotice` shown when unexecuted; stdout never parsed as headline tile. | Not executed in this session | Pending |

#### 5.4.6 Test Results

- **Observed Directly in This Session (Static Code Inspection):** Confirmed 12 backend test files containing `244` `def test_` functions (expanding via `@pytest.mark.parametrize` over fixtures, validation corpus, and 33 contract checks) and 3 frontend Vitest files containing `27` `it(...)` test cases. Local execution of `vitest` failed with exit code 126 (`Permission denied` on copied `node_modules/.bin/vitest`), and local `.venv` execution was not run (`python3 -m pytest --collect-only` used system Python without project `.venv` dependencies).
- **Documented Repository / CI Evidence (`README.md`, `docs/srs-status.md`, `.github/workflows/ci.yml`):** Project documentation reports **362 backend tests** (`357` standard + `5` live Docker sandbox tests) passing with `ruff check app tests` clean, and **27 frontend tests** passing under Vitest alongside `tsc -b` and `vite build`, verified in GitHub Actions CI. *(Re-running the suites locally in a freshly installed `.venv` and `node_modules` is required for live sign-off in the student team's environment.)*

---

### 5.5 Results and Discussions

#### Verified End-to-End Outputs Documented in Repository (`docs/stage7-real-world-run.md`)

In Stage 7, three public real-world CSV datasets (`seaborn-data`) were processed end-to-end through upload, profiling, `/distributions`, `/generate` against live `gemini-3.1-flash-lite`, and `/execute` on a 500-row sample (`LocalSubprocessSandbox`):

| Dataset & Trap | Task & Rule-Selected Metric | Profiler Flags | Columns Dropped by LLM Strategy | Static Checks & Model Calls | Sample Execution Output (`500` rows, `exit 0`) |
|---|---|---|---|---|---|
| `titanic.csv` (891 × 15, target `survived`) | Binary classification / `F1` (balance `1.61:1`) | `alive`: `potential_leakage` (association `1.0`); `deck`: `high_missing` (77% null) | `alive`, `deck`, `class`, `embark_town` | 13/13 passed; **1** model request | CV F1 `0.732`, holdout F1 `0.795` |
| `penguins.csv` (344 × 7, target `species`) | Multiclass classification / `F1-macro` | None | None | 13/13 passed; **1** model request | CV F1-macro `0.980` (all 344 rows) |
| `taxis.csv` (6,433 × 14, target `tip`) | Regression / `RMSE` | `pickup`, `dropoff`: `id_like`; both zones: `high_cardinality` | `pickup`, `dropoff`, `total` *(semantic leak)* | Attempt 1 failed `removed_sklearn_api` (`squared=False`); **repaired** on attempt 2 -> 13/13 passed (**2** requests) | CV RMSE `1.505`, holdout RMSE `3.329` |

#### Key Observations & Discussion
1. **Statistical + Semantic Leakage Complementarity:** On `titanic.csv`, deterministic purity scored `alive` at `1.0` and flagged `potential_leakage`. On `taxis.csv`, `total` ($=\text{fare}+\text{tip}+\text{tolls}$) had a univariate rank association of only `0.499` (below `0.98`), yet the LLM inferred from domain semantics that `total` contains `tip`, dropped it, and documented the risk.
2. **Closed-Loop Self-Correction in Action:** On `taxis.csv`, Gemini initially emitted `mean_squared_error(..., squared=False)` (removed in `scikit-learn 1.6`). The `removed_sklearn_api` check caught it, fed the exact replacement (`root_mean_squared_error`) into the repair round, and the repaired script passed 13/13 checks and exited `0`.
3. **Resilience Against Transient Provider 503s:** During Stage 7 runs, Gemini returned HTTP 503 on 5 of 11 model calls; each surfaced cleanly as retryable `LLM_UNAVAILABLE` (or preserved the first-round result when 503 hit during repair).

#### Suggested Graphs & Visualizations for Final Report
- **Chart 1:** Distribution of the 362 backend tests across modules (Profiler, API, Execution, LLM, Security, Storage, Distributions, Ingest, Prompts, Validation, Errors, Types Contract).
- **Chart 2:** Comparison of Stage 0 vs. Post-Prompt latency (seconds) and generated line counts across Gemini Flash models (`docs/spike-01` data).
- **Chart 3:** Class-balance ratio bands (`<=1.5:1` Accuracy, `1.5–10:1` F1, `>10:1` PR-AUC) illustrating metric selection behavior.

---

### 5.6 Inferences Drawn

1. **Separating Measurement from Reasoning Eliminates Statistical Hallucination:** Computing `ProfileCard` deterministically in Python guarantees that every number shown on screen is reproducible from the CSV file, while keeping prompt size $O(\text{columns})$ rather than $O(\text{rows})$.
2. **Schema Ordering + Static Repair Substantially Improve LLM Code Reliability:** Enforcing strategy-before-code ordering in `GenResult` paired with targeted AST feedback (`_CHECK_REPAIR_ROUNDS = 1`) resolves stale library APIs and column typos deterministically without rewriting the core system prompt.
3. **Explicit Execution Boundaries Are Essential for Safe Agentic ML:** Keeping execution disabled by default (`MVP-1`) and isolating optional sample runs behind AST preflight, stripped environments, and `--network none` read-only Docker containers (`MVP-1.5`) prevents LLM-authored code from jeopardizing host files or API secrets.

---

### 5.7 Validation of Objectives

| Obj. ID | Objective | Implemented Feature & Module(s) | Verification Evidence |
|---|---|---|---|
| **O1** | Streaming CSV ingest & structural validation | `ingest.py` (`stream_to_disk`, `reject_duplicate_columns`, `parse_csv`, `validate_shape`, `validate_memory`) | `test_ingest.py` (11 test defs), 9 ingest CSV fixtures, CI `deploy-smoke` upload test |
| **O2** | Deterministic profiling, flags, leakage & metric rules | `dtypes.py`, `profiler.py`, `leakage.py`, `metrics.py`, `heuristics.py`, `distributions.py` | `test_profiler.py` (53 defs incl. >200k sampling), `test_distributions.py` (13 defs), 16 profiler CSV fixtures |
| **O3** | Constrained LLM synthesis with rotation & repair | `prompts.py`, `llm.py` (`GeminiProvider`, `_KeyRing`, `generate`, `generate_validated`), `models.py` (`GenResult`) | `test_prompts.py` (21 defs), `test_llm.py` (29 defs), 3 cassettes, `docs/spike-01`, `docs/stage7-real-world-run.md` |
| **O4** | Non-executing 13-check static validator | `validation.py` (7 ERROR, 6 WARNING checks) | `test_validation.py` + `validation_corpus.py`, verified on Stage 7 datasets |
| **O5** | 5-stage frontend with recovery, charts & honest UI | `frontend/src/App.tsx`, `state.ts`, `routes.ts`, `screens/`, `components/` | `state.test.ts` (9), `api.test.ts` (8), `components.test.tsx` (10), `test_types_contract.py` |
| **O6** | Optional sandboxed execution, auth, rate limits & Docker | `execution.py` (`LocalSubprocessSandbox`, `DockerSandbox`), `security.py`, `docker-compose.yml`, `nginx.conf` | `test_execution.py` (32 defs incl. Docker tests), `test_security.py` (15 defs), CI `docker-sandbox` & `deploy-smoke` |

---

## CHAPTER 6 – CONCLUSIONS AND FUTURE DIRECTIONS

### 6.1 Conclusions

AutoNexus demonstrates that automated tabular machine learning synthesis does not require sacrificing privacy, transparency, or code auditability. By enforcing the architectural rule **"Python computes facts, the LLM reasons over facts, and the LLM never sees raw rows,"** the system delivers deterministic dataset profiles, imbalance-aware evaluation metrics, explainable modelling strategies, and 13-check statically validated `scikit-learn` scripts while preventing unverified score fabrication. Through contract-first schemas (`models.py` ↔ `types.ts`), bounded self-correction (`MAX_ATTEMPTS = 2`, `CHECK_REPAIR_ROUNDS = 1`), SQLite WAL persistence with a 24-hour TTL, bearer-token access control, and an optional container-isolated sample execution backend (`DockerSandbox`), AutoNexus provides a complete, production-structured engineering platform validated against both synthetic edge-case fixtures and real-world datasets.

### 6.2 Environmental, Economic and Societal Benefits

- **Economic Benefits:** Reduces repetitive exploratory data analysis and baseline pipeline boilerplate hours for analysts and small teams; avoids expensive GPU/CPU AutoML search sweeps by generating lightweight `scikit-learn` scripts using compact metadata prompts (~2k–12k tokens) compatible with Gemini's free tier.
- **Environmental Benefits:** Eliminates unnecessary multi-hour hyperparameter grid searches and redundant multi-model training by default (`MVP-1` executes zero training), bounding optional sample runs to 500 rows, 2 CPU threads (`EXECUTION_THREAD_CAP = 2`), and 60-second wall-clock limits.
- **Societal & Privacy Benefits:** Protects sensitive user records (healthcare, financial, or personal spreadsheets) by keeping raw rows strictly on the server/local machine and sending only aggregate column metadata to the LLM; promotes reproducible, honest ML literacy by preventing misleading accuracy claims under severe class imbalance.

### 6.3 Reflections

Building AutoNexus highlighted the value of **contract-first invariants and empirical verification over assumptions**:
- Testing Gemini structured output in Stage 0 (`spike-01`) exposed both `$ref` enum description stripping and a deprecated `gemini-2.5-flash` entitlement trap before downstream layers depended on them.
- Authoring fixture CSVs prior to the profiler (`IMPLEMENTATION_PLAN.md`) caught subtle interactions between sampling and cardinality (`heuristics.md`), leading to full-column `nunique()` paired with 200k-row sampled leakage checks.
- Live testing against real datasets (`stage7-real-world-run.md`) and clean Docker builds uncovered issues no unit test had caught—specifically `mean_squared_error(..., squared=False)` removal in `scikit-learn 1.6` and `httpx` missing as an explicit runtime dependency in `pyproject.toml`.

### 6.4 Future Work

Based on `README.md`, `docs/srs-status.md`, and `docs/not-building.md`, items are categorized strictly below:

| Category | Item | Current Status & Context |
|---|---|---|
| **Implemented** | Core 5-stage synthesis workflow, 13 static checks + check repair, distribution charts, SQLite WAL + 24h TTL, `LocalSubprocessSandbox`, `DockerSandbox`, bearer auth & rate limits, Docker Compose + CI. | Complete in repository (`v0.1.0`). |
| **Partially Implemented** | **Security & Load Verification:** Static AST checks, preflight, auth, rate-limit, and container-isolation tests exist, but dependency vulnerability scanning, formal penetration testing, and performance/load testing are absent (`docs/srs-status.md`). | `Security testing` marked 🟡 Partial; `Performance / load testing` marked ❌. |
| **Proposed Future Enhancements** (`docs/srs-status.md` Backlog) | 1. **User Accounts & Per-User Dataset Ownership:** Replace shared `API_TOKENS` so authenticated users can access only their own uploaded UUID datasets.<br>2. **Shared Rate-Limit & Lock Store:** Externalize `RateLimiter` and `_IN_FLIGHT` registries (e.g., for multi-worker horizontal scaling).<br>3. **Prompt Note on Removed `scikit-learn` APIs:** Add explicit prompt guidance if `removed_sklearn_api` repair triggers frequently on regression tasks.<br>4. **Automated OpenAPI-to-TypeScript Codegen** and **Frontend Dev-Dependency Upgrade** (upgrading Vite to resolve dev-only esbuild advisory `GHSA-67mh-4wv8-2f99`). | Not yet implemented; prioritized backlog if scope expands. |
| **Explicitly Out of Scope** (`docs/not-building.md`) | Multi-target prediction, unsupervised learning, user-chosen algorithms/hyperparameters, client-supplied `ProfileCard`, in-browser code editing, chat refinement, non-CSV formats (Parquet/Excel/BigQuery), and fabricated/headline performance scores. | Deliberately excluded to preserve architectural guarantees. |

---

## CHAPTER 7 – PROJECT METRICS

### 7.1 Challenges Faced

#### Documented Challenges from Codebase (`docs/development.md`, `docs/spike-01`, `docs/stage7`, `IMPLEMENTATION_PLAN.md`)
1. **Gemini `$ref` Description Dropping & Model Availability:** `google-genai` drops `Field(description=...)` on enum fields (`problem_type`, `primary_metric`) when inlining `$ref`, requiring steering text to be placed inside `StrEnum` class docstrings. Additionally, `gemini-2.5-flash` returned 404 for new API keys despite appearing in `models.list()`.
2. **Stale LLM Knowledge vs. `scikit-learn >= 1.5`:** Gemini repeatedly generated `mean_squared_error(..., squared=False)` (removed in `scikit-learn 1.6`), solved via the 13th static check (`removed_sklearn_api`) feeding the repair loop.
3. **Engineered Features Triggering False-Positive Hallucinations:** Live generations created derived datetime columns (`df["signup_year"] = ...`), requiring `defined_column_literals()` subtraction before fuzzy typo matching.
4. **Pandas 3.0 & `pyarrow` Semantic Drift:** Preventing `pandas` 3.0 `str` dtype shifts and `pyarrow` null mismatches required pinning `pandas>=2.2,<3` and mandating `engine="c"` everywhere.
5. **Sampling vs. Cardinality Distortion:** Avoiding downward `unique_count` bias under 200k sampling required computing cardinality on the full frame and sampling only the leakage step.
6. **Frontend Subtle Traps:** Included `shiki` full-bundle bloat (solved via `shiki/core`), `react-dropzone` accessible tab-stop placement on the outer wrapper, `onClick={handler}` accidentally passing React `MouseEvent` into `JSON.stringify` (solved with runtime type guards in `api.ts`), and `asyncio.create_task` GC risk for the background sweeper.
7. **Windows / Container Build Quirks:** Missing `httpx` in non-dev container builds, `-X utf8` needed alongside `python -I` for non-ASCII Windows console printing, and `taskkill /T` / `os.killpg` process-group reaping.

*(Inferred Challenge: Balancing prompt stability against iterative refinements—because cassette filenames hash the exact prompt text, every change to `ProfileCard` or `prompts.py` invalidates recorded cassettes and consumes scarce 20/day free-tier Gemini quota.)*

### 7.2 Relevant Subjects

| B.E. CSE Subject | Concepts Applied in AutoNexus | Project Evidence |
|---|---|---|
| **Data Structures and Algorithms** | Sliding-window `deque` rate limiting, AST tree traversal (`ast.walk`), set operations, fuzzy string matching (`SequenceMatcher`), rank-based Spearman & variance-ratio statistics. | `security.py`, `validation.py`, `leakage.py` |
| **Database Management Systems** | Relational schema design, WAL concurrency (`PRAGMA journal_mode=WAL`), parameterized SQL queries, indexing (`idx_datasets_created_at`, `idx_generations_dataset_id`, `idx_runs_dataset_id`), TTL purging. | `storage.py` |
| **Operating Systems** | Process creation (`subprocess.Popen`), process groups & signal killing (`os.killpg`, `SIGKILL`, `taskkill /T`), isolated Python mode (`-I`), environment scrubbing, Linux container namespaces/cgroups (`--cap-drop ALL`, `--pids-limit`, `--memory`). | `execution.py`, `runner.Dockerfile` |
| **Computer Networks** | HTTP/1.1 REST APIs, `multipart/form-data` streaming, CORS policy enforcement, reverse proxying (`nginx` `/api`), `X-Forwarded-For` handling, bearer-token headers, `--network none` isolation. | `main.py`, `nginx.conf`, `api.ts`, `execution.py` |
| **Software Engineering** | Contract-first schema design, ADRs, WBS staged delivery, fixture-driven testing, offline cassette replay, automated CI pipelines (`GitHub Actions`), strict linting (`ruff`, `tsc`). | `IMPLEMENTATION_PLAN.md`, `docs/adr/`, `.github/workflows/ci.yml` |
| **Object-Oriented Programming** | Protocol-based polymorphism (`LLMProvider`, `Sandbox`), Pydantic `BaseModel` inheritance & validation, `StrEnum` hierarchies, custom exception hierarchy (`AppError`). | `models.py`, `llm.py`, `execution.py`, `errors.py` |
| **Artificial Intelligence & Machine Learning** | Supervised learning task taxonomy, tabular preprocessing (`ColumnTransformer`, `Pipeline`, imputation, encoding), imbalance-aware metrics (F1, PR-AUC), leakage detection, structured LLM prompting & prompt-injection defense. | `profiler.py`, `metrics.py`, `leakage.py`, `prompts.py` |
| **Web Technologies** | React 18 hooks (`useReducer`, `useEffect`), History API routing (`pushState`/`replaceState`/`popstate`), CSS design tokens (`Tailwind CSS v4`), accessible SVG data visualizations, `sessionStorage`/`localStorage`. | `frontend/src/` |

### 7.3 Interdisciplinary Knowledge Sharing

AutoNexus integrates four distinct technical disciplines:
1. **Applied Statistics & Machine Learning:** Bridges data profiling, correlation/purity theory, and class-imbalance evaluation theory [1, 2] with automated `scikit-learn` pipeline synthesis.
2. **Compiler & Static Program Analysis:** Applies Python AST parsing and symbolic call/import inspection (`ast.Module`, `ast.Subscript`, `ast.Call`) to verify safety and semantic consistency without executing untrusted code.
3. **Systems & Container Security:** Combines constant-time cryptographic digest comparison (`hmac.compare_digest`), OS process-group isolation, and Linux container cgroup/capability hardening (`DockerSandbox`).
4. **Human-Computer Interaction (HCI) & Frontend Engineering:** Operationalizes Apple HIG clarity principles (`docs/Agentic_AutoML_Apple_HIG_Design_System.md`), tabular monospace typography, reduced-motion accessibility, and non-deceptive UI framing (`UnexecutedNotice`).

### 7.4 Peer Assessment Matrix (Template)

> *Note: Individual team member names and contribution scores are not determinable from repository source files and must be filled manually by the project team and guide.*

| Criterion | Member 1: `[Name]` | Member 2: `[Name]` | Member 3: `[Name]` | Member 4: `[Name]` |
|---|---|---|---|---|
| **Role / Primary Ownership** | `[Requires confirmation]` | `[Requires confirmation]` | `[Requires confirmation]` | `[Requires confirmation]` |
| **Requirement Analysis & Design (1-5)** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| **Backend / ML / Security Coding (1-5)** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| **Frontend / UI / Integration (1-5)** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| **Testing, Deployment & Docs (1-5)** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| **Teamwork & Communication (1-5)** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |
| **Total / Average Score** | `[ ]` | `[ ]` | `[ ]` | `[ ]` |

### 7.5 Role Playing and Work Schedule

Evidence in `IMPLEMENTATION_PLAN.md` documents a staged ~99–120 hour schedule across Stages 0–7 (Section 3.3). Because `IMPLEMENTATION_PLAN.md` notes a solo-developer baseline plan while B.E. projects typically involve 2–4 students, individual role assignments and exact calendar dates **require manual completion by the project team**:

| Phase / Stage | Planned Duration (`IMPLEMENTATION_PLAN.md`) | Actual Calendar Dates | Assigned Team Member(s) | Key Output |
|---|---|---|---|---|
| Stage 0: Walking Skeleton & Spike 01 | 7 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `models.py`, `types.ts`, `docs/spike-01` |
| Stage 1: Ingest & SQLite Storage | 6 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `ingest.py`, `storage.py`, `errors.py` |
| Stage 2: Deterministic Profiler & Fixtures | 15 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `dtypes.py`, `profiler.py`, `leakage.py`, `metrics.py` |
| Stage 3: LLM Integration & Cassettes | 11 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `prompts.py`, `llm.py`, `tests/cassettes/` |
| Stage 4: 13-Check Static Validator | 7 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `validation.py`, `validation_corpus.py` |
| Stage 5: React + Tailwind Frontend | 22 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `frontend/src/` (6 screens, 24 components) |
| Stage 6: MVP-1.5 Execution Sandbox | 6 hrs | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `execution.py`, `ExecutionPanel.tsx` |
| Stage 7 & Phase 2: Hardening, Auth, Docker, CI | 10+ hrs (plus ~35h integration/contingency) | `[DD/MM - DD/MM]` | `[Team Member(s)]` | `security.py`, `distributions.py`, `DockerSandbox`, `ci.yml` |

### 7.6 Student Outcomes Description and Performance Indicators (A–K Mapping)

| Outcome (ABET a–k) | Outcome Description | Project Feature & Supporting Evidence |
|---|---|---|
| **a** | Apply knowledge of mathematics, science, and engineering | Statistical formulas in `leakage.py` (Spearman rank, correlation ratio $\eta$, normalized purity), `metrics.py` class-balance bands, and algorithmic complexity bounds. |
| **b** | Design and conduct experiments, analyze and interpret data | Stage 0 structured-output spike (`docs/spike-01`), Stage 7 evaluation on `titanic`/`penguins`/`taxis` (`docs/stage7-real-world-run.md`), 16-fixture profiler corpus. *(Formal load testing remains future work.)* |
| **c** | Design a system, component, or process to meet desired needs within realistic constraints | Constrained architecture under 20 RPD Gemini free-tier quota, 50 MB / 500 MB memory limits, privacy boundary (`ADR 0001`), and off-by-default execution (`ADR 0002`). |
| **d** | Function on multidisciplinary teams | Modular separation across backend API, ML profiling, AST analysis, frontend UX, and DevOps; peer roles template in Section 7.4/7.5. |
| **e** | Identify, formulate, and solve engineering problems | Solved duplicate-header pandas mangling (`ingest.py`), pandas 3.0 dtype drift (`pyproject.toml`), removed sklearn kwargs (`validation.py`), and sampling cardinality distortion (`heuristics.md`). |
| **f** | Understanding of professional and ethical responsibility | Strict no-raw-data-to-LLM rule, zero fabricated accuracy scores (`GenResult` lacks score field), explicit `UnexecutedNotice`, prompt-injection defenses, and honest limitation disclosure. |
| **g** | Communicate effectively | Comprehensive `README.md`, `CLAUDE.md`, `ADR 0001/0002`, human-actionable error messages (`errors.py`), and clear strategy/risk explanations in UI. |
| **h** | Understand impact of engineering solutions in global/economic/environmental/societal context | Privacy preservation for sensitive tabular datasets and compute-minimal pipeline synthesis avoiding unnecessary model-training energy waste (Section 6.2). |
| **i** | Recognition of need for, and ability to engage in life-long learning | Migrated to unified `google-genai` SDK, adapted `validation.py` to `scikit-learn >= 1.5/1.6` API deprecations, adopted Tailwind CSS v4 CSS-first `@theme` architecture. |
| **j** | Knowledge of contemporary issues | LLM hallucination mitigation, prompt injection defense, container sandbox isolation (`DockerSandbox`), and AI-assisted structured synthesis workflows. |
| **k** | Use techniques, skills, and modern engineering tools necessary for engineering practice | FastAPI, Pydantic v2, React 18, TypeScript 5.6, Vite, Vitest, Pytest, Ruff, Docker Compose, nginx, and GitHub Actions CI. |

### 7.7 Brief Analytical Assessment

- **Functionality:** Complete end-to-end implementation covering all 8 stages of `IMPLEMENTATION_PLAN.md` plus Phase 2 features (distribution charts, token auth, rate limiting, `DockerSandbox`, Compose, CI).
- **Technical Implementation & Complexity:** Demonstrates high engineering rigor—notably the Pydantic/TypeScript contract test, AST static validator with near-miss column resolution, dual-layer self-correction (schema + static check), and kernel/container-level execution containment.
- **Limitations & Honest Gaps:** As detailed below, the system intentionally restricts input to single-target supervised CSVs, stores rate limits in single-worker memory, uses shared bearer tokens rather than user accounts, and lacks load/performance test benchmarks.

---

### Consolidated Known Limitations and Code Audit Findings

1. **CSV-Only, Single-Target, Supervised Only:** No Excel, Parquet, JSON, SQL/BigQuery, multi-target prediction, or unsupervised learning (`docs/not-building.md`).
2. **Sample-Only Execution (Off by Default):** When enabled, runs see at most `500` rows (`EXECUTION_SAMPLE_ROWS`); output is verbatim stdout/stderr showing the script runs, never a full-dataset performance benchmark.
3. **Shared Bearer Tokens & Single-Worker Memory State:** `API_TOKENS` prevents unauthorized public access, but any token holder can reach a known `dataset_id` UUID (mitigated by random UUIDv4s, 24h TTL, and keeping IDs out of URLs). Rate-limit windows and `_IN_FLIGHT` locks live in process memory (`--workers 1` required).
4. **Configuration Wiring Subtlety (`config.py` vs. `heuristics.py`):** While `backend/.env.example` and `config.py` expose `MAX_FILE_MB` and `MAX_COLS`, `ingest.py` currently reads `heuristics.MAX_FILE_MB` (`50`) and `heuristics.MAX_COLS` (`1000`) directly rather than `settings.max_file_mb` / `settings.max_cols`.
5. **Univariate Statistical Leakage Ceiling:** `leakage.py` cannot detect composite/semantic leaks with low univariate correlation (e.g., `total = fare + tip + tolls`), relying on the LLM's semantic reading of column names (`docs/stage7-real-world-run.md`).
6. **AST Static Check Blind Spot (`validation.py`):** `_dotted_call_name` returns `None` for dynamic calls such as `getattr(__builtins__, "eval")(...)`; mitigated during optional execution by `execution.preflight_findings()` blocking dunder attributes/strings and `DockerSandbox` isolation.
7. **Dev-Only Frontend Dependency Advisory:** `README.md` documents an open moderate `npm audit` advisory on Vite 5's bundled `esbuild` (`GHSA-67mh-4wv8-2f99`), affecting `npm run dev` only and not the production `nginx` build.
8. **Missing Project License & Standalone Formal SRS PDF:** No `LICENSE` file is committed (`README.md`: all-rights-reserved by default), and no standalone external SRS PDF exists (`docs/srs-status.md`).

---

## References (IEEE Format)

### Academic & Peer-Reviewed Literature (Externally Verified)

[1] S. Kaufman, S. Rosset, C. Perlich, and O. Stitelman, "Leakage in Data Mining: Formulation, Detection, and Avoidance," *ACM Transactions on Knowledge Discovery from Data (TKDD)*, vol. 6, no. 4, Art. 15, pp. 1–21, Dec. 2012, doi: 10.1145/2382577.2382579.

[2] T. Saito and M. Rehmsmeier, "The Precision-Recall Plot Is More Informative than the ROC Plot When Evaluating Binary Classifiers on Imbalanced Datasets," *PLOS ONE*, vol. 10, no. 3, p. e0118432, Mar. 2015, doi: 10.1371/journal.pone.0118432.

[3] M. Feurer, A. Klein, K. Eggensperger, J. T. Springenberg, M. Blum, and F. Hutter, "Efficient and Robust Automated Machine Learning," in *Proceedings of the 28th International Conference on Neural Information Processing Systems (NeurIPS)*, Montreal, Canada, 2015, pp. 2962–2970.

[4] R. S. Olson, N. Bartley, R. J. Urbanowicz, and J. H. Moore, "Evaluation of a Tree-based Pipeline Optimization Tool for Automating Data Science," in *Proceedings of the Genetic and Evolutionary Computation Conference (GECCO)*, Denver, CO, USA, 2016, pp. 485–492, doi: 10.1145/2908812.2908918.

[5] N. Erickson, J. W. Mueller, A. Shirkov, H. Zhang, P. Larroy, M. Li, and A. Smola, "AutoGluon-Tabular: Robust and Accurate AutoML for Structured Data," *arXiv preprint arXiv:2003.06505*, 2020. [Online]. Available: https://arxiv.org/abs/2003.06505

[6] F. Pedregosa *et al.*, "Scikit-learn: Machine Learning in Python," *Journal of Machine Learning Research (JMLR)*, vol. 12, pp. 2825–2830, 2011.

[7] W. McKinney, "Data Structures for Statistical Computing in Python," in *Proceedings of the 9th Python in Science Conference (SciPy)*, Austin, TX, USA, 2010, pp. 56–61, doi: 10.25080/Majora-92bf1922-00a.

### Official Technical Documentation & Standards (Externally Verified)

[8] Google AI for Developers, "Gemini API & Google GenAI Python SDK (`google-genai`) Documentation." [Online]. Available: https://ai.google.dev/

[9] S. Ramírez, "FastAPI Documentation." [Online]. Available: https://fastapi.tiangolo.com/

[10] Pydantic Services Inc., "Pydantic v2 Documentation." [Online]. Available: https://docs.pydantic.dev/

[11] SQLite Consortium, "Write-Ahead Logging (WAL Mode)." [Online]. Available: https://sqlite.org/wal.html

[12] Meta Open Source, "React 18 Documentation," [Online]. Available: https://react.dev/; and Vite, "Next Generation Frontend Tooling," [Online]. Available: https://vite.dev/

[13] Apple Inc., "Human Interface Guidelines," cited in `docs/Agentic_AutoML_Apple_HIG_Design_System.md`. [Online]. Available: https://developer.apple.com/design/human-interface-guidelines/

[14] Docker Inc., "Docker Engine & Compose Documentation." [Online]. Available: https://docs.docker.com/

### Internal Project Repository Sources (Derived Directly from Codebase)

- `README.md`, `CLAUDE.md`, `IMPLEMENTATION_PLAN.md`
- `docs/adr/0001-llm-reasons-over-computed-facts.md`, `docs/adr/0002-execution-boundary.md`
- `docs/spike-01-gemini-structured-output.md`, `docs/stage7-real-world-run.md`
- `docs/not-building.md`, `docs/srs-status.md`, `docs/development.md`, `docs/what-is-autonexus.md`
- `backend/app/*`, `backend/tests/*`, `frontend/src/*`, `docker-compose.yml`, `.github/workflows/ci.yml`
