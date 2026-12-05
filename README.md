# Financial Intelligence RAG Assistant

## Overview
A proof-of-concept RAG assistant for broker research. It retrieves from the provided financial news, market-price data, and SEC filings, then generates evidence-grounded answers using a local Chroma vector store.

## Features
- Natural-language questions with dated evidence and source citations
- Guardrails for stale data, missing evidence, and mismatched filing periods
- DeepEval evaluation of relevance, faithfulness, and completeness
- GEPA prompt optimization and comparison of retrieval configurations

## Data and Setup
The course-provided dataset is not included in this repository. Place the supplied files in a local folder and set `DATA_DIR` to that location.

Set `OPENAI_API_KEY` in your environment or a local `.env` file. Never commit `.env` or API credentials. Install dependencies using the notebook’s setup instructions.

## Run
Open `financial_rag_poc.ipynb` in VS Code or Jupyter and run the notebook from top to bottom. Model, embedding, and evaluation calls may incur API costs.

## Limitations
The supplied news and price data are historical (through April 22 and April 23, 2026, respectively). Results should not be treated as current market information or investment advice. Evaluation uses a small benchmark, so scores are preliminary.
