# 🧠 RAG Learning Project

A hands-on project to understand Retrieval-Augmented Generation (RAG)
by building a PDF-based question-answering pipeline.

---

## 📌 About This Project

This project is my hands-on exploration of Retrieval-Augmented
Generation (RAG).

The goal is to understand how a PDF can be converted into a searchable
knowledge base and how relevant information can later be retrieved
and provided to an LLM to generate an answer.

---

## 🤖 What is RAG?

RAG stands for **Retrieval-Augmented Generation**.

It combines:

- Information Retrieval
- Vector Search
- Large Language Models

Instead of directly asking an LLM a question, RAG first retrieves
relevant information from an external knowledge source.

That information is then provided to the LLM as context.

---

## 🔄 RAG Workflow

```text
PDF
 ↓
Extract Text
 ↓
Split Text into Chunks
 ↓
Create Embeddings
 ↓
Store Embeddings in ChromaDB
 ↓
User Asks a Question
 ↓
Create Question Embedding
 ↓
Search Relevant Chunks
 ↓
Retrieve Context
 ↓
Send Context + Question to Gemini
 ↓
Generate Answer