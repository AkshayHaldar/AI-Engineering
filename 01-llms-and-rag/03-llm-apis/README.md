# 1.3 Working with LLM APIs

> **Goal:** Build production-grade, fault-tolerant LLM API clients supporting streaming, bounded concurrency, retries, and cost telemetry.

## 📚 Resources
- [Working with LLM APIs (Video)](https://youtu.be/-A7njXsJl5M?si=QESXJajkNvfYQxgu)
- [DeepLearning.AI — Building Systems with the ChatGPT API](https://www.deeplearning.ai/courses/chatgpt-building-system)
- [Alternate LLM API Guide — OpenAI, Claude & Gemini](https://machinelearningplus.com/gen-ai/llm-api-call-openai-claude-gemini/)

## 🧠 Core Concepts
- Unified provider abstraction across OpenAI, Anthropic (Claude), and Google (Gemini)
- Server-Sent Events (SSE) / token streaming for low Time-To-First-Token (TTFT)
- `asyncio` batching with bounded concurrency (`asyncio.Semaphore`)
- Timeouts, transient vs. fatal errors (`429`/`5xx` vs. `400`/`401`), and exponential backoff with jitter
- Per-request token & cost accounting

## 🛠️ Lab Deliverable (`03-llm-apis/`)
Build a **Framework-Free Multi-Provider Async Client** that:
1. Exposes a single normalized `LLMResponse` interface (`text`, `model`, `input_tokens`, `output_tokens`, `latency_ms`, `cost_usd`).
2. Supports streaming and non-streaming calls across at least two providers (e.g., OpenAI + Gemini or Anthropic).
3. Implements bounded async batching + exponential backoff with jitter using mocked failure tests.

## ✅ Acceptance Criteria
- [ ] Never retries `4xx` client/auth bugs; retries `429` and `5xx` with capped backoff + jitter.
- [ ] Enforces explicit request timeouts and logs token usage on every call.
- [ ] Unit tests verify retry/backoff and error classification without burning live API credits.
