---
title: Clear Head Bot
description: An FSM-based LLM CBT self-help bot with a fail-closed pre-generation moderation filter.
---

> Not therapy and not a medical device. A self-help prototype that guides one structured CBT exercise.

## Problem

An anxious thought often spirals at moments when nobody is around to walk you through a structured CBT exercise. Clear Head Bot is a Telegram bot that takes a user through one short CBT session on a single concrete situation, and it is explicit that it is not a crisis service.

## Approach & architecture

- **Safety first.** Every incoming message passes through a crisis middleware before any handler runs. Text is checked with the OpenAI Moderation API. If it is flagged for self-harm, violence or child endangerment, the user is locked out of the dialogue for 30 minutes and gets emergency contacts (112 / 103 / 102 and the national emergency psychological helpline). The check is **fail-closed**: if moderation itself errors, the message is treated as uncertain and blocked too.
- **Onboarding with consent.** `/start` explains that the bot is not for emergencies and what data is kept, and asks for explicit consent. `/start_session` refuses to run without it.
- **A guided session as a finite-state machine** (aiogram 3 FSM) with three stages:
  1. **Validation**: empathic listening, narrowing a general problem down to one concrete situation, and asking whether the user is ready to analyse it.
  2. **ABC analysis**: A for activating event (facts), B for the automatic thought, C for consequences (emotions rated 0–100, body sensations, behaviour), then a summary.
  3. **Cognitive restructuring**: evidence for and against the thought, an alternative thought, re-rating the emotion, and a small next-step plan.
- **LLM-driven transitions with a structured check.** The dialogue model answers in free text and ends a stage by emitting a control signal (for example `##START_ABC_ANALYSIS##`). A second, cheaper model then confirms the move with structured output: a `ConsentDecision {agreed, rationale}` from the last turns, and an `AbcSummary {event, beliefs, emotions, body sensations, behaviour}` extracted before restructuring.
- **Guardrails on the session**: a 1-hour TTL and at most 15 messages per stage, after which the bot offers to start over.
- **Privacy by design**: dialogue history and the ABC summary live only in FSM memory. SQLite stores just the Telegram user id and event metadata (consent, crisis category, token usage), never message text.

```mermaid
flowchart TD
    U[Telegram message] --> M{Crisis middleware<br/>OpenAI Moderation}
    M -- "flagged or moderation error" --> B[30-min lock<br/>+ emergency contacts]
    M -- clean --> C{Consent given<br/>in onboarding?}
    C -- no --> O[Onboarding:<br/>not a crisis service, data limits, consent]
    C -- yes --> V[VALIDATION<br/>pick one concrete situation]
    V -- "LLM signal + ConsentDecision" --> A[ABC ANALYSIS<br/>event, thought, emotions 0-100, body, behaviour]
    A -- "LLM signal + AbcSummary extraction" --> R[RESTRUCTURING<br/>evidence for/against, alternative thought, re-rate]
    R -- "END_SESSION signal" --> E[Session closed, state cleared]
    V & A & R -.-> L[Limits: 1h TTL, 15 msgs per stage]
```

## What I did personally

- Designed the session flow (validation, ABC, restructuring) and implemented it as an aiogram FSM.
- Wrote the stage system prompts and the in-band signal protocol that lets the dialogue model end a stage.
- Split the models by role: a stronger model for the conversation and a cheap one for routing and structured extraction (consent decision, ABC summary).
- Built the fail-closed crisis middleware with time-boxed locks and an emergency-contacts reply.
- Designed minimal storage: an events table with metadata only and no message content.

## Status

Honest version: this is an early **private prototype**, Russian-only and Telegram-only, with the core logic tied to Telegram handlers. A **clean public repository is being prepared** as a rewrite. In it the core runs in a console and Telegram is a thin wrapper, the LLM layer goes through any OpenAI-compatible API, and several CBT techniques (thought check, downward arrow, venting, ABC restructuring) each live in their own module, sharing a safety layer. The link will appear here once it's public.

## Stack

Python 3.13 · aiogram 3 (FSM, middleware) · Google Gemini via `google-genai` (`gemini-2.5-pro` for dialogue, `gemini-2.5-flash-lite` for transitions and extraction) · OpenAI Moderation API (`omni-moderation-latest`) · SQLAlchemy + aiosqlite (SQLite) · pydantic / pydantic-settings · uv
