# Chatbot Charia — Multi-Agent RAG Pipeline for Islamic Knowledge

[![Python](https://img.shields.io/badge/Python-3.11%2B-blue?logo=python&logoColor=white)](https://python.org)
[![License](https://img.shields.io/badge/License-MIT-green)](LICENSE)
[![Version](https://img.shields.io/badge/Version-0.1.0-informational)](https://github.com/oblackx/chatbot-chariaa)
[![Docker](https://img.shields.io/badge/Docker-Ready-blue?logo=docker&logoColor=white)](https://docker.com)

> **Production-grade multi-agent RAG system** built with LangGraph, pgvector, and PostgreSQL for semantic search and conversational AI over Islamic texts (Quran, Hadith).

---

## 🎯 Why This Exists

Most RAG demos are simple retrieval + generation. This project demonstrates a **production-ready multi-agent pipeline**:

- **Agentic orchestration** with LangGraph for complex conversation flows
- **Hybrid retrieval** (dense + sparse + reranking) for high-precision results
- **Multilingual support** — Arabic/English with proper embedding models
- **Scalable architecture** — Docker, pgvector, Ollama for local LLMs
- **Observable** — Structured logging, tracing, metrics

---

## 🏗 Architecture

```
┌─────────────────────────────────────────────────────────────────────┐
│                        chatbot-chariaa                              │
├─────────────────────────────────────────────────────────────────────┤
│  Frontend (Streamlit)  │  LangGraph Orchestration  │  Data Layer   │
│  ──────────────────    │  ──────────────────────   │  ─────────    │
│  - Web UI              │  - Query Router           │  - PostgreSQL │
│  - Terminal CLI        │  - Retriever Agent        │  - pgvector   │
│                        │  - Generator Agent        │  - BM25 tsv   │
│                        │  - Validator Agent        │  - Ollama     │
└─────────────────────────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.11+**
- **Docker Desktop** (for PostgreSQL + pgvector)
- **Ollama** (for local LLMs & embeddings)
- **Git**

### Installation

```bash
# Clone repository
git clone https://github.com/oblackx/chatbot-chariaa.git
cd chatbot-chariaa

# Install uv (fast Python package manager)
pip install uv

# Install dependencies
uv sync

# Configure environment
cp .env.example .env
# Edit .env with your settings
```

### Start Services

```bash
# Start PostgreSQL with pgvector
docker compose up -d

# Pull required models (first run only)
ollama pull qwen3:8b          # Chat model
ollama pull bge-m3            # Embedding model
```

### Initialize Database & Import Data

```bash
# Create tables, indexes, and import Quran + Hadith data
uv run python rag/database.py
uv run python rag/create_normalize_function.py
uv run python data/import_quran.py
uv run python data/import_bukhari.py
```

### Run the Chatbot

```bash
# Web UI (recommended) — elegant "Mosque" themed interface
uv run streamlit run app.py
# Opens http://localhost:8501

# Terminal mode
uv run python main.py
```

---

## 🔧 Configuration

Key environment variables (`.env`):

| Variable | Description | Default |
|----------|-------------|---------|
| `DB_HOST` | PostgreSQL host | `localhost` |
| `DB_PORT` | PostgreSQL port | `5432` |
| `DB_USER` | Database user | `postgres` |
| `DB_PASSWORD` | Database password | — |
| `DB_NAME` | Database name | `charia_db` |
| `OLLAMA_BASE_URL` | Ollama API endpoint | `http://localhost:11434` |
| `OLLAMA_MODEL` | Chat model | `qwen3:8b` |
| `OLLAMA_EMBED_MODEL` | Embedding model | `bge-m3` |

---

## 🧠 Multi-Agent Pipeline

| Agent | Role |
|-------|------|
| **Query Router** | Classifies intent, routes to specialized handlers |
| **Retriever Agent** | Hybrid search (dense pgvector + sparse BM25 + cross-encoder rerank) |
| **Generator Agent** | Synthesizes answers with citations from sources |
| **Validator Agent** | Checks faithfulness, hallucination detection |

---

## 📊 Evaluation

Run the built-in evaluation suite:

```bash
# Install rag-eval-toolkit
pip install git+https://github.com/oblackx/rag-eval-toolkit.git

# Evaluate retrievers
rag-eval eval run --dataset hotpotqa --retriever hybrid --top-k 10
rag-eval eval compare --dataset msmarco --retrievers dense,sparse,hybrid,reranked
```

---

## 📁 Project Structure

```
chatbot-chariaa/
├── app.py                 # Streamlit web UI
├── main.py                # Terminal CLI entry
├── pyproject.toml         # Project config (uv)
├── uv.lock                # Locked dependencies
├── .env.example           # Environment template
├── docker-compose.yml     # PostgreSQL + pgvector
├── agents/                # LangGraph agent definitions
├── data/                  # Import scripts + raw data
├── graph/                 # LangGraph workflows
├── rag/                   # RAG pipeline (retrievers, embeddings)
└── requirements.txt       # pip fallback
```

---

## 🛠 Development

```bash
# Install dev dependencies
uv sync --dev

# Run tests
pytest

# Lint & format
ruff check .
ruff format .

# Type check
mypy .
```

---

## 📄 License

MIT License – see [LICENSE](LICENSE) for details.

---

## 👤 Author

**Mohammed Amine ELBOUHALI**  
Computer Engineering Student | Full-Stack & AI/RAG Developer  
GitHub: [@oblackx](https://github.com/oblackx)  
Email: amineelbouhali6@gmail.com