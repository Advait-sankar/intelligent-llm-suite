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

## 🔹 Project Structure

intelligent-llm-suite/
│
├── Chatbot.py # Main chatbot interface
├── pages/
│ ├── 1_File_Q&A.py # Document-based Q&A (RAG)
│ ├── 2_Chat_with_search.py # Context-based AI chat
│ ├── 3_Langchain_Quickstart.py # LangChain demo
│ ├── 4_Langchain_PromptTemplate.py# Prompt engineering
│ └── 5_Chat_with_user_feedback.py# Feedback system
│
├── requirements.txt
└── README.md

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
