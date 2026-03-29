# LangChain Demo

A learning project exploring LangChain concepts — document loaders, text splitters, and an agentic PDF routing pipeline with privacy guardrails.

## Project Structure

```
langchain-demo/
├── main.py
├── loaders/
│   └── CsvDocumentLoader.ipynb   # Notebook: loading CSV data with LangChain
├── splitters/
│   └── TextSplitting.ipynb       # Notebook: recursive text splitting
├── embeddings/
│   └── embedding.ipynb           # Notebook: embeddings with LangChain
├── Kennzahl.csv           # Sample CSV data for loader experiments
└── pyproject.toml
```

## Notebooks

- **`loaders/CsvDocumentLoader.ipynb`** — demonstrates `CSVLoader`, `TextLoader`, and `ChatGPTLoader` from `langchain-community`
- **`splitters/TextSplitting.ipynb`** — demonstrates `RecursiveCharacterTextSplitter` from `langchain-text-splitters`
- **`embeddings/embedding.ipynb`** — demonstrates embeddings with LangChain

## Setup

### Prerequisites

- Python 3.13+
- [uv](https://github.com/astral-sh/uv) (recommended) or pip

### Install dependencies

```bash
uv sync
```

### Activate the virtual environment

```bash
source .venv/bin/activate
```

To deactivate:

```bash
deactivate
```

> Alternatively, skip activation entirely and prefix commands with `uv run` (e.g. `uv run python safe_agent.py`). uv will use the project venv automatically.

### Environment variables

Copy `.env.example` to `.env` and fill in the values:

```bash
# Required
OPENAI_API_KEY=your_openai_api_key

# Optional — LangSmith tracing
LANGCHAIN_API_KEY=your_langchain_api_key
LANGCHAIN_PROJECT=your_project_name

# Optional — daily email summary
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=you@example.com
SMTP_PASSWORD=your_smtp_password
SUMMARY_TO_EMAIL=recipient@example.com
```

### Run

```bash
uv run python main.py
```

## Dependencies

- [LangChain](https://python.langchain.com/) — document loading, splitting, LLM orchestration
- [langchain-openai](https://python.langchain.com/docs/integrations/platforms/openai/) — OpenAI embeddings and chat models
