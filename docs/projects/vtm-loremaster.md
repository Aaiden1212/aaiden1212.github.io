---
title: VTM Loremaster
description: A multi-agent LangGraph system featuring rigorous Langfuse evaluation to compare agentic generation against baseline RAG.
---

A Telegram bot that answers questions on *Vampire: The Masquerade* V5 rules and lore. Instead of classic vector RAG, it uses a domain-routed multi-agent graph built with LangGraph.

## Problem & Motivation

The bot answers questions over a bounded, domain-structured knowledge base. Many of those questions are compositional: the relevant rule and a linked exception often live in different documents and may use different wording. A single-pass retriever can return the main rule and still miss the weakly linked exception.

This project tests a domain-routed alternative to flattening the corpus into chunks only. The design is meant for a stable, hand-structured corpus and synthesis-heavy questions, not for a high-QPS search path with a tight latency budget.

## Engineering Highlights

A Router sends each question to one or more domain experts. Experts are loaded from knowledge-base folders (attributes, clans, disciplines, factions, lore, mechanics, skills): they read markdown files from a file-based knowledge base and write facts to a shared blackboard. Control then returns to the Router, which can call further experts or hand off to a Synthesizer that writes the final answer. The loop stops when the Router selects no further experts, or after eight iterations.

```mermaid
flowchart TD
    Q[User question] --> Router
    Router -->|one or more domain experts| Experts[Domain experts]
    Router -->|no further experts, or 8 iterations| Synthesizer
    Experts -->|read markdown KB, write facts to blackboard| Router
    Synthesizer --> A[Final answer]
```

Experts see a domain manifest and a `read_document` tool rather than relying on fixed-size chunks as the primary representation. The Telegram interface is built with aiogram. Langfuse records traces and user feedback.

Evaluation uses a frozen 40-question English set with 101 checklist facts and an LLM-as-a-judge fact-coverage metric. The scored comparison used a tuned hybrid RAG baseline (Markdown-aware chunking, multilingual-e5 with `query:` / `passage:` prefixes, BM25, Reciprocal Rank Fusion, and cross-encoder rerank to six chunks), not a minimal vector search. Both systems used the same generator model at temperature 0.0 and the same judge.

The [public repository](https://github.com/snakerzr/vtm_loremaster) is a reduced snapshot with a simpler Chroma + multilingual-e5 top-k RAG baseline. The hybrid RAG baseline and the evaluation results below live in a local branch that has not been published.

## What I did personally

Architected the system, including Langfuse evaluation to compare agentic generation against baseline RAG.

## Trade-offs & Results

On 12 August 2026 a comparison was run on dataset `vtm_loremaster_eval_v2` (40 questions, 101 expected facts). Fact coverage is LLM-as-a-judge recall of expected checklist facts, not factual precision.

| Category | Hybrid RAG | Agent |
|---|---:|---:|
| **Overall** | 54.5% (55/101) | **70.3% (71/101)** |
| Level 1 — Fact retrieval | **77.3% (17/22)** | 72.7% (16/22) |
| Level 2 — Synthesis | 44.8% (13/29) | **65.5% (19/29)** |
| Level 3 — Cross-domain | 43.3% (13/30) | **73.3% (22/30)** |
| Hallucination traps | 46.7% (7/15) | **60.0% (9/15)** |
| Out-of-domain refusal | **100% (5/5)** | **100% (5/5)** |

In a paired view, the agent scored higher on 12 questions, hybrid RAG on 4, and the systems tied on 24.

Latency and cost (judge calls excluded):

| System | n | p50 latency | p95 latency | Mean cost / answer |
|---|---:|---:|---:|---:|
| Hybrid RAG | 39 | 2.38 s | 3.23 s | $0.00061 |
| Agent | 40 | 5.15 s | 17.28 s | $0.0062 |

The RAG cost sample is n=39 because one trace failed to export (HTTP 422). Token counts were not stored in the latency/cost exports. RAG accuracy and RAG latency/cost come from two different run IDs.

These figures are a single-run case study on one corpus and one model (`google/gemini-3.1-flash-lite-preview` as both generator and judge). The checklist was not independently human-validated. They are not a general claim that agents beat RAG: a stronger retrieval baseline closed the lookup gap, and the remaining advantage was concentrated in composition-heavy questions, at roughly 2× median latency and roughly 10× mean generation cost.

## Stack

- Python 3.13+, uv
- LangGraph, LangChain, OpenRouter (Gemini)
- Langfuse (traces, evaluation, feedback)
- aiogram 3
- Hybrid RAG baseline used in the local eval (not on public `main`): multilingual-e5, BM25, Reciprocal Rank Fusion, cross-encoder rerank, Chroma

## Links

- [github.com/snakerzr/vtm_loremaster](https://github.com/snakerzr/vtm_loremaster)
