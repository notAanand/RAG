# RAG Learning Project

A small, notebook-based exploration of retrieval-augmented generation (RAG)
building blocks in Python. The notebooks demonstrate loading text and PDF
documents, splitting documents into chunks, and generating sentence embeddings.

> **Project status:** This is a learning prototype, not a complete RAG
> application. It does not currently provide a question-answering API or
> command-line workflow.

## What is included

- `notebook/document.ipynb` — examples of creating LangChain documents and
  loading text and PDF files.
- `notebook/pdfLoader.ipynb` — PDF ingestion, chunking with
  `RecursiveCharacterTextSplitter`, and embeddings with Sentence Transformers.
- `src/rag/` — the Python package entry point.
- `data/text_files/` — small text examples used by the document notebook.

## Requirements

- Python 3.11 or newer
- [uv](https://docs.astral.sh/uv/) (recommended), or pip
- VS Code with the Python and Jupyter extensions to run the notebooks

The default embedding model is `all-MiniLM-L6-v2`. Sentence Transformers
downloads it the first time the notebook is run, so an internet connection is
needed for initial setup.

## Setup

Clone the repository and install its dependencies:

```powershell
git clone https://github.com/notAanand/RAG.git
cd RAG
uv sync
```

Alternatively, create and activate a virtual environment, then install from
`requirements.txt`:

```powershell
python -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
```

In VS Code, open either notebook, select the environment created above as the
kernel, and run cells from top to bottom.

## Add your own documents

The PDF notebook searches for PDF files under `data/`. Place documents you are
authorized to process in `data/pdf/`, then run the notebook. The directory is
intentionally ignored by Git because source documents can contain personal or
confidential information. Do not commit private documents or notebook outputs
containing extracted document text.

The notebook creates document chunks and embeddings in memory. Configure a
vector store and retrieval/generation steps separately if you want to extend
this prototype into a complete RAG pipeline.

## Dependencies

Core dependencies include LangChain, PyMuPDF, pypdf, Sentence Transformers,
FAISS, and ChromaDB. See `pyproject.toml` and `requirements.txt` for the
dependency lists.