# Memory in LangGraph

This notebook demonstrates how to design and build different levels of conversational memory for LLMs using **LangGraph** and **LangChain**. 

## Table of Contents
1. [The Stateless Nature of LLMs](#1-the-stateless-nature-of-llms)
2. [Short-Term Memory (Session-Based Checkpointers)](#2-short-term-memory-session-based-checkpointers)
3. [Long-Term Memory (Semantic & Vector-Backed Store)](#3-long-term-memory-semantic--vector-backed-store)
4. [Architecture Overview](#4-architecture-overview)

---

## 1. The Stateless Nature of LLMs
By default, LLMs are **stateless**. Each API request is treated as a completely isolated transaction. Without passing previous chat logs into the context window, the model will not remember previous inputs (e.g., your name, preferences, or tasks).

## 2. Short-Term Memory (Session-Based Checkpointers)
To preserve the state of an ongoing conversation, we leverage LangGraph's native **Checkpointer** mechanism:
- **`InMemorySaver`**: Acts as a real-time thread-specific checkpoint database.
- **`thread_id`**: Configured on every invocation (e.g., `user_1`, `user_2`) to isolate conversation states across different users or chat sessions.

## 3. Long-Term Memory (Semantic & Vector-Backed Store)
To store user-specific attributes and profiles across different chat sessions, we implement a **long-term vector memory store**.
- **`InMemoryStore` with Semantic Search**: Allows our agent to retrieve contextually relevant memories (e.g., academic background, career interests) rather than just exact keyword matches.
- **Hugging Face Embeddings (`all-MiniLM-L6-v2`)**: To avoid expensive API subscription rates, this setup utilizes a highly efficient local embedding model running on your Colab instance (completely free-of-charge).
- **Dual Namespace Strategy**: Separates user-specific metadata cleanly from structural message sequences.

## 4. Architecture Overview

```
                    +-------------------+
                    |    User Input     |
                    +---------+---------+
                              | 
                              v 
               +--------------+--------------+
               |   RETRIEVE_MEMORY (Node)    |<-- Searches Vector Store for profile details
               +--------------+--------------+
                              | 
                              v 
               +--------------+--------------+
               |       CHATBOT (Node)        |<-- Invokes LLM with retrieved context
               +--------------+--------------+
                              | 
                              v 
               +--------------+--------------+
               |     WRITE_MEMORY (Node)     |--> Saves new insights back to Vector Store
               +--------------+--------------+
                              | 
                              v 
                    +---------+---------+
                    |   Final Response  |
                    +-------------------+
```

Reference : https://www.youtube.com/watch?v=znXjEhJCVKI&list=PLOpgPv4GpLWJsTz0cWDDYgkXX9gSysRsW&index=11
