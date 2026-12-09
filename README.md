# DeepEval Evaluation Dashboard

A web dashboard for evaluating LLM responses with [DeepEval](https://github.com/confident-ai/deepeval). Try three workflows: generate and evaluate an LLM answer, evaluate an answer against retrieved context, or score an existing answer without generating a new one.

The app has a React + TypeScript frontend, an Express + TypeScript API, and a Python FastAPI evaluation service. The browser talks to Express; Express coordinates model calls and forwards evaluations to the Python service.


## At a glance: the problem and the solution

**Problem:** LLM and RAG outputs can sound convincing while being irrelevant, unsupported or incorrect. Teams need a repeatable way to inspect response quality instead of relying only on manual checks.

**What I built:** A React/TypeScript dashboard backed by Express and a Python FastAPI evaluation service, with workflows for LLM evaluation, RAG evaluation and scoring an existing response using DeepEval metrics.

**Evidence of work:** Real screenshots show the dashboard, reachable services and FastAPI Swagger endpoints; frontend and backend TypeScript builds passed. **End-to-end model scoring has not been verified** because a provider authentication error occurred during the live evaluation attempt.

**Why it matters:** Demonstrates how AI evaluation metrics and service health can be brought into one interface, while clearly separating a functioning UI from confirmed model-evaluation results.

[View screenshots](#application-screenshots-and-current-status) · [Architecture guide](docs/PORTFOLIO_DEMO.md)

## Application screenshots and current status

The application has a **React + TypeScript evaluation dashboard**, a **Node.js/Express API**, and a **Python/FastAPI evaluation service**.

### 1. Evaluation dashboard

The browser-based evaluation workspace includes pages for LLM evaluation, RAG evaluation, existing-response evaluation and metric guidance. This real screenshot shows the Express API as online and the evaluator as reachable.

![DeepEval React evaluation dashboard overview](docs/screenshots/dashboard-overview.png)

### 2. FastAPI evaluation service

Interactive Swagger documentation is available at `/docs` while the FastAPI service is running. It exposes `POST /eval`, `GET /health`, `GET /example`, and `GET /metrics-info`.

![FastAPI DeepEval evaluation service Swagger API documentation](docs/screenshots/fastapi-swagger.png)

### Verification and limitations

- **Verified:** React frontend loads in GitHub Codespaces; Express API and FastAPI evaluation service are reachable; TypeScript backend and frontend build checks pass.
- **Not yet verified end-to-end:** The generated-response evaluation currently encounters an API provider authentication error (401). A displayed status indicator or Swagger interface does not prove successful LLM scoring.
- **Limitations:** Demonstration RAG context is keyword-based and fixed rather than production vector retrieval; evaluation results are not persisted; no application authentication is implemented.

**[Architecture and screenshot checklist](docs/PORTFOLIO_DEMO.md)** · **[Build checks](https://github.com/Nhlaf/deepeval-evaluation-dashboard/actions)**

> These are authentic screenshots from local Codespaces testing. The screenshots show the interface and documented endpoints, not a completed end-to-end AI evaluation.

## Portfolio overview

**Application type:** React + TypeScript dashboard, Express API and Python FastAPI evaluator.

**[Architecture diagram and demo recording checklist](docs/PORTFOLIO_DEMO.md)** · **[Automated build checks](https://github.com/Nhlaf/deepeval-evaluation-dashboard/actions)**

**Screenshot status:** Real screenshots of the dashboard overview and FastAPI Swagger documentation are included above. A screenshot of a successful model evaluation remains outstanding while the provider authentication error is investigated.


## Features

- **LLM evaluation:** generate an answer and evaluate its relevance to the prompt.
- **RAG evaluation:** generate an answer using retrieved demo context and evaluate faithfulness.
- **Existing-output evaluation:** evaluate supplied answers with one or more metrics, without generating a response.
- **Metric guidance and results:** view scores, explanations, metric-specific errors, and live service status.
- **Supported metrics:** faithfulness, answer relevancy, contextual precision, contextual recall, conversation completeness, and hallucination.

Scores are evaluation signals, not guarantees of correctness. Hallucination scores are better when lower; the other listed metrics are generally better when higher.

## Requirements

- Node.js and npm
- Python 3.13 (the version used by this project's setup notes)
- A Groq API key for the default model and DeepEval judge, or an OpenAI API key with a compatible model

## Run locally

### 1. Configure the API

From the repository root, install the Node dependencies and create a local environment file:

```powershell
npm install
Copy-Item .env.example .env
```

Add your provider key to `.env`. By default, the project uses the Groq model `llama-3.3-70b-versatile`; set `GROQ_API_KEY` to use it. For OpenAI, set `OPENAI_API_KEY` and choose a compatible `EVAL_MODEL` beginning with `gpt-`.

Install the Python dependencies:

```powershell
py -3.13 -m pip install -r requirements.txt
```

### 2. Start the Python evaluator

In a terminal at the repository root:

```powershell
py -3.13 -m uvicorn deepeval_server:app --reload --host 127.0.0.1 --port 8000
```

The evaluator's interactive API documentation is available at `http://localhost:8000/docs`.

### 3. Start the Express API

In a second terminal at the repository root:

```powershell
npm run dev
```

The API listens on `http://localhost:3000` by default. It forwards evaluations to `http://localhost:8000/eval`; change `DEEPEVAL_URL` in `.env` if the evaluator uses a different address.

### 4. Start the dashboard

In a third terminal:

```powershell
Set-Location frontend
npm install
Copy-Item .env.example .env
npm run dev
```

Open the local URL printed by Vite (typically `http://localhost:5173`). During development, Vite proxies `/api` requests to the Express API at `http://localhost:3000`.

## Configuration

The root `.env.example` documents the backend settings:

| Variable | Purpose | Default |
| --- | --- | --- |
| `PORT` | Express API port | `3000` |
| `GROQ_API_KEY` | Groq model and evaluator credential | — |
| `OPENAI_API_KEY` | OpenAI model and evaluator credential | — |
| `DEEPEVAL_URL` | Python evaluator `/eval` endpoint | `http://localhost:8000/eval` |
| `EVAL_MODEL` | Model used by DeepEval as its judge | `llama-3.3-70b-versatile` |

The frontend's `VITE_API_BASE_URL` is documented in [frontend/.env.example](frontend/.env.example). Keep credentials in the backend environment; do not put API keys in frontend configuration.

## Development checks

Build the Express API:

```powershell
npm run build
```

Type-check and build the frontend:

```powershell
Set-Location frontend
npm run typecheck
npm run build
```

## API overview

The Express API is mounted at `/api`:

| Method | Path | Purpose |
| --- | --- | --- |
| `POST` | `/api/llm/eval` | Generate an LLM answer and evaluate it |
| `POST` | `/api/rag/eval` | Generate an answer using demo context and evaluate it |
| `POST` | `/api/eval-only` | Evaluate a supplied answer and optional context or messages |
| `GET` | `/api/health` | Check API health |
| `GET` | `/api/metrics` | Retrieve metric metadata |

The Python evaluator also exposes `/eval`, `/health`, `/example`, and `/metrics-info`.

## Current limitations

- RAG retrieval is a demo implementation using keyword matching and hard-coded text; it is not a vector search or production retrieval system.
- Evaluations are run synchronously, and results are not persisted.
- The services do not provide application authentication. Add suitable access controls and deployment configuration before exposing them publicly.

See [BACKEND.md](BACKEND.md) and [FRONTEND.md](FRONTEND.md) for implementation details, request requirements, and workflow documentation. Frontend-specific setup is also available in [frontend/README.md](frontend/README.md).
