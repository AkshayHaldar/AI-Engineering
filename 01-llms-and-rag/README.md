# Module 1: LLMs & Retrieval-Augmented Generation (RAG)

> **Objective:** Master LLM mechanics, resilient API engineering, vector representations, document ingestion, and production retrieval architectures—building every layer from raw primitives before adopting frameworks.

---

## 🏗️ Target Retrieval Architecture (End of Module 1)

```mermaid
flowchart LR
    D["Raw Docs (PDF, MD, Tables)"] --> P["1.7 Structure-Aware Chunking + Metadata"]
    P --> V["1.4 / 1.5 Dense Embeddings + Vector DB"]
    P --> B["1.8 Sparse BM25 Index"]
    Q["User Query"] --> QR["1.8 Query Rewriting / Expansion"]
    QR --> V
    QR --> B
    V --> RRF["1.8 Reciprocal Rank Fusion (RRF)"]
    B --> RRF
    RRF --> RR["1.8 Cross-Encoder Re-ranker"]
    RR --> G["1.2 / 1.3 Grounded LLM Generation + Citations"]
```

---

## 📚 Module 1 Curriculum & Resource Map

| Step | Topic | Primary Video | Deep-Dive Course / Guide | Hands-on Lab |
|---|---|---|---|---|
| **1.1** | **LLM Fundamentals** | [Intro to LLMs (Karpathy)](https://youtu.be/zjkBMFhNj_g?si=dd3SjEUKROLJsnH0) | [Hugging Face LLM Course (Ch. 1)](https://huggingface.co/learn/llm-course/chapter1/1) | [01-llm-fundamentals](./01-llm-fundamentals/README.md) |
| **1.2** | **Prompt Engineering for Devs** | [Prompt Engineering Video](https://youtu.be/2BpCk4d2Cc0?si=gG9h9BLjKm45Z-a7) | [DeepLearning.AI: ChatGPT Prompt Eng](https://www.deeplearning.ai/courses/chatgpt-prompt-eng) | [02-prompt-engineering](./02-prompt-engineering/README.md) |
| **1.3** | **Working with LLM APIs** | [Working with LLM APIs](https://youtu.be/-A7njXsJl5M?si=QESXJajkNvfYQxgu) | [Building Systems with ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system) · [OpenAI/Claude/Gemini Guide](https://machinelearningplus.com/gen-ai/llm-api-call-openai-claude-gemini/) | [03-llm-apis](./03-llm-apis/README.md) |
| **1.4** | **Embeddings & Semantic Search** | [Embeddings & Search Video](https://youtu.be/viZrOnJclY0?si=YyGuvdZY0UIIM-Yx) | [DeepLearning.AI: Google Cloud Vertex AI](https://www.deeplearning.ai/courses/google-cloud-vertex-ai) | [04-embeddings-and-semantic-search](./04-embeddings-and-semantic-search/README.md) |
| **1.5** | **Vector Databases** | [Vector Databases Video](https://youtu.be/gl1r1XV0SLw?si=JdbhYaCJ8KDavHMv) | [Building Applications with Vector DBs](https://www.deeplearning.ai/courses/building-applications-vector-databases) | [05-vector-databases](./05-vector-databases/README.md) |
| **1.6** | **Basic RAG** | [Basic RAG Video](https://youtu.be/sVcwVQRHIc8?si=saSw7K16IWyJEsYE) | [LangChain: Chat with Your Data](https://learn.deeplearning.ai/courses/langchain-chat-with-your-data/lesson/snbj5/document-loading) | [06-basic-rag](./06-basic-rag/README.md) |
| **1.7** | **Document Processing & Chunking** | [5 Levels of Splitting Video](https://youtu.be/8OJC21T2SL4?si=f3IRN_4ZIKTBwejr) | [Preprocessing Unstructured Data](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications) | [07-document-processing-and-chunking](./07-document-processing-and-chunking/README.md) |
| **1.8** | **Advanced Retrieval** | [Advanced Retrieval Video](https://youtu.be/_ZHM4wsUwPs?si=4QjtgSI2inSXRmiR) | [DeepLearning.AI: Advanced Retrieval for AI](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai) | [08-advanced-retrieval](./08-advanced-retrieval/README.md) |

---

## 🛠️ Engineering Standards for All Labs

1. **No magic abstractions first:** Write the raw logic (`tiktoken`, `httpx`/official SDKs, `numpy`, `rank_bm25`) before comparing with LangChain/LlamaIndex.
2. **Typed & testable Python:** Use type hints, `dataclasses` or Pydantic models, and `pytest` checks for edge cases.
3. **Failure-mode driven:** Document *where* Naive approaches break (e.g., token truncation, `429` bursts, pre- vs. post-filtering drops, split tables, keyword misses).
4. **Measured retrieval:** From `1.6` onward, evaluate against a fixed golden Q&A set using `Recall@k` and citation accuracy.

---

## 🚩 Checkpoint Project 1: Production Multi-Document RAG Engine

Once `1.1`–`1.8` are complete, integrate everything into a capstone service inside `projects/`:
- Multi-format ingestion (PDFs with tables, Markdown, plain text) with source/page metadata
- Hybrid retrieval (Dense vector + BM25 sparse) fused via RRF + Cross-Encoder re-ranking
- Query rewriting for ambiguous/multi-hop questions
- Strict inline citations (`[doc, page]`) and explicit abstention when retrieved context is insufficient
- Automated benchmark comparing Naive RAG vs. Advanced RAG on `Recall@k` and groundedness
