# Weaviate-LLM-retriever

A small demo showing how to build a retrieval → LLM pipeline using a local Weaviate instance and a notebook-driven workflow. The project ingests PDF text, encodes it with local embeddings (SentenceTransformers), indexes vectors into Weaviate, then runs retrieval-augmented generation with an LLM.

## Contents
- `main.ipynb` — interactive notebook demonstrating ingestion, indexing and a minimal RAG chain.
- `docker-compose.yml` — Weaviate service used for local testing.
- `requirements.txt` — Python dependencies.

## Quickstart
1. Create and activate a Python environment (recommended):

```bash
python -m venv .venv
.\.venv\Scripts\activate
```

2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Start Weaviate locally:

```bash
docker compose up -d
```

4. Open and run `main.ipynb` in Jupyter / VS Code; follow the cells in order.

## How it works (overview)
- PDF pages are split into chunks and encoded using `sentence-transformers`.
- Encodings are stored in a Weaviate collection (`RAG`) with `content` property.
- Queries are encoded locally and used in a hybrid Weaviate search to fetch relevant passages.
- The top passages are combined into a context prompt and passed to a conversational LLM for an answer.

## Notes
- This repo uses local embeddings by default to avoid remote vectorizer auth issues.
- If you want to enable server-side vectorizers or Hugging Face integration, configure Weaviate modules and set the appropriate API tokens.

## License
MIT — see `LICENSE` (not yet added).
