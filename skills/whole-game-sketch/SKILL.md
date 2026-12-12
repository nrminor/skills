---
name: whole-game-sketch
description: Turn fragmented design discussion into a complete, checked implementation sketch, then resolve it into a spec.
disable-model-invocation: true
---

# Whole Game Sketch

Sketch the whole solution to the current effort, outside-in: public API,
realistic callers, private internals, integration, and failure paths.
Use this complete sketch to resolve design questions together.

Load code-sketches and speak-in-code. Follow their guidance, but show
at most one alternative for a questionable fragment, rather than
competing whole solutions.

The code is the context. Describing desired code is one degree removed.
Show the solution itself, with minimal prose.

Infer the intended outcome from the conversation and codebase.
Make provisional choices so unresolved details do not stop the sketch.

Take time to inspect dependencies, run probes, and compile/type-check
and test the sketch with the project's tooling. Implement the hard parts
instead of leaving placeholders. Report what passed and what remains
unverified.

Present the complete sketch and its checks. Revise the code through
discussion until the design is agreed. Then record the whole resolved
sketch as the spec before actual implementation begins.
