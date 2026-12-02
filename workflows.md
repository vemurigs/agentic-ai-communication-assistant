# Proposed workflows — fictional examples

| Flow | Experience | Agent contribution |
|---|---|---|
| 1. AAC communication | Select a phrase and hear it spoken | Optional contextual assistance; deterministic speech and logging do not require AI |
| 2. Proactive opportunity | A contextual check-in offers optional choices | Retrieve relevant context; suggest without assuming intent |
| 3. Alternative visual path | Navigate to a familiar scene when suggestions do not fit | Retrieve relevant visual content; preserve original suggestion as AI activity |
| 4. Supported modeling | A support person models a phrase using the shared interface | Offer relevant optional vocabulary without claiming who selected it |
| 5. Memory and personalization | Familiar activity content becomes easier to discover | Retrieve evidence-linked patterns without overriding explicit communication |

## Session learning differentiator
An authorized fictional practice transcript contains a provider prompt, a pause and positive feedback. The agent extracts the teaching target and provider feedback, then records a possible successful response as an inference, not a verified skill. If the provider moves on, the result remains unconfirmed rather than being labeled a failed skill.

```mermaid
flowchart LR
 A[Authorized sample audio or transcript] --> B[Transcription if needed]
 B --> C[Speaker attribution when reliable]
 C --> D[Structured teaching and feedback extraction]
 E[AAC events with timestamps] --> D
 D --> F[Observation and inference separation]
 F --> G[Session evidence]
 G --> H[Candidate memory update]
```

Prototype scope: short synthetic transcript or prerecorded fictional sample, structured extraction and evidence-linked memory. Live session capture and cross-provider deployment are future work. Praise is not proof of an independent or correct response; timestamp alignment alone does not establish actor identity or causation.
