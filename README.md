# AI Engineering

[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Orchestration](https://img.shields.io/badge/Orchestration-LangGraph-1C3C3C?style=flat-square)](https://github.com/langchain-ai/langgraph)
[![License](https://img.shields.io/badge/License-MIT-EAB308?style=flat-square)](./LICENSE)
[![Status](https://img.shields.io/badge/Status-In%20Active%20Development-2EA44F?style=flat-square)](#curriculum-progress)

A production-oriented **AI Engineering** workspace and implementation log. Every module follows a **primitives-first** discipline: build core mechanics in pure Python and NumPy before adopting orchestration frameworks, benchmark retrieval and model quality with explicit metrics, and ship end-of-module capstone systems.

---

## Curriculum Progress

Full checklist and syllabus: **[ROADMAP_TRACKER.md](./ROADMAP_TRACKER.md)**

| Module | Focus Area | Progress | Specification |
| :--- | :--- | ---: | :--- |
| `01-llms-and-rag/` | LLM Core, APIs, Vector Search & Production RAG | `0 / 9` | [Module 01 Guide](./01-llms-and-rag/README.md) |
| `02-agents-and-orchestration/` | Tool Use, Structured Outputs, LangGraph & MCP | `0 / 11` | [Module 02 Guide](./02-agents-and-orchestration/README.md) |
| `03-llmops-and-eval/` | vLLM, FastAPI, Tracing, Ragas, LLM-as-a-Judge & CI/CD | `0 / 11` | [Module 03 Guide](./03-llmops-and-eval/README.md) |
| `04-safety-and-guardrails/` | OWASP LLM Top 10, Red Teaming, Guardrails & Governance | `0 / 6` | [Module 04 Guide](./04-safety-and-guardrails/README.md) |
| `05-ml-foundations/` | Scikit-Learn Pipelines, Data Quality, MLflow, DVC & Drift | `0 / 8` | [Module 05 Guide](./05-ml-foundations/README.md) |

---

## Active Focus: Module 01 — LLMs & RAG

| Unit | Topic | Engineering Deliverable | Status |
| :--- | :--- | :--- | :--- |
| **1.1** | [LLM Fundamentals](./01-llms-and-rag/README.md#11-llm-fundamentals) | BPE tokenizer inspector & context/cost budget CLI | Not Started |
| **1.2** | [Prompt Engineering for Devs](./01-llms-and-rag/README.md#12-prompt-engineering-for-developers) | Delimiter-isolated prompt templates & regression harness | Not Started |
| **1.3** | [Working with LLM APIs](./01-llms-and-rag/README.md#13-working-with-llm-apis) | Async multi-provider client (OpenAI / Claude / Gemini) with retry & backoff | Not Started |
| **1.4** | [Embeddings & Semantic Search](./01-llms-and-rag/README.md#14-embeddings-and-semantic-search) | Pure-NumPy cosine/dot-product semantic search engine | Not Started |
| **1.5** | [Vector Databases](./01-llms-and-rag/README.md#15-vector-databases) | Local Chroma/Qdrant index with strict metadata filtering | Not Started |
| **1.6** | [Basic RAG](./01-llms-and-rag/README.md#16-basic-retrieval-augmented-generation-rag) | End-to-end Naive RAG in raw Python & failure-mode baseline | Not Started |
| **1.7** | [Document Processing & Chunking](./01-llms-and-rag/README.md#17-document-processing-and-chunking) | Structure-aware token chunker with PDF & table support | Not Started |
| **1.8** | [Advanced Retrieval](./01-llms-and-rag/README.md#18-advanced-retrieval) | Hybrid Search (Dense + BM25), RRF, Query Rewriting & Cross-Encoder Re-ranking | Not Started |
| **CP1** | [Production Multi-Document RAG Engine](./projects/01-production-rag-engine/README.md) | Capstone RAG service with citations, abstention & golden evals | Not Started |

---

## Repository Layout

| Directory | Purpose | Guide |
| :--- | :--- | :--- |
| `01-llms-and-rag/` | LLM fundamentals, APIs, vector search & production retrieval | [README](./01-llms-and-rag/README.md) |
| `02-agents-and-orchestration/` | Tool calling, structured outputs, LangGraph & MCP servers | [README](./02-agents-and-orchestration/README.md) |
| `03-llmops-and-eval/` | Model serving, observability, automated evals & CI/CD gates | [README](./03-llmops-and-eval/README.md) |
| `04-safety-and-guardrails/` | Threat models, red-teaming suites & guardrail enforcement | [README](./04-safety-and-guardrails/README.md) |
| `05-ml-foundations/` | Classical ML pipelines, versioning & drift monitoring | [README](./05-ml-foundations/README.md) |
| `projects/` | End-of-module capstone implementations | [README](./projects/README.md) |
| `notes/` | Architecture notes, trade-off logs & postmortems | [README](./notes/README.md) |

---

## Engineering Operating Model

1. **Learn:** Study underlying mechanics, system trade-offs, and production failure modes before writing boilerplate.
2. **Code:** Implement core components from raw primitives (`tiktoken`, `httpx`/SDKs, `numpy`, `rank_bm25`) prior to adopting abstractions.
3. **Critique:** Review every module for edge cases—token truncation, rate-limit bursts, unnormalized vectors, filter traps, and injection surfaces.
4. **Measure & Ship:** Prove quality gains with explicit metrics (`Recall@k`, `MRR`, faithfulness, latency) and document architectural decisions.

---

## Local Setup

```bash
# 1. Clone and enter the repository
git clone https://github.com/AkshayHaldar/AI-Engineering.git
cd AI-Engineering

# 2. Create and activate a Python 3.11+ virtual environment
python -m venv .venv
# Windows PowerShell: .venv\Scripts\Activate.ps1
# Git Bash / Linux / macOS: source .venv/bin/activate

# 3. Configure API keys
cp .env.example .env
```
