---
name: naive-agent-test
description: Test whether fresh agents can recover priorities, guidelines, and process from the proposed context or handoff.
disable-model-invocation: true
---

# Naive Agent Test

Test whether a fresh agent can become effective from the context intended
for its next session, without help from the current agent's memory.

Identify the exact handoff or continuation context being tested. If none
exists, assemble a candidate from current context and label it as such.

Run three independent, fresh subagents against the same candidate.
When supported, include a smaller, less capable model. Report the models
used and any unavoidable shared instructions or limits on isolation.

Give each subagent only the candidate and access to resources the receiving
agent would actually have. Let it follow pointers. Do not supply missing
answers or coach it toward the expected interpretation.

Ask each to report:
- The destination, current state, and immediate priorities.
- Applicable guidelines, required skills, and process sequence.
- Settled decisions, open questions, and approval gates.
- Its next permitted action and how it would know that action is complete.
- Missing or conflicting information, with the sources it consulted.

Keep the experiment read-only: agents describe intended actions rather
than executing the effort.

Compare their answers with the authoritative context available to you.
Look for wrong priorities, skipped gates, invented decisions, missing
guidelines, and unnecessary rediscovery. Agreement alone is not correctness.

Report failures across the samples with evidence. Propose the smallest
context or pointer changes that address them. After revision, repeat with
fresh agents; distinguish original and revised results.

Treat this as a diagnostic experiment, not proof that every future agent
will succeed.
