# 📘 Technical Document Assistant (RAG)

Upload engineering PDFs such as manuals, datasheets and papers, then ask questions in plain language. The app retrieves the most relevant passages from your documents and has an LLM answer using only that context, with the source file and page shown next to each answer.

## Features

- Upload one or several PDFs in a single step
- Retrieval-augmented answers grounded in your own documents
- Page-level source references under every answer
- Answers rendered as Markdown (lists, tables, code blocks)
- Embeddings computed locally; only the question and retrieved passages are sent to the LLM
- Responsive web UI
- JSON endpoint (`/api/ask`) for use from other tools
- Docker image for easy deployment

## Screenshots

<img src="upload_documents.png" width="48%"/> <img src="result.png" width="48%"/>

## How it works

```
PDFs -> page loader -> chunks (1000 chars, 200 overlap) -> embeddings -> Chroma index
Question -> embedding -> top 3 similar chunks -> prompt with context -> LLM -> Markdown answer + sources
```

1. Uploaded PDFs are read page by page with PyPDF.
2. Text is split into overlapping chunks so answers are not cut off at chunk boundaries.
3. Each chunk is embedded with `all-MiniLM-L6-v2` (Sentence-Transformers) and stored in a Chroma vector index.
4. A question is embedded the same way, and the 3 closest chunks are retrieved.
5. The chunks are passed as context to DeepSeek (through OpenRouter), and the answer is returned with the matching source file and page.

## Tech stack

Backend: Python 3.11, Flask
Retrieval: LangChain, ChromaDB, Sentence-Transformers, PyPDF
LLM: DeepSeek via the OpenRouter API
UI: HTML/CSS (Jinja template), markdown2 for rendering
Deployment: Docker (CPU-only PyTorch)

## Getting started

```bash
git clone <your-repo-url>
cd Smart-Technical-Document-Assistant-using-RAG
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

Create a `.env` file in the project root:

```
OPENROUTER_API_KEY=your_key_here
```

Run the app:

```bash
python app.py
```

Open http://localhost:5000, upload one or more PDFs, and start asking questions.

## Run with Docker

```bash
docker build -t doc-assistant .
docker run -p 5000:5000 --env-file .env doc-assistant
```

## API

```bash
curl -X POST http://localhost:5000/api/ask \
  -H "Content-Type: application/json" \
  -d '{"query": "What is the procedure for error code 404?"}'
```

Response:

```json
{ "answer": "..." }
```

Upload at least one PDF through the web UI first; the API answers from the currently loaded documents.

## Project structure

```
app.py              Flask app: upload, indexing, retrieval, answering
pdf_loader.py       Standalone script for testing the RAG pipeline on one PDF from the command line
templates/          Web UI
sample_manual.pdf   Example documents for testing
Dockerfile          Container build (python:3.11-slim, CPU PyTorch)
requirements.txt    Pinned dependencies
```


## Roadmap

- Persist the Chroma index and support adding and removing individual documents
- Replace the citation heuristic with chunk-level source tracking
- Add a small question set to measure retrieval and answer quality
- Hybrid search (keyword plus vector) and reranking
- Per-session indexes instead of one shared global index

## License

MIT
