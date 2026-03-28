# RepoMind — AI Agent for GitHub Repository Q&A

> An intelligent conversational agent that ingests, indexes, and answers questions about any GitHub repository's documentation and codebase.

---

## Overview

RepoMind is a retrieval-augmented generation (RAG) pipeline that transforms any GitHub repository into a queryable knowledge base. Given a repository URL, the system downloads and parses all markdown documentation, chunks and indexes the content into a search engine, and exposes a conversational interface for natural language Q&A.

This project is developed as part of the [AI Hero crash course](https://alexeygrigorev.com/aihero/) by Alexey Grigorev.

---

## Architecture

```
GitHub Repository
      │
      ▼
 Data Ingestion          ← requests, python-frontmatter
 (zip download + MD parsing)
      │
      ▼
 Chunking & Processing   ← text splitting, metadata extraction
      │
      ▼
 Search Index            ← vector / keyword search engine
      │
      ▼
 Conversational Agent    ← LLM + retrieval tool
      │
      ▼
 Q&A Interface
```

---

## Setup Instructions

### Prerequisites

- Python 3.10 or higher
- [`uv`](https://github.com/astral-sh/uv) package manager

### Install `uv`

**macOS / Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

**Windows (PowerShell):**
```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

### Clone and Initialize

```bash
git clone https://github.com/<your-username>/repomind.git
cd repomind/course

uv init
uv add requests python-frontmatter
uv add --dev jupyter
```

### Launch Jupyter

```bash
uv run jupyter notebook
```

---

## Usage

### Ingest a Repository

```python
from ingestion import read_repo_data

# Download and parse all markdown files from a GitHub repo
documents = read_repo_data('DataTalksClub', 'faq')
print(f"Loaded {len(documents)} documents")
```

### Inspect Parsed Documents

```python
# Each document is a dictionary with metadata + content
doc = documents[0]
print(doc['filename'])   # e.g. "faq-main/mlops/README.md"
print(doc['content'])    # markdown body
print(doc.keys())        # all frontmatter fields + content + filename
```

### Query the Agent *(coming in later lessons)*

```python
from agent import RepoAgent

agent = RepoAgent(index=my_index)
response = agent.ask("What are the prerequisites for the MLOps course?")
print(response)
```

---

## Project Structure

```
aihero/
├── course/               # Course exercises (reproduced from lessons)
│   ├── day1_ingest.ipynb
│   ├── day2_chunking.ipynb
│   └── ...
└── project/              # Your own project implementation
    ├── ingestion.py
    ├── indexing.py
    ├── agent.py
    └── README.md
```

---

## Roadmap

- [x] Day 1 — Data ingestion: download and parse GitHub repositories
- [ ] Day 2 — Chunking: split large documents for better retrieval
- [ ] Day 3 — Indexing: load chunks into a search engine
- [ ] Day 4 — Retrieval: query the index and rank results
- [ ] Day 5 — Agent: connect retrieval to an LLM with tool use
- [ ] Extension — Support non-markdown sources (PDF, notebooks, code)
- [ ] Extension — Web interface for interactive Q&A

---

## Dependencies

| Package | Purpose |
|---|---|
| `requests` | Download repository zip archives from GitHub |
| `python-frontmatter` | Parse YAML metadata from markdown files |
| `jupyter` | Interactive development environment (dev only) |

---

## Acknowledgements

Built following the [AI Hero course](https://alexeygrigorev.com/aihero/) by [Alexey Grigorev](https://github.com/alexeygrigorev). Community support via [DataTalks.Club Slack](https://datatalks.club/slack.html) in `#course-ai-hero`.

---

## License

MIT
