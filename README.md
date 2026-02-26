# 🧠 Personal Knowledge Assistant

A production-ready multi-agent RAG (Retrieval-Augmented Generation) application that allows users to upload documents and ask natural language questions with accurate, citation-backed answers.

![Python](https://img.shields.io/badge/Python-3.9+-blue.svg)
![Gradio](https://img.shields.io/badge/Gradio-6.0-orange.svg)
![OpenAI](https://img.shields.io/badge/OpenAI-GPT--4o-green.svg)
![License](https://img.shields.io/badge/License-MIT-yellow.svg)

## ✨ Features

- **📄 Multi-format Document Support**: PDF, DOCX, TXT, PNG, JPG
- **🤖 Multi-Agent Architecture**: Specialized agents for retrieval, generation, and verification
- **📚 Citation-backed Answers**: Every claim is grounded in source documents
- **💾 Local Storage**: No cloud database dependencies - runs completely offline
- **🚀 Easy Deployment**: Compatible with Hugging Face Spaces, Docker, and local deployment
- **🎨 Modern UI**: Clean step-by-step interface with beautiful design

## 🎯 How It Works

```
Step 1: Upload Document → Step 2: Get Summary → Step 3: Ask Questions → Step 4: View Chunks
```

1. **Upload** your document (PDF, Word, Text, or Image)
2. **Generate** an AI-powered summary of your document
3. **Ask** questions and get accurate, citation-backed answers
4. **Explore** how your document was chunked for processing

---

## 🚀 Quick Start

### Prerequisites

- **Python 3.9+** (Python 3.10 or 3.11 recommended)
- **OpenAI API Key** ([Get one here](https://platform.openai.com/api-keys))

### Installation (3 Easy Steps)

```bash
# 1. Clone or download the repository
git clone https://github.com/your-username/personal-knowledge-assistant.git
cd personal-knowledge-assistant

# 2. Install dependencies
pip install -r requirements.txt

# 3. Set up your API key
cp .env.example .env
# Edit .env and add your OpenAI API key
```

### Run the Application

```bash
python app.py
```

Then open your browser at: **http://localhost:7860**

---

## 📦 One-Command Setup (Windows)

```powershell
# Run this in PowerShell
git clone https://github.com/your-username/personal-knowledge-assistant.git; cd personal-knowledge-assistant; pip install -r requirements.txt; copy .env.example .env; notepad .env
```

After adding your API key to the `.env` file, run:
```powershell
python app.py
```

## 📦 One-Command Setup (macOS/Linux)

```bash
# Run this in Terminal
git clone https://github.com/your-username/personal-knowledge-assistant.git && cd personal-knowledge-assistant && pip install -r requirements.txt && cp .env.example .env && nano .env
```

After adding your API key to the `.env` file, run:
```bash
python app.py
```

---

## 🔧 Configuration

### Environment Variables

Create a `.env` file in the project root (copy from `.env.example`):

```env
# Required - Get your API key from https://platform.openai.com/api-keys
OPENAI_API_KEY=sk-your-api-key-here
```

### Optional Configuration

You can customize the application by editing `utils/config.py`:

| Setting | Default | Description |
|---------|---------|-------------|
| `CHUNK_SIZE` | 400 | Tokens per chunk |
| `CHUNK_OVERLAP` | 50 | Overlapping tokens |
| `TOP_K_RETRIEVAL` | 5 | Number of chunks to retrieve |
| `LARGE_MODEL` | gpt-4o | Model for answer generation |
| `SMALL_MODEL` | gpt-4o-mini | Model for other tasks |

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                     Gradio Frontend                              │
│         (Upload / Summary / Chat / Chunks / Status)              │
└─────────────────────────┬───────────────────────────────────────┘
                          │
┌─────────────────────────▼───────────────────────────────────────┐
│                  LangGraph Orchestrator                          │
│         (Deterministic Agent Flow Control)                       │
└─────────────────────────┬───────────────────────────────────────┘
                          │
        ┌─────────────────┼─────────────────┐
        │                 │                 │
┌───────▼───────┐ ┌───────▼───────┐ ┌───────▼───────┐
│   Retriever   │ │   Answer      │ │   Citation    │
│    Agent      │ │  Generator    │ │   Verifier    │
│ (gpt-4o-mini) │ │   (gpt-4o)    │ │ (gpt-4o-mini) │
└───────────────┘ └───────────────┘ └───────────────┘
        │
┌───────▼───────────────────────────────────────────────────────┐
│                      FAISS Vector Store                        │
│                  (Local Embeddings Cache)                      │
└───────────────────────────────────────────────────────────────┘
```

---

## 📁 Project Structure

```
personal-knowledge-assistant/
├── app.py                    # Main Gradio application
├── .env.example              # Environment template (copy to .env)
├── requirements.txt          # Python dependencies
├── README.md                 # This file
├── PROJECT_DETAILS.md        # Detailed technical documentation
│
├── agents/                   # Multi-agent system
│   ├── __init__.py
│   ├── retriever.py          # Query → Vector search
│   ├── answer_generator.py   # Context → Grounded answer
│   ├── citation_verifier.py  # Verify claims have citations
│   └── orchestrator.py       # LangGraph flow control
│
├── rag/                      # RAG components
│   ├── __init__.py
│   ├── ingest.py             # Document ingestion
│   ├── chunker.py            # Token-aware chunking
│   └── vector_store.py       # FAISS with caching
│
├── memory/                   # Memory management
│   ├── __init__.py
│   └── conversation.py       # Sliding window memory
│
├── utils/                    # Utilities
│   ├── __init__.py
│   ├── config.py             # Configuration loading
│   └── logger.py             # Structured logging
│
└── storage/                  # Local storage (auto-created)
    ├── uploads/              # Uploaded files
    ├── vectors/              # FAISS index
    └── metadata.json         # Document metadata
```

---

## 🚢 Deployment Options

### Option 1: Hugging Face Spaces (Recommended - Free Hosting)

1. Create a new Space on [Hugging Face](https://huggingface.co/spaces)
2. Select **Gradio** as the SDK
3. Upload all project files (or connect your GitHub repo)
4. Add `OPENAI_API_KEY` as a **Secret** in Space Settings
5. The app will auto-deploy! 🎉

### Option 2: Docker Deployment

```dockerfile
# Dockerfile
FROM python:3.11-slim

WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
EXPOSE 7860

CMD ["python", "app.py"]
```

Build and run:
```bash
docker build -t knowledge-assistant .
docker run -p 7860:7860 -e OPENAI_API_KEY=your-key knowledge-assistant
```

### Option 3: Cloud Deployment (Railway, Render, etc.)

1. Push your code to GitHub
2. Connect your repository to Railway/Render
3. Add `OPENAI_API_KEY` as an environment variable
4. Deploy!

---

## 📋 Supported File Types

| Format | Description | Features |
|--------|-------------|----------|
| **PDF** | Adobe PDF files | Page-aware text extraction |
| **DOCX** | Microsoft Word | Paragraph-aware extraction |
| **TXT** | Plain text | Direct text ingestion |
| **PNG/JPG** | Images | OCR via Vision API |

---

## 💡 Usage Guide

### Step 1: Upload Documents
1. Click the upload area or drag & drop your file
2. Click **"🚀 Process Document"**
3. Wait for processing confirmation

### Step 2: Generate Summary
1. Click **"✨ Generate Summary"**
2. Review the AI-generated overview

### Step 3: Ask Questions
1. Type your question in the input box
2. Press Enter or click **Send**
3. View the answer with citations

### Step 4: View Chunks (Optional)
1. Click **"📦 View Chunks"**
2. See how your document was segmented

---

## 💰 Cost Optimization

The application uses smart model selection to minimize costs:

| Component | Model | Cost | Rationale |
|-----------|-------|------|-----------|
| Query Rewriting | gpt-4o-mini | $ | Simple transformation |
| Retrieval | gpt-4o-mini | $ | Structured task |
| Verification | gpt-4o-mini | $ | Binary decisions |
| **Answer Generation** | **gpt-4o** | $$$ | Quality matters |

**Estimated costs per query**: ~$0.01-0.05 depending on document size

---

## 🔒 Security Notes

- Your `.env` file containing API keys is **automatically ignored** by git
- Never commit API keys to version control
- Use environment variables or secrets management in production

---

## 🐛 Troubleshooting

| Issue | Solution |
|-------|----------|
| "OPENAI_API_KEY not found" | Create `.env` file with your API key |
| "No documents uploaded" | Upload a document in Step 1 first |
| Empty or generic answers | Try more specific questions |
| Slow responses | Large documents take longer to process |
| Import errors | Run `pip install -r requirements.txt` |

---

## 🤝 Contributing

Contributions are welcome! Please feel free to submit a Pull Request.

1. Fork the repository
2. Create your feature branch (`git checkout -b feature/AmazingFeature`)
3. Commit your changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

---

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

## 🙏 Acknowledgments

Built with:
- [OpenAI](https://openai.com/) - GPT-4o & Embeddings
- [LangGraph](https://github.com/langchain-ai/langgraph) - Agent orchestration
- [LangChain](https://langchain.com/) - LLM framework
- [FAISS](https://github.com/facebookresearch/faiss) - Vector search
- [Gradio](https://gradio.app/) - Web interface

---

**Made with ❤️ for intelligent document understanding**
