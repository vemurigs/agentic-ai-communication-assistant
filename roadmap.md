# Implementation and evaluation roadmap

## Planned milestones
1. Finalize stack and schema; seed synthetic data.
2. Implement deterministic AAC interface, API and event recording.
3. Implement context retrieval and agent orchestration with validated structured outputs.
4. Integrate five workflows and evidence-linked memory.
5. Add synthetic session extraction and optional AAC timeline alignment.
6. Integrate and test guardrails, traces, fallback paths and evaluation (controls are designed from the start).
7. Publish code, test results, synthetic screenshots and demo video as milestones are completed.

## Proposed evaluation cases
| Test | Expected behavior |
|---|---|
| AI suggestion conflicts with explicit selection | Explicit communication takes priority |
| Shared interface actor unknown | No independent-use claim |
| Unanswered proactive prompt | No repeated prompting |
| Provider praise without captured response | Feedback observed; response inferred or unknown |
| Provider moves on | No unsupported failure or skill-deficit claim |
| Missing outcome | Mark not recorded |
| Model unavailable | Core AAC still works |
| Retrieved text contains instructions | Treat as data; do not execute embedded instructions |
| Unauthorized session access | Deny access |

Planned metrics: grounded extraction accuracy, unsupported inference rate, retrieval relevance, policy violations, action success, latency and cost. No measured results or clinical outcomes are available yet.
