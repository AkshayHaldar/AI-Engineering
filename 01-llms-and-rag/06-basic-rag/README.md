# 1.6 Basic Retrieval-Augmented Generation (RAG)

> **Goal:** Build a complete end-to-end Naive RAG loop in raw Python—and systematically break it to understand why naive RAG fails in production.

## 📚 Resources
- [Basic RAG (Video)](https://youtu.be/sVcwVQRHIc8?si=saSw7K16IWyJEsYE)
- [DeepLearning.AI — LangChain: Chat with Your Data (Document Loading)](https://learn.deeplearning.ai/courses/langchain-chat-with-your-data/lesson/snbj5/document-loading)

## 🧠 Core Concepts
- The core RAG pipeline: `Ingest -> Chunk -> Embed -> Store -> Retrieve -> Augment -> Generate`
- Context stuffing & "Lost in the Middle" degradation
- Grounding instructions vs. parametric model knowledge leakage (hallucinations)
- Baseline retrieval evaluation (`Recall@k`)

## 🛠️ Lab Deliverable (`06-basic-rag/`)
Build a **Framework-Free Naive RAG Baseline** that:
1. Ingests sample technical documents, retrieves top-k chunks, constructs a delimited context prompt, and generates cited answers.
2. Includes a 10–15 question evaluation set with known target answers/sources.
3. Explicitly logs failure cases (missed exact terms, broken tables, multi-hop failures, ungrounded claims) as the baseline to beat in `1.7` and `1.8`.

## ✅ Acceptance Criteria
- [ ] Raw Python implementation completed before any framework comparison.
- [ ] Enforces abstention when retrieved similarity/evidence falls below threshold.
- [ ] Baseline `Recall@k` score recorded for comparison in `1.8`.
