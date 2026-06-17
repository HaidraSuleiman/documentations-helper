# LangChain Documentation Helper

An AI-powered Retrieval-Augmented Generation (RAG) assistant that enables developers to ask natural language questions about the LangChain documentation and receive context-aware answers with source citations.

The application automatically crawls the LangChain documentation, processes and indexes the content into a vector database, and uses an LLM-powered agent to retrieve relevant context before generating responses.

---

## Features

*  Semantic search over LangChain documentation
*  Agent-based retrieval using LangChain Agents
*  Automated documentation crawling with Tavily
*  Intelligent document chunking
*  OpenAI embeddings for vector search
*  Pinecone vector database integration
*  Interactive Streamlit chat interface
*  Source attribution for generated answers
*  Asynchronous ingestion and indexing pipeline

---

## Architecture

```text
LangChain Documentation Website
                │
                ▼
         Tavily Crawl
                │
                ▼
      Document Extraction
                │
                ▼
      Text Chunking
                │
                ▼
 OpenAI Embeddings Model
                │
                ▼
      Pinecone Vector DB
                │
                ▼
        Retriever Tool
                │
                ▼
      LangChain Agent
                │
                ▼
         GPT-4.1 Mini
                │
                ▼
     Context-Aware Answer
                │
                ▼
        Streamlit UI
```

---

## Tech Stack

### AI & LLM

* OpenAI GPT-4.1 Mini
* OpenAI Embeddings (`text-embedding-3-small`)
* LangChain Agents
* Retrieval-Augmented Generation (RAG)

### Vector Database

* Pinecone

### Data Collection

* Tavily Crawl
* Tavily Extract

### Frontend

* Streamlit

### Backend

* Python
* Asyncio

---

## How It Works

### 1. Documentation Ingestion

The ingestion pipeline:

1. Crawls the LangChain documentation website.
2. Extracts raw page content.
3. Splits documents into semantic chunks.
4. Generates embeddings for each chunk.
5. Stores embeddings in Pinecone.

### 2. Question Answering

When a user asks a question:

1. The query is sent to a LangChain Agent.
2. The agent invokes a retrieval tool.
3. Relevant documentation chunks are retrieved from Pinecone.
4. Retrieved context is provided to GPT-4.1 Mini.
5. The model generates an answer.
6. Source URLs are returned alongside the response.

---

## Project Structure

```text
documentations-helper/
│
├── ingestion.py          # Documentation ingestion pipeline
├── backend/
│   └── core.py           # RAG retrieval and agent logic
│
├── frontend/
│   └── app.py            # Streamlit user interface
│
├── logger.py             # Logging utilities
│
├── .env
├── requirements.txt
└── README.md
```

---

## Installation

### Clone the Repository

```bash
git clone https://github.com/HaidraSuleiman/documentations-helper.git
cd documentations-helper
```

### Create a Virtual Environment

```bash
python -m venv .venv
```

### Activate the Environment

Windows:

```bash
.venv\Scripts\activate
```

Linux / macOS:

```bash
source .venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

---

## Environment Variables

Create a `.env` file in the root directory:

```env
OPENAI_API_KEY=your_openai_key
PINECONE_API_KEY=your_pinecone_key
TAVILY_API_KEY=your_tavily_key
```

---

## Running the Ingestion Pipeline

Before using the chatbot, index the documentation:

```bash
python ingestion.py
```

This will:

* Crawl LangChain documentation
* Chunk documents
* Generate embeddings
* Upload vectors to Pinecone

---

## Running the Application

Start the Streamlit interface:

```bash
streamlit run frontend/app.py
```

Open your browser and begin asking questions about LangChain documentation.

---

## Example Queries

* What are LangChain Agents?
* How do retrievers work in LangChain?
* Explain LangGraph.
* What are tools in LangChain?
* How can I create a RAG application?
* What are Deep Agents?

---

## Key Learning Outcomes

This project demonstrates:

* Retrieval-Augmented Generation (RAG)
* Agentic AI workflows
* Semantic search systems
* Vector databases
* Documentation ingestion pipelines
* OpenAI embeddings
* Tool calling
* Context-aware response generation
* Production-style AI application architecture

---

## Future Improvements

* Conversation memory
* Hybrid search (dense + keyword)
* Streaming responses
* Multi-documentation support
* Citation highlighting
* LangGraph orchestration
* Docker deployment
* Authentication and user sessions

---

## Author

### Haidra Suleiman

AI / LLM Engineer

* Built Retrieval-Augmented Generation (RAG) systems
* Developed conversational AI applications
* Experienced with LangChain, OpenAI, Pinecone, ChromaDB, and Vector Search

GitHub: https://github.com/HaidraSuleiman

---

## License

This project is licensed under the MIT License.
