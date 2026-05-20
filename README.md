
---

# 📘 **RAG Chatbot — README**

## 🚀 Overview

This project implements a **Retrieval-Augmented Generation (RAG) chatbot** using:

* **LangChain** (document loading, embeddings, retrieval)
* **ChromaDB** (vector storage)
* **OpenAI** models (`ChatOpenAI`, `OpenAIEmbeddings`)
* **Gradio** (web UI)

The system loads documents (PDFs), embeds them using OpenAI embeddings, stores vectors in ChromaDB, and uses them for contextual question answering.

---

## 📂 Project Structure

```
rag-chatbot/
│── data/                # PDF documents to index
│── chroma_db/           # Persisted Chroma vector store
│── chatbot.py               # Main application (RAG + Gradio)
│── ingest_database.py            # Document loading + splitting + indexing
│── README.md            # Documentation
│── .env.example         # API keys and environment variables
│── requirements.txt     # Python dependencies
```

---

## 🔧 Installation

### 1. Clone the repository

```bash
git clone https://github.com/IKRAM1919/RAG-Chatbot.git
cd rag-chatbot
```

### 2. Create a virtual environment

```bash
python -m venv .venv
source .venv/bin/activate   # Mac/Linux
.\.venv\Scripts\activate    # Windows
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

---

## 🔑 Environment Variables

Create a **`.env.example`** file with:

```
OPENAI_API_KEY=your_api_key_here
```

---

## 🧠 Document Ingestion (Create Vector Store)

Run this to load PDFs → split text → embed → store in Chroma:

```bash
python ingest_database.py
```

This populates the `chroma_db/` directory.

---

## 💬 Run the Chatbot

```bash
python chatbot.py
```

This launches a **Gradio web UI**.

---

## 🏗️ How It Works

### **1. Embeddings**

The system uses:

* `text-embedding-3-large` via `OpenAIEmbeddings`

These embeddings convert text chunks into vectors.

### **2. Vector Store**

All embeddings are persisted locally using:

* **ChromaDB**

### **3. Retrieval**

Relevant chunks are retrieved using similarity search (`k=3` by default).

### **4. Generation**

A final answer is produced using:

* `gpt-4o-mini` via `ChatOpenAI`

Context from retrieved documents is included in the prompt.

---

## 📥 Adding New PDFs

Place files inside:

```
data/
```

Then re-run:

```bash
python ingest.py
```

---

## 🧪 Example Query

Type questions like:

* *"Summarize the document."*
* *"What does the second PDF say about risk management?"*
* *"Explain section 3.2 using simple words."*

The chatbot will retrieve only relevant text and answer accurately.

---

## ⚙️ Requirements

* Python 3.9+
* OpenAI API key
* Internet connection (for OpenAI API)
* Local storage (for Chroma persistence)

---


