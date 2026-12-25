# Checkpoint Project 1: Production Multi-Document RAG Engine

[![Module](https://img.shields.io/badge/Module-01%20Capstone-0A66C2?style=flat-square)](../../01-llms-and-rag/README.md)
[![Status](https://img.shields.io/badge/Status-Not%20Started-lightgrey?style=flat-square)](#definition-of-done)

Synthesizes Units `1.1`–`1.8` into a measurable, citation-backed RAG service querying heterogeneous technical documents (PDFs, Markdown, and tables) with explicit abstention under insufficient evidence.

---

## System Requirements

1. **Structure-Aware Ingestion (`1.7`):** Parse PDFs and Markdown while preserving section hierarchy, page numbers, and tables using token-budgeted chunking (`1.1`).
2. **Idempotent Indexing (`1.5`):** Maintain deterministic chunk IDs in a local vector store (Chroma/Qdrant) alongside a synchronized BM25 lexical index (`1.8`).
3. **Two-Stage Hybrid Retrieval (`1.8`):** Execute query rewriting, parallel Dense + BM25 search, Reciprocal Rank Fusion (RRF), and Cross-Encoder re-ranking.
4. **Resilient Grounded Synthesis (`1.2`, `1.3`):** Enforce delimiter-isolated prompts, async API retries/timeouts, inline citations (`[source, page]`), and explicit abstention thresholds.
5. **Quantitative Evaluation (`1.6`, `1.8`):** Run an automated golden Q&A benchmark reporting `Recall@k`, `MRR`, latency, and per-query cost.

---

## Definition of Done

- [ ] Clean Python package structure + CLI (and optional FastAPI endpoint)
- [ ] Unit tests covering chunking boundaries, RRF fusion, retry logic, and abstention behavior
- [ ] Evaluation report comparing Naive RAG (`1.6`) vs. Hybrid + Re-ranked RAG (`1.8`)
- [ ] Architecture and engineering trade-off README
