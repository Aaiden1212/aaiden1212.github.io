---
title: Channel Sense
description: A Telegram-channel analytics prototype that labels posts with an LLM and looks for content features linked to reach and engagement.
---

A prototype analytics system for Telegram channels: it collects hourly engagement snapshots over MTProto, labels posts with an LLM, and looks for content features associated with reach and engagement. The public one-line summary — 67k+ snapshots in a 38-day pilot — refers to a documented single-channel collection run, not a multi-channel production rollout.

## Problem & Motivation

Channel authors can see surface metrics (views, engagement rate) but often cannot tell which elements of a post — format, tone, structure, a poll, a CTA — actually move reach or conversions. Channel Sense was built to test whether automated semantic labeling plus simple uplift-style analysis can turn that history into concrete content hypotheses, rather than another page of raw charts.

The broader product idea (an “AI strategist” that ships weekly recipes, tracks experiments, and detects DNA drift) is still largely a vision. What was actually exercised in the pilot is the collection loop plus an analyzer pipeline on one partner channel.

## Architecture

A collector service talks to Telegram through Telethon (MTProto), supports a history backfill when a channel is added, and can be run as a one-shot cycle (the documented pilot was an hourly collection loop). It writes to PostgreSQL: channels, posts, comments, edit history, and time-series snapshot tables for post views, forwards, reactions, and poll results. Some early design notes mention TimescaleDB; the running compose stack and models use ordinary PostgreSQL 18.

The analyzer, in the current `run_pipeline`, does the following on a channel:

1. Load roughly the last nine weeks of data.
2. Compute core metrics (visibility, engagement rate, virality, subscriber growth, new commenters) and Z-scores.
3. Run a strategist LLM step (via OpenRouter) that labels the channel’s phase and focus metric.
4. Discover post features with an LLM (dynamic feature extraction). Fixed meta/semantic extractors exist in the codebase but are commented out in the current runner.
5. Build a tabular dataset and run a statistical hypothesis validator (group-size and FDR-style filters designed for small N) that emits “growth drivers” and “warnings”.

```mermaid
flowchart TD
    TG[Telegram via MTProto / Telethon] --> Col[Collector: backfill or run-once cycle]
    Col --> DB[(PostgreSQL: posts, comments, hourly snapshots)]
    DB --> Fetch[Analyzer: last 9 weeks]
    Fetch --> Metrics[Core metrics and Z-scores]
    Metrics --> Strat[Strategist LLM]
    Fetch --> Feat[LLM feature discovery]
    Feat --> DS[Dataset builder]
    Strat --> Val[Statistical hypothesis validator]
    DS --> Val
    Val --> Out[Growth drivers and warnings]
```

A separate `analyzer_v2` experiment inspects snapshot timing and interpolates a 24-hour views estimate; it is a diagnostic path, not the main pipeline above. Telegram bots (aiogram) and a sensitive-content side service exist in the repo as messy work in progress and were not treated as the published core here.

## What I did personally

Designed and implemented the collector and analyzer services, ran the single-channel collection pilot, and built the LLM-labeling plus statistical validation pipeline.

## Results & Trade-offs

A documented collector run on **one channel** from **16 November 2025 to 24 December 2025** recorded:

| Metric | Value |
|---|---:|
| Channels | 1 |
| Posts | 92 |
| Time-series snapshots | 67,496 |
| Observation window | 909.4 hours (~37.9 days; the “38-day pilot”) |
| Hours with at least one snapshot | 906 |
| Documented collector uptime | 99.62% |
| Database size (as recorded) | 51 MB |

These figures come from the project’s collection artifacts and were not re-counted from a live database for this page. No independent labeling-quality study (human agreement, precision/recall of LLM tags) is in the repo. A Streamlit dataset labeler exists, but scored labeler results were not found.

Later local analyzer artifacts (January 2026) show that the pipeline produced a strategy report and a Channel DNA file on a 24-post slice, plus 19 enriched posts. Feature-level uplift percentages from that single partner channel are not published here: they are one-channel, small-N, and easy to over-read. The README’s “+30% reach” style examples are product copy, not measured overall outcomes.

Main trade-offs, including ones already noted in the project write-up: the pilot is a single channel, so there is a real overfitting risk; statistical tests on a few dozen posts are fragile; the repo is a messy work-in-progress (multiple analyzer versions, unfinished bots); and there is no public, cleaned release of the code or data.

## Stack

- Python 3.12+, uv
- Telethon (MTProto)
- PostgreSQL, SQLAlchemy, asyncpg, Pydantic
- OpenRouter / OpenAI / Gemini clients for LLM steps
- scikit-learn, SciPy, pandas for the validator
- Docker Compose for Postgres
- aiogram in the bot services (not the collection core)

## Status

A working single-channel prototype: collector + analyzer were run in a real pilot, with later local analysis artifacts. It is not a public product, and there is no public repository yet. The larger “weekly strategist / experiment tracking / DNA drift” product remains planned.
