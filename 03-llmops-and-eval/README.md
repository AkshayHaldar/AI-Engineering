# Module 03: LLMOps, Production Deployment & Evaluation

[![Module](https://img.shields.io/badge/Module-03%20%E2%80%94%20LLMOps%20%26%20Eval-0A66C2?style=flat-square)](#)
[![Units](https://img.shields.io/badge/Units-10%20Labs%20%2B%201%20Capstone-2EA44F?style=flat-square)](#curriculum-overview)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Not%20Started-lightgrey?style=flat-square)](#curriculum-overview)

Production-first curriculum covering open-weight model serving, containerized FastAPI microservices, distributed trace observability, LLM-as-a-Judge design, RAG/agent evaluation frameworks, and CI/CD regression gates.

---

## Curriculum Overview

| Unit | Topic | Core Focus | Implementation Target | Status |
| :--- | :--- | :--- | :--- | :--- |
| **3.1** | LLMOps Fundamentals | Prompt versioning, Latency vs. Cost vs. Quality Pareto frontier | Lifecycle & versioning blueprint | Not Started |
| **3.2** | Serving Open-Source Models | vLLM (PagedAttention, continuous batching), Ollama, AWQ/GGUF/GPTQ | Local OpenAI-compatible inference endpoint | Not Started |
| **3.3** | Deploying LLM Applications | FastAPI, `uv`, Docker containerization, async SSE streaming | Production FastAPI + Docker streaming service | Not Started |
| **3.4** | Observability & Monitoring | Span tracing, TTFT/latency breakdown, token budgets (Langfuse / OTel) | Full agent & RAG trace instrumentation | Not Started |
| **3.5** | CI/CD for LLM Applications | Automated eval gates in GitHub Actions, prompt regression tests | PR-blocking CI evaluation workflow | Not Started |
| **3.6** | Evaluation Fundamentals | Golden datasets, deterministic vs. non-deterministic checks | Versioned golden dataset & baseline runner | Not Started |
| **3.7** | LLM-as-a-Judge | Rubric design, pairwise comparisons, position bias & calibration | Custom faithfulness & adherence judge | Not Started |
| **3.8** | RAG Evaluation | RAG Triad: Context Relevance, Faithfulness, Answer Relevance | Automated Ragas evaluation suite | Not Started |
| **3.9** | Evaluating AI Agents | Trajectory evaluation, tool-call accuracy, cost per successful run | Multi-step agent benchmark suite | Not Started |
| **3.10** | Benchmarking Models | `lm-evaluation-harness`, MMLU/GSM8K/HumanEval, internal benchmarks | Domain benchmark comparison | Not Started |

---

## Checkpoint Project 3: Production LLMOps Platform

- **Target Deliverable:** Containerized FastAPI microservice instrumented with Langfuse/OpenTelemetry tracing, automated Ragas + LLM-as-a-Judge regression suites, and GitHub Actions CI/CD quality gates.
- **Prerequisite:** [Module 01](../01-llms-and-rag/README.md) and [Module 02](../02-agents-and-orchestration/README.md).
