# Blackout Factory

**Turn off the lights. Keep shipping.**

*Build your own autonomous software factory.*

Blackout Factory is an initiative to build an open, configurable execution engine for autonomous software delivery — from business intent to production.

Inspired by industrial *lights-out factories*, we explore how software development can operate with increasing autonomy, without requiring continuous human intervention and without sacrificing governance, accountability, or human control.

## The vision

AI coding agents can write code. But writing code is only one part of delivering software.

An autonomous software factory must also manage work, coordinate engineering activities, validate changes, enforce governance policies, deliver software, and observe the results.

**Blackout Factory is not a ready-made software factory. It aims to provide the tools to define, configure, and operate your own.**

Every product has different requirements, risks, engineering practices, and delivery constraints. Its factory should reflect those differences rather than conform to a universal development workflow.

## How it works

The architecture separates three fundamental concerns:

| Component | Responsibility |
| --- | --- |
| **Business intents** | Describe what the product should achieve, independently of implementation. |
| **Factory composition** | Define how a particular product is built: lifecycle, agents, hooks, integrations, and governance policies. |
| **Product** | The software built and evolved by the factory. |

Blackout Engine is the generic execution layer that brings these elements together.

```mermaid
flowchart TD
    E["Blackout Engine"] -->|Executes| F["Configured software factory"]
    I["Business intents"] --> F
    F --> P["Software product"]
    G["Governance policies"] -.-> F
    P -.->|Delivery and operational feedback| F
```

This diagram illustrates the intended architecture, not a fixed workflow or a claim that every capability is already implemented.

## Guiding principles

- **Autonomous by design.** Autonomy belongs to the delivery system, not just to individual coding agents.
- **Configurable by design.** Each factory defines a lifecycle appropriate to its product and context.
- **Agent-agnostic.** The execution engine should not depend on a particular AI agent, model, or provider.
- **Policy-driven.** Explicit governance rules determine what can proceed autonomously and when human approval is required.
- **Observable by default.** Intents, execution results, decisions, state transitions, and artifacts should remain traceable.
- **Human oversight.** The objective is controlled autonomy, not the elimination of human judgment.

## Explore the project

| Repository | Purpose |
| --- | --- |
| [docs](https://github.com/blackout-factory/docs) | Vision, architecture, specifications, and governance principles. |
| [sandbox-blog-intents](https://github.com/blackout-factory/sandbox-blog-intents) | Incremental business intents for an experimental To-Do List application. |
| [sandbox-todo-factory](https://github.com/blackout-factory/sandbox-todo-factory) | A product-specific factory composition for the To-Do List experiment. |
| [sandbox-todo-app](https://github.com/blackout-factory/sandbox-todo-app) | The target product of the To-Do List factory. |

### The first experiment

We are starting with a deliberately simple To-Do List application. A sequence of incremental business intents serves as the input to a dedicated software factory, which is intended to build and evolve the product one change at a time.

The application itself is not the main objective. The experiment is about understanding whether a configurable factory can deliver incremental changes reliably, preserve existing behavior, and progressively reduce the need for manual intervention.

In the longer term, we aim to use Blackout Engine to support its own development.

## Project status

Blackout Factory is in early development and experimentation. The public documentation describes the vision and intended architecture; the execution engine is currently under development and is not yet publicly available.

Feedback and architectural discussions are welcome in the [documentation repository](https://github.com/blackout-factory/docs/issues).

---

*From business intent to production. Powered by agents. Governed by policies.*
