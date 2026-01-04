# 📚 RAG Pipeline using FAISS & Groq LLM

This project implements a **Retrieval-Augmented Generation (RAG)** system that enables semantic search and question answering over custom documents using **Sentence Transformers**, **FAISS**, and **Groq-hosted LLMs**.

The system retrieves the most relevant document chunks from a vector database and generates concise, context-aware answers using a large language model.

---

## 🚀 Features

- 📄 Load and preprocess documents (text / PDF)
- ✂️ Chunk documents using recursive text splitting
- 🔢 Generate dense embeddings with Sentence Transformers
- 🧠 Store and query embeddings using FAISS
- 🔍 Semantic similarity search
- 🤖 Answer generation using Groq LLMs (LLaMA-3.1)
- 🔐 Secure API key handling via environment variables
- 🧩 Modular, clean, and extensible architecture

---

## 🏗️ Project Architecture
RAG/
│
├── data/ # Input documents
├── faiss_store/ # FAISS index + metadata
│
├── notebook/ # Experimentation notebooks
│
├── src/
│ ├── data_loader.py # Loads documents & PDFs
│ ├── embedding.py # Text chunking & embeddings
│ ├── vectorstore.py # FAISS wrapper
│ ├── search.py # RAG search + summarization
│ └── init.py
│
├── app.py # Main application entry
├── main.py # Alternate runner
├── requirements.txt
├── .gitignore
├── .env.example # Environment template
└── README.md


---

## ⚙️ Tech Stack

- **Python**
- **Sentence Transformers** (`all-MiniLM-L6-v2`)
- **FAISS** (vector similarity search)
- **LangChain**
- **Groq LLM API** (LLaMA-3.1)
- **dotenv** for secure configuration

---

## 🔐 Environment Setup

Create a `.env` file (not committed):

```env
GROQ_API_KEY=your_api_key_here

Install dependencies:

pip install -r requirements.txt

▶️ Running the Application
python app.py


Example query:

"What is object-oriented programming?"


The system will:

Retrieve the most relevant document chunks

Pass context to the LLM

Generate a concise summary

🧠 How RAG Works (Brief)

Documents are split into chunks

Each chunk is converted into an embedding

FAISS indexes embeddings for fast search

User query is embedded and matched

Top results are sent to the LLM for answer generation

📌 Best Practices Followed

No hardcoded secrets

.env ignored via .gitignore

Clean Git history (no leaked keys)

Modular code structure

Production-ready design

🔮 Future Enhancements

FastAPI backend

Streaming LLM responses

Source citations

Re-ranking

Multi-document metadata filters

👨‍💻 Author

Karthik
Computer Science Engineer | Backend | ML | RAG Systems
