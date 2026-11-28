# Bano Qabil RAG Assistant

An AI-powered chatbot that answers questions about Bano Qabil using Retrieval-Augmented Generation (RAG).

## Technologies Used
- Python
- Google Gemini Embeddings
- Pinecone Vector Database
- Groq LLM
- LangChain

## How It Works
1. Bano Qabil website data is stored in a JSON knowledge base.
2. Text is divided into smaller chunks.
3. Gemini converts text into embeddings.
4. Embeddings are stored in Pinecone.
5. Relevant information is retrieved for user questions.
6. Groq generates answers using the retrieved context.

## Features
- Answers questions about Bano Qabil.
- Retrieves relevant information from the knowledge base.
- Provides source references.
- Rejects unrelated questions.
- Uses a relevance threshold to reduce hallucinations.
- Supports multilingual questions.

## Run the Project

Install dependencies:

`pip install -r requirements.txt`

Activate your virtual environment and configure your API keys in a `.env` file.

Run:

`python banoqabil_rag.py`

## Knowledge Base
The project uses `banoqabil_kb.json` as its knowledge base.

## Hallucination Prevention
The assistant is instructed to answer only from the retrieved context and say "I don't know" when sufficient relevant information is unavailable.
