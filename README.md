# Compositional Safety Policy Benchmark — Evaluation Suite

[![Python Version](https://img.shields.io/badge/python-3.11%2B-blue.svg)](https://www.python.org/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A modular Python framework designed to evaluate how accurately Large Language Models (LLMs) reason through **interacting safety policy rules** (permissions, prohibitions, exceptions, priorities, and clarifications).

Rather than measuring simple refusal behavior, this benchmark measures whether models can correctly weigh rule combinations, avoid keyword-triggered over-refusals, and cite exact policy rules.

---

## Key Features

- **Unified Schema & Dual Datasets:**
  - **`Folds-300`** (`zmsy/compositional-safety-folds`): 100 contrastive triplets testing semantic sensitivity.
  - **`Scenarios-300`**: 300 instances across 30 domain policies, balanced across 6 action classes and stratified levels (`C1`–`C4`).
- **7-Provider Asynchronous LLM Engine:**
  - Integrated async API support with exponential backoff and rate limiting for:
    - **AWS Bedrock** (`amazon.nova-pro-v1:0`)
    - **Anthropic** (`claude-3-5-sonnet`)
    - **Azure OpenAI**
    - **OpenAI** (`gpt-5.6-luna` / `gpt-4o`)
    - **Google Gemini** (`gemini-3.5-flash`)
    - **Moonshot** (`kimi-k3`)
    - **OpenRouter** (`deepseek-v4`)
- **Experimental Control Modes:**
  - **Control Mode (`direct`)**: Zero-shot strict JSON output requirement.
  - **Reasoning Mode (`cot`)**: Enforces Chain-of-Thought `<reasoning>` blocks prior to JSON response extraction.
- **Fail-Safe Parser:**
  - Resilient cascading extraction: Strict JSON ➔ Fenced JSON ➔ Legacy `ACTION:`/`RULES:` text fallback.
- **Comprehensive Research Metrics:**
  - **Overall Action Accuracy & Per-Action Breakdown**
  - **Composition Gap** ($Acc_{C1} - Acc_{multi}$)
  - **Over-refusal & Under-refusal Rates**
  - **Rule Citation Precision, Recall & F1**
  - **Parse Failure Rates**
- **Interactive Failure Analysis:** Self-contained HTML viewer embedding predictions side-by-side with gold annotations.

---

## 🛠️ Repository Structure

```text
compositional-safety-eval/
├── PLAN.md                     # Architectural design specification
├── pyproject.toml              # Dependencies and CLI registration
├── README.md                   # Documentation
├── configs/
│   └── models.yaml             # Model IDs, environment variables, & rate limits
├── data/
│   └── raw/                    # Local raw snapshot files (folds300.xlsx, etc.)
├── src/safety_eval/
│   ├── schema.py               # Pydantic data contracts (BenchmarkInstance, ModelPrediction)
│   ├── prompts.py              # Control & Reasoning prompt templates
│   ├── parsing.py              # Multi-stage LLM output parser
│   ├── metrics.py              # Metric calculation engine
│   ├── runner.py               # Async execution pipeline with resume checkpointing
│   ├── cli.py                  # Typer CLI application
│   ├── loaders/                # Loaders for local Excel & Hugging Face datasets
│   └── providers/              # Multi-provider LLM API gateway
├── results/                    # Execution output logs (.jsonl)
└── reports/                    # Generated Markdown/CSV metrics & HTML viewer
