# BookChat API (LangChain backend)

FastAPI + LangChain + FAISS for PDF ingestion, retrieval, and chat.

## Features

- PDF ingestion and chunking (`page`, `chapter` metadata)
- Vector indexing per book with FAISS (Ollama or Gemini embeddings)
- Query classification and intent-aware chat
- Book / chapter summaries
- Optional Gemini native TTS (`POST /tts`)

## Setup

1. Create and activate a virtual environment.
2. `pip install -r requirements.txt`
3. `cp .env.example .env` and configure (Ollama URL, optional `GEMINI_API_KEY`).
4. With Ollama: `ollama pull nomic-embed-text` and `ollama pull llama3.2` (or your chosen models).
5. Run: `uvicorn app.main:app --reload --port 8001`

## Main endpoints

- `POST /books/ingest` (multipart PDF)
- `GET /books`
- `POST /chat`
- `POST /tts` (Gemini speech, WAV)
- `POST /query/classify`
- `GET /books/{book_id}/summary`
