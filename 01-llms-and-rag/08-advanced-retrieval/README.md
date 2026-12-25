# 1.8 Advanced Retrieval

> **Goal:** Master hybrid search, re-ranking, and query rewriting—the retrieval engineering techniques that separate a weekend RAG demo from a system a company trusts.

## 📚 Resources
- [Advanced Retrieval (Video)](https://youtu.be/_ZHM4wsUwPs?si=4QjtgSI2inSXRmiR)
- [DeepLearning.AI — Advanced Retrieval for AI](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai)

## 🧠 Core Concepts
- **Hybrid Search:** Combining Dense vector similarity (semantics) with Sparse BM25 (exact keywords, error codes, names)
- **Reciprocal Rank Fusion (RRF):** Merging heterogeneous score distributions cleanly without brittle score normalization
- **Query Rewriting & Expansion:** Multi-query generation, step-back prompting, and HyDE (Hypothetical Document Embeddings)
- **Two-Stage Retrieval & Re-ranking:** Bi-encoder fast recall (`top-50`) -> Cross-Encoder high-precision re-ranking (`top-5`) via `bge-reranker` or Cohere Rerank

## 🛠️ Lab Deliverable (`08-advanced-retrieval/`)
Upgrade the `1.6`/`1.7` pipeline into a **Production Hybrid Retrieval Engine** that:
1. Runs parallel Dense Vector + BM25 search and fuses results with implemented-from-scratch **RRF**.
2. Adds optional query rewriting and Cross-Encoder re-ranking (`top-25 -> top-5`).
3. Benchmarks Naive RAG (`1.6`) vs. Structure-Aware Chunking (`1.7`) vs. Hybrid + Re-ranking (`1.8`) on `Recall@k` and `MRR`.

## ✅ Acceptance Criteria
- [ ] RRF implemented in pure Python and verified with unit tests.
- [ ] Benchmark table clearly shows retrieval lift across exact-keyword and conceptual queries.
- [ ] Latency/cost overhead of query rewriting and re-ranking measured and documented.
