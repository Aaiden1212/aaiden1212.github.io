---
title: spec_compiler
description: Research on a hard-specs workflow that turns requirements into isolated tests a coding agent cannot read or edit.
---

A research and design project: compare a “hard specs” workflow — textual requirements compiled into isolated, executable checks that a coding agent cannot read or change — with classic spec-driven development, where the same agent often writes both the code and the visible tests.

## Problem & Motivation

LLM coding agents can overfit to tests they can see: they hard-code answers, edit the tests, or otherwise satisfy the examples without meeting the intended rule. The bet is that an *isolated checker* — frozen after a human audit, returning only execution reports — makes that shortcut harder, and is a fairer way to judge whether the agent implemented the specification.

This is a proposed experiment, not a finished tool. The research brief (14 November 2026) argues that public production pipelines of the form “an LLM writes ordinary application code, and a frozen formal spec in CI decides done” are rare, so a small, honest Python comparison would be needed before claiming an advantage. Forecasts from an earlier LLM design discussion are explicitly *not* treated as results.

## Architecture

Intended loop, as written in the project README (no implementation is in the folder):

1. Start from a textual specification.
2. Translate it into invariants / executable properties.
3. A human audits and freezes the checker.
4. An agent writes code against that checker.
5. The agent receives only execution reports, not the test or property source.

The planned first comparison task is a compact “Resilient AI Gateway,” starting with a budget ledger (milestone M1) whose rules are deliberately non-standard (integer microcents, HOLD / COMMIT / ROLLBACK, debt when a fact exceeds HOLD, idempotency behavior) so that a contamination check can see whether a model invents those rules without a spec. If it does, the rule is too commonplace and should not be used as a hard test.

The comparison arm is classic SDD (for example Spec Kit / Kiro plus agent-written example tests).

```mermaid
flowchart TD
    Spec[Textual specification] --> Inv[Invariants / executable properties]
    Inv --> Audit[Human audit]
    Audit --> Freeze[Freeze the isolated checker]
    Freeze --> Agent[Coding agent]
    Agent --> Code[Implementation]
    Code --> Checker[Isolated checker]
    Checker -->|execution reports only| Agent
```

This diagram is the *design*. There is no compiler, checker service, or experiment runner in the local folder.

## What I did personally

Wrote the research brief and literature review, specified the comparison design and the first Gateway milestone, and recorded limitations in the design notes. Implementation of the isolated-checker loop has not started.

## Results & Trade-offs

There are **no experimental results of my own**. The folder contains research notes and a design, not a prototype and not a score table.

The literature review gathers external evidence (for example public work on property-based testing versus unit tests, and isolated-kernel proof pipelines in other domains). Those citations support *why the experiment is worth running*; they are not results of spec_compiler.

Known design caveats already written down: do not treat LLM-generated forecasts as measurements; there are gaps in the Gateway rounding and retry rules; a planned comparison must avoid confounding the two arms. The main trade-off of the approach itself is cost and slowness versus a stronger “done” signal — unmeasured here until M1 is actually run.

## Stack

Intended, not implemented: Python; isolated property-based tests and contracts as the checker; a small service (Resilient AI Gateway, starting with the budget ledger) as the first subject. No runtime dependencies or source tree exist in this folder yet.

## Status

Research / design stage. The local folder has no git history and no implementation code. Several Gemini source pastes listed in the README are missing from disk. Next documented step: implement milestone M1 (budget ledger plus a contamination check) and only then run a comparison.
