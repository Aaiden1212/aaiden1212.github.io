---
title: Weaver
description: An LLM tool that shows, before a message is sent, how the recipient is likely to read it.
---

## Problem

People reliably overestimate how clearly their written messages come across: sarcasm, polite refusals and terse replies are often read very differently from what the sender meant. Weaver shows a sender, before they hit send, how the recipient is likely to read a message and where the intended meaning gets lost. It never rewrites the message for them and never sends anything.

## Approach & architecture

The input is a draft, the author's explicit intent (meaning and tone), the recipient and their relationship to the author, and optional context. The pipeline:

1. **Simulated readings.** An LLM reads the draft as the recipient N times (10 by default), independently and *without* seeing the author's intent, plus one detailed recipient reading.
2. **Clustering by an LLM judge.** A separate judge model groups the readings by the decision the reader takes and their attitude toward the sender (warm / neutral / cold).
3. **Semantic entropy.** Entropy over the meaning clusters (after Farquhar et al., *Nature* 2024) measures how ambiguous the message is for this recipient. Token log-probabilities are kept for a likelihood-weighted variant.
4. **Intent check.** Separate meaning and tone checks score each reading against the author's intent (entailment / neutral / contradiction for meaning, match or mismatch for tone), so the gap between "what I meant" and "how it lands" becomes a number.
5. **Diagnosis and minimal edits.** The model names the causes of the gap and proposes two minimal edits in the author's own voice.
6. **Re-check.** An edit is re-read and re-scored the same way. A good edit lowers entropy and raises intent match while changing as few words as possible.

```mermaid
flowchart TD
    UI["Telegram bot / CLI"] --> IN["Draft + intent (meaning, tone)<br/>+ recipient and relationship + context"]
    IN --> R1["Recipient reading (1, detailed)"]
    IN --> RN["N independent readings<br/>intent hidden, logprobs kept"]
    RN --> CL["LLM judge: cluster by<br/>decision + attitude"]
    CL --> SE["Semantic entropy"]
    RN --> AX["Intent check:<br/>meaning and tone vs. intent"]
    R1 --> FX["Diagnosis + 2 minimal edits"]
    SE --> FX
    AX --> FX
    FX --> RC["Re-check edit:<br/>new readings + scoring"]
    RC --> UI
    LLM[("OpenRouter:<br/>writer model + separate judge model")] -.-> R1
    LLM -.-> RN
    LLM -.-> CL
    LLM -.-> AX
    LLM -.-> FX
    DB[("SQLite: recipients, history")] -.-> UI
```

Around the pipeline there is an evaluation harness: a CLI runs the method over a labelled message set, writes per-stage artifacts and a run manifest (models, parameters, seeds), and separately measures how stable the judge's clustering is across repeated runs.

## What I did personally

- Framed the problem through Weaver's three levels of communication (1949), Watzlawick's content vs. relationship levels and Grice's implicatures, and turned it into a measurable method: hidden-intent readings, semantic entropy, intent match, minimal edits with a re-check.
- Designed the architecture and specs: a library with separate reading, judging, metrics and fixing steps behind one facade, plus a Telegram bot and CLI on top of it. The code was implemented with AI coding agents (Cursor) from my specs; I reviewed, refactored and tested it.
- Built the evaluation harness: per-stage artifacts, run manifests and a judge-stability check.
- Designed and preregistered a human-reader study on OSF: real people read the messages without knowing the sender's intent. I also built the survey infrastructure (Google Sheets + Apps Script) and did the manual reference clustering of reader interpretations.

## Status

Working prototype (Telegram bot and CLI). The method is frozen for the first study wave. Wave 1 of the preregistered human-reader study is collecting responses until 30 November 2026, and results will be published after the analysis. Next: compare Weaver's predicted ambiguity and its edits against human readers, then write it up.

## Stack

Python 3.12 · aiogram 3 (Telegram bot) · OpenAI Python SDK against OpenRouter · Pydantic v2 + pydantic-settings · SQLite (aiosqlite) · pytest + pytest-asyncio · ruff · mypy · uv · Google Sheets + Apps Script (human study)

## Links

- [OSF preregistration](https://osf.io/rxucb) (registration opens Dec 15, 2026)
