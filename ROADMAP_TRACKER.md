# AI Engineering Mastery: Complete Roadmap & Progress Tracker

> **Tracking Standard:** Mark items as `[x]` upon completion. Each module ends with a defensible, production-grade **Checkpoint Project**.

---

## 📌 Overall Curriculum Progress

- [ ] **Module 1:** LLMs & Retrieval-Augmented Generation (RAG) `[0/9]`
- [ ] **Module 2:** Integration, Agents & Multi-Agent Orchestration `[0/11]`
- [ ] **Module 3:** LLMOps, Production Deployment & Evaluation `[0/11]`
- [ ] **Module 4:** Safety, Security, Guardrails & Governance `[0/6]`
- [ ] **Module 5:** ML Foundations, Pipelines & MLOps `[0/8]`

---

## 🧠 Module 1: LLMs & RAG

*Goal: Master language model mechanics, context steering, embeddings, vector indexing, and production retrieval architectures.*

- [ ] **1.1 LLM Fundamentals**
  - *Core Concepts:* Tokenization (BPE), Context Windows, Temperature, Top-p, Autoregressive generation.
  - *Resources:* [Andrej Karpathy "Intro to Large Language Models" (Video)](https://youtu.be/zjkBMFhNj_g?si=dd3SjEUKROLJsnH0), [Hugging Face LLM Course (Ch. 1)](https://huggingface.co/learn/llm-course/chapter1/1).
  - *Hands-on:* Tokenizer inspection, token cost calculator, token count limits.

- [ ] **1.2 Prompt Engineering for Developers**
  - *Core Concepts:* System prompts, In-context learning, Few-shot prompting, Chain-of-Thought (CoT), Prompt Leaking & Delimiters.
  - *Resources:* [Prompt Engineering Video](https://youtu.be/2BpCk4d2Cc0?si=gG9h9BLjKm45Z-a7), [DeepLearning.AI: ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng).
  - *Hands-on:* Crafting resilient prompt templates, delimiter isolation.

- [ ] **1.3 Working with LLM APIs**
  - *Core Concepts:* Direct SDK integration (OpenAI / Anthropic / Google GenAI), Streaming responses, Async batching, Retry loops & Rate limiting.
  - *Resources:* [Working with LLM APIs Video](https://youtu.be/-A7njXsJl5M?si=QESXJajkNvfYQxgu), [DeepLearning.AI: Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system), [Alternate LLM API Guide (OpenAI, Claude, Gemini)](https://machinelearningplus.com/gen-ai/llm-api-call-openai-claude-gemini/).
  - *Hands-on:* Pure Python API client with exponential backoff & structured error handling.

- [ ] **1.4 Embeddings and Semantic Search**
  - *Core Concepts:* Dense vector spaces, Cosine similarity vs Dot product, Embedding models (text-embedding-3, bge, nomic).
  - *Resources:* [Word Embeddings & Semantic Search Video](https://youtu.be/viZrOnJclY0?si=YyGuvdZY0UIIM-Yx), [DeepLearning.AI: Google Cloud Vertex AI Course](https://www.deeplearning.ai/courses/google-cloud-vertex-ai).
  - *Hands-on:* Semantic search engine from scratch using pure NumPy.

- [ ] **1.5 Vector Databases**
  - *Core Concepts:* ANN (Approximate Nearest Neighbors), HNSW, IVF, Metadata filtering, ChromaDB, Pinecone, Qdrant.
  - *Resources:* [Vector Databases Video](https://youtu.be/gl1r1XV0SLw?si=JdbhYaCJ8KDavHMv), [DeepLearning.AI: Building Applications with Vector Databases](https://www.deeplearning.ai/courses/building-applications-vector-databases).
  - *Hands-on:* ChromaDB / Qdrant collection setup with payload filtering.

- [ ] **1.6 Basic Retrieval Augmented Generation (RAG)**
  - *Core Concepts:* The Ingestion -> Embed -> Store -> Retrieve -> Augment -> Generate loop.
  - *Resources:* [Basic RAG Video](https://youtu.be/sVcwVQRHIc8?si=saSw7K16IWyJEsYE), [DeepLearning.AI: LangChain Chat with Your Data (Document Loading)](https://learn.deeplearning.ai/courses/langchain-chat-with-your-data/lesson/snbj5/document-loading).
  - *Hands-on:* End-to-end Naive RAG without third-party frameworks.

- [ ] **1.7 Document Processing and Chunking**
  - *Core Concepts:* 5 Levels of Text Splitting (Character, Recursive, Document-specific, Semantic, Agentic). Handling PDFs, Tables, OCR.
  - *Resources:* [Document Processing & Chunking Video](https://youtu.be/8OJC21T2SL4?si=f3IRN_4ZIKTBwejr), [DeepLearning.AI: Preprocessing Unstructured Data for LLM Applications](https://www.deeplearning.ai/courses/preprocessing-unstructured-data-for-llm-applications).
  - *Hands-on:* Custom recursive chunker with overlap and metadata injection.

- [ ] **1.8 Advanced Retrieval**
  - *Core Concepts:* Hybrid Search (Dense vectors + BM25 sparse keyword), Cross-Encoder Re-ranking (Cohere / BGE-Reranker), Query Rewriting / Expansion.
  - *Resources:* [Advanced Retrieval Video](https://youtu.be/_ZHM4wsUwPs?si=4QjtgSI2inSXRmiR), [DeepLearning.AI: Advanced Retrieval for AI](https://www.deeplearning.ai/courses/advanced-retrieval-for-ai).
  - *Hands-on:* Hybrid retrieval pipeline with Reciprocal Rank Fusion (RRF) and re-ranking.

- [ ] 🚩 **Checkpoint Project 1: Production Multi-Document RAG Engine**
  - *Deliverable:* A production-ready CLI/API RAG system querying heterogeneous PDFs (tables, technical docs), employing hybrid search, reranking, source citation, and hallucination reduction.

---

## 🤖 Module 2: Integration, Agents & Orchestration

*Goal: Transform static LLMs into goal-driven autonomous systems that reason, call external tools, maintain persistent state, and collaborate.*

- [ ] **2.1 Function Calling and Tool Use**
  - *Core Concepts:* JSON Schema tool definitions, Function calling protocols, Schema validation, Multi-turn tool execution loops.
  - *Resources:* [DeepLearning.AI: Functions, Tools & Agents with LangChain](https://www.deeplearning.ai/courses/functions-tools-agents-langchain).
  - *Hands-on:* Native tool execution loop with API validation.

- [ ] **2.2 Structured Outputs and Validation**
  - *Core Concepts:* Pydantic schema enforcement, Instructor library, Guaranteed JSON mode, Self-healing retry loops on schema violation.
  - *Resources:* [Structured Outputs & Validation Video](https://youtu.be/3xUW1Do9zOs?si=tP-cEef3QPj40dKb), [DeepLearning.AI: Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output).
  - *Hands-on:* Complex nested data extraction with Instructor & Pydantic.

- [ ] **2.3 LLM Applications with Frameworks**
  - *Core Concepts:* LCEL (LangChain Expression Language), LlamaIndex abstractions, composability vs over-abstraction trade-offs.
  - *Resources:* [DeepLearning.AI: Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output).

- [ ] **2.4 Agent Fundamentals**
  - *Core Concepts:* ReAct (Reason + Act + Observe) paradigm, Thought-Action-Observation loops, Stopping criteria, Infinite loop guards.
  - *Resources:* [Agent Fundamentals Video](https://youtu.be/F8NKVhkZZWI?si=ilGkcBfa19zD1eoc), [Hugging Face AI Agents Course (Unit 1)](https://huggingface.co/learn/agents-course/unit1/introduction).
  - *Hands-on:* ReAct agent built from scratch using raw Python.

- [ ] **2.5 Agentic Design Patterns**
  - *Core Concepts:* Reflection, Tool Use, Planning, Multi-agent Collaboration, Routing, Dynamic Dispatch.
  - *Resources:* [Agentic Design Patterns Video](https://youtu.be/e2zIr_2JMbE?si=gP2dYMiwcwMJaoq3), [DeepLearning.AI: Agentic AI](https://www.deeplearning.ai/courses/agentic-ai).
  - *Hands-on:* Reflection agent that generates, self-critiques, and refines code output.

- [ ] **2.6 Orchestration with LangGraph**
  - *Core Concepts:* StateGraphs, Nodes, Conditional Edges, Human-in-the-loop checkpoints, Cycle handling, Time travel.
  - *Resources:* [Orchestration with LangGraph Video](https://youtu.be/1w5cCXlh7JQ?si=Kr3yPStWkGa12S6-), [DeepLearning.AI: AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph).
  - *Hands-on:* State machine workflow agent with checkpointing and human approval node.

- [ ] **2.7 Multi-Agent Systems**
  - *Core Concepts:* Hierarchical vs Peer swarms, CrewAI roles/tasks, message passing, handoff protocols.
  - *Resources:* [Multi-Agent Systems Video](https://youtu.be/I90xJlzAUW0?si=84BCPzj5H97-mcjs), [DeepLearning.AI: Multi AI Agent Systems with CrewAI](https://www.deeplearning.ai/courses/multi-ai-agent-systems-with-crewai).
  - *Hands-on:* Multi-agent research & report team (Researcher, Fact-checker, Editor).

- [ ] **2.8 Agent Memory and State**
  - *Core Concepts:* Short-term working memory, Long-term episodic/semantic memory, Session persistence, Zep / Mem0 / LangGraph Persistence.
  - *Resources:* [Agent Memory & State Video](https://youtu.be/e-wBojpJrrQ?si=o2qJqLm1M-xiDfLt), [DeepLearning.AI: Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph/lesson/a0k5a/baseline-email-assistant).
  - *Hands-on:* Persistent agent with user profile recall across sessions.

- [ ] **2.9 Agentic RAG**
  - *Core Concepts:* Router query engines, Sub-question query planning, Corrective RAG (CRAG), Self-RAG.
  - *Resources:* [Agentic RAG Video](https://youtu.be/3ZDeqTIXBPM?si=KZ2nXgVqCb13q_Mg), [DeepLearning.AI: Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex).
  - *Hands-on:* Agent that assesses retrieval relevance and autonomously decides when to search web fallback.

- [ ] **2.10 Model Context Protocol (MCP)**
  - *Core Concepts:* Anthropic MCP standard, Server-Client architecture, Resources, Prompts, Tools over stdio & SSE.
  - *Resources:* [Model Context Protocol (MCP) Video](https://youtu.be/tzrwxLNHtRY?si=i0sj4_F8715DQEc_), [Hugging Face MCP Course (Unit 0)](https://huggingface.co/learn/mcp-course/unit0/introduction).
  - *Hands-on:* Build a custom MCP server exposing local databases or tools.

- [ ] 🚩 **Checkpoint Project 2: Autonomous Enterprise Workflow Agent with LangGraph & MCP**
  - *Deliverable:* Full-fledged multi-agent orchestration service with state persistence, tool calling via MCP, human-in-the-loop safeguards, and self-correction.

---

## ⚙️ Module 3: Ops, Evaluation & LLMOps

*Goal: Deploy, trace, benchmark, evaluate, and scale AI applications with production-level reliability and low latency.*

- [ ] **3.1 LLMOps Fundamentals**
  - *Core Concepts:* Software 2.0 vs 3.0 lifecycle, Prompt versioning, Latency vs Cost vs Quality Pareto frontier.
  - *Resources:* DeepLearning.AI LLMOps Course.

- [ ] **3.2 Serving Open Source Models**
  - *Core Concepts:* vLLM (PagedAttention, continuous batching), Ollama, Hugging Face TGI, Quantization (AWQ, GGUF, GPTQ).
  - *Resources:* DeepLearning.AI Fast and Efficient LLM Inference with vLLM.
  - *Hands-on:* Local model deployment with vLLM/Ollama and OpenAI-compatible API endpoint.

- [ ] **3.3 Deploying LLM Applications**
  - *Core Concepts:* FastAPI, uv dependency management, Docker containerization, Async streaming endpoints.
  - *Resources:* DataTalksClub MLOps Zoomcamp, Alexey Grigorev FastAPI deployment.
  - *Hands-on:* Production FastAPI container wrapping an agent with streaming responses.

- [ ] **3.4 Observability and Monitoring**
  - *Core Concepts:* Tracing LLM calls, span metrics, latency breakdown, token budgeting, Langfuse, LangSmith, Arize Phoenix.
  - *Resources:* DeepLearning.AI Evaluating and Debugging Generative AI.
  - *Hands-on:* Instrumenting full agent traces with Langfuse / OpenTelemetry.

- [ ] **3.5 CI/CD for LLM Applications**
  - *Core Concepts:* Automated eval gates in GitHub Actions, prompt regression tests, synthetic golden datasets.
  - *Resources:* Arize CI/CD for LLM Applications guide.
  - *Hands-on:* GitHub Actions workflow that runs automated evals before PR merge.

- [ ] **3.6 Evaluation Fundamentals**
  - *Core Concepts:* Golden datasets, deterministic vs non-deterministic testing, ground-truth metrics (exact match, BLEU, ROUGE) vs LLM judges.
  - *Resources:* Evidently AI LLM Evaluation Guide.

- [ ] **3.7 LLM-as-a-Judge**
  - *Core Concepts:* Rubric design, Pairwise comparisons, Position bias, Self-consistency, Hamel Husain eval methodology.
  - *Resources:* Hamel Husain LLM Evaluation guide, Comet Judge LLMs tutorial.
  - *Hands-on:* Custom LLM judge grading answer faithfulness and adherence to instructions.

- [ ] **3.8 RAG Evaluation**
  - *Core Concepts:* Ragas & TruLens Triad: Context Relevance, Groundedness / Faithfulness, Answer Relevance.
  - *Resources:* DeepLearning.AI Building & Evaluating Advanced RAG.
  - *Hands-on:* Automated RAG evaluation benchmark using Ragas.

- [ ] **3.9 Evaluating AI Agents**
  - *Core Concepts:* Trajectory evaluation, Tool call accuracy, Cost per successful run, Goal completion rate.
  - *Resources:* Anthropic "Demystifying Evals for AI Agents", DeepLearning.AI Evaluating AI Agents.
  - *Hands-on:* Agent benchmark suite testing multi-step task completion.

- [ ] **3.10 Benchmarking Models**
  - *Core Concepts:* lm-evaluation-harness, MMLU, GSM8K, HumanEval, creating internal domain benchmarks.
  - *Resources:* EleutherAI lm-evaluation-harness repository.

- [ ] 🚩 **Checkpoint Project 3: Production LLMOps Platform with Observability, CI/CD & Automated Evals**
  - *Deliverable:* Complete CI/CD gated application with Langfuse tracing, Ragas eval regression suite, and FastAPI microservice.

---

## 🛡️ Module 4: Safety, Security, Guardrails & Governance

*Goal: Defend LLM applications against adversarial attacks, maintain compliance, protect user data, and implement guardrails.*

- [ ] **4.1 Responsible AI Practices**
  - *Core Concepts:* Fairness, accountability, transparency, explainability, human oversight.
  - *Resources:* Google Cloud Responsible AI Overview, Coursera Responsible AI course.

- [ ] **4.2 Data Ethics and Bias**
  - *Core Concepts:* Representational vs measurement bias, provenance, copyright, ethical dataset curation.
  - *Resources:* fast.ai Practical Data Ethics course.

- [ ] **4.3 LLM Security and Risk**
  - *Core Concepts:* OWASP Top 10 for LLMs (Prompt Injection, Insecure Output Handling, Sensitive Info Disclosure, Model Theft).
  - *Resources:* OWASP GenAI Top 10, DeepLearning.AI Red Teaming LLM Applications.
  - *Hands-on:* Direct & indirect prompt injection vulnerability analysis and defense.

- [ ] **4.4 Guardrails**
  - *Core Concepts:* NVIDIA NeMo Guardrails, Meta Llama Guard, PII redaction (Microsoft Presidio), Input sanitization, Output hallucination filtering.
  - *Resources:* NVIDIA NeMo Guardrails hands-on, OWASP Prompt Injection Cheat Sheet.
  - *Hands-on:* Guardrail implementation enforcing strict topic boundaries and scrubbing PII.

- [ ] **4.5 AI Governance and Frameworks**
  - *Core Concepts:* EU AI Act (Risk classifications, compliance obligations), NIST AI RMF, Model Cards, System Cards.
  - *Resources:* Snowflake EU AI Act guide, Coursera Applying AI Principles.

- [ ] 🚩 **Checkpoint Project 4: AI Safety & Governance Audit**
  - *Deliverable:* Full threat model, red-teaming test harness, NeMo Guardrails configuration, and EU AI Act compliance checklist for an enterprise deployment.

---

## 📊 Module 5: ML Foundations & MLOps

*Goal: Understand the core machine learning, data engineering, versioning, and continuous monitoring foundations that underpin AI systems.*

- [ ] **5.1 ML Fundamentals and Metrics**
  - *Core Concepts:* Overfitting, underfitting, bias-variance tradeoff, Precision, Recall, F1-Score, ROC-AUC, PR Curves.
  - *Resources:* Google Machine Learning Crash Course.

- [ ] **5.2 Scikit-Learn: Pipelines and Model Training**
  - *Core Concepts:* ColumnTransformer, reproducible feature preprocessing, Pipeline, Cross-Validation, Hyperparameter tuning.
  - *Resources:* scikit-learn MOOC.
  - *Hands-on:* End-to-end scikit-learn pipeline for tabular data classification.

- [ ] **5.3 Data Engineering and Quality**
  - *Core Concepts:* ETL vs ELT pipelines, Schema drift, Data contracts, Great Expectations.
  - *Resources:* Great Expectations documentation and hands-on tutorials.
  - *Hands-on:* Automated data quality validation suite before training/ingestion.

- [ ] **5.4 Experiment Tracking with MLflow**
  - *Core Concepts:* Tracking parameters, metrics, artifacts, Model Registry, staging -> production promotion.
  - *Resources:* MLflow Quickstart & Model Registry guide.
  - *Hands-on:* MLflow experiment tracking script logging runs and registering model versions.

- [ ] **5.5 Data Versioning with DVC**
  - *Core Concepts:* Git for data, remote storage syncing (S3/GCS/local), reproducible data pipelines (`dvc.yaml`).
  - *Resources:* DVC hands-on get-started guide.
  - *Hands-on:* Data versioning workflow tracking dataset changes alongside git commits.

- [ ] **5.6 Deployment and CI/CD for ML**
  - *Core Concepts:* Model packaging, automated linting/testing pipelines, GitHub Actions for ML verification.
  - *Resources:* DVC CI/CD for Machine Learning guide.

- [ ] **5.7 Monitoring ML in Production**
  - *Core Concepts:* Data drift, Concept drift, Prediction drift, Evidently AI dashboards and alerts.
  - *Resources:* Evidently AI ML Observability course.
  - *Hands-on:* Drift detection report comparing baseline reference data to production inference data.

- [ ] 🚩 **Checkpoint Project 5: End-to-End MLOps Pipeline with DVC, MLflow & Drift Monitoring**
  - *Deliverable:* Reproducible training and inference pipeline with data validation, experiment tracking, and real-time drift alerts.
