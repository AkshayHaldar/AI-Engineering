# 1.2 Prompt Engineering for Developers

> **Goal:** Treat prompts as versioned software interfaces with strict input/output boundaries rather than ad-hoc chat strings.

## 📚 Resources
- [Prompt Engineering (Video)](https://youtu.be/2BpCk4d2Cc0?si=gG9h9BLjKm45Z-a7)
- [DeepLearning.AI — ChatGPT Prompt Engineering for Developers](https://www.deeplearning.ai/courses/chatgpt-prompt-eng)

## 🧠 Core Concepts
- System vs. Developer vs. User role hierarchy
- Delimiter & XML tag isolation (`<document>...</document>`) for untrusted user/retrieved content
- Zero-shot vs. few-shot calibration & format anchoring
- Chain-of-Thought (CoT) vs. direct extraction (latency/cost trade-off)
- Prompt leaking & basic instruction-override defenses

## 🛠️ Lab Deliverable (`02-prompt-engineering/`)
Build a **Versioned Prompt Runner & Regression Harness** that:
1. Separates prompt templates from application code with explicit input schema validation.
2. Wraps untrusted input inside strict delimiters and enforces structured output formatting.
3. Runs a small suite of normal + adversarial ("ignore previous instructions") test inputs against the template.

## ✅ Acceptance Criteria
- [ ] Templates versioned cleanly (e.g., `v1`, `v2`) with clear input/output contracts.
- [ ] Adversarial test cases explicitly verify delimiter handling and refusal/fallback behavior.
