# 1.1 LLM Fundamentals

> **Goal:** Understand how LLMs tokenize text, manage context windows, sample next tokens, and incur latency/cost—before writing a single API wrapper.

## 📚 Resources
- [Andrej Karpathy — Intro to Large Language Models (Video)](https://youtu.be/zjkBMFhNj_g?si=dd3SjEUKROLJsnH0)
- [Hugging Face LLM Course — Chapter 1](https://huggingface.co/learn/llm-course/chapter1/1)

## 🧠 Core Concepts
- Byte-Pair Encoding (BPE) tokenization & why token count ≠ word count (numbers, JSON, whitespace, non-English text)
- Context window budgeting (`input_tokens + max_output_tokens <= context_limit`)
- Autoregressive generation & KV-cache intuition (prefill vs. decode latency)
- Sampling controls: `temperature`, `top_p`, `top_k`, and deterministic (`temp=0`) reproducibility caveats

## 🛠️ Lab Deliverable (`01-llm-fundamentals/`)
Build a CLI **Tokenizer & Context Budget Inspector** using `tiktoken` (and optionally HF `tokenizers`) that:
1. Visualizes token boundaries and token-to-character ratios across prose, Python code, JSON, and numbers.
2. Calculates estimated API cost and context-window utilization across target models.
3. Flags payloads that breach configurable `input + reserved_output` limits.

## ✅ Acceptance Criteria
- [ ] Pure Python CLI + unit tests covering edge cases (empty strings, Unicode/emojis, oversized inputs).
- [ ] No hardcoded magic token multipliers (actual tokenizer counts used).
- [ ] Concise notes on BPE failure modes documented in `notes/` or local `README.md`.
