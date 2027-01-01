# NLP Class Work

A collection of notebooks and practical exercises covering NLP fundamentals,
word embeddings, retrieval-augmented generation (RAG), vector databases,
chunking, retrievers, and prompting.

[![GitHub](https://img.shields.io/github/v/release/charlesfon/NLP-Class-Work)](https://github.com/charlesfon/NLP-Class-Work)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)

## Repository structure

- `CLASS-04-04-APRIL/` - Classical word embeddings
- `Class-06-07-11-12 -Apr- word2vec-with-Practical/` - Word2Vec and transformer embeddings
- `Class-16-05-May/` - LLM and multimodal examples
- `Class-30-Parsing-for-RAG/` - Document parsing for RAG
- `Class-31-11-July/` - ChromaDB, FAISS, Pinecone, Qdrant, and RAG pipelines
- `Class-32-18-July-Data-Parsing-Extended/` - Extended data parsing examples
- `Class-33-19-July-FAISS/` - FAISS exercises
- `Class-34-25-July-2026-Chromadb-Pinecone-Qdrant/` - Vector database comparisons
- `Class-35-26-July-2026-Chuking-Retriever/` - Chunking and retriever examples
- `Class-37-08-Aug-2026-prompting/` - Prompting and advanced retrieval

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
