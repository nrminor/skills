---
name: codify
description: Turn the full set of conventions and corrections in context into approved automatic checks, reducing repeated user enforcement during sketching, spec resolution, and review. Also used by reflect.
---

# Codify

Reduce the user's enforcement burden. Find all conventions and corrections in the current context that can and should become automatic checks, so future agents cannot silently disregard them and the user need not repeat them. Formatting is out of scope.

## Inventory conventions

Review the discussion, sketches, resolved specs, reviews, and project guidance. Account for every candidate: already enforced, proposed for enforcement, advisory, unresolved, or not worth enforcing. Explain gaps and distinguish accepted conventions from provisional preferences. Request missing context rather than inventing it.

For each proposed check, establish its rationale, scope, failure condition, legitimate exceptions, and examples that must pass and fail. Enforce the intended requirement, not an incidental wording or an unnecessarily broad prohibition.

## Choose enforcement

Inspect the language and existing project tooling. Work through this spectrum in order, stopping at the earliest suitable mechanism for each requirement:

1. Native compiler checks.
2. Native linter checks.
3. Compiler extensions.
4. Linter extensions.
5. Third-party tooling.
6. Our own custom tooling.
7. Third-party decision-model tooling, such as traits in [Traits](https://traits.sh/).
8. Custom or bespoke decision-model tooling.

Prefer existing configuration and dependencies. Explain why earlier options cannot enforce the requirement accurately or at a reasonable maintenance cost. Justify new dependencies and extensions by the coverage they provide.

Match the check to the observable requirement: types and invalid states, structural or semantic code patterns, behavior, dependency structure, or allocations under a defined workload. Reuse existing test and instrumentation frameworks for behavioral and allocation checks rather than inventing an analyzer.

Decision-model tooling is the last stop on this spectrum: it automates judgments that resist deterministic checks. Label those judgments as model-based, not deterministic. Keep them advisory unless blocking enforcement is explicitly approved; fixed thresholds alone do not make model judgments deterministic.

## Implement and prove

Present one enforcement batch for approval: conventions, mechanisms, tooling costs, automatic execution, and coverage limits. Include proposed glossary or guidance changes. Inherit an approved batch from reflect when provided; otherwise obtain approval before changes. Ask again only for material changes to that batch.

For every approved check:

1. Add a violating fixture, a valid fixture, and a legitimate exception where applicable. Demonstrate rejection and acceptance, not merely successful configuration. For model-based checks, evaluate these cases and report observed reliability rather than claiming deterministic proof.
2. Make failures actionable: identify the location, explain the convention, and show the permitted alternative.
3. Expose one check command through the project's existing task runner. Reuse it in normal agent workflows and CI where present. Instructions and optional hooks alone are not enforcement; identify any missing automatic gate.
4. Pin tooling and control inputs that affect results. Treat missing tooling or incomplete analysis as errors, not successful checks.
5. Run against existing code. Discuss violations separately: fix now, grandfather, or propose a ticket. Obtain separate approval for source repairs or ticket creation. If grandfathering is approved, baseline specific findings and demonstrate that a new violation still fails. Avoid blanket suppression.

Keep each rule's implementation authoritative in one place. Record necessary conventions alongside their checks rather than duplicating instructions across documents. Current commits or PRs may remain grandfathered while future changes are checked.

Report the complete inventory, enforcing commands, fixtures, observed results, and coverage limits. Finish with what the user no longer needs to police and what still requires judgment. Do not claim a broader guarantee than the checks demonstrate.
