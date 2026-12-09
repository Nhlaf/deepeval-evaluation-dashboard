# Demo guide and screenshot checklist

## Architecture

```mermaid
flowchart LR
    U[User] --> R[React and TypeScript dashboard]
    R --> E[Express API]
    E --> L[LLM provider]
    E --> P[FastAPI evaluation service]
    P --> M[DeepEval metrics]
    M --> E
    E --> R
```

## Capture real screenshots

Run the three processes using the main [README](../README.md), supply your own backend-only provider credentials, and save **real screenshots** in `docs/screenshots/`.

1. `dashboard.png` — full dashboard and service status.
2. `llm-evaluation.png` — input prompt, generated response and evaluation.
3. `rag-evaluation.png` — demonstration context and faithfulness results.
4. `metric-results.png` — scores and metric explanations.
5. `error-state.png` — a realistic handled failure or validation state.

After saving the images, link them near the top of the README. Do not use fabricated metrics or simulated product screenshots as evidence of a running system.

## Suggested 60-second walkthrough

Show the overview → run one LLM evaluation → run the contextual/RAG example → explain metric results → show service health. Remove API keys or customer data before recording.

## Verification

```bash
npm ci
npm run build
cd frontend
npm ci
npm run typecheck
npm run build
```

The repository's GitHub Actions workflow runs the build checks. These builds do not verify live provider credentials or DeepEval scoring end-to-end.

## Important limitations

Retrieval in the RAG evaluation route is a small keyword-based demonstration with fixed text. Do not describe it as production vector search. The application has no authentication or persisted evaluation history; do not publicly deploy this version without appropriate controls.
