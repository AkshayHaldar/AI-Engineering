# Module 3: LLMOps, Production Deployment & Evaluation

> **Objective:** Serve, containerize, trace, benchmark, and regression-test LLM applications with production SLAs on latency, cost, and answer quality.

---

## 📚 Curriculum Overview

| Step | Topic | Core Focus | Hands-on Deliverable | Status |
|---|---|---|---|---|
| **3.1** | **LLMOps Fundamentals** | Prompt versioning, Latency vs. Cost vs. Quality Pareto frontier | Lifecycle & versioning blueprint | ⬜ Not Started |
| **3.2** | **Serving Open-Source Models** | vLLM (PagedAttention, continuous batching), Ollama, AWQ/GGUF/GPTQ quantization | Local OpenAI-compatible inference server | ⬜ Not Started |
| **3.3** | **Deploying LLM Applications** | FastAPI, `uv`, Docker containerization, async SSE streaming endpoints | Production FastAPI + Docker streaming microservice | ⬜ Not Started |
| **3.4** | **Observability & Monitoring** | Span tracing, TTFT/latency breakdown, token budgets (Langfuse / OpenTelemetry) | Full agent trace instrumentation | ⬜ Not Started |
| **3.5** | **CI/CD for LLM Applications** | Automated eval gates in GitHub Actions, prompt regression suites | PR-blocking CI eval workflow | ⬜ Not Started |
| **3.6** | **Evaluation Fundamentals** | Golden datasets, deterministic vs. non-deterministic evals, exact/ROUGE vs. judges | Versioned golden dataset & baseline runner | ⬜ Not Started |
| **3.7** | **LLM-as-a-Judge** | Rubric design, pairwise comparison, position bias & calibration | Custom faithfulness & instruction-adherence judge | ⬜ Not Started |
| **3.8** | **RAG Evaluation** | RAG Triad: Context Relevance, Groundedness/Faithfulness, Answer Relevance | Automated Ragas benchmark suite | ⬜ Not Started |
| **3.9** | **Evaluating AI Agents** | Trajectory evaluation, tool-call accuracy, cost per successful run | Multi-step task completion benchmark | ⬜ Not Started |
| **3.10** | **Benchmarking Models** | `lm-evaluation-harness`, MMLU/GSM8K/HumanEval, internal domain evals | Custom domain benchmark comparison | ⬜ Not Started |

---

## 🚩 Checkpoint Project 3: Production LLMOps Platform
- **Target:** FastAPI microservice with Langfuse/OpenTelemetry tracing, Ragas + LLM-judge regression suite, and GitHub Actions CI/CD eval gates.
