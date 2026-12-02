# Architecture and design decisions

## Component responsibilities
| Component | Responsibility |
|---|---|
| AAC UI | Stable vocabulary, visual scenes, speech output and separate suggestions |
| Application API | Deterministic message construction, event persistence, outcomes and media access |
| Orchestrator | Trigger handling, retrieval, model calls, action validation and execution |
| Retrieval | Select relevant profile, memory, history and session evidence |
| LLM | Structured suggestions, session extraction and candidate memory summaries |
| Storage | Authoritative records, media references and evidence links |
| Observability | Trace IDs, retrieval references, model/prompt versions, latency, failures and evaluation |

## Proposed technology stack (not finalized or implemented)
Python/FastAPI backend, OpenAI API for model calls, Git/GitHub for version control. React web with SQLite is a lightweight prototype option; React Native/Expo with PostgreSQL is a possible mobile-oriented evolution. Start with structured queries; evaluate semantic retrieval only when unstructured content warrants it. No vector database is required for the initial design.

## Data boundaries
- Personal Model: explicitly maintained preferences, vocabulary and support context; changes are auditable.
- Interaction and Communication Event: observed app activity and completed messages. Actor remains unknown when the shared interface cannot establish identity.
- Outcome: separately recorded observable result; missing feedback is not failure.
- Agent Activity: prompts and suggestions, separate from user communication.
- Session Learning: source-linked teaching, practice, feedback and uncertain response hypotheses.
- Agent Memory: learned patterns with evidence references, confidence and lifecycle state; never silently overwrites the explicit profile.
- Trace: technical execution metadata, not hidden model reasoning or unnecessary sensitive content.

## Execution loop
Trigger → retrieve relevant context → decide → validate structured action → execute once → record → wait for new evidence. Deterministic AAC remains independent of model availability. Treat retrieved text as untrusted data, enforce scoped access, and validate tool arguments before execution.

## Privacy and deployment boundaries
Prototype uses synthetic data only. Future real-world session capture requires explicit authorization and appropriate participant consent, visible recording controls, retention/deletion policies, access controls and legal/privacy review before deployment. No covert or always-on recording is proposed for the prototype.
