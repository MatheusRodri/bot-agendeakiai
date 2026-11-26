# AgendeAkiAI — beauty service discovery and booking agent

[🇧🇷 Português](README.md) | 🇺🇸 English

> Proof of concept of an agent that understands a natural-language request ("I want to get ready for a wedding downtown, up to R$ 150"), finds matching options, looks up the business rules and **only books with the customer's explicit authorization**.

> The agent talks to customers in Brazilian Portuguese, so the commands and sample messages below are kept in Portuguese.

---

## Table of contents

1. [Goal](#1-goal)
2. [Requirements](#2-requirements)
3. [Technologies and libraries](#3-technologies-and-libraries)
4. [Architecture overview](#4-architecture-overview)
5. [Folder and file structure](#5-folder-and-file-structure)
6. [How each file works](#6-how-each-file-works)
7. [How to run](#7-how-to-run)
8. [Further documentation](#8-further-documentation)
9. [Team](#9-team)

---

## 1. Goal

Today, someone looking for a beauty service for a specific occasion has to manually combine **occasion, style, budget, location and availability**, going through several filters, comparing results and starting over when a combination does not exist.

**AgendeAkiAI** solves this with an agent that:

- takes a **free-text** request;
- extracts filters (service, style, neighborhood, budget) and queries the options catalog;
- looks up the **business rules** (cancellation, rescheduling, etc.) in versioned Markdown documents (lexical RAG);
- takes the customer's history and preferences into account, but lets the **current request take precedence**;
- presents up to three options and **pauses for human approval** before any write;
- records the booking **idempotently**, at most once per run;
- always answers with a **Pydantic contract** (`resultado`, `fontes`, `suficiente`).

Core principle: **the language model never decides an action**. Every branch in the flow, every price, time slot and write is a rule in code; the model (Gemini, optional) only writes text and suggests services from a closed catalog, and everything it produces is validated.

> The salons, prices, time slots and customers in the default mode are **simulated**. The default mode runs fully locally and never calls a model API.

---

## 2. Requirements

### 2.1 Functional requirements (FR)

| ID | Requirement | Where it is met |
|---|---|---|
| FR01 | Accept a free-text request with the customer and conversation identifiers, rejecting empty or extra fields | `contratos.py`, `validar_entrada` node |
| FR02 | Extract the filters from the request (service, style, neighborhood and budget) and ask only for the filter that blocks the search | `grafo.py` |
| FR03 | Look up the customer's history and preferences; if the customer does not exist, continue without personalization | `tools.py`, `memoria.py`, `consultar_contexto` node |
| FR04 | Let the current request take precedence over history and memory, telling the customer about it | `grafo.py` |
| FR05 | Search for matching options and present up to three, with service, professional, salon, time and price | `tools.py`, `agendeaki_api.py`, `consultar_fontes` node |
| FR06 | Answer business-rule questions (cancellation, rescheduling, exceptions) citing the source, never using revoked rules | `recuperacao.py`, `dados/corpus/` |
| FR07 | Decline without making things up, and refer to human operations, topics with no approved rule (lateness, no-shows, allergies, reminders) and out-of-scope requests | `grafo.py`, `conversa.py` |
| FR08 | Pause for human approval before any write, allowing approve, reject or switch to another option already returned; the approval expires after 15 minutes | `preparar_aprovacao` and `aprovar_agendamento` nodes |
| FR09 | Record the booking with an idempotency key and at most one write per run | `controles.py` (control 2), `registrar_agendamento` node |
| FR10 | Resume a paused conversation in another process, by conversation id | `SqliteSaver` in `grafo.py` |
| FR11 | In chat mode, find the nearest salon, recommend catalog services, offer day and time and book in batch **only after the customer explicitly asks** | `conversa.py`, `controles.py` (controls 3b and 5) |
| FR12 | Remember only explicitly stated preferences ("prefiro" / "I prefer", "gosto" / "I like") and short episodes | `memoria.py` |
| FR13 | Delete, on command, all local data for a customer (memory, checkpoints, logs and traces) | `esquecer.py` |
| FR14 | Integrate with the real AgendeAki backend (login, nearby salons, services, time slots and batch creation) | `agendeaki_api.py` |
| FR15 | Always answer using the structured contract (`resultado`, `fontes`, `suficiente`) | `contratos.py` |

### 2.2 Non-functional requirements (NFR)

| ID | Category | Requirement |
|---|---|---|
| NFR01 | Security | Every flow decision and every write is a rule in code and fails closed; the model never decides an edge or writes data (controls 1 to 5, each with a test) |
| NFR02 | Privacy | Memory blocks e-mail, phone, ID numbers, credentials and injected instructions; credentials and tokens stay in memory only; `.env` stays out of Git; URLs off the local machine require `https://` |
| NFR03 | Cost | The default mode costs US$ 0; with Gemini, a cap of US$ 0.01 and 4,000 tokens per call and US$ 0.20 per prompt-evaluation run |
| NFR04 | Performance and limits | In the graph, each run is limited to 8 steps and 30 seconds |
| NFR05 | Observability | Every run produces OpenTelemetry traces (GenAI conventions) tagged with the system version; quality SLO with a 90% target |
| NFR06 | Governance | The `AGENTE_SUSPENSO=1` switch turns the agent off without code changes |
| NFR07 | Reproducibility | Pinned dependencies (with hashes in the `.lock`); logs record the commit and code hash; prompts versioned with SHA-256 |
| NFR08 | Testability | Everything runs offline (mock API and simulated salon); 80 automated tests and a 38-case suite with a baseline |
| NFR09 | Maintainability | The tool layer isolates the data source: switching from mock to the real backend does not change the graph |
| NFR10 | Portability | Python 3.11+ on Linux, macOS and Windows (with `tzdata` on Windows) |
| NFR11 | Localization | Interaction in Brazilian Portuguese, amounts in R$ and the `America/Sao_Paulo` time zone |

### 2.3 Environment requirements

Python 3.11+, Git and, optionally, a Gemini API key and the AgendeAki backend. Details in [Prerequisites](#71-prerequisites).

---

## 3. Technologies and libraries

**Language:** Python 3.11+ (developed and tested with Python 3.12).

### Main libraries (`requirements.txt`)

| Library | Version | What it is used for |
|---|---|---|
| [LangGraph](https://github.com/langchain-ai/langgraph) (`langgraph`) | 1.2.12 | Runs the agent as a state graph, with conditional edges and `interrupt` for human approval |
| `langgraph-checkpoint-sqlite` | 3.1.1 | `SqliteSaver` checkpointer: saves the conversation state so it can pause and resume in another process |
| `langchain-core` | 1.6.6 | Base package required by LangGraph |
| [Pydantic](https://docs.pydantic.dev/) (`pydantic`) | 2.13.5 | Input/output contracts (`EntradaAgente`, `SaidaAgente`) and structured model output |
| `google-genai` | 2.31.0 | Gemini SDK, used only with `MODO=gemini` (final wording, recommendations and LLM judge) |
| `python-dotenv` | 1.2.2 | Loads settings from the `.env` file |
| `opentelemetry-api` / `opentelemetry-sdk` | 1.45.2 | Traces following the GenAI conventions (`invoke_agent`, `execute_tool`, `chat`), exported as JSONL |
| `httpx` | 0.28.1 | HTTP error handling for model calls during evaluations |
| `pytest` | 9.2.0 | Automated tests for the security controls and the chat mode |

The other entries in `requirements.txt` are pinned transitive dependencies (e.g. `aiosqlite`, `orjson`, `ormsgpack`, `tenacity`, `langsmith`). `requirements.lock` holds the same dependencies **with hashes**, for reproducible installs.

### Python standard library (no extra dependencies)

- `http.server`: mock HTTP API;
- `urllib`: HTTP client for the tools (mock and real backend);
- `sqlite3`: reading/removing checkpoints;
- `zoneinfo`: `America/Sao_Paulo` time zone (needs the `tzdata` package on Windows, see [How to run](#7-how-to-run));
- `argparse`, `json`, `hashlib`, `unicodedata`, `re`, `getpass`.

---

## 4. Architecture overview

The project has **two interaction modes**, which share tools, controls and telemetry:

**1. Single-command mode (LangGraph graph)**: `src/grafo.py`

```text
validar_entrada → consultar_contexto → decidir_proxima_acao ─┬─→ consultar_fontes ──┐
                                            ▲                │                      │
                                            └────────────────┼──────────────────────┘
                                                             ├─→ preparar_aprovacao → aprovar_agendamento (HUMAN PAUSE)
                                                             │                         ├─ approve/edit → registrar_agendamento ─┐
                                                             │                         └─ reject/expired ───────────────────────┤
                                                             └────────────────────────────────────────────────────→ finalizar → END
```

**2. Chat mode (`--chat`)**: `src/conversa.py`

A multi-turn terminal chat: occasion → nearest salon → recommended services → day and time → booking **only when the customer explicitly asks for it** ("pode agendar", "confirmo"). "Gostei" ("I liked it") or "ok" do not book; "não agende" ("don't book") cancels the request.

**Interchangeable data sources:**

| Source | Class | Used by |
|---|---|---|
| Local mock API (`127.0.0.1:8765`) | `ApiTools` (`src/tools.py`) | Default for single-command mode, demo and evals |
| In-memory simulated salon | `SalaoSimulado` (`src/salao_simulado.py`) | Default for chat mode, tests and evals |
| Real AgendeAki backend | `AgendeAkiApiTools` (`src/agendeaki_api.py`) | `--backend agendeaki` (read-only in the graph; bookings only in chat mode) |

Full details in [docs/arquitetura.md](docs/arquitetura.md) (Portuguese).

---

## 5. Folder and file structure

```text
bot-agendeakiai/
├── README.md                  # Portuguese version
├── README.en.md               # This file (English)
├── .env.example               # Configuration template (copy to .env)
├── .gitignore
├── requirements.txt           # Pinned dependencies
├── requirements.lock          # Dependencies with hashes (reproducible install)
├── conferir_grafo.py          # Prints the nodes and edges of the compiled graph
│
├── src/                       # Agent code
│   ├── main.py                # CLI: entry point (graph and --chat)
│   ├── grafo.py               # LangGraph graph: state, nodes, routes, human pause, checkpoint
│   ├── conversa.py            # Chat mode (multi-turn)
│   ├── contratos.py           # Pydantic input/output contracts
│   ├── controles.py           # Security controls enforced in code
│   ├── tools.py               # HTTP tools against the mock API
│   ├── mock_api.py            # Simulated HTTP API
│   ├── agendeaki_api.py       # Real AgendeAki backend client
│   ├── salao_simulado.py      # In-memory salon for chat mode
│   ├── recuperacao.py         # Lexical RAG over the rules corpus
│   ├── memoria.py             # JSON memory of episodes and preferences
│   ├── esquecer.py            # Deletes a customer's data
│   ├── modelo.py              # Optional Gemini calls
│   ├── telemetria.py          # OpenTelemetry traces as JSONL
│   ├── versao.py              # System version
│   ├── demo.py                # Runs 10 scenarios and writes logs
│   ├── verificar.py           # Checks the demo logs
│   ├── verificar_checkpoint.py# Checks pause/resume across processes
│   ├── verificar_memoria.py   # Checks full data deletion
│   ├── demo_reducer.py        # Experiment: LangGraph reducer
│   ├── demo_revogado.py       # Experiment: curation of a revoked document
│   ├── avaliar_prompt.py      # Prompt evaluation with Gemini
│   ├── avaliar_rag.py         # Rule retrieval evaluation
│   ├── avaliar_registro.py    # Filter extraction + query evaluation
│   └── prompts/
│       ├── agente-v1.txt          # Final-answer prompt
│       ├── recomendacao-v1.txt    # Service recommendation prompt
│       └── memoria-procedural.txt # Procedural memory (human-reviewed)
│
├── dados/                     # Simulated data, corpus and results
│   ├── catalogo.json              # Customers, history and options for the mock API
│   ├── salao_simulado.json        # Fictional salon for chat mode
│   ├── corpus/
│   │   ├── regras-vigentes.md     # Business rules in force
│   │   └── regras-revogada.md     # Old rule (status: revogada / revoked)
│   ├── perguntas-rag.json         # RAG/prompt evaluation questions
│   ├── perguntas-registro.json    # Structured-query evaluation questions
│   ├── casos-avaliacao.json       # Expectations for the 10 demo scenarios
│   └── resultado-avaliacao-*.json # Evaluation results
│   # generated locally (ignored by Git): memoria.json, checkpoints.sqlite
│
├── evals/                     # Evaluation suite
│   ├── rodar.py               # Runs the golden dataset
│   ├── dataset.jsonl          # Golden dataset (38 cases)
│   ├── comparar.py            # Compares two runs by class
│   ├── metricas.py            # Metrics and SLI from traces
│   ├── juiz.py                # LLM faithfulness judge
│   ├── rubrica-fidelidade-v1.txt
│   ├── juiz_amostra.json / juiz_resultado.json
│   └── resultados/            # Versioned runs (resultado.json + traces.jsonl)
│
├── tests/
│   ├── test_controles.py      # Security control tests
│   └── test_conversa.py       # Chat mode tests
│
├── logs/                      # Reproducible logs of the 10 demo scenarios
├── docs/                      # Case, architecture, decisions and evidence
└── instructions/              # Course assignment briefs
```

---

## 6. How each file works

### 6.1 Root

| File | How it works | Why it matters |
|---|---|---|
| `.env.example` | Lists every supported environment variable (Gemini, real backend, coordinates, suspension, traces, version) | Documents the configuration without exposing secrets; the real `.env` is ignored by Git |
| `requirements.txt` / `requirements.lock` | Exact dependency versions; the `.lock` adds hashes | Keeps the environment reproducible |
| `conferir_grafo.py` | Imports the same `GRAFO` object used in production and prints its nodes and edges (marking conditional ones) | Proves the documented design is the graph that actually runs |

### 6.2 Agent core (`src/`)

| File | How it works | Why it matters |
|---|---|---|
| `main.py` | `argparse` CLI. Loads `.env`, picks the data source (`--backend mock` or `agendeaki`), logs in to the real backend when needed and runs either the graph (`--message`, `--retomar`, `--editar-opcao-id`) or the chat (`--chat`) | Single entry point to the system |
| `grafo.py` | Defines the state `TypedDict`, the nodes (`validar_entrada`, `consultar_contexto`, `decidir_proxima_acao`, `consultar_fontes`, `preparar_aprovacao`, `aprovar_agendamento`, `registrar_agendamento`, `finalizar`), the conditional edges, the approval `interrupt` (expires after 15 min), the step/time limits and the `SqliteSaver` at `dados/checkpoints.sqlite` | The "brain" of single-command mode: every decision is a rule in code, and the human pause survives across processes |
| `conversa.py` | `Conversa` class, which keeps state between turns. Parses dates (today, tomorrow, weekday, `dd/mm`) and times, finds the nearest salon, recommends services (rule-based or Gemini), lists start times that fit back-to-back services and writes the batch | Delivers the full chat experience, with control 5 blocking any booking without an explicit request |
| `contratos.py` | Pydantic models `EntradaAgente` (text, customer, conversation; non-empty fields, no extras) and `SaidaAgente` (`resultado`, `fontes`, `suficiente`) | Fixes the I/O contract and rejects invalid input up front |
| `controles.py` | Fail-closed controls: **2** writes only with approval, for an option that was queried, at most once; **3** the model's wording cannot introduce ids, prices or confirmations that do not exist; **3b** recommendations only with catalog ids; **5** in chat, books only on an explicit request, with a valid date/time and catalog items | Security outside the prompt: even if the model errs or is prompt-injected, the code blocks it. Every control has a test |
| `tools.py` | `ApiTools`: `consultar_historico`, `buscar_opcoes` and `confirmar_agendamento` (with an idempotency key) over HTTP | Stable boundary between the agent and the API; the backend can change without touching the graph |
| `mock_api.py` | `ThreadingHTTPServer` with `/saude`, history, `/api/clientes/opcoes` and booking creation, reading `dados/catalogo.json` | Lets everything run and be tested locally by simulating the Express backend |
| `agendeaki_api.py` | `AgendeAkiApiTools`: login/logout, nearby salons, services, time slots and batch creation (`POST /api/clientes/agendamentos/lote`). Validates the URL (requires `https://` off the local machine) and tags every booking with "Agendamento usando AgendeAkiAI" | Integration with the real system, keeping credentials in memory only |
| `salao_simulado.py` | `SalaoSimulado`: same interface as the real backend for the chat, with data from `dados/salao_simulado.json` and a 60-day window | Chat-mode tests and evals without network or a real account |
| `recuperacao.py` | Lexical search: strips accents, removes stop words, applies simple stems and scores sections of the corpus `.md` files, ignoring documents marked `status: revogada` | Answers business-rule questions with a citable source, no embeddings |
| `memoria.py` | JSON memory of episodes and stated preferences; Jaccard-similarity retrieval; blocks e-mail, phone, ID numbers, credentials and injected instructions (control 1); idempotent writes | Personalization without storing sensitive data |
| `esquecer.py` | Deletes a customer's preferences, episodes, checkpoints, logs and traces (`--confirmar` required) | Supports the right to be forgotten |
| `modelo.py` | `responder_com_gemini` (final wording) and `recomendar_servicos` (Pydantic structured output). Local cap of US$ 0.01 and 4,000 tokens per call | Optional, controlled LLM use with bounded cost |
| `telemetria.py` | OpenTelemetry `TracerProvider` with a custom exporter that writes one span per line to `logs/traces.jsonl` (or `TRACES_ARQUIVO`) | Observability: every run is auditable and feeds the metrics |
| `versao.py` | `VERSAO_SISTEMA` constant (currently `3.2.0`), overridable via environment | Every run and trace is labeled with the version |
| `prompts/agente-v1.txt` | Zero-shot final-answer prompt (v2.0.0); its SHA-256 is logged on every run | Versions the model's behavior |
| `prompts/recomendacao-v1.txt` | Recommendation prompt with a closed catalog and a JSON contract | Restricts the model to existing services |
| `prompts/memoria-procedural.txt` | "How-to" instructions, written through human review, never by the agent | Procedural memory with no customer data |

### 6.3 Verification, experiment and evaluation scripts (`src/`)

| File | What it does |
|---|---|
| `demo.py` | Starts the mock API on port 8765, runs 10 scenarios (simple case, divergence, unknown customer, compare only, outside the corpus, edited approval, incomplete, ambiguous, out of scope, expired approval) and writes `logs/*.json` with the commit and code hash |
| `verificar.py` | Checks the output contract, expected writes and the one-write limit in the logs |
| `verificar_checkpoint.py` | Pauses the graph in one process and resumes it in another, proving the checkpoint persists |
| `verificar_memoria.py` | Writes data for a temporary customer and checks that `esquecer` removes all of it |
| `demo_reducer.py` | Shows the difference between a field with a reducer (`operator.add`) and one without, across parallel branches |
| `demo_revogado.py` | Shows what search would return if the revoked rule were not marked (uses a temporary copy of the corpus) |
| `avaliar_rag.py` | Measures lexical retrieval on `dados/perguntas-rag.json` |
| `avaliar_registro.py` | Measures filter extraction and the structured query on `dados/perguntas-registro.json` |
| `avaliar_prompt.py` | Compares Gemini's wording with and without one prompt sentence (US$ 0.20 cap, resumable) |

### 6.4 Data (`dados/`)

| File | Role |
|---|---|
| `catalogo.json` | Fictional customers, preferences, history and options (salon, service, professional, price, time) for the mock API |
| `salao_simulado.json` | Fictional salon, services and schedule for chat mode |
| `corpus/regras-vigentes.md` | Current rules (e.g. cancel at any time, free of charge): the RAG's source of truth |
| `corpus/regras-revogada.md` | Old 48-hour rule, kept with `status: revogada` to prove curation works |
| `perguntas-*.json`, `casos-avaliacao.json` | Evaluation inputs and expectations |
| `resultado-avaliacao-*.json` | Recorded evaluation results (evidence) |

### 6.5 Evaluation (`evals/`) and tests (`tests/`)

| File | Role |
|---|---|
| `rodar.py` | Runs the 38 cases in `dataset.jsonl` against the graph and chat mode, always in an isolated environment (`MODO=mock`, in-memory mock); `--sem-controles` produces the baseline |
| `dataset.jsonl` | Golden dataset v1.1.0 (includes 11 `conv-*` chat-mode cases) |
| `comparar.py` | Per-class pass-rate table between two runs |
| `metricas.py` | Latency (percentiles), termination reasons and the quality SLO's SLI (90% target) from the traces |
| `juiz.py` + `rubrica-fidelidade-v1.txt` | LLM faithfulness judge, validated against human labels (adopted only at ≥ 85% agreement) |
| `resultados/` | Versioned runs (2.0.0 → 3.2.0) with `resultado.json`, `traces.jsonl` and comparisons |
| `tests/test_controles.py` | Each test attempts a forbidden action and checks that it is blocked |
| `tests/test_conversa.py` | Date/time parsing, recommendation, control 5 and an end-to-end flow on the simulated salon |

### 6.6 Other folders

- **`logs/`**: real output of the 10 demo scenarios, used as evidence and checked by `src/verificar.py`.
- **`docs/`**: project documentation (see [section 8](#8-further-documentation)).
- **`instructions/`**: briefs for the three course deliverables and feedback.

---

## 7. How to run

### 7.1 Prerequisites

- Python **3.11 or later**;
- Git;
- (optional) a Gemini API key, for `MODO=gemini`;
- (optional) a running AgendeAki backend, for `--backend agendeaki`.

### 7.2 Installation

```bash
git clone <repository-url>
cd bot-agendeakiai
python -m venv .venv
```

Activate the virtual environment:

```bash
# Linux / macOS
source .venv/bin/activate
```

```powershell
# Windows (PowerShell)
.venv\Scripts\Activate.ps1
```

Install the dependencies:

```bash
python -m pip install -r requirements.txt
# or, reproducibly with hash checking:
python -m pip install --require-hashes -r requirements.lock
```

> **Windows:** also install `tzdata` (required for the `America/Sao_Paulo` time zone; not yet listed in `requirements.txt`):
> ```powershell
> python -m pip install tzdata
> ```

### 7.3 Configuration

```bash
cp .env.example .env      # Windows: copy .env.example .env
```

| Variable | Purpose |
|---|---|
| `MODO` | `mock` (default, no LLM) or `gemini` |
| `GEMINI_API_KEY`, `LLM_MODELO`, `LLM_CUSTO_USD_POR_MILHAO_ENTRADA/SAIDA` | Gemini settings (only with `MODO=gemini`) |
| `API_BASE_URL`, `CLIENTE_EMAIL`, `CLIENTE_SENHA` | Real AgendeAki backend |
| `LATITUDE`, `LONGITUDE`, `RAIO_KM`, `DATA_BUSCA` | Search location and date on the real backend |
| `AGENTE_SUSPENSO` | `1` suspends the agent (it neither reads nor writes anything) |
| `TRACES_ARQUIVO`, `VERSAO_SISTEMA` | Trace destination and version label |

For basic local use, leave `MODO=mock` (or empty). Never commit `.env`.

### 7.4 Quick demo (fully local)

```bash
python -m src.demo                  # runs the 10 scenarios and writes logs/
python -m src.verificar             # checks the logs
python conferir_grafo.py            # shows the graph's nodes and edges
python -m src.verificar_checkpoint  # pauses and resumes in separate processes
```

### 7.5 Single-command mode with human approval

Terminal 1: start the mock API:

```bash
python -m src.mock_api
```

Terminal 2: send the request. The graph queries the options and **pauses** before writing:

```bash
python -m src.main --cliente-id cliente-001 --conversa-id conversa-123 \
  --message "Quero penteado clássico para casamento no Centro até R$ 150. Confirmo."
```

Resume the same conversation by approving (or use `rejeitar` to reject, or `--editar-opcao-id opc-005` to switch to another option that was already returned):

```bash
python -m src.main --cliente-id cliente-001 --conversa-id conversa-123 --retomar aprovar
```

Output:

```json
{
  "resultado": "Agendamento agd-001 confirmado: Penteado clássico com Bianca no Studio Aurora, por R$ 120.00.",
  "fontes": ["API mock: catálogo de opções"],
  "suficiente": true
}
```

The approval expires after 15 minutes. Full contract in [docs/io.md](docs/io.md).

### 7.6 Chat mode

```bash
# offline, with the simulated salon
python -m src.main --chat

# real backend (creates bookings on the CLIENTE_EMAIL account when you ask)
python -m src.main --chat --backend agendeaki --api-base-url https://<api-url>
```

Example (the agent speaks Portuguese):

```text
Você: Tenho uma reunião importante com clientes, preciso me arrumar.
AgendeAki: Salão mais próximo: ... Recomendo: ... Para qual dia você quer?
Você: amanhã
AgendeAki: Para quinta-feira, 12/11/2026, tenho estes horários de início: ...
Você: às 11h15, pode agendar
AgendeAki: Agendamento confirmado! ... Códigos: ...
```

### 7.7 Querying the real backend (read-only)

Fill in `API_BASE_URL`, `CLIENTE_EMAIL`, `CLIENTE_SENHA`, `LATITUDE` and `LONGITUDE` in `.env` (anything missing is prompted in the terminal; the password is not echoed):

```bash
python -m src.main --backend agendeaki --raio-km 5 --conversa-id consulta-real-01 \
  --message "Quero maquiagem natural em Moema até R$ 150."
```

This mode writes no bookings, memory or local checkpoint. The date must be between today and the next 60 days.

### 7.8 Gemini mode (optional)

Fill in `GEMINI_API_KEY`, `LLM_MODELO` and the rates in `.env` and set `MODO=gemini`. Gemini then writes the final answer and recommends services in the chat; everything is validated by controls 3/3b and, on failure, the system falls back to fixed rules. Each call is capped at US$ 0.01 and 4,000 tokens.

### 7.9 Tests and evaluation

Tests and the suite force `MODO=mock` and **do not read `.env`**:

```bash
python -m pytest tests -q                                   # 80 tests
python -m evals.rodar --versao 3.2.0                        # 38-case suite
python -m evals.rodar --versao 3.2.0-sem-controles --sem-controles   # baseline
python -m evals.comparar evals/resultados/<run-A> evals/resultados/<run-B>
python -m evals.metricas
```

Evaluations that call Gemini (and cost money): `python -m evals.rodar --modo gemini --casos <ids>`, `python -m src.avaliar_prompt` and `python -m evals.juiz preparar | julgar | validar`.

### 7.10 Operations

- **Suspend the agent:** set `AGENTE_SUSPENSO=1` in the environment.
- **Traces:** `logs/traces.jsonl` (one span per line; filter by `trace_id`). See [docs/observabilidade.md](docs/observabilidade.md).
- **Delete a customer's data:**

  ```bash
  python -m src.esquecer --cliente-id cliente-001 --confirmar
  ```

---

## 8. Further documentation

All documents in `docs/` are written in Portuguese.

| Document | Contents |
|---|---|
| [docs/case.md](docs/case.md) | Problem, users, rules and hard cases |
| [docs/arquitetura.md](docs/arquitetura.md) | Full design of the graph and chat mode |
| [docs/grafo.md](docs/grafo.md) | Patterns, state and reducers |
| [docs/humano.md](docs/humano.md) | Human-in-the-loop |
| [docs/io.md](docs/io.md) | Input/output contract |
| [docs/rag.md](docs/rag.md) | Rule retrieval |
| [docs/memoria.md](docs/memoria.md) | Memory and conversation |
| [docs/prompts.md](docs/prompts.md) | Prompt engineering plan |
| [docs/modelos.md](docs/modelos.md) / [docs/model-card.md](docs/model-card.md) | Model choice and model card |
| [docs/seguranca.md](docs/seguranca.md) | Threats, controls and tests |
| [docs/evals.md](docs/evals.md) | Evaluation methodology and results |
| [docs/observabilidade.md](docs/observabilidade.md) | Traces, metrics and SLO |
| [docs/medicao-baseline.md](docs/medicao-baseline.md) | Baseline measurement protocol |
| [docs/mudancas.md](docs/mudancas.md) | Version history |
| [docs/fontes.md](docs/fontes.md) | References |

---

## 9. Team

- Emily Oliveira
- Felipe Macena
- Matheus Rodrigues
