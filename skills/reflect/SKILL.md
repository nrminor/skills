---
name: reflect
description: Review what a session taught us and turn it into better processes and automatic enforcement for future agents.
disable-model-invocation: true
---

# Reflect

Step back from implementation and improve the process that produces it. Use the current context to find where automatic checks could prevent future mistakes and remove the need for repeated user correction. Treat source changes as evidence, not as the target of this workflow. Formatting is out of scope.

## Gather evidence

Review corrections and agreed decisions from discussion, sketching, spec resolution, and code review. Keep their rationale and scope. Separate accepted conventions from suggestions and unresolved questions; identify missing context rather than reconstructing it.

Load domain-modeling and improve-codebase-architecture. Use their terminology and architecture reviews to identify recurring friction and missing enforcement. Keep source refactors separate; include proposed glossary or guidance changes in the approval batch rather than applying their editing workflows immediately.

Borrow pr-score's paired evidence, coverage reporting, and distinction between measured, unavailable, and not applicable. Load pr-score and use it as an advisory assessment when an eligible comparison with verified required checks exists. Preserve its prerequisites and read-only review. If scoring is blocked or no comparison exists, report why and continue reflection; a score is not a gate for process improvement.

## Codify and verify

Load codify to account for all enforceable conventions in context and present one enforcement batch for approval. Keep unresolved design questions outside that batch. After approval, use codify to implement and verify the process changes; ask again only for material changes to the approved batch.

Adopting future enforcement does not require repairing current commits or PRs. Discuss existing violations separately: fix in the current effort, grandfather with a scoped baseline, or propose a follow-up ticket. Source repairs and ticket creation require separate approval.

Finish with what the user no longer needs to police, evidence that the checks run automatically, remaining judgment calls, and agreed follow-up work. Claim only the guarantees the checks demonstrate.
