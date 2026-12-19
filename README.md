@'
# RAGScope

**RAGScope** is an automated evaluation and observability framework for Retrieval-Augmented Generation (RAG) pipelines. It uses an LLM-as-a-Judge approach (LangChain + Together AI) to score retrieved document chunks for binary relevance, computes classification metrics, and streams real-time traces to Arize Phoenix.

## Key Features
- **LLM-as-a-Judge Relevance Scoring:** Scores each `(query, chunk)` pair as `1` (relevant) or `0` (not relevant) with a confidence score.
- **Retrieval Metrics & Error Analysis:** Computes Precision, Recall, Accuracy, F1-Score, confusion matrix, per-query metrics, and False Positive / False Negative breakdowns.
- **Real-Time Observability:** Integrated Arize Phoenix tracing UI (`http://localhost:6006`) for inspecting LLM calls, latency, and relevance decisions.
- **Automated Reporting:** Exports structured outputs to CSV and interactive HTML reports.
- **Production-Ready Setup:** Includes `pytest` test suite, Docker & Docker Compose support, and GitHub Actions CI/CD.

## Quick Start
```bash
git clone [https://github.com/themonusharma/ragscope.git](https://github.com/themonusharma/ragscope.git)
cd ragscope
python -m venv venv
venv\Scripts\activate
pip install -r Package_management/requirements.txt
python evaluator.py