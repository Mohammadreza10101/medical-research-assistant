# Medical Research Assistant

A multimodal RAG and GraphRAG research assistant for Multiple Sclerosis (MS) scientific literature.

## Project Goals

The system aims to:

- Ingest and process scientific PDF papers.
- Extract text, tables, and figures.
- Retrieve relevant evidence using vector search.
- Build and query a medical knowledge graph.
- Generate evidence-grounded answers with source citations.
- Compare different retrieval and generation strategies.

## Planned Architecture

1. Document ingestion
2. Document processing and chunking
3. Vector database
4. Knowledge graph
5. Retrieval pipelines
6. Answer generation and citation verification
7. Evaluation
8. API and user interface

## Technology Stack

- Python 3.12
- LangChain and LangGraph
- ChromaDB
- Neo4j
- FastAPI
- Streamlit
- Ollama / Groq

## Project Status

**Currently in setup and architecture development.**

Features will be implemented incrementally, starting with the baseline homework requirements.

## Setup

```bash
uv sync --extra dev
source .venv/bin/activate
```

## Project Structure

```text
medical-research-assistant/
├── data/
├── notebooks/
├── reports/
├── scripts/
├── src/
│   └── medical_rag/
│       ├── ingestion/
│       ├── processing/
│       ├── retrieval/
│       ├── graph/
│       ├── generation/
│       ├── evaluation/
│       └── api/
├── tests/
├── pyproject.toml
└── README.md
```
