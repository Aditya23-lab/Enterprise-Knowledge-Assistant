# Enterprise Knowledge Assistant

A RAG-based application that lets users upload PDF documents and ask questions about their content.

The system searches the uploaded documents, retrieves relevant information and uses a Large Language Model (LLM) to generate answers based on that information.

## Overview

Reading and searching through large documents can take a lot of time. This application makes that process easier by allowing users to interact with their PDF documents through a chat interface.

It uses Retrieval-Augmented Generation (RAG), where relevant information is retrieved from documents before generating an answer.

The application includes:
- PDF upload and document management
- Semantic and keyword-based search
- Hybrid retrieval and result re-ranking
- Context-based answer generation
- User authentication and document isolation

## Key Features

### Document Management
- Upload and manage PDF documents.
- Extract text and process documents in the background.
- Track document processing status.
- Detect duplicate documents.

### Intelligent Search
- Semantic search to find information based on meaning.
- BM25 for keyword-based search.
- Hybrid search to combine both methods.
- CrossEncoder to improve search result ranking.

### Question Answering
- Ask questions about uploaded documents.
- Generate answers using retrieved document context.
- Display source references with answers.
- Support configurable LLM providers.

### Security
- JWT-based authentication.
- Password hashing using Argon2.
- User-level document access.
- Sensitive-data detection and protection.
- Prompt and context injection checks.

### Reliability
- Background document processing.
- Query caching and request timeouts.
- Controlled retries and error handling.
- API rate limiting and health checks.

## How It Works

The application follows a simple RAG pipeline:

```text
       PDF Upload
           |
           v
      Text Extraction
           |
           v
      Text Chunking
           |
           v
    Generate Embeddings
           |
           v
     Store in Qdrant
           |
           v
     User Asks Question
           |
           v
     Retrieve Relevant Text
           |
           v
      Re-rank Results
           |
           v
     Build Context
           |
           v
       LLM Provider
           |
           v
      Final Answer
```

### 1. Document Processing

When a PDF is uploaded, its text is extracted and divided into smaller chunks.

The current configuration uses approximately 1,000 characters per chunk with 200 characters of overlap.

### 2. Embedding Generation

Each text chunk is converted into a numerical vector using:

`BAAI/bge-small-en-v1.5`

These vectors help the application find information with similar meanings.

### 3. Retrieval Methods

The application supports four retrieval configurations:

| Method | Purpose |
|---|---|
| Semantic Search | Finds information based on meaning. |
| BM25 | Finds information based on keywords. |
| Hybrid Search | Combines semantic and keyword search. |
| Hybrid + CrossEncoder | Re-ranks retrieved results to improve relevance. |

Hybrid search uses Reciprocal Rank Fusion (RRF) to combine results from semantic search and BM25.

### 4. Context Expansion

Sometimes an answer is spread across multiple chunks on the same page.

To handle this, the system can retrieve additional chunks from the same page and include them in the final context.

### 5. Answer Generation

The retrieved information is passed to the configured LLM provider.

The model uses this context to generate an answer related to the uploaded documents.

## Retrieval Evaluation

The retrieval system was tested using questions based on the Python Programming Handbook.

The following metrics were used:

- **Precision@5:** How many of the top five retrieved results are relevant.
- **Recall@5:** How many relevant results are found in the top five.
- **MRR:** How highly the first relevant result is ranked.

### Benchmark Results

| Retrieval Method | Precision@5 | Recall@5 | MRR |
|---|---:|---:|---:|
| Semantic Search | 0.20 | 0.75 | 0.617 |
| BM25 | 0.24 | 0.85 | 0.383 |
| Hybrid Search | 0.20 | 0.75 | 0.750 |
| Hybrid + CrossEncoder | 0.22 | 0.80 | 0.642 |

### Key Observations

- BM25 achieved the highest Recall@5.
- Hybrid Search achieved the highest MRR.
- Hybrid + CrossEncoder provided a balanced retrieval result.
- The evaluation helped identify cases where retrieving only one chunk was not enough to answer a question.

*These results are specific to the current benchmark dataset.*

## System Architecture

The application is divided into the following main components:

```text
       Streamlit Frontend
               |
               v
          FastAPI Backend
               |
       +-------+-------+
       |       |       |
       v       v       v
     Auth   Document  Query
            Service  Service
               |       |
               v       v
            Qdrant  Retrieval
                    Service
                       |
                       v
                LLM Integration
                       |
                       v
                  Final Answer
```

## Technology Stack

| Category | Technology |
|---|---|
| Language | Python 3.13 |
| Backend | FastAPI |
| Frontend | Streamlit |
| Vector Database | Qdrant |
| Database | SQLite, SQLAlchemy |
| Embeddings | BAAI/bge-small-en-v1.5 |
| Keyword Search | BM25 |
| Hybrid Search | Reciprocal Rank Fusion |
| Re-ranking | CrossEncoder |
| LLM Integration | OpenRouter, Groq |
| Authentication | JWT, Argon2 |
| Deployment | Docker, Docker Compose |

## Project Structure

```text
Enterprise-Knowledge-Assistant/
│
├── app/
│   ├── api/
│   ├── chunking/
│   ├── config/
│   ├── embeddings/
│   ├── evaluation/
│   ├── llm/
│   ├── loaders/
│   ├── prompts/
│   ├── retrieval/
│   ├── schemas/
│   ├── services/
│   ├── utils/
│   └── vectorstore/
│
├── frontend/
├── scripts/
├── assets/
├── tests/
│
├── main.py
├── requirements.txt
├── Dockerfile
├── docker-compose.yml
└── README.md
```

## Installation

### 1. Clone the Repository

```bash
git clone https://github.com/Aditya23-lab/Enterprise-Knowledge-Assistant.git
cd Enterprise-Knowledge-Assistant
```

### 2. Create a Virtual Environment

```bash
python -m venv .venv
```

Activate on Windows:

```bash
.venv\Scripts\activate
```

### 3. Install Dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure Environment Variables

```bash
copy .env.example .env
```

Add the required application settings and LLM provider credentials to the `.env` file.

### 5. Start the Backend

```bash
uvicorn main:app --reload
```

Backend: `http://localhost:8000`

### 6. Start the Frontend

Open another terminal:

```bash
streamlit run frontend/ui.py
```

## Docker Deployment

Run the application using:

```bash
docker compose up --build
```

Stop the application:

```bash
docker compose down
```

## Usage

1. Start the application.
2. Log in to your account.
3. Upload one or more PDF documents.
4. Wait for document processing to finish.
5. Open the chat interface.
6. Select a retrieval method.
7. Ask questions about your documents.
8. Review the generated answer and its sources.

## Future Improvements

- Improve retrieval for questions involving multiple pages.
- Expand the evaluation dataset.
- Support more document formats.
- Explore AI agents and MCP integration.
- Improve retrieval accuracy and response quality.

## Known Limitations

- The current application primarily supports PDF documents.
- The evaluation dataset is limited.
- Retrieval quality can vary depending on document structure and query type.
- SQLite and local Qdrant are used in the current setup.

## License

This project is distributed under the MIT License. Please retain the original license and copyright notices.