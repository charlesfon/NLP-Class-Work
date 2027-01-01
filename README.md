# NLP Class Work

[![Repository checks](https://github.com/charlesfon/NLP-Class-Work/actions/workflows/repository-checks.yml/badge.svg)](https://github.com/charlesfon/NLP-Class-Work/actions/workflows/repository-checks.yml)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python](https://img.shields.io/badge/Python-3.10%2B-blue.svg)](https://www.python.org/)

A practical, notebook-based NLP course covering text representation,
word embeddings, document parsing, retrieval-augmented generation,
vector databases, chunking, retrievers, and prompt engineering.

<p align="center">
  <img src="assets/charles-fon.jpg" alt="Charles Fon" width="220">
</p>

## Learning path

| Module | Topics |
|---|---|
| [01 - Classical embeddings](01-classical-word-embeddings/) | Bag-of-words, TF-IDF, classical text representation |
| [02 - Word2Vec and transformers](02-word2vec-and-transformers/) | Word2Vec, transformer embeddings, model comparison |
| [03 - Multimodal and LLM access](03-multimodal-and-llm-access/) | Multimodal models and LLM workflows |
| [04 - Document parsing](04-document-parsing-for-rag/) | PDF, HTML, DOCX, parsing, extraction, and RAG preparation |
| [05 - Vector databases and RAG](05-vector-databases-and-rag/) | ChromaDB, FAISS, Pinecone, Qdrant, and RAG pipelines |
| [06 - Chunking and retrieval](06-chunking-and-retrieval/) | Chunk strategies, BM25, dense retrieval, and reranking |
| [07 - Prompting](07-prompting/) | Prompt design, prompting patterns, and advanced retrieval |

## Repository map

```text
01-classical-word-embeddings/
02-word2vec-and-transformers/
03-multimodal-and-llm-access/
04-document-parsing-for-rag/
05-vector-databases-and-rag/
06-chunking-and-retrieval/
07-prompting/
data/
docs/
artifacts/
.github/
```

- `data/samples/` contains shared sample data and documents.
- `data/generated/` contains generated indexes and database output.
- `docs/notes/` contains handwritten and course reference notes.
- `artifacts/pages/` contains parsed pages and generated images.

## Setup

Python 3.10 or newer is recommended. On Windows PowerShell:

```powershell
python -m venv .venv
.\\.venv\\Scripts\\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python -m ipykernel install --user --name nlp-class-work --display-name "Python (NLP Class Work)"
```

For vector database examples only:

```powershell
python -m pip install -r requirements_vectordb.txt
```

## API configuration

Create a local environment file and add only the credentials needed for the
notebooks you run:

```powershell
Copy-Item .env.example .env
```

Never commit `.env` or real API credentials. Use environment variables in
notebooks and keep secrets outside source control.

## Recommended order

1. Start with the classical embeddings notebooks.
2. Continue through Word2Vec and transformer embeddings.
3. Practice document parsing and RAG pipelines.
4. Compare vector databases.
5. Explore chunking, retrieval, and prompting.

Open the repository in VS Code or JupyterLab and select the
`nlp-class-work` kernel.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). For security concerns, see
[SECURITY.md](SECURITY.md).

## License

This project is available under the [MIT License](LICENSE).
