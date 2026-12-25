# 1.5 Vector Databases

> **Goal:** Move beyond brute-force linear scans to production vector indexes with Approximate Nearest Neighbors (ANN) and metadata filtering.

## 📚 Resources
- [Vector Databases (Video)](https://youtu.be/gl1r1XV0SLw?si=JdbhYaCJ8KDavHMv)
- [DeepLearning.AI — Building Applications with Vector Databases](https://www.deeplearning.ai/courses/building-applications-vector-databases)

## 🧠 Core Concepts
- Exact search (Flat) vs. Approximate Nearest Neighbors: HNSW (graph-based) and IVF (cluster-based)
- Recall vs. Latency vs. Memory (`ef_construction`, `ef_search`, `M`)
- Metadata / payload filtering—and the **pre-filtering vs. post-filtering** trap (why post-filtering can return fewer than `k` results)
- Local & managed options: ChromaDB, Qdrant, Pinecone, pgvector

## 🛠️ Lab Deliverable (`05-vector-databases/`)
Build a **Local Vector Store Lab (ChromaDB or Qdrant)** that:
1. Defines a strict document/chunk metadata schema (`source`, `section`, `doc_type`, `created_at`).
2. Performs upserts with deterministic IDs (idempotent re-ingestion without duplicates).
3. Demonstrates filtered vector queries and compares latency/recall against the pure-NumPy baseline from `1.4`.

## ✅ Acceptance Criteria
- [ ] Re-running ingestion does not create duplicate chunks (deterministic IDs).
- [ ] Metadata filters are tested for edge cases (empty match sets, selective filters).
- [ ] Trade-offs between embedded local stores and client-server DBs documented.
