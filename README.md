# Enterprise Agentic RAG

**An AI chatbot that answers technical questions about Kubernetes, Intel hardware, and enterprise networking, using only a trusted knowledge base, and shows you the sources behind every answer.**

Ask it a question in plain English, for example:

- *"How do I start Redis for a Kubernetes work queue?"*
- *"How do I configure a Horizontal Pod Autoscaler?"*

It searches the technical documents, picks the passages that matter, and writes an answer grounded in them, instead of guessing from the model's general memory. Every response comes with the **source documents** used, so you can verify it.

---

## What Problem Does It Solve?

A general-purpose LLM can sound confident and still be wrong (hallucination), and it knows nothing about your private documents. This project uses **RAG (Retrieval-Augmented Generation)**:

1. **Retrieve**: find the most relevant parts of the documents for the question.
2. **Augment**: give those parts to the LLM as context.
3. **Generate**: the LLM answers from that context only.

The knowledge base deliberately mixes **trusted technical documents** with **irrelevant "noisy" documents**, to prove the system can ignore distractions and still retrieve the right information.

---

## How a Question Is Answered

```mermaid
graph TD
    User((User)) --> UI[Streamlit Chat UI]
    UI --> API[FastAPI /query]
    API --> Guard{NeMo Guardrails}
    Guard -->|Unsafe or off-topic| UI
    Guard -->|Safe| Planner{Planner}
    Planner -->|Small talk| Responder[Responder]
    Planner -->|Technical question| Retriever[Retriever: hybrid search on Qdrant]
    Retriever --> Reranker[Jina Reranker]
    Reranker --> Responder
    Responder --> UI
    Responder -.-> Memory[(Conversation memory: Neon Postgres)]
```

1. **Guardrails**: unsafe, off-topic, jailbreak, and prompt-injection inputs are blocked before any retrieval or LLM cost.
2. **Planner**: decides whether the message is casual conversation or a technical question, and rewrites technical questions into better search queries using the conversation history.
3. **Retriever**: runs **hybrid search** in Qdrant (dense semantic embeddings + sparse keyword matching) so both meaning and exact terms (commands, model numbers, protocol names) are found.
4. **Reranker**: Jina Reranker reorders the candidates by true relevance, pushing noisy documents down.
5. **Responder**: the LLM writes the final answer from the top passages, and the API returns the answer, the reasoning steps, and the sources.

Conversations are remembered per `thread_id`, so follow-up questions like *"and how do I scale it?"* work.

---

## Key Features

- **Agentic workflow**: LangGraph planner → retriever → responder with persistent conversation memory.
- **Hybrid search + reranking**: dense + sparse retrieval in Qdrant, then Jina reranking.
- **Guardrails**: NeMo Guardrails (Colang) filter unsafe input before it reaches the pipeline.
- **LLM gateway**: Portkey handles routing, caching, and provider fallback (OpenAI with Anthropic fallback).
- **Async API**: FastAPI `/query` endpoint with async execution.
- **Embeddings**: Jina `jina-embeddings-v3` (1024-dim), with a local `mxbai-embed-large-v1` fallback.
- **Local document parsing**: PDF, HTML, TXT, DOCX, and PPTX parsed on-device, with no external OCR service.
- **Production readiness**: bearer-token auth, Redis rate limiting (Upstash), retries with backoff, `/health` and `/ready` probes.
- **Observability**: Pydantic Logfire, LangSmith tracing, and Prometheus `/metrics`.
- **Evaluation**: RAGAS evaluation suite with a Streamlit demo and a headless runner.
- **Deployment**: Docker, AWS ECS Fargate, and GitHub Actions CI/CD.

---

## Evaluation Results

Measured with RAGAS on a golden dataset (averages):

| Metric | Score | What it measures |
|--------|-------|------------------|
| Context Precision | **0.95** | Retrieved passages are relevant and ranked well |
| Answer Relevancy | **0.93** | The answer addresses the question |
| Context Recall | **0.88** | All the information needed was retrieved |
| Faithfulness | **0.77** | The answer is supported by the retrieved context |

---

## Tech Stack

| Layer | Technology |
|-------|-----------|
| API | FastAPI |
| Orchestration | LangChain + LangGraph |
| LLMs | OpenAI `gpt-5-mini` with Anthropic fallback via Portkey |
| Guardrails | NeMo Guardrails |
| Vector DB | Qdrant Cloud (hybrid search) |
| Reranking | Jina Reranker (`jina-reranker-v3`) |
| Embeddings | Jina `jina-embeddings-v3` (1024-dim) + local mxbai fallback |
| Memory | Neon Postgres (LangGraph checkpointer) |
| Rate limiting | Upstash Redis |
| Document parsing | pypdf + pdfplumber |
| Observability | Pydantic Logfire, LangSmith, Prometheus |
| Evaluation | RAGAS |
| UI | Streamlit |
| Deployment | Docker, AWS ECS Fargate, GitHub Actions |

---

## Project Structure

```text
├── app/
│   ├── agents/          # LangGraph state, graph, and Planner/Retriever/Responder nodes
│   ├── gateway/         # Portkey LLM gateway clients
│   ├── guardrails/      # NeMo Guardrails initialization and rules
│   ├── ingestion/       # Document loaders, chunking, and indexing into Qdrant
│   ├── services/        # Embeddings, Qdrant search, reranking, health checks
│   ├── config.py        # Centralized environment settings
│   └── main.py          # FastAPI entrypoint (/query, /health, /ready, /metrics)
├── ui/                  # Streamlit chat interface
├── evals/               # RAGAS evaluation suite + Streamlit demo
├── DATA/                # Knowledge base: true_data (trusted) and noisy_data (distractors)
├── processed_data/      # Generated chunk metadata (intermediate output)
├── tests/               # pytest: auth, rate limit, retry, health, memory, metrics
├── scripts/             # AWS deployment helpers and load testing
├── .aws/                # ECS task definitions
├── .github/workflows/   # CI (lint + tests) and CD (build + deploy)
└── Dockerfile
```

---

## Getting Started

### 1. Install dependencies

```powershell
python -m venv .venv
.\.venv\Scripts\activate
pip install -r requirements.txt
```

### 2. Configure environment

Copy `.env.example` to `.env` and fill in your keys:

```env
# LLM
OPENAI_API_KEY = "..."
PORTKEY_API_KEY = "..."

# Embeddings + Reranker
JINA_API_KEY = "..."

# Vector DB
QDRANT_API_KEY = "..."
QDRANT_CLUSTER_ENDPOINT = "https://your-cluster.cloud.qdrant.io:6333"

# Conversation memory (Neon) and rate limiting (Upstash Redis)
NEON_DB_URL = "postgresql://user:password@host.neon.tech/enterprise_rag?sslmode=require"
UPSTASH_REDIS_REST_URL = "https://your-db.upstash.io"
UPSTASH_REDIS_REST_TOKEN = "your-upstash-token"

# API safety
RAG_API_KEY = ""                 # set in production to require bearer auth
RATE_LIMIT_PER_MINUTE = 20

# Observability
LOGFIRE_TOKEN = "..."
LANGSMITH_API_KEY = "..."
LANGSMITH_PROJECT = "enterprise_rag"
LANGSMITH_TRACING = true
LANGSMITH_ENDPOINT = https://api.smith.langchain.com

# Evals
JUDGE_OPENAI_API_KEY = "..."

# Backend URL for the Streamlit UI
BACKEND_URL = "http://localhost:8000"
```

### 3. Ingest the documents

Parses everything in `DATA/`, chunks it, saves metadata to `processed_data/`, and indexes the vectors into Qdrant.

```powershell
python -m app.ingestion.processor DATA --wipe
```

> `--wipe` drops and recreates the Qdrant collection. Omit it to append.

### 4. Run the app

Optional: verify all external connections first.

```powershell
python -m app.services.health.connection_checker
```

```powershell
# Terminal 1: FastAPI backend
uvicorn app.main:app --reload --port 8000

# Terminal 2: Streamlit chat UI
streamlit run ui/app.py
```

### 5. Query the API

```powershell
curl -X POST "http://localhost:8000/query" `
  -H "Content-Type: application/json" `
  -d '{"q": "How do I start Redis for a Kubernetes work queue?", "thread_id": "user-1"}'
```

Response shape:

```json
{
  "question": "...",
  "answer": "...",
  "thought_process": ["..."],
  "status": "...",
  "sources": ["..."]
}
```

Reuse the same `thread_id` to continue a conversation.

### 6. Run the evaluations

```powershell
# Headless runner (requires the backend on :8000)
python -m evals.run_evals

# Or the Streamlit demo
streamlit run evals/app.py
```

### 7. Run the tests

```powershell
ruff check app tests evals
ruff format --check app tests evals

$env:LOGFIRE_IGNORE_NO_CONFIG=1
pytest tests/
```

---

*Built for enterprise document intelligence: grounded answers, safe inputs, and measurable quality.*
