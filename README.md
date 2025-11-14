---
title: RAG PDF Chatbot
emoji: 📄🤖
colorFrom: blue
colorTo: purple
sdk: streamlit
sdk_version: "1.38.0"
app_file: app.py
---

# 📄 RAG Q&A Conversation With PDF (Including Chat History)

This project is a **Conversational RAG (Retrieval-Augmented Generation)** chatbot built with **Streamlit, LangChain, and Groq LLM**.  
It allows users to upload PDFs and ask natural language questions, while the chatbot answers strictly based on the document content — with full chat history tracking.  

---

## 🎯 Objective
- Enable interactive **question answering** from uploaded PDFs.  
- Maintain **conversational memory** across sessions.  
- Ensure responses are **grounded in documents only**, avoiding hallucinations.  

---

## ⚙️ Tech Stack
- **Frontend & Hosting**: Streamlit, Hugging Face Spaces  
- **LLM**: Groq API (`Gemma2-9b-It`)  
- **Framework**: LangChain (RAG, history-aware retriever, conversational chain)  
- **Embeddings**: HuggingFace (`all-MiniLM-L6-v2`)  
- **Vector Database**: ChromaDB  
- **File Handling**: PyPDFLoader for PDF parsing  

---

## 🚀 Features
✅ Upload one or more PDFs  
✅ Split documents into chunks & generate embeddings  
✅ Store and retrieve document embeddings with **Chroma**  
✅ Conversational memory with **ChatMessageHistory**  
✅ Prevent hallucinations — answers strictly based on document content  
✅ Session-based interaction for multiple chats  

---
## Demo
https://huggingface.co/spaces/Anjalikeshri/QueryDocs?logs=container
