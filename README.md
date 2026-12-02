# Personalized Agentic AI for Assistive Communication

**Status: Architecture and design case study research — implementation planned; no working prototype or validated outcomes claimed.**

## Problem
Assistive communication tools can be difficult to adopt consistently across home, educational and support settings. Personalization, communication opportunities and continuity of learning can require substantial manual effort. This project explores how an agentic system could reduce that burden while preserving user autonomy and predictable augmentative and alternative communication (AAC) interfaces.

## Proposed solution
A shared AAC interface with stable vocabulary, personalized visual content and a separate AI suggestion area. An agent retrieves relevant context, proposes communication opportunities and learns from evidence over time. Authorized session learning provides an additional source of context about vocabulary and strategies being practiced.

## Architecture
```mermaid
flowchart TD
 U[User / authorized support person] --> UI[AAC interface and visual scenes]
 UI --> API[Application API]
 API --> DB[(Structured records and media metadata)]
 API --> O[Agent orchestrator]
 O --> R[Context and retrieval]
 R --> DB
 R --> M[(Evidence-linked agent memory)]
 R --> O
 O --> L[LLM with structured outputs]
 L --> O
 O --> G[Policy and action validation]
 G --> UI
 G --> M
 S[Authorized sample session] --> T[Transcription and session extraction]
 T --> DB
 O --> X[Trace and evaluation]
```

Cross-cutting controls: consent, authorization, data minimization, uncertainty, versioning, observability and failure handling. Core AAC functionality must remain usable when AI is unavailable.

## Design differentiators
- Explicit personal profile plus separate, evidence-linked learned memory.
- Proactive communication opportunities with cooldowns and no repeated unanswered prompts.
- Stable AAC navigation with contextual suggestions kept separate.
- Session learning that distinguishes provider teaching, observed events and inferred responses.
- Continuity across authorized support environments as a future product capability.

## Documentation
- [Architecture and proposed stack](architecture.md)
- [Synthetic workflows and session learning](workflows.md)
- [Evaluation and implementation roadmap](roadmap.md)

All examples are fictional. No real child records, recordings, images or therapy transcripts are included. This is a design exploration, not a clinical efficacy claim.
