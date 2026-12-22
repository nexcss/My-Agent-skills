---
name: implement
description: "Implement a piece of work based on a spec or set of tickets."
disable-model-invocation: true
---

# Implement

Implement a piece of work based on a spec, set of tickets, or user prompt.

If the user passes a ticket reference, fetch it from the issue tracker and state its title before starting. If the reference is ambiguous, ask.

## Spec-Driven Implementation (Sub-Mode)

When implementing a formal spec (derived from `/to-spec` or `/to-tickets`), switch to spec-driven mode:
1. Ensure all tickets associated with the spec are tracked.
2. Implement the work on a single **integration branch**.
3. Resolve every ticket systematically the way the issue tracker closes work.

Call the Skill tool with "tdd" where possible, at pre-agreed seams.

Run typechecking regularly, single test files regularly, and the full test suite once at the end.

Once done, call the Skill tool with "code-review" to review the work.

Commit your work to the current branch.
