<div align="center">
<h1>DocSage</h1>

**Ask questions about your own documents, and get answers with citations.**

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE) [![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)](https://www.python.org/) [![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?logo=streamlit&logoColor=white)](https://streamlit.io/) [![ChromaDB](https://img.shields.io/badge/ChromaDB-4D7C0F)](https://www.trychroma.com/) [![Live Demo](https://img.shields.io/badge/Live%20Demo-Hugging%20Face-FFD21F?logo=huggingface&logoColor=black)](https://huggingface.co/spaces/summaira-muzaffar/docsage)

[What it does](#what-it-does) · [Quick Start](#how-to-run-it) · [Live Demo](https://huggingface.co/spaces/summaira-muzaffar/docsage) · [How it works](#how-it-works) · [Settings](#settings)
</div>

Live demo: https://huggingface.co/spaces/summaira-muzaffar/docsage

## What it does

Ask questions about your own documents.

- The app finds the most relevant passages in your documents.
- It gives those passages to Gemini, and Gemini writes the answer.
- Gemini is Google's large language model.
- Every answer comes with citations like `[1]`, so you can check where it came from.
- This method is called RAG: retrieval augmented generation.
- Retrieval means finding the right passages first, instead of asking the model to guess from memory.

## How it works

![Architecture](architecture.svg)

- Put your documents in data/docs/, as PDF, TXT or MD files.
- Ingest once with python ingest.py, which splits them into chunks and stores vectors in ChromaDB.
- Ask a question with python ask.py, or in the Streamlit app, app.py.
- The retriever in rag/retriever.py finds the top 4 passages closest to your question.
- Gemini, Google large language model, answers using only those passages.
- Every answer comes with citations like [1], so you can check where it came from.

## How to run it

### Quick start

| Step | Windows | Mac / Linux |
|---|---|---|
| 1. Create environment | `python -m venv .venv` | `python -m venv .venv` |
| 2. Activate it | `.venv\Scripts\activate` | `source .venv/bin/activate` |
| 3. Install | `pip install -r requirements.txt` | `pip install -r requirements.txt` |
| 4. Create settings file | `copy .env.example .env` | `cp .env.example .env` |
| 5. Add your key | Open `.env`, set `GEMINI_API_KEY=<redacted> | Open `.env`, set `GEMINI_API_KEY=<redacted> |
| 6. Build the index | `python ingest.py` | `python ingest.py` |
| 7. Ask | `python ask.py "How many sick days do I get?"` | same |

- Get a free key at [aistudio.google.com](https://aistudio.google.com), then Get API key.
- The first `ingest.py` run downloads a small embedding model, so it takes a minute.
- An embedding model turns text into numbers (vectors) so similar text can be found by search.
- No key yet? Set `LLM_BACKEND=echo` in `.env` to see only the retrieved text.

### Ways to run it

| Want | Command |
|---|---|
| Terminal Q and A | `python ask.py` |
| Web app (chat UI) | `streamlit run app.py --server.fileWatcherType none` |
| Web API (docs at `/docs`) | `uvicorn api:app --reload` |
| Retrieval score | `python evaluate.py` |

In the web app, click **Build / rebuild index** in the sidebar once before asking.

## Use your own documents

1. Put `.md`, `.txt` or `.pdf` files in `data/docs/`.
2. Run `python ingest.py` again.
3. Replace `eval/questions.json` with 20 to 30 questions about your files.

## Settings (`.env`)

| Setting | Default | Meaning |
|---|---|---|
| `GEMINI_API_KEY` | none | Your Gemini key. Never commit `.env`. |
| `GEMINI_MODEL` | `gemini-2.5-flash-lite` | Model used to write answers |
| `LLM_BACKEND` | `gemini` | `gemini` or `echo` (no LLM) |
| `EMBED_BACKEND` | `local` | `local` (real model) or `hash` (offline test) |
| `CHUNK_SIZE` | `500` | Characters per chunk |
| `CHUNK_OVERLAP` | `80` | Characters shared between chunks |
| `TOP_K` | `4` | Passages sent to the LLM |

## How it works

Two steps, ingest once, ask every time:

- Ingest: documents become chunks, chunks become vectors, vectors are saved in `chroma_db/`.
- Ask: your question becomes a vector, the top-k chunks are found, Gemini answers with sources.
- ChromaDB is the vector database that stores and searches the vectors.
- Top-k means the k most relevant passages, here 4 by default.

| File | Job |
|---|---|
| `config.py` | All settings |
| `rag/loader.py` | Read .md / .txt / .pdf |
| `rag/chunker.py` | Split text into overlapping chunks |
| `rag/embedder.py` | Text to vectors |
| `rag/store.py` | ChromaDB: save and search vectors |
| `rag/retriever.py` | Question to top-k chunks |
| `rag/llm.py` | Prompt + Gemini call (or echo mode) |
| `rag/pipeline.py` | Connects everything |
| `ingest.py`, `ask.py`, `evaluate.py` | Command line tools |
| `app.py` | Streamlit chat app |
| `api.py` | FastAPI web API |

## Results

The original README gives no measured accuracy numbers, only the command `python evaluate.py` to score retrieval yourself. No results are invented here.

## Troubleshooting

| Problem | Fix |
|---|---|
| `API key not valid` | Check `.env`: no quotes, no spaces around `=` |
| `429` error | Free tier limit. Wait a minute and retry |
| Answer is "I don't know based on the documents" | The documents don't cover it. This is correct behavior |
| No results or empty answers | Run `python ingest.py` again |

## Experiments

- Change one setting at a time, then re-run `python ingest.py` and `python evaluate.py`.

| Setting | Try |
|---|---|
| `CHUNK_SIZE` | 200, 500, 1000 |
| `TOP_K` | 1, 2, 4, 8 |
| `CHUNK_OVERLAP` | 0, 80 |

Next upgrades: hybrid search (BM25 + vectors), a reranker, metadata filters, query rewriting, RAGAS evaluation, Docker.
