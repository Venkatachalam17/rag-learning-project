# 🧠 RAG Learning Project

A hands-on learning project to understand and implement the fundamentals of **Retrieval-Augmented Generation (RAG)** using Python.

This project explores how a Large Language Model (LLM) can be connected to an external knowledge source, such as a PDF, so that it can retrieve relevant information before generating an answer.

> 🚧 This is a learning project focused on understanding the RAG pipeline step by step.

---

# 📌 Table of Contents

- [What is RAG?](#-what-is-rag)
- [Why RAG?](#-why-rag)
- [What I Learned](#-what-i-learned)
- [RAG Architecture](#-rag-architecture)
- [Complete Workflow](#-complete-workflow)
- [1. Document Loading](#1-document-loading)
- [2. Text Extraction](#2-text-extraction)
- [3. Text Chunking](#3-text-chunking)
- [4. Embeddings](#4-embeddings)
- [5. Vector Database](#5-vector-database)
- [6. Retrieval](#6-retrieval)
- [7. Generation](#7-generation)
- [Technologies Used](#-technologies-used)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Environment Variables](#-environment-variables)
- [What Happens Internally](#-what-happens-internally)
- [Key Concepts Learned](#-key-concepts-learned)
- [Current Progress](#-current-progress)
- [Future Improvements](#-future-improvements)
- [Learning Outcome](#-learning-outcome)

---

# 🤖 What is RAG?

**RAG stands for Retrieval-Augmented Generation.**

It is a technique that combines:

1. **Information Retrieval**
2. **A Large Language Model (LLM)**

Instead of asking an LLM to answer a question only using the knowledge it learned during training, RAG allows the system to first retrieve relevant information from an external knowledge source.

The retrieved information is then provided to the LLM as context.

### Traditional LLM

```text
User Question
      ↓
     LLM
      ↓
   Answer