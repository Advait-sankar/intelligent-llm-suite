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

User
  │
  ▼
Chatbot.py (Main App)
  │
  ├── Document Q&A (RAG)
  │      → Upload File
  │      → Chunk Text
  │      → Embeddings
  │      → Vector Search
  │      → LLM Output
  │
  ├── Search-based Chat
  │      → Retrieve Context
  │      → Inject into Prompt
  │      → LLM Answer
  │
  ├── LangChain Demo
  │      → Chain Execution
  │      → Model Output
  │
  ├── Prompt Engineering
  │      → Templates & Variables
  │      → Controlled Prompting
  │
  └── Feedback System
         → User Rating
         → Store Feedback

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
