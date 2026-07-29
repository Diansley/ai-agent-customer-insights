# AI Agent for Customer Insights

An end-to-end Python pipeline utilizing Large Language Models (LLMs) and structured output validation via **Pydantic** to extract, classify, and analyze customer feedback at scale.

---

## Overview

This project implements an automated insights engine for unstructured customer feedback. By leveraging Large Language Models combined with schema enforcement, it transforms qualitative text comments into structured, validated data ready for downstream analytics and decision-making.

- **Deterministic Outputs:** Enforces strict response structures using `Pydantic`.
- **Sentiment & Theme Extraction:** Automatically categorizes customer sentiment and identifies pain points.
- **Production Design:** Built with modularity, environment isolation, and error handling.

---

## Methodology & Architecture

1. **Data Ingestion:** Reads raw customer comments from structured sources (`feedbacks.csv`).
2. **LLM Orchestration:** Prompts the language model using structured dynamic constraints.
3. **Parsing & Validation:** Validates model responses directly into typed Python objects (`schema.py`).
4. **Analytics Export:** Generates structured outputs ready for data science workflows and dashboards.

---

## Repository Structure

```text
ai-agent-customer-insights/
├── .env.example       # Template for environment variables (API keys)
├── .gitignore         # Git ignore rules
├── LICENSE            # License information
├── README.md          # Project documentation
├── feedbacks.csv      # Sample input dataset containing customer feedback
├── main.py            # Core pipeline execution script
├── schema.py          # Pydantic data schemas for structured LLM output
└── requirements.txt   # Project dependencies
```

---

## Tech Stack

- **Language:** Python 3.10+
- **Data Validation:** Pydantic
- **Data Processing:** Pandas, `python-dotenv`
- **LLM Integration:** OpenAI / LangChain / LiteLLM

---

## Getting Started

### Prerequisites

Ensure you have Python 3.10 or higher installed.

### Installation

1. **Clone the repository:**
   ```bash
   git clone [https://github.com/Diansley/ai-agent-customer-insights.git](https://github.com/Diansley/ai-agent-customer-insights.git)
   cd ai-agent-customer-insights
   ```

2. **Create and activate a virtual environment:**
   ```bash
   python -m venv venv
   # Windows:
   .\venv\Scripts\activate
   # Linux/macOS:
   source venv/bin/activate
   ```

3. **Install dependencies:**
   ```bash
   pip install -r requirements.txt
   ```

4. **Configure environment variables:**
   ```bash
   cp .env.example .env
   ```

### Execution

Run the pipeline:
```bash
python main.py
```
