# 🔁 Self-Healing RAG Pipeline

A production-grade Retrieval-Augmented Generation system that **critiques its own outputs, detects hallucinations, and automatically retries** with refined queries or gracefully falls back. Built with **LangGraph** to model a stateful, cyclical workflow instead of a brittle linear chain.

## ✨ Features

- 🔄 **Cyclic LangGraph Workflow**: Non-linear execution with conditional routing & retry loops
- 🧠 **Critic Agent**: LLM-powered grounding evaluator that flags hallucinations or unsupported claims
-  **Auto-Retry & Query Reformulation**: Dynamically rewrites queries when retrieval/generation fails quality checks
- 🛡️ **Graceful Fallback**: Returns a safe "insufficient information" response instead of making things up
- 📊 **Observable & Testable**: Structured logging, metrics hooks, and comprehensive test coverage
-  **Modular Architecture**: Swappable vector stores, embedding models, and LLM providers

## 🏗️ Architecture
