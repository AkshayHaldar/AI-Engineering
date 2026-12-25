# Module 2: Integration, Agents & Multi-Agent Orchestration

> **Objective:** Transform static LLM calls into goal-driven, tool-using systems with validated schemas, persistent memory, state-machine orchestration, and Model Context Protocol (MCP) integrations.

---

## 📚 Curriculum Overview

| Step | Topic | Core Focus | Hands-on Deliverable | Status |
|---|---|---|---|---|
| **2.1** | **Function Calling & Tool Use** | JSON Schema tool definitions, multi-turn tool execution loops | Native tool execution loop with strict schema validation | ⬜ Not Started |
| **2.2** | **Structured Outputs & Validation** | Pydantic enforcement, Instructor, self-healing retries on schema violation | Nested data extractor with deterministic validation | ⬜ Not Started |
| **2.3** | **LLM Applications with Frameworks** | LCEL, LlamaIndex abstractions, composability vs. over-abstraction trade-offs | Minimal framework comparison against raw Python pipelines | ⬜ Not Started |
| **2.4** | **Agent Fundamentals** | ReAct (Reason + Act + Observe), stopping criteria, infinite loop guards | ReAct agent built from scratch in pure Python | ⬜ Not Started |
| **2.5** | **Agentic Design Patterns** | Reflection, Tool Use, Planning, Routing, Multi-agent Collaboration | Self-critiquing reflection agent for code/output refinement | ⬜ Not Started |
| **2.6** | **Orchestration with LangGraph** | StateGraphs, conditional edges, cycles, human-in-the-loop checkpoints | Stateful workflow agent with checkpointing & approval node | ⬜ Not Started |
| **2.7** | **Multi-Agent Systems** | Hierarchical vs. peer swarms, CrewAI roles, handoff protocols | Multi-agent research team (Researcher, Fact-Checker, Editor) | ⬜ Not Started |
| **2.8** | **Agent Memory & State** | Working vs. episodic/semantic memory, session persistence (Zep/Mem0) | Persistent agent with cross-session user recall | ⬜ Not Started |
| **2.9** | **Agentic RAG** | Router query engines, Corrective RAG (CRAG), Self-RAG | Retrieval-grading agent with web search fallback | ⬜ Not Started |
| **2.10** | **Model Context Protocol (MCP)** | Client-server architecture, Tools/Resources/Prompts over stdio & SSE | Custom MCP server exposing local DB/tools | ⬜ Not Started |

---

## 🚩 Checkpoint Project 2: Autonomous Enterprise Workflow Agent
- **Target:** Multi-agent LangGraph orchestration service with persistent memory, MCP tool servers, human-in-the-loop approval gates, and self-correction loops.

> **Prerequisite:** Complete [Module 1: LLMs & RAG](../01-llms-and-rag/README.md) first so your retrieval and API foundations are rock-solid.
