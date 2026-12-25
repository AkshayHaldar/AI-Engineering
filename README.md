# AI Engineering Roadmap
[![Python 3.11+](https://img.shields.io/badge/Python-3.11+-3776AB?style=flat&logo=python&logoColor=white)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)
[![Architecture: LangGraph](https://img.shields.io/badge/Orchestration-LangGraph-orange)](https://github.com/langchain-ai/langgraph)
[![Status: Active](https://img.shields.io/badge/Status-In%20Active%20Development-success)]()

A structured, production-first **AI Engineering** repository and implementation log. Every module follows a **primitives-first** discipline: build core mechanics in pure Python/NumPy before adopting orchestration frameworks, benchmark retrieval and model behavior with real metrics, and ship defensible checkpoint systems.

---

## 📊 Curriculum Progress

Full checklist & syllabus: **[ROADMAP_TRACKER.md](./ROADMAP_TRACKER.md)**

| Module | Focus Area | Progress | Module Guide |
|---|---|---:|---|
| `01-llms-and-rag/` | LLM Core, APIs, Vector Search & Production RAG | `0 / 9` | [Module 1 Roadmap](./01-llms-and-rag/README.md) |
| `02-agents-and-orchestration/` | Function Calling, Structured Outputs, LangGraph & MCP | `0 / 11` | [Module 2 Roadmap](./02-agents-and-orchestration/README.md) |
| `03-llmops-and-eval/` | vLLM, FastAPI, Tracing, Ragas, LLM-as-a-Judge & CI/CD | `0 / 11` | [Module 3 Roadmap](./03-llmops-and-eval/README.md) |
| `04-safety-and-guardrails/` | OWASP LLM Top 10, Red Teaming, NeMo Guardrails & Governance | `0 / 6` | [Module 4 Roadmap](./04-safety-and-guardrails/README.md) |
| `05-ml-foundations/` | Scikit-Learn Pipelines, Great Expectations, MLflow, DVC & Drift | `0 / 8` | [Module 5 Roadmap](./05-ml-foundations/README.md) |

---

## 🎯 Active Focus: Module 1 — LLMs & RAG

| # | Topic | Engineering Deliverable | Status |
|---|---|---|---|
| 1.1 | [LLM Fundamentals](./01-llms-and-rag/01-llm-fundamentals/README.md) | BPE tokenizer inspector & context/cost budget CLI | ⬜ Not Started |
| 1.2 | [Prompt Engineering for Devs](./01-llms-and-rag/02-prompt-engineering/README.md) | Delimiter-isolated prompt templates & regression suite | ⬜ Not Started |
| 1.3 | [Working with LLM APIs](./01-llms-and-rag/03-llm-apis/README.md) | Async multi-provider client (OpenAI / Claude / Gemini) with retry & backoff | ⬜ Not Started |
| 1.4 | [Embeddings & Semantic Search](./01-llms-and-rag/04-embeddings-and-semantic-search/README.md) | Pure-NumPy cosine/dot-product semantic search engine | ⬜ Not Started |
| 1.5 | [Vector Databases](./01-llms-and-rag/05-vector-databases/README.md) | Local Chroma/Qdrant index with strict metadata filtering | ⬜ Not Started |
| 1.6 | [Basic RAG](./01-llms-and-rag/06-basic-rag/README.md) | End-to-end Naive RAG in raw Python + failure-mode analysis | ⬜ Not Started |
| 1.7 | [Document Processing & Chunking](./01-llms-and-rag/07-document-processing-and-chunking/README.md) | Structure-aware recursive/semantic chunker with PDF & table support | ⬜ Not Started |
| 1.8 | [Advanced Retrieval](./01-llms-and-rag/08-advanced-retrieval/README.md) | Hybrid Search (Dense + BM25), RRF, Query Rewriting & Cross-Encoder Re-ranking | ⬜ Not Started |
| 🚩 | **[Checkpoint Project 1](./projects/01-production-rag-engine/README.md)** | Production Multi-Document RAG Engine with Citations & Golden Evals | ⬜ Not Started |

---

## 🧭 Repository Layout

| Directory | Purpose |
|---|---|
| [`01-llms-and-rag/`](./01-llms-and-rag/README.md) | Hands-on implementations & labs for Module 1 |
| [`02-agents-and-orchestration/`](./02-agents-and-orchestration/README.md) | Autonomous agents, tool use, LangGraph & MCP servers |
| [`03-llmops-and-eval/`](./03-llmops-and-eval/README.md) | Serving, observability, automated evals & CI/CD gates |
| [`04-safety-and-guardrails/`](./04-safety-and-guardrails/README.md) | Threat models, red-teaming tests & guardrails |
| [`05-ml-foundations/`](./05-ml-foundations/README.md) | Classical ML pipelines, versioning & drift monitoring |
| [`projects/`](./projects/README.md) | End-of-module capstone projects |
| [`notes/`](./notes/README.md) | Architecture notes, trade-off analyses & interview prep |

---

## ⚡ Engineering Operating Model

1. **Learn:** Understand model mechanics, system trade-offs, and failure modes before writing boilerplate.
2. **Code:** Implement core components from raw primitives first (`tiktoken`, `httpx`/SDKs, `numpy`, `rank_bm25`) before using abstractions.
3. **Critique:** Review every module for edge cases—token overflow, rate limits, unnormalized vectors, filter traps, and hallucination vectors.
4. **Measure & Ship:** Prove improvements with retrieval/eval metrics (`Recall@k`, `MRR`, faithfulness) and document decisions.

---

## 🛠️ Local Setup

```bash
# 1. Clone and enter workspace
git clone https://github.com/AkshayHaldar/AI-Engineering.git
cd AI-Engineering

# 2. Create and activate Python 3.11+ virtual environment
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Git Bash / Linux / macOS: source .venv/bin/activate

# 3. Configure environment variables
cp .env.example .env
```
