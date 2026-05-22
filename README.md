# 🌹 Rumi's Masnavi – Context-Aware AI Chatbot

> *"Out beyond ideas of wrongdoing and rightdoing, there is a field. I'll meet you there."*
> — Jalal-ud-din Rumi

A production-quality, multilingual AI chatbot that lets you have a philosophical conversation with the wisdom of **Masnavi Ma'navi** by Jalal-ud-din Rumi, powered by **Retrieval-Augmented Generation (RAG)**, **LangChain**, and **FAISS**.

---

## ✨ Features

| Feature | Details |
|---|---|
| **RAG Pipeline** | Retrieves the most relevant Masnavi passages before answering — no hallucination |
| **Conversation Memory** | Remembers the last 6 exchanges in a session |
| **Multilingual** | Responds in English, Urdu, Arabic, Persian, Turkish, German, Pashto |
| **Topic Suggestions** | Sidebar shortcuts: Love, Soul, Life, Spiritual Growth, Self-awareness |
| **Clear Chat** | One-click conversation reset |
| **Vector Store Caching** | FAISS index saved to disk; rebuilt only when missing |
| **Spiritual UI** | Dark, warm, gold-accented design with custom typography |

---

## 🏗️ Project Structure

```
rumi_masnavi/
│
├── app.py                  # Streamlit entry point
├── config.py               # All configuration (models, paths, keys)
├── requirements.txt
├── README.md
│
├── data/
│   └── masnavi.txt         # Rumi's Masnavi knowledge base
│
├── src/
│   ├── loader.py           # Load & clean masnavi.txt → Documents
│   ├── splitter.py         # Chunk documents for embedding
│   ├── embeddings.py       # OpenAI embedding model setup
│   ├── vector_store.py     # FAISS index (build / load / cache)
│   ├── retriever.py        # Similarity search wrapper
│   ├── memory.py           # ConversationBufferWindowMemory
│   └── chatbot.py          # ConversationalRetrievalChain (RAG)
│
├── ui/
│   ├── layout.py           # CSS theming, header, chat bubbles
│   └── sidebar.py          # Language selector, topic buttons
│
└── utils/
    └── language.py         # Language detection & RTL helpers
```

---

## 🛠️ Tech Stack

- **Python 3.11**
- **Streamlit** – UI framework
- **LangChain** – RAG orchestration, memory, chains
- **OpenAI** – GPT-3.5-turbo (LLM) + text-embedding-3-small (embeddings)
- **FAISS** – Fast vector similarity search
- **langdetect** – Automatic language detection

---

## ⚙️ Setup Instructions

### 1. Prerequisites

- Python 3.10 or 3.11
- An **OpenAI API key** → [platform.openai.com](https://platform.openai.com)

### 2. Clone / Download the Project

```bash
git clone <your-repo-url>
cd rumi_masnavi
```

### 3. Create a Conda Environment (Recommended)

```bash
conda create -n rumi_chatbot python=3.11 -y
conda activate rumi_chatbot
```

Or with plain `venv`:

```bash
python -m venv .venv
source .venv/bin/activate        # macOS/Linux
.venv\Scripts\activate           # Windows
```

### 4. Install Dependencies

```bash
pip install -r requirements.txt
```

> **Note for Windows users:** If `faiss-cpu` fails to install, try:
> ```bash
> pip install faiss-cpu --no-build-isolation
> ```

### 5. Set Your OpenAI API Key

Create a `.env` file in the project root:

```env
OPENAI_API_KEY=sk-...your-key-here...
```

Or export it as an environment variable:

```bash
export OPENAI_API_KEY=sk-...     # macOS/Linux
set OPENAI_API_KEY=sk-...        # Windows CMD
```

---

## 🚀 Running the App

```bash
streamlit run app.py
```

The app opens at **http://localhost:8501** in your browser.

> **First run:** The FAISS vector store is built from `data/masnavi.txt` and saved to `vector_store_cache/`. Subsequent runs load it instantly from disk.

---

## 💬 Example Usage

**English:**
> *"What does Rumi say about the pain of love?"*

**Urdu:**
> *"رومی محبت کے بارے میں کیا کہتے ہیں؟"*

**Persian:**
> *"درباره روح از دیدگاه مثنوی توضیح بده"*

You can also click any **topic button** in the sidebar to auto-fill a philosophical question.

---

## 🔧 Configuration

All tunable parameters are in `config.py`:

| Parameter | Default | Description |
|---|---|---|
| `LLM_MODEL` | `gpt-3.5-turbo` | OpenAI chat model |
| `EMBEDDING_MODEL` | `text-embedding-3-small` | Embedding model |
| `CHUNK_SIZE` | `600` | Characters per text chunk |
| `CHUNK_OVERLAP` | `100` | Overlap between chunks |
| `TOP_K_RESULTS` | `4` | Passages retrieved per query |
| `MEMORY_WINDOW_SIZE` | `6` | Conversation turns remembered |

---

## 📝 License

This project is for educational purposes. The Masnavi text used is in the public domain.
