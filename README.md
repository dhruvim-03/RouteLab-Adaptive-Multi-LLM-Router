<div align="center">

# 🧪 RouteLab — Adaptive Multi-LLM Query Routing System

### Classify the query. Gather the right evidence. Route to the right model.

**A runnable two-stage pipeline: a lightweight intent classifier chooses a direct path or adaptive evidence gathering, then an empirical router selects the best configured LLM provider. Every run emits a trace.**

<br/>

![Status](https://img.shields.io/badge/status-functional%20MVP-f59e0b?style=for-the-badge&labelColor=0d1117)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Render](https://img.shields.io/badge/Render-46E3B7?style=for-the-badge&logo=render&logoColor=black)
![Python](https://img.shields.io/badge/Python-3.11+-3776AB?style=for-the-badge&logo=python&logoColor=white)

</div>


## 🎯 The Problem

Most applications send every query down the same path to the same model. That quietly breaks down:

| Pain point | What happens |
|---|---|
| 🎲 **No model is universally best** | Each model is stronger at different query types: code, reasoning, factual recall, creative writing |
| 🧠 **Unsupported answers** | Factual and data questions are answered from model memory instead of retrieved evidence |
| 💸 **Wasted spend** | Simple queries go to expensive models, and every query triggers every tool |
| 🔁 **Fragile calls** | A failed or empty provider response goes straight to the user |
| 📉 **No evidence** | Teams can't show *why* a model was chosen or whether routing beats a single fixed model |

---

## 💡 The Solution

**RouteLab** is a two-stage routing pipeline that decides *how* to answer before it decides *who* answers:

1. **Stage 1** classifies the query's intent and decides whether it needs decomposition or evidence gathering
2. The **adaptive planner** invokes only the evidence agents Stage 1 selected, never all of them
3. **Stage 2** picks a configured LLM using category scores plus cost and latency priors
4. A **critique and retry guard** checks the output, retries once if needed, and falls back to a local mock provider
5. Every request emits a **trace** showing the classification, evidence, routing decision and outcome

> Routing becomes an inspectable, testable decision instead of a hardcoded default.

---

## ✨ Key Features

- 🧭 **Stage 1 intent classifier**: fast, deterministic classification into factual, structured, reasoning, code, creative and general queries
- 🧩 **Adaptive planner**: calls only the agent types Stage 1 selected, with no blanket fan-out
- 🔎 **Evidence agents**: Tavily web retrieval (optional key), a read-only SQLite SQL agent, and a research connector placeholder that reports when no corpus is connected
- 🏆 **Stage 2 empirical router**: chooses among OpenAI, Gemini, Claude, Groq and a local mock provider using category scores and cost/latency priors
- 🛡️ **Critique and retry guard**: bounded retry with fallback to the local mock provider
- ⚡ **Semantic cache**: dependency-free hashed-token cosine similarity with TTL
- 🔐 **Account authentication**: email/password sign-up and sign-in with signed bearer sessions
- 🌗 **Dark and light themes**: persistent theme preference
- 📊 **Product workspace**: six-area responsive React + TypeScript interface
- 🧪 **Evaluation harness**: labelled sample query set and a runner that records results without inventing quality scores

---

## 🏗️ Architecture

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#58a6ff','lineColor':'#58a6ff','fontFamily':'Inter, sans-serif'}}}%%
flowchart TD
    U["👤 User"]:::client
    UI["📊 React + TypeScript Workspace"]:::client

    subgraph CORE["⚙️ RouteLab Core · FastAPI"]
        direction TB
        AUTH["🔐 Auth · signed bearer session"]:::core
        CACHE["⚡ Semantic Cache"]:::core
        S1["🧭 Stage 1 · Intent Classifier"]:::core
        PLAN["🧩 Adaptive Planner"]:::core
        SYN["🧱 Synthesizer Context"]:::core
        S2["🏆 Stage 2 · Empirical Router"]:::core
        CRIT["🛡️ Critique and Retry Guard"]:::core
    end

    subgraph AGENTS["🔎 Evidence Agents"]
        direction LR
        A1["Tavily Web"]:::agent
        A2["Read-only SQL · SQLite"]:::agent
        A3["Research Connector"]:::agent
    end

    subgraph PROV["☁️ LLM Providers"]
        direction LR
        P1["OpenAI"]:::prov
        P2["Gemini"]:::prov
        P3["Claude"]:::prov
        P4["Groq"]:::prov
        P5["Local Mock"]:::prov
    end

    U --> UI
    UI --> AUTH
    AUTH --> CACHE
    CACHE --> S1
    S1 --> PLAN
    PLAN -.-> A1 & A2 & A3
    A1 & A2 & A3 -.-> SYN
    PLAN --> SYN
    SYN --> S2
    S2 --> P1 & P2 & P3 & P4 & P5
    P1 & P2 & P3 & P4 & P5 --> CRIT
    CRIT --> UI

    classDef client fill:#0d1117,stroke:#58a6ff,stroke-width:4px,color:#e6edf3
    classDef core fill:#161b22,stroke:#a371f7,stroke-width:4px,color:#e6edf3
    classDef agent fill:#161b22,stroke:#3fb950,stroke-width:4px,color:#e6edf3
    classDef prov fill:#0d1117,stroke:#f0883e,stroke-width:4px,color:#e6edf3
```

---

## 🔄 How a Request Flows

```mermaid
%%{init: {'theme':'dark','themeVariables':{'primaryColor':'#0d1117','primaryTextColor':'#e6edf3','primaryBorderColor':'#58a6ff','lineColor':'#58a6ff'}}}%%
flowchart TD
    A(["📥 Authenticated request"]):::start
    B{"Cache hit?"}:::decision
    C["⚡ Return cached answer"]:::good
    D["🧭 Stage 1: classify intent"]:::step
    E{"Evidence needed?"}:::decision
    F["🔎 Invoke only the selected agents"]:::step
    G["🧱 Build synthesizer context"]:::step
    H["🏆 Stage 2: route to a configured provider"]:::step
    I["🤖 Generate answer"]:::step
    J{"Critique passed?"}:::decision
    K["🔁 One bounded retry"]:::warn
    L["🧪 Fall back to local mock"]:::warn
    M["💾 Emit trace and update cache"]:::step
    N(["📤 Return answer + trace"]):::start

    A --> B
    B -- Yes --> C --> N
    B -- No --> D --> E
    E -- Yes --> F --> G
    E -- No --> G
    G --> H --> I --> J
    J -- Yes --> M
    J -- No --> K
    K --> I
    K -. retries exhausted .-> L --> M
    M --> N

    classDef start fill:#0d1117,stroke:#58a6ff,stroke-width:4px,color:#e6edf3
    classDef step fill:#161b22,stroke:#a371f7,stroke-width:4px,color:#e6edf3
    classDef decision fill:#0d1117,stroke:#f0883e,stroke-width:4px,color:#e6edf3
    classDef good fill:#161b22,stroke:#3fb950,stroke-width:4px,color:#e6edf3
    classDef warn fill:#161b22,stroke:#f85149,stroke-width:4px,color:#e6edf3
```

---

## 🖥️ Product Workspace

The frontend is organized into six areas:

| Area | What it does |
|---|---|
| 📈 **Overview** | Live API, provider and cache status, plus metrics calculated from the browser's retained request history |
| 🎮 **Playground** | Run queries, choose automatic or forced provider routing, toggle evidence tools, bypass cache, copy answers, inspect trace and evidence |
| 🕘 **Request History** | Search, reopen, clear and export locally retained requests as CSV |
| 🧪 **Evaluation Centre** | Benchmark harness instructions and a research-integrity checklist; seed scores are labelled illustrative |
| ☁️ **Providers** | Shows which providers the backend reports as configured, with safe server-side credential guidance |
| ⚙️ **Settings** | Runtime endpoint, application health, provider list and local storage/cache information |

> Request history is stored in the current browser only. It is **not** a multi-user audit log. API keys are never entered into the frontend: configure them in `backend/.env` locally or in the hosting platform's secret environment settings.

---

## 🧮 Routing Engine

**Stage 1** is a deterministic classifier. It decides the intent category, whether decomposition is needed, and which evidence-agent types to call.

| Intent category | Typical query |
|---|---|
| 📚 Factual | Lookups that benefit from retrieved evidence |
| 🗃️ Structured | Data and SQL-style questions |
| 🧠 Reasoning | Multi-step analysis and comparison |
| 💻 Code | Writing, explaining or debugging code |
| 🎨 Creative | Open-ended writing |
| 💬 General | Everything else |

**Stage 2** chooses among the configured providers:

```text
provider = argmax over configured providers of
           category_score(provider, intent) adjusted by cost prior and latency prior
```

| Provider | Role |
|---|---|
| OpenAI | Candidate provider |
| Gemini | Candidate provider |
| Claude | Candidate provider |
| Groq | Candidate provider |
| Local Mock | Zero-credential demo mode and final fallback |

> `evaluation/benchmarks.json` holds **illustrative seed scores**, not measured results. Replace them with scores from a labelled validation set.

---

## 🔎 Evidence Agents

| Agent | Behavior |
|---|---|
| 🌐 **Tavily web retrieval** | Live web evidence, enabled with an optional API key |
| 🗄️ **Read-only SQL agent** | Executes a single `SELECT` / `WITH` statement from an explicit fenced SQL block on a read-only SQLite connection |
| 📖 **Research connector** | Placeholder that explicitly reports when no corpus is connected |

The SQL agent rejects mutation keywords and multiple statements. Natural-language-to-SQL generation is deliberately **not** auto-executed in this version.

Structured evidence, confidence and source metadata are passed to the final model through the synthesizer context.

---

## 🛡️ Reliability and Failure Handling

| Situation | RouteLab behavior |
|---|---|
| Empty or misaligned output | Critique guard triggers one bounded retry |
| Retry exhausted or provider failure | Falls back to the local mock provider |
| Provider not configured | Not offered by the router; forcing it is rejected |
| Cache hit | Returns the cached answer without calling a provider |
| No API keys at all | Runs fully in mock mode |

The current critique is a lightweight token-overlap and output heuristic with one bounded retry. It is **not** a second LLM judge.

The semantic cache uses hashed-token cosine similarity with TTL. It is a prototype: swap in a versioned embedding model and FAISS or Redis for a research-grade deployment.

---

## 🧰 Tech Stack

| Layer | Technology |
|---|---|
| **Backend** | Python 3.11+, FastAPI |
| **Frontend** | React, TypeScript, Node.js 20+ |
| **Data** | SQLite (demo SQL database, account store) |
| **Cache** | In-process semantic cache (hashed-token cosine similarity, TTL) |
| **Auth** | PBKDF2-HMAC-SHA256 password hashing, signed 12-hour bearer sessions |
| **AI Providers** | OpenAI, Gemini, Claude, Groq, local mock |
| **Evidence** | Tavily (optional), read-only SQLite |
| **Deployment** | Render Blueprint (`render.yaml`) |

---

## ⚙️ Getting Started

### Prerequisites

- Python 3.11+
- Node.js 20+
- Optional provider credentials: OpenAI, Gemini, Anthropic, Groq
- Optional Tavily key for live web retrieval
- **No credentials are required for local mock mode**

### 1. Backend

```powershell
cd backend
py -3.11 -m venv .venv
.\.venv\Scripts\Activate.ps1
pip install -r requirements.txt
Copy-Item .env.example .env
# Edit .env and add the API keys you have. Leave all keys blank for mock mode.
uvicorn app.main:app --reload --port 8000
```

| Service | URL |
|---|---|
| ❤️ Health | http://localhost:8000/health |
| 📚 API Docs | http://localhost:8000/docs |

### 2. Frontend (second terminal)

```powershell
cd frontend
npm install
npm run dev
```

| Service | URL |
|---|---|
| 🖥️ Dashboard | http://localhost:5173 |

The dashboard reads the backend from `VITE_API_URL` (defaults to `http://localhost:8000`).

### 3. Optional demo SQL database

```powershell
cd backend
py scripts/init_demo_db.py
```

### 4. Authentication setup

Set an application-specific signing secret before starting the API (PowerShell):

```powershell
$env:AUTH_SECRET_KEY = [Convert]::ToBase64String([Security.Cryptography.RandomNumberGenerator]::GetBytes(48))
python -m uvicorn app.main:app --reload
```

The account database is created automatically at `backend/routelab_auth.db` when the backend is started from that directory. **Back it up and exclude it from Git.** The default development signing key is for local experimentation only; production startup refuses to run without `AUTH_SECRET_KEY`.

---

## 🚀 Deploy Publicly on Render

The repository includes a `render.yaml` Blueprint for a public API and static dashboard.

1. Push the project to GitHub
2. In Render, choose **New → Blueprint**, connect the repository, and apply the Blueprint
3. Render creates `routelab-api` and `routelab-ui`. The demo runs in **mock mode** by default, so visitors need no provider keys
4. Verify the deployment:

| Service | URL |
|---|---|
| ❤️ Health | https://routelab-api.onrender.com/health |
| 🖥️ Dashboard | https://routelab-ui.onrender.com |
| 📚 API Docs | https://routelab-api.onrender.com/docs |

> Free web services may sleep after inactivity, so the first request can take longer. If Render assigns different domains, update `VITE_API_URL` on the static site and `CORS_ORIGINS` on the API, then redeploy. Add provider credentials only through Render's environment-variable settings and never commit `.env`.

---

## 📡 API Reference

### `POST /api/query`

```json
{
  "query": "Explain database indexing and compare B-tree with hash indexes",
  "use_tools": true,
  "force_model": null,
  "bypass_cache": false
}
```

| Field | Description |
|---|---|
| `query` | The user question |
| `use_tools` | Enable or disable evidence tools |
| `force_model` | `openai`, `gemini`, `claude`, `groq` or `mock`; the provider must be configured |
| `bypass_cache` | Skip the semantic cache for a fresh run |

| Method | Endpoint | Description |
|---|---|---|
| `POST` | `/api/query` | Run a query through the full pipeline (auth required) |
| `GET` | `/api/metrics` | Live provider and cache metrics (auth required) |
| `GET` | `/health` | Application and provider health |

---

## 🧪 Evaluation and Research Validity

The supplied harness records provider, latency, reported cost and outputs. It intentionally does **not** invent an answer-quality score. Grade outputs with a documented rubric or ground truth, repeat runs, and compare:

| # | Baseline | Meaning |
|---|---|---|
| 1 | **One fixed model** | The same model for every query |
| 2 | **Adaptive routing** | RouteLab's two-stage router |
| 3 | **Oracle upper bound** | Best model per query, selected after seeing evaluation results |

Report these separately: **answer quality, end-to-end latency, cost per query, cache hit rate, critique trigger rate and retry exhaustion.** Keep a held-out test split so the router is not evaluated on the examples used to tune it.

---

## 🔐 Authentication

| Capability | Implementation |
|---|---|
| Registration and sign-in | Email and password |
| Password storage | PBKDF2-HMAC-SHA256 |
| Sessions | Signed 12-hour bearer token |
| Protected endpoints | `/api/query` and `/api/metrics` |
| Theme | Persistent dark / light preference |

The frontend stores the bearer token in browser local storage, so use HTTPS in deployment.

### ⚠️ Production limitations

This is an initial single-instance implementation, not a managed identity platform. It does not yet include email verification, password reset, MFA, account deletion, audit log retention, per-user request quotas, distributed login rate limiting, or multi-tenant isolation for query history and cache. The SQLite account store needs persistent storage on hosts with ephemeral filesystems, otherwise account data may be lost on restart or redeployment.

For a public commercial launch, use a managed identity provider or independently security-review this implementation, add CSRF-safe cookie or hardened token handling, enforce rate limits, and complete a security review.

---

## 📂 Project Structure

```text
routelab/
├── backend/
│   ├── app/
│   │   ├── core/            # Settings and Stage 1 classifier
│   │   ├── providers/       # Provider adapters and local mock
│   │   ├── agents/          # Research, web and read-only SQL agents
│   │   └── services/        # Cache, router and orchestrator
│   ├── tests/               # Unit and API tests
│   ├── scripts/             # init_demo_db.py
│   ├── requirements.txt
│   └── .env.example
├── frontend/
│   └── src/                 # React dashboard
├── evaluation/              # Seed benchmarks, query set and runner
├── render.yaml              # Render Blueprint
└── README.md
```

---

## ⚠️ Implementation Boundaries

This is a functional mini-project MVP, not a production multi-tenant service.

- The cache is in-memory and resets on restart
- Provider cost values are populated only when a provider reports usage or cost (many do not return dollar cost)
- SQL agent execution is intentionally conservative
- The research agent needs a future corpus connector
- The critique guard checks output presence and a small deterministic alignment heuristic
- API keys must stay in `.env` and must never be committed

---

## 🗺️ Roadmap

- [x] Stage 1 intent classifier and adaptive planner
- [x] Evidence agents (Tavily, read-only SQL, research placeholder)
- [x] Stage 2 empirical router with local mock fallback
- [x] Critique and bounded retry guard
- [x] Prototype semantic cache
- [x] Six-area product workspace
- [x] Request history with CSV export
- [x] Evaluation harness and sample query set
- [x] Email/password authentication and dark/light themes
- [x] Render Blueprint deployment
- [ ] Rubric-based or separate judge model for critique
- [ ] Research corpus connector
- [ ] Versioned embedding model with FAISS or Redis cache
- [ ] Measured benchmark scores on a labelled validation set
- [ ] Email verification, password reset and MFA
- [ ] Per-user quotas, rate limiting and multi-tenant data isolation

---

<div align="center">

**🧪 RouteLab: Adaptive Multi-LLM Query Routing System**

*If this project helped you, consider giving it a ⭐*

</div>
