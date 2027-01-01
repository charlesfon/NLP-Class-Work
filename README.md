# NLP Class Work

A collection of notebooks and practical exercises covering NLP fundamentals,
word embeddings, retrieval-augmented generation (RAG), vector databases,
chunking, retrievers, and prompting.

[![GitHub](https://img.shields.io/github/v/release/charlesfon/NLP-Class-Work)](https://github.com/charlesfon/NLP-Class-Work)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Repository structure

- `01-classical-word-embeddings/` - Classical embedding examples
- `02-word2vec-and-transformers/` - Word2Vec and transformer embeddings
- `03-multimodal-and-llm-access/` - LLM and multimodal examples
- `04-document-parsing-for-rag/` - Document parsing for RAG
- `05-vector-databases-and-rag/` - ChromaDB, FAISS, Pinecone, Qdrant, and RAG
- `09-chunking-and-retrieval/` - Chunking and retriever examples
- `10-prompting/` - Prompting and advanced retrieval
- `data/samples/` - Shared sample datasets and documents
- `data/generated/` - Generated indexes and database output
- `docs/notes/` - Handwritten and course reference notes
- `artifacts/pages/` - Parsed pages and generated images

## Setup

Python 3.10 or newer is recommended.

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name nlp-class-work --display-name "Python (NLP Class Work)"
```

For the vector database examples:

```powershell
python -m pip install -r requirements_vectordb.txt
```

## Environment variables

Copy [.env.example](.env.example) to `.env`, then add only the credentials you
need for the notebooks you run:

```powershell
Copy-Item .env.example .env
```

Never commit `.env` or real API credentials. All notebook credentials should be
loaded from environment variables.

## Usage

Open the repository in VS Code or JupyterLab and select the
`nlp-class-work` kernel. Start with the files in the earliest class folders,
then continue with the RAG, vector database, and prompting notebooks.

Generated databases, caches, PDFs produced locally, virtual environments, and
other machine-specific files should not be committed.
