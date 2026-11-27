---
title: Weaver
description: An LLM tool that shows, before a message is sent, how the recipient is likely to read it.
---

An LLM tool that shows, before a message is sent, how the recipient is likely to read it. It generates several recipient-perspective readings, measures their ambiguity (semantic entropy, Farquhar et al., 2024) and their match with the author's intent, and suggests minimal edits in the author's own voice instead of rewriting the text. A human-reader validation study on 42 real messages is [preregistered on OSF](https://osf.io/rxucb) (registration opens Dec 15, 2026). In a pilot check, meaning-based clustering of readings by a human and two LLMs agreed at Krippendorff's α ≈ 0.95–0.97 after aligning cluster granularity.

## Problem

TODO (ask project bot)

## Approach & architecture

The prototype uses an LLM-as-a-judge pipeline to quantify semantic entropy (Farquhar et al.). Further architecture detail: TODO (ask project bot).

<!--
TODO (ask project bot): architecture diagram (mermaid), verify against real code.
-->

## What I did personally

Developed a working prototype that predicts recipient interpretation of messages, and implemented the LLM-as-a-judge pipeline described above.

## Results / status

A human-reader validation study on 42 real messages is [preregistered on OSF](https://osf.io/rxucb) (registration opens Dec 15, 2026). Predictions are currently being validated against human readers. In a pilot check, meaning-based clustering of readings by a human and two LLMs agreed at Krippendorff's α ≈ 0.95–0.97 after aligning cluster granularity.

## Stack

TODO (ask project bot)

## Links

- [OSF preregistration](https://osf.io/rxucb) (registration opens Dec 15, 2026)
