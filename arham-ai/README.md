# Isnee Personal AI Assistant

Isnee is a production-oriented personal AI assistant scaffold built with Python 3.12, FastAPI, Streamlit, SQLite, LangGraph, and LangChain. The project is designed as a modular foundation that can grow from a local assistant into a deployed multi-provider AI application.

## Goals

- Provide a clean, maintainable architecture for chat, memory, RAG, research, finance workflows, notes, file management, dashboard views, settings, and logging.
- Store local state in SQLite first while keeping the database layer easy to upgrade later.
- Support OpenAI-compatible LLM providers, including OpenAI, Ollama, Gemini, and OpenRouter through configuration.
- Avoid hardcoded secrets by using environment variables loaded from `.env`.

## Planned Project Structure

```text
arham-ai/
├── backend/          # FastAPI application, API routes, schemas, dependencies
├── frontend/         # Streamlit user interface
├── agents/           # LangGraph workflows and assistant agent orchestration
├── memory/           # Long-term memory services and retrieval logic
├── database/         # SQLite models, migrations, sessions, repositories
├── tools/            # Research, finance, notes, file, and utility tools
├── rag/              # Document ingestion, chunking, embeddings, retrieval
├── uploads/          # Local uploaded-file storage directory
├── prompts/          # System prompts and prompt templates
├── config/           # Settings, provider configuration, logging setup
├── tests/            # Unit and integration tests
├── docs/             # Project documentation
├── requirements.txt  # Python dependencies
├── README.md         # Project overview and usage documentation
└── .env.example      # Example environment variables
```

## Feature Roadmap

### Chat

- Chat with conversation memory.
- Persist conversation history.
- Stream responses from the backend to the frontend.
- Render Markdown responses in the Streamlit UI.

### Long-Term Memory

- Save user preferences and important facts.
- Retrieve relevant memories automatically during chat.
- Store memories in SQLite with metadata for future search and ranking.

### Document Assistant

- Upload PDFs, Word documents, and text files.
- Extract and chunk document text.
- Ask questions over uploaded files using Retrieval-Augmented Generation.

### Research Agent

- Search the web.
- Read and summarize multiple sources.
- Cite sources in final reports.
- Save research history for dashboard review.

### Finance Assistant

- Stock research workflow.
- ETF, commodity, and gold-market explainers.
- Option-chain analysis framework.
- Trading journal support.

> Isnee is for research and education only. It must not provide personalized financial advice.

### Notes

- Save notes.
- Search notes.
- Organize notes by category.

### File Management

- Upload files.
- Delete files.
- Search uploaded files and metadata.

### Dashboard

- Show recent chats.
- Show uploaded files.
- Show saved memories.
- Show research history.

### Settings

- Change AI provider.
- Change model.
- Change temperature.
- Edit the system prompt.

### Logging

- Log errors.
- Log tool calls.
- Log LLM usage.

## Getting Started

### 1. Create a virtual environment

```bash
cd arham-ai
python3.12 -m venv .venv
source .venv/bin/activate
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Configure environment variables

Copy the example environment file when it is added:

```bash
cp .env.example .env
```

Then set the provider, model, API keys, database URL, and application settings.

### 4. Run the backend

```bash
uvicorn backend.main:app --reload
```

### 5. Run the frontend

```bash
streamlit run frontend/app.py
```

## Development Standards

- Python 3.12.
- Type hints throughout the codebase.
- Modular architecture with clear boundaries.
- Object-oriented design where it improves clarity.
- No hardcoded secrets.
- Defensive error handling around external systems.
- Structured logging for errors, tools, and LLM usage.
- Tests for core services and workflows.

## Current Status

This repository currently contains the initial folder structure, dependency manifest, and project overview. Implementation files will be added incrementally.
