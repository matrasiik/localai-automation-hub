# LocalAI Automation Hub

A production-ready, privacy-first automation platform built with **n8n**, **Ollama** (local LLM), and **Qdrant** (vector database). All AI runs locally — no cloud APIs, no data leaving your machine, zero ongoing cost.

## What It Does

Three practical automation workflows that demonstrate the full RAG (Retrieval-Augmented Generation) pattern:

| Workflow | What it solves |
|----------|---------------|
| **Document Ingestion Pipeline** | Feed any text into an AI-searchable knowledge base via a REST API |
| **RAG Chat Interface** | Ask questions in natural language — AI answers using only your documents |
| **Daily AI Digest** | Automatically summarizes tech news every morning and sends it to Discord/Telegram |

## Architecture

```
┌─────────────────────────────────────────────────────┐
│                   n8n (port 5678)                   │
│  Workflow orchestration — no-code automation engine │
└──────────┬──────────────┬──────────────┬────────────┘
           │              │              │
    ┌──────▼──────┐ ┌─────▼─────┐ ┌────▼────────────┐
    │   Ollama    │ │  Qdrant   │ │   PostgreSQL    │
    │  port 11434 │ │ port 6333 │ │   port 5432     │
    │  llama3.2   │ │  Vector   │ │  n8n metadata   │
    │  nomic-     │ │  Store    │ │                 │
    │  embed-text │ │  (RAG)    │ │                 │
    └─────────────┘ └───────────┘ └─────────────────┘
```

## Stack

- **[n8n](https://n8n.io)** — visual workflow automation (400+ integrations)
- **[Ollama](https://ollama.ai)** — local LLM runtime
  - `llama3.2` — chat & reasoning
  - `nomic-embed-text` — text embeddings for RAG
- **[Qdrant](https://qdrant.tech)** — vector database for semantic search
- **PostgreSQL** — n8n workflow & execution storage
- **Docker Compose** — single-command deployment

## Quick Start

**Prerequisites:** Docker Desktop, 8 GB RAM (16 GB recommended for GPU)

```bash
# 1. Clone the repo
git clone https://github.com/YOUR_USERNAME/localai-automation-hub
cd localai-automation-hub

# 2. Configure environment
cp .env.example .env
# Edit .env — change passwords and encryption keys

# 3. Start all services (CPU mode)
docker compose --profile cpu up -d

# 4. Wait ~2 minutes for Ollama to pull models, then open:
# n8n UI:      http://localhost:5678
# Qdrant UI:   http://localhost:6333/dashboard
```

> **GPU users:** Replace `cpu` with `gpu-nvidia` or `gpu-amd` for faster inference.

## Workflow Guide

### Workflow 1 — Document Ingestion Pipeline

Exposes a REST endpoint. POST any text document and it gets split into chunks, embedded, and stored in Qdrant.

```bash
# Ingest a document
curl -X POST http://localhost:5678/webhook/ingest \
  -H "Content-Type: application/json" \
  -d '{
    "text": "Your document text here. Can be an article, FAQ, manual, anything.",
    "source": "my-document.txt"
  }'

# Response:
# {"status":"ok","message":"Document ingested successfully","source":"my-document.txt"}
```

Activate the workflow in n8n UI before testing.

---

### Workflow 2 — RAG Chat Interface

Open the n8n chat widget and ask questions. The AI agent retrieves the top 5 relevant document chunks from Qdrant and uses `llama3.2` to generate a grounded answer.

**Access:** n8n UI → Workflow 02 → "Chat" button (top right)

The agent uses conversation memory — it remembers context within a session.

---

### Workflow 3 — Daily AI Digest

Runs every weekday at 08:00. Fetches articles from HackerNews, The Verge, and Ars Technica, summarizes each with `llama3.2` in Polish, then sends the digest to a Discord webhook.

**Setup:**
1. Create a Discord server → Edit channel → Integrations → Webhooks → Copy URL
2. In n8n: create a Variable named `WEBHOOK_URL` with the Discord URL
3. Activate the workflow

**Manual test:** Open the workflow → click "Test workflow" to trigger immediately.

## Project Structure

```
localai-automation-hub/
├── docker-compose.yml              # Full infrastructure stack
├── .env.example                    # Environment variable template
├── n8n/
│   └── demo-data/
│       ├── credentials/            # Pre-configured Ollama & Qdrant credentials
│       │   ├── xHuYe0MDGOs9IpBW.json   # Ollama API
│       │   └── sFfERYppMeBnFNeA.json   # Qdrant API
│       └── workflows/              # Importable workflow definitions
│           ├── 01_document_ingestion.json
│           ├── 02_rag_chat.json
│           └── 03_daily_digest.json
├── shared/                         # Folder accessible inside n8n container
└── docs/
    └── screenshots/                # Demo screenshots
```

## Key Design Decisions

**Why local LLM?** Privacy-first — documents never leave your infrastructure. Eliminates per-token costs at scale.

**Why n8n?** Visual workflow builder with 400+ native integrations. Export/import workflows as JSON enables version control and reproducibility.

**Why Qdrant?** Purpose-built vector database with filtering, payload storage, and a clean REST API. Supports both cosine and dot-product similarity.

**Why nomic-embed-text?** Lightweight embedding model (274M params) with strong benchmark performance — ideal for a CPU deployment where speed matters.

## Extending the Workflows

- **Add a PDF ingestion endpoint:** Use n8n's "Extract from File" node before the text splitter
- **Add more RSS sources:** Edit the "RSS Sources" code node in Workflow 3
- **Swap the LLM:** Change the model name in any Ollama node (`mistral`, `phi3`, `gemma2`, etc.)
- **Add Telegram notifications:** Replace the Discord HTTP node with n8n's native Telegram node

## License

MIT
