# Working-With-LangChain

This repository demonstrates a RAG workflow using LangChain, 
from loading raw data to querying a vector store with LLMs.

It is split into four Jupyter notebooks for clarity:

---

## 1. dataingestion.ipynb – Data Loading

Convert raw sources into LangChain Document objects.

- Load text files (TextLoader)
- Load PDFs (PyPDFLoader)
- Load web pages (WebBaseLoader)
- Load research papers (ArxivLoader)
- Inspect .page_content (text) and .metadata (source info)

---

## 2. textsplitting.ipynb – Text Processing

Split documents into smaller, overlapping chunks suitable for embeddings.

- RecursiveCharacterTextSplitter – smart splitting (respects structure)
- CharacterTextSplitter – simple character-level split
- HTMLHeaderTextSplitter / HTMLSectionSplitter – for HTML docs
- RecursiveJsonSplitter – for deeply nested JSON (OpenAPI specs, configs)

Output: list of document chunks.

---

## 3. embedding.ipynb – Embeddings

Convert text chunks into numerical vector representations.

- OpenAI Embeddings (text-embedding-3-large)
- Ollama Embeddings (local, e.g. gemma:2b)
- Hugging Face Embeddings (all-MiniLM-L6-v2)
- Cosine similarity function for comparing queries vs docs

Output: embeddings ready for indexing.

---

## 4. vectorstore.ipynb – Vector Stores & Retrieval

Goal: Store embeddings and query them efficiently.

- DocArrayInMemorySearch – in-memory (fast, volatile)
- Chroma – persistent (saves to disk with persist_directory)
- Similarity search: similarity_search & similarity_search_with_score
- RetrievalQA: combine retriever + ChatOpenAI for natural language answers
- Save/load preprocessed docs (pickle, persistent stores)

Output: a retrieval-ready pipeline.

---

## Workflow Diagram

[ Data Ingestion ] → [ Text Splitting ] → [ Embeddings ] → [ Vector Store ] → [ RetrievalQA with LLM ]

---

## Setup

1. Clone repo & install requirements:
   ```bash
   pip install -r requirements.txt

2. Create a `.env` file in the project root:

```env
OPENAI_API_KEY="your_openai_api_key_here"
LANGCHAIN_API_KEY="your_langchain_api_key_here"
LANGCHAIN_PROJECT="your_project_name_here"
HF_TOKEN="your_huggingface_token_here"
LANGCHAIN_TRACING_V2=true

Important!!!:
Do not commit .env with real keys

