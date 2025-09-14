# SmartDoc Q&A System (Powered by RAG)

A Retrieval-Augmented Generation (RAG) system that enables natural language questioning of uploaded documents.

## ✨ Features

- **Multi-format support**: Upload PDF and CSV files
- **Natural language queries**: Ask questions in plain English
- **Accurate responses**: Answers with source references
- **Easy to use**: Simple upload and chat interface
- **Powered by Google Gemini**: State-of-the-art embeddings and chat

## 🚀 Quick Start

### Prerequisites

- Node.js (v18 or later)
- n8n.io account
- Google Gemini API key

### Installation

1. Clone this repository:
```bash
git clone https://github.com/your-username/document-qa-rag.git
cd document-qa-rag
```

---

##Project Structure

project/
├── workflows/            # n8n workflow definitions
│   ├── load-data.json    # Document loading workflow
│   └── retriever.json    # Question answering workflow
├── public/               # Frontend assets
├── src/                  # Source code
│   ├── api/              # API endpoints
│   ├── components/       # React components
│   └── utils/            # Utility functions
├── config/               # Configuration files
├── .env.example          # Environment variables template
└── README.md             # This file
