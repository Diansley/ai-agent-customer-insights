# AI Agent for Customer Insights 🤖📊

An end-to-end Python pipeline utilizing Large Language Models (LLMs) and structured output validation via **Pydantic** to extract, classify, and analyze customer feedback at scale.

---

## Features

- **Structured Output Validation:** Enforces strict response schemas using `Pydantic` to ensure deterministic data extraction from unstructured text.
- **Sentiment & Theme Classification:** Automatically categorizes customer sentiment, identifies key pain points, and extracts actionable business insights.
- **Production-Ready Architecture:** Designed with modularity, environment configuration via `.env`, and clean error handling.

---

## Architecture & Workflow

1. **Data Ingestion:** Reads raw customer comments from structured sources (`feedbacks.csv`).
2. **LLM Orchestration:** Processes text prompts with dynamic validation constraints.
3. **Parsing & Structuring:** Converts model outputs directly into validated Python data objects (`schema.py`).
4. **Analytics Export:** Generates structured datasets ready for downstream data science workflows and dashboards.

---

## Repository Structure

```text
ai-agent-customer-insights/
├── .env.example       # Template for environment variables (API keys)
├── .gitignore         # Git ignore configuration
├── LICENSE            # License information
├── README.md          # Project documentation
├── feedbacks.csv      # Sample input dataset containing customer feedback
├── main.py            # Core pipeline execution script
├── schema.py          # Pydantic data schemas for structured LLM output
└── requirements.txt   # Project dependencies
