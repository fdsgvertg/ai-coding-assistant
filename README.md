# AI Coding Assistant

**Repository-level RAG coding assistant** inspired by GitHub Copilot, Cursor, and Cody.

Index an entire codebase (local path or GitHub URL), ask natural-language questions, get inline explanations, run a debugging mode that turns error messages into concrete fixes, and receive suggested code changes. Optionally open a Pull Request via the GitHub API.

## Features

| Feature | Description |
|---------|-------------|
| **Repository indexing** | Clone (or use local) + AST-aware / windowed chunking → embeddings → ChromaDB |
| **Natural-language Q&A** | RAG over the whole repo with file:line citations |
| **Inline code explanation** | Explain any snippet in the context of the surrounding codebase |
| **Debugging mode** | Error / stack-trace + relevant code → root-cause + minimal fix |
| **Change suggestions** | Natural-language request → unified-diff style proposals |
| **GitHub PR creation** | Turn a suggestion into a real PR (requires `GITHUB_TOKEN`) |

## Architecture

```
GitHub / local repo
        │
        ▼
   Clone / walk files
        │
        ▼
  Structure-aware chunking
  (functions / classes / windows)
        │
        ▼
   Code embeddings
  (HuggingFace / OpenAI / Voyage)
        │
        ▼
     ChromaDB
        │
        ▼
  Retriever + LLM
  (OpenAI / Anthropic / Ollama)
        │
        ├── Q&A
        ├── Explain
        ├── Debug
        └── Suggest change → optional PR
```

## Quick start

```bash
# 1. Clone this project and install
cd ai-coding-assistant
python -m venv .venv
source .venv/bin/activate   # or .venv\Scripts\activate on Windows
pip install -r requirements.txt

# 2. Configure
cp .env.example .env
# Edit .env – at minimum set OPENAI_API_KEY if you want LLM answers
# (embeddings can stay on the free local HuggingFace model)

# 3. Index a repo
python -m app.cli index https://github.com/pallets/flask
# or a local path
python -m app.cli index /path/to/your/project

# 4. Ask questions
python -m app.cli ask https://github.com/pallets/flask "How does the request context work?"

# 5. Interactive chat
python -m app.cli chat https://github.com/pallets/flask

# 6. Debug mode
python -m app.cli debug https://github.com/pallets/flask "TypeError: 'NoneType' object is not subscriptable"

# 7. Suggest a change
python -m app.cli change https://github.com/pallets/flask "Add a simple health-check endpoint that returns 200 OK"

# 8. Run the API server
uvicorn app.api:app --reload --port 8000
```

## API endpoints

| Method | Path | Body | Purpose |
|--------|------|------|---------|
| `POST` | `/index` | `{source, force?}` | Index a repository |
| `POST` | `/ask` | `{source, question}` | Q&A |
| `POST` | `/explain` | `{source, code, language?}` | Explain code |
| `POST` | `/debug` | `{source, error, extra_code?}` | Debugging mode |
| `POST` | `/change` | `{source, request}` | Change suggestions |
| `POST` | `/pr` | `{repo_full_name, title, head, base?, suggestion, sources?}` | Create GitHub PR |
| `GET`  | `/health` | – | Health check |

## Configuration (`.env`)

| Variable | Default | Notes |
|----------|---------|-------|
| `LLM_PROVIDER` | `openai` | `openai` \| `anthropic` \| `ollama` \| `none` |
| `OPENAI_API_KEY` | – | Required for OpenAI LLM / embeddings |
| `OPENAI_MODEL` | `gpt-4o-mini` | |
| `EMBEDDING_PROVIDER` | `huggingface` | Local, no key needed |
| `HUGGINGFACE_EMBEDDING_MODEL` | `sentence-transformers/all-MiniLM-L6-v2` | Swap for a code-specialized model for better retrieval |
| `GITHUB_TOKEN` | – | Private repos + PR creation |
| `CHROMA_PERSIST_DIR` | `./data/chroma` | |
| `TOP_K` | `8` | Chunks retrieved per query |

## Design notes & best practices implemented

- **Chunking**: Prefer function/class boundaries for Python; sliding windows with overlap for other languages. Each chunk carries a rich header (path, lines, symbol) so the embedding captures location and intent.
- **Hybrid-ready**: The vector store is Chroma; you can later add BM25 / keyword search and Reciprocal Rank Fusion for better exact-identifier hits.
- **Citations**: Every answer is grounded in retrieved chunks; metadata always includes `file_path` + line range.
- **Incremental potential**: Content hashes are stored; a future pass can re-index only changed files.
- **Privacy**: Default embeddings run locally. Set `LLM_PROVIDER=ollama` for a fully local stack.
- **PR flow**: The `/change` endpoint returns a suggestion; `/pr` turns it into a real GitHub pull request once you have pushed a branch.

## Extending

- Swap the embedding model for `voyage-code-2` / `jina-embeddings-v2-base-code` for stronger code retrieval.
- Add tree-sitter based chunkers for more languages (stubs already in requirements).
- Plug in a re-ranker (cross-encoder) after the first-stage vector retrieval.
- Expose the same tools via an MCP server so Cursor / Claude Code / VS Code can call them.

## License

MIT
