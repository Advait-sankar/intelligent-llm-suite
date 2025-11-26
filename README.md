# Intelligent LLM Application Suite 🚀

A production-style multi-feature GenAI platform built using Python and Streamlit, demonstrating real-world use of Large Language Models (LLMs) such as conversational AI, document question answering, prompt engineering, vector search, and feedback systems.

This project is designed as an engineering showcase for building, deploying, and experimenting with LLM applications using API-based models.

---

## 🔹 Features

✅ LLM-powered chatbot  
✅ Document Q&A with Retrieval-Augmented Generation (RAG)  
✅ Search-assisted AI chat  
✅ Prompt engineering and templating  
✅ LangChain integration  
✅ Human feedback collection  
✅ Modular multi-page application  
✅ Cloud deployable using Streamlit

---

## 🔹 Tech Stack

- **Language:** Python  
- **Framework:** Streamlit  
- **GenAI:** LLM APIs  
- **Vector Search:** Embeddings + similarity search  
- **Frameworks:** LangChain  
- **Deployment:** Streamlit Cloud  

---

## 🔹 Application Flow Diagram

```mermaid
flowchart TD

    A[User Opens App] --> B[Chatbot.py (Main Interface)]

    B --> C[Document Q&A Page]
    B --> D[Search-Based Chat]
    B --> E[LangChain Demo]
    B --> F[Prompt Engineering]
    B --> G[Feedback System]

    C --> C1[Upload File]
    C1 --> C2[Text Chunking]
    C2 --> C3[Embeddings Generation]
    C3 --> C4[Vector Search]
    C4 --> C5[LLM Response]

    D --> D1[User Query]
    D1 --> D2[Search Retrieval]
    D2 --> D3[Context Injection]
    D3 --> D4[LLM Answer]

    E --> E1[Load LLM via LangChain]
    E1 --> E2[Prompt Chain Execution]
    E2 --> E3[Model Output]

    F --> F1[Prompt Template]
    F1 --> F2[Variable Injection]
    F2 --> F3[Final Prompt]
    F3 --> F4[LLM Response]

    G --> G1[User Feedback]
    G1 --> G2[Store Feedback]

## 🔹 Application Overview

### 1. LLM Chatbot
A conversational interface powered by LLM APIs enabling real-time question answering and chat-based interaction.

### 2. Document Q&A (RAG System)
Users upload files (PDFs/text). The app generates embeddings, performs vector search, and answers queries based only on the document data.

### 3. Search-Assisted Chat
LLM responses are grounded using external search context instead of relying on the model alone.

### 4. Prompt Engineering
Demonstrates structured prompt templates for predictable and optimized LLM responses.

### 5. LangChain Integration
Shows how LLM workflows can be simplified using LangChain orchestration utilities.

### 6. Feedback Loop
Users can provide feedback on responses, enabling iterative system improvement.

---

## Run it locally

```sh
virtualenv .venv
source .venv/bin/activate
pip install -r requirements.txt
streamlit run Chatbot.py
```
