# Module 01: Large Language Models & Retrieval-Augmented Generation

[![Module](https://img.shields.io/badge/Module-01%20%E2%80%94%20LLMs%20%26%20RAG-0A66C2?style=flat-square)](#)
[![Units](https://img.shields.io/badge/Units-8%20Labs%20%2B%201%20Capstone-2EA44F?style=flat-square)](#curriculum--resource-index)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Not%20Started-lightgrey?style=flat-square)](#curriculum--resource-index)

Production-first curriculum covering language model internals, resilient API integration, vector representations, document ingestion, and multi-stage retrieval systems. Every layer is implemented from raw Python and NumPy primitives before adopting orchestration frameworks, then validated against measurable retrieval benchmarks.

---

## Target Outcomes

Upon completing this module, you should be able to:
- Budget token usage, context windows, and inference latency across model providers.
- Design structured, delimiter-isolated prompts resistant to untrusted input injection.
- Build fault-tolerant async LLM clients with streaming, bounded concurrency, and retry/backoff policies.
- Implement dense semantic search in pure NumPy and configure ANN indexes with metadata filtering.
- Diagnose why naive RAG degrades in production and eliminate those failure modes using structure-aware chunking, hybrid search (Dense + BM25), Reciprocal Rank Fusion (RRF), and Cross-Encoder re-ranking.

---

## Curriculum & Resource Index

| Unit | Topic | Primary Video | Course / Technical Guide | Implementation | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **1.1** | [LLM Fundamentals](#11-llm-fundamentals) | [Intro to Large Language Models — Andrej Karpathy](https://youtu.be/zjkBMFhNj_g?si=dd3SjEUKROLJsnH0) | [Hugging Face LLM Course (Chapter 1)](https://huggingface.co/learn/llm-course/chapter1/1) | `01_llm_fundamentals/` | Not Started |
| **1.2** | [Prompt Engineering for Developers](#12-prompt-engineering-for-developers) | [Prompt Engineering Guide](https://youtu.be/2BpCk4d2Cc0?si=gG9h9BLjKm45Z-a7) | [DeepLearning.AI — ChatGPT Prompt Engineering](https://www.deeplearning.ai/courses/chatgpt-prompt-eng) | `02_prompt_engineering/` | Not Started |
| **1.3** | [Working with LLM APIs](#13-working-with-llm-apis) | [Working with LLM APIs](https://youtu.be/-A7njXsJl5M?si=QESXJajkNvfYQxgu) | [Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system) · [OpenAI / Claude / Gemini API Guide](https://machinelearningplus.com/gen-ai/llm-api-call-openai-claude-gemini/) | `03_llm_apis/` | Not Started |
| **1.4** | [Embeddings & Semantic Search](#14-embeddings-and-semantic-search) | [Embeddings & Semantic Search](https://youtu.be/viZrOnJclY0?si=YyGuvdZY0UIIM-Yx) | [DeepLearning.AI — Google Cloud Vertex AI](https://www.deeplearning.ai/courses/google-cloud-vertex-ai) | `04_embeddings_search/` | Not Started |
| **1.5** | [Vector Databases](#15-vector-databases) | [Vector Databases Explained](https://youtu.be/gl1r1XV0SLw?si=JdbhYaCJ8KDavHMv) | [Building Applications with Vector Databases](https://www.deeplearning.ai/courses/building-applications-vector-databases) | `05_vector_databases/` | Not Started |
| **1.6** | [Basic RAG](#16-basic-retrieval-augmented-generation-rag) | [Retrieval-Augmented Generation](https://youtu.be/sVcwVQRHIc8?si=saSw7K16IWyJEsYE) | [LangChain: Chat with Your Data (Document Loading)](https://learn.deeplearning.ai/courses/langchain-chat-with-your-data/lesson/snbj5/document-loading) | `06_basic_rag/` | Not Started |
| **1.7** | [Document Processing & Chunking](#17-document-processing-and-chunking) | [The 5 Levels of Text Splitting](https://youtu.be/8OJC21T2SL4?si=f3IRN_4ZIKTBwejr) | [Preprocessing Unstructured Data for LLM Apps](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications) | `07_chunking/` | Not Started |
| **1.8** | [Advanced Retrieval](#18-advanced-retrieval) | [Advanced Retrieval Techniques](https://youtu.be/_ZHM4wsUwPs?si=4QjtgSI2inSXRmiR) | [DeepLearning.AI — Advanced Retrieval for AI](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai) | `08_advanced_retrieval/` | Not Started |
| **CP1** | [Capstone: Production RAG Engine](#checkpoint-project-1-production-multi-document-rag-engine) | — | Integrated System Specification | [`projects/01-production-rag-engine/`](../projects/01-production-rag-engine/README.md) | Not Started |

---

## Reference Retrieval Architecture

By the end of Unit 1.8, all components compose into the two-stage hybrid retrieval pipeline below:

```mermaid
flowchart LR
    subgraph Ingestion["Offline Ingestion Pipeline"]
        D["Heterogeneous Docs (PDF, MD, Tables)"] --> P["1.7 Structure-Aware Chunker + Metadata"]
        P --> V["1.4 / 1.5 Dense Vector Store (HNSW)"]
        P --> B["1.8 Sparse Lexical Index (BM25)"]
    end

    subgraph Retrieval["Online Query & Generation Pipeline"]
        Q["User Query"] --> QR["1.8 Query Rewriting / Expansion"]
        QR --> V
        QR --> B
        V --> RRF["1.8 Reciprocal Rank Fusion (RRF)"]
        B --> RRF
        RRF --> RR["1.8 Cross-Encoder Re-ranker (Top-K -> Top-N)"]
        RR --> G["1.2 / 1.3 Grounded LLM Synthesis + Citations"]
    end
```

---

## Engineering Standards & Evaluation Protocol

All labs in this module adhere to four production engineering constraints:

1. **Primitives Before Frameworks** — Core algorithms (tokenization budgets, retry/backoff loops, NumPy cosine similarity, recursive splitting, BM25 + RRF) are built from scratch before comparing against high-level SDKs.
2. **Typed Interfaces & Unit Tests** — Every lab exposes typed Python modules (`dataclasses` / Pydantic) with `pytest` coverage over failure and edge cases rather than isolated notebook scripts.
3. **Failure-Mode Driven Iteration** — Naive implementations are benchmarked first to expose concrete defects (context overflow, rate-limit bursts, post-filtering drops, split tables, lexical misses).
4. **Quantitative Progression** — Starting at Unit 1.6, all retrieval changes are evaluated against a fixed golden Q&A dataset:

| Stage | Pipeline Configuration | Primary Metric Tracked | Expected Bottleneck Addressed |
| :--- | :--- | :--- | :--- |
| Baseline (`1.6`) | Fixed-size chunks + Dense Top-K | `Recall@k`, Abstention Rate | Establishes baseline; exposes split tables & exact-term misses |
| Ingestion (`1.7`) | Token-aware + Structure/Header Injection | `Recall@k` delta vs. `1.6` | Eliminates broken tables, lost section context & mid-sentence splits |
| Retrieval (`1.8`) | Query Rewrite + Dense/BM25 RRF + Cross-Encoder | `Recall@k`, `MRR`, Latency (ms) | Resolves vocabulary mismatch and lifts precision in top-5 context |

---

## Unit Specifications

### 1.1 LLM Fundamentals

> Understand tokenization mechanics, context-window accounting, autoregressive decoding, and sampling parameters before writing model integrations.

- **References**
  - Video: [Intro to Large Language Models — Andrej Karpathy](https://youtu.be/zjkBMFhNj_g?si=dd3SjEUKROLJsnH0)
  - Course: [Hugging Face LLM Course — Chapter 1](https://huggingface.co/learn/llm-course/chapter1/1)
- **Core Concepts & Failure Modes**
  - Byte-Pair Encoding (BPE) subword splitting and token inflation across code, JSON, whitespace, numbers, and non-English text.
  - Strict context budgeting (`input_tokens + reserved_output_tokens <= model_context_limit`) to prevent silent truncation.
  - Autoregressive generation, prefill vs. decode latency, and KV-cache memory scaling.
  - Sampling dynamics (`temperature`, `top_p`, `top_k`) and why `temperature=0` does not guarantee bitwise determinism across hosted APIs.
- **Deliverable (`01_llm_fundamentals/`)**
  - CLI **Tokenizer & Context Budget Inspector** (`tiktoken`) that profiles token-to-character ratios, estimates request cost across models, and flags budget overflows.
- **Verification Criteria**
  - Uses exact tokenizer counts (no character-heuristic approximations).
  - Unit tests cover empty inputs, multi-byte Unicode/emojis, JSON payloads, and context-limit boundary violations.

---

### 1.2 Prompt Engineering for Developers

> Treat prompts as versioned software contracts with explicit input boundaries and deterministic output schemas.

- **References**
  - Video: [Prompt Engineering Guide](https://youtu.be/2BpCk4d2Cc0?si=gG9h9BLjKm45Z-a7)
  - Course: [DeepLearning.AI — ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)
- **Core Concepts & Failure Modes**
  - Instruction hierarchy (`system` / `developer` vs. `user` roles).
  - Delimiter and XML-tag sandboxing (`<document>...</document>`) to isolate untrusted user or retrieved text from system instructions.
  - Zero-shot vs. few-shot calibration, output schema anchoring, and Chain-of-Thought (CoT) latency/cost trade-offs.
  - Direct prompt injection and prompt-leaking attack surfaces.
- **Deliverable (`02_prompt_engineering/`)**
  - **Versioned Prompt Runner & Regression Harness** decoupling prompt templates from application logic and validating outputs against test fixtures.
- **Verification Criteria**
  - Templates are explicitly versioned (`v1`, `v2`) with typed input variables.
  - Regression suite includes adversarial inputs (`"Ignore previous instructions..."`) verifying delimiter containment and safe fallback behavior.

---

### 1.3 Working with LLM APIs

> Engineer fault-tolerant, observable, multi-provider LLM clients capable of streaming, bounded concurrency, and graceful degradation.

- **References**
  - Video: [Working with LLM APIs](https://youtu.be/-A7njXsJl5M?si=QESXJajkNvfYQxgu)
  - Course: [DeepLearning.AI — Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system)
  - Guide: [Multi-Provider LLM API Reference (OpenAI, Claude, Gemini)](https://machinelearningplus.com/gen-ai/llm-api-call-openai-claude-gemini/)
- **Core Concepts & Failure Modes**
  - Provider-agnostic client abstraction normalizing OpenAI, Anthropic, and Google Gemini responses.
  - Server-Sent Events (SSE) token streaming to minimize Time-To-First-Token (TTFT).
  - `asyncio` batch processing with bounded concurrency (`asyncio.Semaphore`) to avoid self-inflicted rate-limit storms.
  - Fault classification: retrying transient errors (`429`, `500`, `502`, `503`) with capped exponential backoff + jitter while failing fast on client errors (`400`, `401`, `403`).
  - Per-call telemetry (`input_tokens`, `output_tokens`, `latency_ms`, `estimated_cost_usd`).
- **Deliverable (`03_llm_apis/`)**
  - **Framework-Free Multi-Provider Async Client** returning a unified `LLMResponse` dataclass/model with streaming and batch support.
- **Verification Criteria**
  - Explicit request timeouts enforced on every network call.
  - Mocked unit tests validate retry/backoff timing, jitter, and non-retryable `4xx` fail-fast behavior without consuming live API quota.

---

### 1.4 Embeddings and Semantic Search

> Understand dense vector geometry and implement exact semantic retrieval from scratch using vectorized NumPy operations.

- **References**
  - Video: [Embeddings & Semantic Search](https://youtu.be/viZrOnJclY0?si=YyGuvdZY0UIIM-Yx)
  - Course: [DeepLearning.AI — Google Cloud Vertex AI](https://www.deeplearning.ai/courses/google-cloud-vertex-ai)
- **Core Concepts & Failure Modes**
  - Dense semantic spaces vs. lexical matching; why cosine similarity equals dot product on L2-normalized vectors.
  - Asymmetric query-to-passage retrieval and instruction-prefixed embedding models (`text-embedding-3-small`, `bge`, `nomic-embed-text`).
  - Dimensionality, storage footprint, and Matryoshka representation trade-offs.
  - Blind spots of dense embeddings on exact product codes, UUIDs, error strings, and rare domain acronyms.
- **Deliverable (`04_embeddings_search/`)**
  - **Pure-NumPy Semantic Search Engine** supporting embedding persistence, L2 normalization, vectorized similarity scoring, and Top-K ranking.
- **Verification Criteria**
  - Zero vector-database dependencies in core search logic.
  - Guards against zero-norm vectors (`NaN`-safe division) and includes a documented comparison of conceptual vs. exact-identifier queries.

---

### 1.5 Vector Databases

> Scale from brute-force scans to Approximate Nearest Neighbor (ANN) indexes with deterministic upserts and metadata filtering.

- **References**
  - Video: [Vector Databases Explained](https://youtu.be/gl1r1XV0SLw?si=JdbhYaCJ8KDavHMv)
  - Course: [DeepLearning.AI — Building Applications with Vector Databases](https://www.deeplearning.ai/courses/building-applications-vector-databases)
- **Core Concepts & Failure Modes**
  - Exact Flat index vs. ANN algorithms: HNSW (graph navigation) and IVF (inverted file lists).
  - Tuning recall vs. latency vs. memory (`M`, `ef_construction`, `ef_search`).
  - The **pre-filtering vs. post-filtering** trap: why post-filtering selective metadata can silently return fewer than `k` results.
  - Idempotent ingestion via deterministic content/chunk IDs.
- **Deliverable (`05_vector_databases/`)**
  - **Local Vector Store Lab (ChromaDB / Qdrant)** implementing strict payload schemas (`source`, `section`, `doc_type`), deterministic IDs, and filtered search queries.
- **Verification Criteria**
  - Re-running ingestion is idempotent (zero duplicate records).
  - Tests verify selective metadata filters and empty-match handling alongside latency/recall notes vs. the Unit 1.4 NumPy baseline.

---

### 1.6 Basic Retrieval-Augmented Generation (RAG)

> Build a minimal end-to-end RAG loop in pure Python and systematically catalog its failure modes as a measurable baseline.

- **References**
  - Video: [Retrieval-Augmented Generation](https://youtu.be/sVcwVQRHIc8?si=saSw7K16IWyJEsYE)
  - Course: [DeepLearning.AI — LangChain: Chat with Your Data (Document Loading)](https://learn.deeplearning.ai/courses/langchain-chat-with-your-data/lesson/snbj5/document-loading)
- **Core Concepts & Failure Modes**
  - Core loop: `Ingest -> Chunk -> Embed -> Store -> Retrieve -> Augment -> Generate`.
  - "Lost in the Middle" attention degradation as retrieved context grows.
  - Parametric memory leakage vs. strict context grounding and abstention thresholds.
- **Deliverable (`06_basic_rag/`)**
  - **Framework-Free Naive RAG Baseline** paired with a 10–15 question golden evaluation set covering factual, multi-section, and unanswerable queries.
- **Verification Criteria**
  - Implemented in raw Python prior to any framework comparison.
  - Refuses to speculate when similarity/evidence falls below threshold and records baseline `Recall@k` scores.

---

### 1.7 Document Processing and Chunking

> Transform unstructured PDFs, Markdown, and tables into context-preserving, provenance-rich chunks optimized for retrieval.

- **References**
  - Video: [The 5 Levels of Text Splitting](https://youtu.be/8OJC21T2SL4?si=f3IRN_4ZIKTBwejr)
  - Course: [DeepLearning.AI — Preprocessing Unstructured Data for LLM Applications](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications)
- **Core Concepts & Failure Modes**
  - Five levels of splitting: Character -> Recursive -> Document/Structure-specific -> Semantic -> Agentic.
  - Token-measured chunk sizing and overlap tuning (replacing brittle character counts).
  - Extraction hazards in PDFs: multi-column reading order, repeating headers/footers, and shredded Markdown/HTML tables.
  - Contextual header injection (`[Document Title > Section]`) and parent-child chunk mapping.
- **Deliverable (`07_chunking/`)**
  - **Structure-Aware Document Ingestion & Chunking Pipeline** handling Markdown and PDFs while preserving heading hierarchy and intact tables.
- **Verification Criteria**
  - Chunk boundaries enforced in tokens via the Unit 1.1 tokenizer.
  - Every chunk carries provenance metadata (`source`, `page`, `heading_path`, `chunk_index`) and demonstrates measurable `Recall@k` improvement over Unit 1.6.

---

### 1.8 Advanced Retrieval

> Implement hybrid search, query rewriting, and cross-encoder re-ranking—the retrieval architecture separating prototypes from enterprise-grade RAG.

- **Goal:** Master hybrid search, re-ranking, and query rewriting so retrieval stays accurate across both semantic questions and exact domain terminology.
- **References**
  - Video: [Advanced Retrieval Techniques](https://youtu.be/_ZHM4wsUwPs?si=4QjtgSI2inSXRmiR)
  - Course: [DeepLearning.AI — Advanced Retrieval for AI](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai)
- **Core Concepts & Failure Modes**
  - **Hybrid Search:** Combining Dense bi-encoder vectors (semantic intent) with Sparse BM25 (exact keywords, IDs, symbols).
  - **Reciprocal Rank Fusion (RRF):** Rank-based score fusion (`1 / (k + rank)`) avoiding fragile cross-system score calibration.
  - **Query Rewriting & Expansion:** Multi-query decomposition, step-back prompting, and HyDE (Hypothetical Document Embeddings).
  - **Two-Stage Re-ranking:** High-recall candidate generation (`top-25`) followed by Cross-Encoder scoring (`top-5` via `bge-reranker` or Cohere Rerank).
- **Deliverable (`08_advanced_retrieval/`)**
  - **Hybrid Retrieval & Re-ranking Engine** integrating BM25 + Dense search, from-scratch RRF, optional query rewriting, and Cross-Encoder re-ranking.
- **Verification Criteria**
  - RRF algorithm unit-tested against edge cases (disjoint sets, tie-breaking).
  - Quantitative comparison table across Units `1.6`, `1.7`, and `1.8` reporting `Recall@k`, `MRR`, and added latency/cost overhead.

---

## Checkpoint Project 1: Production Multi-Document RAG Engine

Full specification: **[`projects/01-production-rag-engine/README.md`](../projects/01-production-rag-engine/README.md)**

Consolidates Units `1.1`–`1.8` into a production-ready CLI and service querying heterogeneous technical documents with:
- Structure-aware ingestion, token-budgeted chunking, and idempotent indexing
- Hybrid search (Dense + BM25) fused with RRF and Cross-Encoder re-ranking
- Strict inline source citations (`[source, page]`) and explicit abstention when supporting evidence is insufficient
- Automated evaluation harness comparing baseline vs. advanced retrieval configurations
