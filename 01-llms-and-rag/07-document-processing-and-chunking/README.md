# 1.7 Document Processing and Chunking

> **Goal:** Turn messy real-world documents (PDFs, Markdown, tables) into clean, context-preserving chunks that retrieval models can actually rank.

## 📚 Resources
- [5 Levels of Text Splitting / Document Processing (Video)](https://youtu.be/8OJC21T2SL4?si=f3IRN_4ZIKTBwejr)
- [DeepLearning.AI — Preprocessing Unstructured Data for LLM Applications](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications)

## 🧠 Core Concepts
- The 5 levels of splitting: Character -> Recursive -> Document/Structure-specific -> Semantic -> Agentic
- Chunk size, overlap, and **token-based** vs. character-based sizing
- Extracting PDFs, multi-column layouts, headers/footers, and Markdown/HTML tables without destroying structure
- Parent-document retrieval & contextual header injection (`[Title > Section]` prepended to every chunk)

## 🛠️ Lab Deliverable (`07-document-processing-and-chunking/`)
Build a **Custom Structure-Aware Chunker & Ingestion Pipeline** that:
1. Parses Markdown and PDF files while preserving section hierarchy and tables.
2. Implements a recursive token-aware splitter with configurable overlap and metadata/header injection.
3. Re-runs the `1.6` baseline evaluation set to measure how chunking alone changes `Recall@k`.

## ✅ Acceptance Criteria
- [ ] Chunk sizes measured in tokens (using `1.1` tokenizer), not raw character counts alone.
- [ ] Every chunk carries rich provenance (`source`, `page`, `heading_path`, `chunk_index`).
- [ ] Tables or code blocks are not silently sliced mid-row without context.
