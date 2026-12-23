# Agentic-RAG
# College Handbook Assistant (Agentic RAG with n8n)

A Retrieval-Augmented Generation (RAG) chatbot built with **n8n** and **OpenAI** that answers student questions strictly using indexed college handbook PDF documents[cite: 1, 2].

## Overview

The project consists of two separate n8n workflows:
1. **Document Ingestion (`RAG`)** – Accepts a PDF upload via a form, extracts and chunks the content, generates embeddings, and stores them in a vector store.
2. **Query & Chat (`RAG-retrieve`)** – Provides a chat interface powered by an AI Agent that searches the indexed handbook before responding to student questions.

---

## Architecture & Workflows

### 1. Ingestion Workflow (`RAG`)
Handles uploading and indexing college handbook PDFs:
* **On form submission**: Triggers when a user uploads a PDF file (`Upload_the_PDF` field, e.g., `AIDS-R2022_Batch_2023-2027.pdf`).
* **Default Data Loader**: Loads and splits the uploaded PDF into chunks.
* **Embeddings OpenAI**: Converts the document chunks into vector embeddings.
* **Simple Vector Store**: Stores the embedded document chunks for retrieval.

### 2. Retrieval & Chat Workflow (`RAG-retrieve`)
Handles student questions using conversational AI and vector search:
* **Chat Trigger (`chat`)**: Receives incoming student queries.
* **AI Agent**: Orchestrates reasoning, decides when to query the vector store, and generates responses.
* **OpenAI Chat Model**: Language model powering the agent.
* **Simple Memory**: Maintains conversation context across turns.
* **Vector Store Tool (`tool`)**: Connected to **Embeddings OpenAI** to retrieve relevant handbook excerpts based on the student's question[cite: 2].

---

## System Prompt

Configure the **AI Agent** node with the following system prompt to prevent hallucinations:

```text
You are a College Handbook Assistant.

Answer student questions using the indexed college handbook documents available through the connected vector store tool.

Use the vector store to retrieve relevant information before answering.

Do not invent policies, dates, eligibility criteria, or academic rules.

If the information is not found in the retrieved documents, clearly say that the handbook does not contain the answer.

Give clear, concise answers suitable for students.
