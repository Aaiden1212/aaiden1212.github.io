---
title: VTM Loremaster
description: A multi-agent LangGraph system featuring rigorous Langfuse evaluation to compare agentic generation against baseline RAG.
---

A Telegram bot that answers questions on *Vampire: The Masquerade* V5 rules and lore. Instead of classic vector RAG, it uses a domain-routed multi-agent graph built with LangGraph.

## Problem

Answer player questions about Vampire: The Masquerade V5 rules and lore without relying on a classic vector-RAG pipeline.

## Approach & architecture

A Router sends each question to one or more domain experts. Experts are loaded from knowledge-base folders (attributes, clans, disciplines, factions, lore, mechanics, skills): they read markdown files from a file-based knowledge base and write facts to a shared blackboard. Control then returns to the Router, which can call further experts or hand off to a Synthesizer that writes the final answer. The loop stops when the Router selects no further experts, or after eight iterations.

```mermaid
flowchart TD
    Q[User question] --> Router
    Router -->|one or more domain experts| Experts[Domain experts]
    Router -->|no further experts, or 8 iterations| Synthesizer
    Experts -->|read markdown KB, write facts to blackboard| Router
    Synthesizer --> A[Final answer]
```

The Telegram interface is built with aiogram. Langfuse records traces and user feedback. Evaluation runs the same dataset through the agentic graph and a classic RAG baseline (Chroma, multilingual-e5 embeddings, top-k retrieval), scored with a Langfuse fact-coverage LLM-as-a-judge.

## What I did personally

Architected the system, including Langfuse evaluation to compare agentic generation against baseline RAG.

## Results / status

The repository includes Langfuse experiment runners for the agentic graph and the RAG baseline, with a fact-coverage judge. No evaluation scores are published in the repo.

## Stack

- Python 3.13+, uv
- LangGraph, LangChain, OpenRouter (Gemini)
- Langfuse (traces, evaluation, feedback)
- aiogram 3
- RAG baseline (optional extra): Chroma, sentence-transformers (multilingual-e5)

## Links

- [github.com/snakerzr/vtm_loremaster](https://github.com/snakerzr/vtm_loremaster)
