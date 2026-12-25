# Checkpoint Project 1: Production Multi-Document RAG Engine

> **Objective:** Synthesize `1.1`–`1.8` into a reliable, measurable RAG service over heterogeneous documents (technical PDFs, Markdown, tables) with strict source citations and groundedness controls.

---

## 🏗️ Required Capabilities
1. **Structure-Aware Ingestion (`1.7`):** Parse PDFs and Markdown while preserving headings, page numbers, and tables with token-budgeted chunking (`1.1`).
2. **Idempotent Indexing (`1.5`):** Deterministic chunk IDs in a local vector store (Chroma/Qdrant) + serialized BM25 sparse index (`1.8`).
3. **Hybrid Retrieval + Re-ranking (`1.8`):** Query rewriting -> Dense + BM25 search -> Reciprocal Rank Fusion (RRF) -> Cross-Encoder re-ranking.
4. **Resilient Generation (`1.2`, `1.3`):** Delimiter-isolated prompt templates, async client with retries/timeouts, inline citations (`[source, page]`), and explicit abstention when evidence is weak.
5. **Measured Quality (`1.6`, `1.8`):** Golden Q&A evaluation script reporting `Recall@k`, `MRR`, and latency/cost per query.

## ✅ Definition of Done
- [ ] Clean package structure + CLI (and optional FastAPI endpoint)
- [ ] Unit tests for chunker, RRF fusion, and API retry/abstention logic
- [ ] Benchmark table comparing Naive RAG vs. Hybrid + Re-ranked RAG
- [ ] Architecture & trade-off README
