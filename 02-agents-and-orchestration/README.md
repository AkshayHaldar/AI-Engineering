# Module 02: Integration, Orchestration & Agents

[![Module](https://img.shields.io/badge/Module-02%20%E2%80%94%20Agents%20%26%20Orchestration-0A66C2?style=flat-square)](#)
[![Units](https://img.shields.io/badge/Units-10%20Labs%20%2B%201%20Capstone-2EA44F?style=flat-square)](#curriculum--resource-index)
[![Python](https://img.shields.io/badge/Python-3.11%2B-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Status](https://img.shields.io/badge/Status-Not%20Started-lightgrey?style=flat-square)](#curriculum--resource-index)

Production-first curriculum covering deterministic tool execution, schema-enforced structured outputs, state-machine orchestration (LangGraph), multi-agent coordination, persistent memory, Agentic RAG, and the Model Context Protocol (MCP). Every loop is built from raw primitives first so control flow, termination bounds, and failure recovery remain transparent before adopting frameworks.

---

## Target Outcomes

Upon completing this module, you should be able to:
- Turn stateless chat completions into reliable software interfaces using JSON Schema tool calling and Pydantic validation with self-healing retries.
- Implement a raw Python ReAct (`Reason -> Act -> Observe`) loop with explicit max-step guards, token budgets, and safe error feedback.
- Design stateful agent workflows using LangGraph (`StateGraph`, conditional routing, checkpointing, and human-in-the-loop approval gates).
- Architect persistent short-term and long-term agent memory as well as Corrective/Self-RAG routers.
- Build and expose standardized external tools, resources, and prompts via custom Model Context Protocol (MCP) servers.

---

## Curriculum & Resource Index

| Unit | Topic | Primary Video | Course / Technical Guide | Implementation | Status |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **2.1** | [Function Calling & Tool Use](#21-function-calling-and-tool-use) | — | [DeepLearning.AI — Functions, Tools & Agents with LangChain](https://www.deeplearning.ai/courses/functions-tools-agents-langchain) | `01_function_calling/` | Not Started |
| **2.2** | [Structured Outputs & Validation](#22-structured-outputs-and-validation) | [Structured Outputs & Validation](https://youtu.be/3xUW1Do9zOs?si=tP-cEef3QPj40dKb) | [DeepLearning.AI — Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output) | `02_structured_outputs/` | Not Started |
| **2.3** | [LLM Applications with Frameworks](#23-llm-applications-with-frameworks) | — | [DeepLearning.AI — Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output) | `03_frameworks_tradeoffs/` | Not Started |
| **2.4** | [Agent Fundamentals](#24-agent-fundamentals) | [Agent Fundamentals](https://youtu.be/F8NKVhkZZWI?si=ilGkcBfa19zD1eoc) | [Hugging Face AI Agents Course — Unit 1](https://huggingface.co/learn/agents-course/unit1/introduction) | `04_agent_fundamentals/` | Not Started |
| **2.5** | [Agentic Design Patterns](#25-agentic-design-patterns) | [Agentic Design Patterns](https://youtu.be/e2zIr_2JMbE?si=gP2dYMiwcwMJaoq3) | [DeepLearning.AI — Agentic AI](https://www.deeplearning.ai/courses/agentic-ai) | `05_agentic_patterns/` | Not Started |
| **2.6** | [Orchestration with LangGraph](#26-orchestration-with-langgraph) | [Orchestration with LangGraph](https://youtu.be/1w5cCXlh7JQ?si=Kr3yPStWkGa12S6-) | [DeepLearning.AI — AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph) | `06_langgraph/` | Not Started |
| **2.7** | [Multi-Agent Systems](#27-multi-agent-systems) | [Multi-Agent Systems](https://youtu.be/I90xJlzAUW0?si=84BCPzj5H97-mcjs) | [DeepLearning.AI — Multi AI Agent Systems with CrewAI](https://www.deeplearning.ai/courses/multi-ai-agent-systems-with-crewai) | `07_multi_agent/` | Not Started |
| **2.8** | [Agent Memory & State](#28-agent-memory-and-state) | [Agent Memory & State](https://youtu.be/e-wBojpJrrQ?si=o2qJqLm1M-xiDfLt) | [DeepLearning.AI — Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph/lesson/a0k5a/baseline-email-assistant) | `08_agent_memory/` | Not Started |
| **2.9** | [Agentic RAG](#29-agentic-rag) | [Agentic RAG](https://youtu.be/3ZDeqTIXBPM?si=KZ2nXgVqCb13q_Mg) | [DeepLearning.AI — Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex) | `09_agentic_rag/` | Not Started |
| **2.10** | [Model Context Protocol (MCP)](#210-model-context-protocol-mcp) | [Model Context Protocol (MCP)](https://youtu.be/tzrwxLNHtRY?si=i0sj4_F8715DQEc_) | [Hugging Face MCP Course — Unit 0](https://huggingface.co/learn/mcp-course/unit0/introduction) | `10_mcp/` | Not Started |
| **CP2** | [Capstone: Autonomous Enterprise Workflow Agent](#checkpoint-project-2-autonomous-enterprise-workflow-agent) | — | Integrated System Specification | `../projects/` | Not Started |

---

## Reference Agentic Architecture

By the end of Unit 2.10, single-turn tool calls evolve into bounded, checkpointed state machines backed by persistent memory and standardized MCP tool servers:

```mermaid
flowchart LR
    U["User Request"] --> M["2.8 Episodic / Semantic Memory Recall"]
    M --> P["2.5 / 2.6 LangGraph StateGraph (Plan & Route)"]
    P -->|"Needs Knowledge"| R["2.9 Agentic RAG (Grade & Rewrite / Web Fallback)"]
    P -->|"Needs Action"| T["2.1 / 2.10 Validated Tool Call via MCP"]
    P -->|"High-Risk Action"| H["2.6 Human-in-the-Loop Checkpoint"]
    R --> O["2.2 / 2.4 Observation + Schema Validation"]
    T --> O
    H -->|"Approved"| T
    O -->|"Critique / Retry (Bounded)"| P
    O -->|"Done"| S["2.2 Structured Final Output + Memory Write"]
```

---

## Engineering Standards & Safety Constraints

All labs in this module adhere to four production engineering constraints:

1. **Raw Control Loops First** — Implement native tool dispatch, schema validation retries, and the ReAct loop in pure Python (`2.1`, `2.2`, `2.4`) before adopting LangGraph, CrewAI, or LlamaIndex.
2. **Strict Schema Boundaries** — Every tool argument and structured LLM response must pass Pydantic validation; validation failures feed concise error messages back into bounded retry loops.
3. **Hard Termination & Budget Guards** — Every agent loop enforces `max_iterations`, cumulative token/cost ceilings, and per-tool timeouts so runaway loops cannot hang or drain spend.
4. **Least-Privilege Tooling & HITL** — Side-effecting tools (writes, external emails, destructive operations) require explicit validation and human-in-the-loop checkpoints before execution.

---

## Unit Specifications

### 2.1 Function Calling and Tool Use

> Equip an LLM with typed tool contracts so it transitions from passive text generation into software that safely executes real actions.

- **Goal:** Give a model callable tools—the capability that turns an LLM from a chatbot into software that takes real actions.
- **References**
  - Course: [DeepLearning.AI — Functions, Tools & Agents with LangChain](https://www.deeplearning.ai/courses/functions-tools-agents-langchain)
- **Core Concepts & Failure Modes**
  - JSON Schema function definitions (`name`, `description`, `parameters`, strict required fields).
  - Multi-turn tool execution lifecycle (`assistant tool_call -> local dispatch -> tool result message -> final synthesis`).
  - Parallel tool calls vs. sequential dependencies.
  - Failure modes: hallucinated tool names, missing/wrong-type arguments, and unhandled exceptions crashing the conversation loop.
- **Deliverable (`01_function_calling/`)**
  - **Native Tool Execution Loop** in raw Python supporting multiple deterministic local tools (e.g., calculator, SQLite read query, file/API lookup) with argument validation and graceful error return strings.
- **Verification Criteria**
  - Rejects unknown tool names and invalid argument payloads cleanly without crashing.
  - Unit tests cover multi-turn tool chaining and malformed tool-call recovery.

---

### 2.2 Structured Outputs and Validation

> Enforce deterministic, type-safe JSON contracts on LLM responses using Pydantic schemas and self-healing retry loops.

- **References**
  - Video: [Structured Outputs & Validation](https://youtu.be/3xUW1Do9zOs?si=tP-cEef3QPj40dKb)
  - Course: [DeepLearning.AI — Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output)
- **Core Concepts & Failure Modes**
  - Constrained decoding (`response_format` / JSON Schema mode) vs. prompt-only JSON instructions.
  - Pydantic model enforcement, custom field validators, nested schemas, and `Enum` constraints.
  - Instructor-style self-healing retry loops: feeding exact Pydantic `ValidationError` traces back to the model up to `max_retries`.
  - Failure modes: partial/truncated JSON on `max_tokens`, silent null defaults, and schema drift.
- **Deliverable (`02_structured_outputs/`)**
  - **Nested Extraction & Validation Pipeline** extracting structured entities/records from messy unstructured text with automatic Pydantic validation and bounded retry repair.
- **Verification Criteria**
  - Zero raw `json.loads()` without schema validation.
  - Mocked tests verify self-healing repair on intentionally malformed outputs and hard failure after `max_retries`.

---

### 2.3 LLM Applications with Frameworks

> Understand when orchestration frameworks accelerate delivery—and when raw Python is simpler, faster, and easier to debug.

- **References**
  - Course: [DeepLearning.AI — Getting Structured LLM Output](https://www.deeplearning.ai/courses/getting-structured-llm-output)
- **Core Concepts & Failure Modes**
  - Composable chain abstractions (LCEL / LlamaIndex workflows) vs. explicit Python async pipelines.
  - Inspection and debugging friction when frameworks bury prompts, retries, and token accounting behind opaque wrappers.
  - Vendor lock-in and breaking version churn vs. thin internal adapter layers.
- **Deliverable (`03_frameworks_tradeoffs/`)**
  - **Side-by-Side Comparison Lab** implementing one structured extraction + retrieval workflow in raw Python (using Module 1 primitives) vs. a framework pipeline, documenting latency, LOC, and debuggability trade-offs.
- **Verification Criteria**
  - Both implementations produce identical schema-validated outputs on shared test fixtures.
  - Trade-off matrix recorded covering observability, error handling, and bundle/dependency footprint.

---

### 2.4 Agent Fundamentals

> Internalize the Thought-Action-Observation loop and build a bounded autonomous ReAct agent from scratch.

- **Goal:** Understand what makes an AI agent different from a chatbot and how the observe/reason/act loop works—the mental model behind every agentic system.
- **References**
  - Video: [Agent Fundamentals](https://youtu.be/F8NKVhkZZWI?si=ilGkcBfa19zD1eoc)
  - Course: [Hugging Face AI Agents Course — Unit 1](https://huggingface.co/learn/agents-course/unit1/introduction)
- **Core Concepts & Failure Modes**
  - Chatbot (single-turn or stateless chat) vs. Agent (goal-directed, environment-observing loop).
  - ReAct (`Reason -> Act -> Observe`) loop mechanics and scratchpad formatting.
  - Stopping criteria, cycle detection (repeating the same failing tool call), and `max_steps` / token budget circuit breakers.
- **Deliverable (`04_agent_fundamentals/`)**
  - **From-Scratch Python ReAct Agent** operating over a small toolset with full step-by-step trajectory logging and loop-guard termination.
- **Verification Criteria**
  - No agent frameworks used in the core loop.
  - Tests prove the agent terminates gracefully when hitting `max_steps`, repeated-action loops, or unrecoverable tool errors.

---

### 2.5 Agentic Design Patterns

> Master the core architectural patterns—Reflection, Tool Use, Planning, Routing, and Multi-Agent Collaboration—that govern reliable agent behavior.

- **References**
  - Video: [Agentic Design Patterns](https://youtu.be/e2zIr_2JMbE?si=gP2dYMiwcwMJaoq3)
  - Course: [DeepLearning.AI — Agentic AI](https://www.deeplearning.ai/courses/agentic-ai)
- **Core Concepts & Failure Modes**
  - **Reflection:** Generator + Critic self-refinement loops (when critique helps vs. when it oscillates or drifts).
  - **Planning & Decomposition:** Upfront task graphs vs. dynamic replanning.
  - **Routing & Dynamic Dispatch:** Classifying intent to specialized prompts/models/tools.
  - **Cost/Latency Amplification:** Why multi-step reflection multiplies token spend and TTFT if left uncalibrated.
- **Deliverable (`05_agentic_patterns/`)**
  - **Reflection Code/Spec Refinement Agent** that generates an artifact, runs deterministic checks/critique (e.g., unit tests or schema linter), and refines output up to a fixed iteration cap.
- **Verification Criteria**
  - Reflection stops immediately once deterministic verification passes (no wasted cycles).
  - Logs token usage and quality delta across iteration `0 -> N`.

---

### 2.6 Orchestration with LangGraph

> Model complex agent workflows as explicit state graphs with conditional routing, persistent checkpoints, and human-in-the-loop interrupts.

- **References**
  - Video: [Orchestration with LangGraph](https://youtu.be/1w5cCXlh7JQ?si=Kr3yPStWkGa12S6-)
  - Course: [DeepLearning.AI — AI Agents in LangGraph](https://www.deeplearning.ai/courses/ai-agents-in-langgraph)
- **Core Concepts & Failure Modes**
  - `StateGraph`, typed state schemas (`TypedDict` / Pydantic), reducer functions, nodes, and conditional edges.
  - Cyclic execution vs. DAGs and bounded retry edges.
  - Checkpointing, thread IDs, time-travel state replay, and **Human-in-the-Loop (HITL)** `interrupt` gates before high-impact actions.
- **Deliverable (`06_langgraph/`)**
  - **Stateful Workflow Agent in LangGraph** implementing conditional routing, SQLite/memory checkpointing, and a human approval pause before executing a simulated external write action.
- **Verification Criteria**
  - Graph can pause mid-execution, persist state across process restarts (via `thread_id`), and resume cleanly upon approval or rejection.

---

### 2.7 Multi-Agent Systems

> Coordinate specialized agents using hierarchical, supervisor, or peer handoff topologies without descending into coordination chaos.

- **References**
  - Video: [Multi-Agent Systems](https://youtu.be/I90xJlzAUW0?si=84BCPzj5H97-mcjs)
  - Course: [DeepLearning.AI — Multi AI Agent Systems with CrewAI](https://www.deeplearning.ai/courses/multi-ai-agent-systems-with-crewai)
- **Core Concepts & Failure Modes**
  - Single-agent with well-scoped tools vs. multi-agent specialization (when splitting context actually improves accuracy).
  - Topologies: Supervisor/Worker, Sequential Pipeline, Hierarchical Delegation, Peer Handoffs.
  - CrewAI roles, tasks, structured handoff payloads, and avoiding "telephone game" context loss across agent hops.
- **Deliverable (`07_multi_agent/`)**
  - **Multi-Agent Research & Review Pipeline** (Researcher -> Fact-Checker -> Editor) passing typed intermediate artifacts rather than bloated raw chat histories.
- **Verification Criteria**
  - Explicit handoff contracts between roles and deterministic final output schema.
  - Documents when a single LangGraph agent outperforms multi-agent overhead.

---

### 2.8 Agent Memory and State

> Persist working, episodic, and semantic memory across sessions without polluting the context window with stale or conflicting facts.

- **References**
  - Video: [Agent Memory & State](https://youtu.be/e-wBojpJrrQ?si=o2qJqLm1M-xiDfLt)
  - Course: [DeepLearning.AI — Long-Term Agentic Memory with LangGraph](https://www.deeplearning.ai/courses/long-term-agentic-memory-with-langgraph/lesson/a0k5a/baseline-email-assistant)
- **Core Concepts & Failure Modes**
  - Memory taxonomy: Short-term working state (thread messages), Episodic memory (past interaction examples), Semantic memory (user/domain facts), Procedural memory (learned rules/prompts).
  - Memory retrieval, summarization/compaction, and conflict resolution (overwriting outdated user preferences).
  - Persistence backends: LangGraph Store / Checkpointer, Zep, Mem0.
- **Deliverable (`08_agent_memory/`)**
  - **Cross-Session Stateful Assistant** that extracts user preferences/facts into a persistent store, recalls relevant memory on new threads, and updates stale entries cleanly.
- **Verification Criteria**
  - Memory persists across independent session runs (`thread_id` A -> `thread_id` B).
  - Tests verify preference updates overwrite/supersede conflicting older facts.

---

### 2.9 Agentic RAG

> Upgrade static RAG into a self-evaluating retrieval loop capable of query routing, sub-question decomposition, relevance grading, and web fallback.

- **References**
  - Video: [Agentic RAG](https://youtu.be/3ZDeqTIXBPM?si=KZ2nXgVqCb13q_Mg)
  - Course: [DeepLearning.AI — Building Agentic RAG with LlamaIndex](https://www.deeplearning.ai/courses/building-agentic-rag-with-llamaindex)
- **Core Concepts & Failure Modes**
  - Router query engines (vector index vs. summary index vs. structured SQL/tool lookup).
  - Sub-question query planning for multi-part comparative questions.
  - **Corrective RAG (CRAG):** Grading retrieved chunk relevance; rewriting queries or triggering web fallback when local recall fails.
  - **Self-RAG:** Checking groundedness/support before emitting final answers.
- **Deliverable (`09_agentic_rag/`)**
  - **Corrective Agentic RAG Router** integrating Module 1 hybrid retrieval with relevance grading, query reformulation, and an explicit fallback path when local documents lack coverage.
- **Verification Criteria**
  - Evaluates in-domain, out-of-domain, and multi-hop queries cleanly.
  - Bounded rewrite retries prevent infinite retrieval loops on unanswerable questions.

---

### 2.10 Model Context Protocol (MCP)

> Standardize how agents discover and invoke external tools, data resources, and prompt templates using Anthropic's open MCP specification.

- **References**
  - Video: [Model Context Protocol (MCP)](https://youtu.be/tzrwxLNHtRY?si=i0sj4_F8715DQEc_)
  - Course: [Hugging Face MCP Course — Unit 0](https://huggingface.co/learn/mcp-course/unit0/introduction)
- **Core Concepts & Failure Modes**
  - MCP Client-Host-Server architecture decoupling agent logic from external integrations.
  - Core primitives: **Tools** (model-controlled actions), **Resources** (application/context-controlled read data), **Prompts** (user-invoked templates).
  - Transports: `stdio` (local subprocesses) vs. Streamable HTTP / SSE (remote services), plus schema validation and auth/sandboxing boundaries.
- **Deliverable (`10_mcp/`)**
  - **Custom Python MCP Server & Client** exposing local database/document search tools and structured resources over `stdio`, connected to an agent loop.
- **Verification Criteria**
  - Server passes schema discovery (`list_tools`, `list_resources`) and executes valid/invalid tool calls cleanly.
  - Read vs. write capabilities are clearly separated with input sanitization.

---

## Checkpoint Project 2: Autonomous Enterprise Workflow Agent

- **Target Deliverable:** Production-oriented multi-agent orchestration service built with **LangGraph** and **MCP** featuring:
  - Persistent thread checkpointing and cross-session semantic memory
  - Standardized tool integrations via custom MCP server(s)
  - Corrective Agentic RAG for grounded knowledge lookup
  - Human-in-the-loop approval gates for side-effecting actions
  - Full trajectory logging, bounded step/cost limits, and automated failure-recovery tests
