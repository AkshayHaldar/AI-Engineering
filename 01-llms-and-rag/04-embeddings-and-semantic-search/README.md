# 1.4 Embeddings and Semantic Search

> **Goal:** Understand dense vector geometry and build a fast, exact semantic search engine from scratch using pure NumPy.

## 📚 Resources
- [Embeddings & Semantic Search (Video)](https://youtu.be/viZrOnJclY0?si=YyGuvdZY0UIIM-Yx)
- [DeepLearning.AI — Google Cloud Vertex AI Course](https://www.deeplearning.ai/courses/google-cloud-vertex-ai)

## 🧠 Core Concepts
- Dense semantic representations vs. exact keyword matching
- Cosine similarity vs. Dot product vs. L2 (Euclidean) distance—and why L2 normalization makes cosine == dot product
- Asymmetric retrieval (short query vs. long passage) and model choices (`text-embedding-3-small`, `bge`, `nomic-embed-text`)
- Dimensionality, quantization, and Matryoshka embeddings trade-offs

## 🛠️ Lab Deliverable (`04-embeddings-and-semantic-search/`)
Build a **Pure-NumPy Semantic Search Engine** that:
1. Embeds a local corpus (using a local `sentence-transformers` model or API embeddings) and persists embeddings cleanly.
2. Implements vectorized cosine similarity and top-k ranking in pure NumPy (`np.linalg.norm`, matrix multiplication).
3. Compares semantic search vs. simple keyword search on queries with synonyms vs. exact codes/IDs.

## ✅ Acceptance Criteria
- [ ] Zero vector-DB dependencies—pure NumPy similarity & top-k selection.
- [ ] Handles zero-norm edge cases safely without `NaN` scores.
- [ ] Benchmarks search behavior and documents where pure dense embeddings fail (exact identifiers, rare acronyms).
