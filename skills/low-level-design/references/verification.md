# Verification

Tests prove the design behaves as specified today. The change simulation proves it can absorb tomorrow. The self-review catches the two opposite failures, too little structure and too much. All three are needed.

## Test design

- **Invariants first.** For each invariant in the model, write a test that tries to break it and checks that it holds.
- **Lifecycles.** Test every legal transition, and at least one rejected transition from each state, checking that a rejected move leaves state unchanged.
- **Failure rows.** One test per error in the contract. For idempotency, send the same request twice and check that the effect happens once.
- **Races.** Every race from the shared-state table gets a concurrency test that starts many callers together and then checks the invariant.
- **Substitutability.** When several implementations share an interface, write the contract tests once and run them against each implementation.
- **Boundaries.** Test at limits: an empty input, exactly at a limit, one past it, and an expiry at its exact instant.

**Test doubles.** Use the real object whenever it is fast and deterministic. A fake or stub is justified for a clock, randomness, the network or the file system. A test double for anything else does not justify an interface in the ledger: it is a sign the test should use the real thing.

Test behavior through public entry points rather than private details, so that the tests survive restructuring.

## Change simulation, in practice

Choose the change before looking for it in the design: write it as the user would ask for it, with its source. Then trace the work honestly.

1. List each existing function, method and table that would be edited, and what the edit is.
2. List the new code: functions, types, files.
3. Note each public signature that breaks, and each existing test that must be edited.
4. Judge it by how much existing code the change rewrites:

| Verdict | Meaning |
|---|---|
| Absorbed | New code, plus at most one wiring edit to existing code |
| Contained | The existing edits stay inside the one place that holds the rule being changed |
| Poor | Several existing functions are edited, a function's logic is rewritten, a public signature breaks, or the same edit repeats |

Module count does not matter: a change that rewrites three methods of a one-file design is Poor.

An honest simulation picks the sourced change the design handles worst. If every change lands neatly on a ledger row or a rule table, you are confirming the design, not testing it. At Full tier, the second change should come from outside the ledger: a different requirement, or a hard part of the problem that the design did not plan for.

Simulate changes of behavior. A move to a database or several processes belongs in the hardening stage's process-boundary note; simulating it pushes in-memory designs toward layers they do not need yet.

**Never leave a trace in the user's tree.** Trace on paper by default. To apply a change, use a copy in the system's temporary directory and delete it before you reply; a forgotten copy inside the project can break its tests.

A Poor result calls for restructuring now, not for building the change. Look first for a rule written into a flow, or a responsibility in the wrong place. Moving it into its own function or table usually fixes the blast without new types. Add an abstraction only if it earns its own ledger row.

## Self-review lists

| Under-design | Over-design |
|---|---|
| One class that knows and does everything | An abstraction with no ledger row |
| The same branch on type in several places | A class or method that only forwards calls |
| Data in one place, the rules about it somewhere else | A layer that adds a name and no decision |
| A type that can hold an illegal state | A factory that only ever makes one product |
| Subclasses that differ only in a constant | A pattern named in the design with no force behind it |
| Hidden global state reached from many places | Configuration options nobody asked for |

Check both columns every time, and record what you checked even when you find nothing. Neither column is the default fix for the other: removing a needless layer is as valid a revision as adding a missing boundary.

## Reporting what ran

Report each command and its result. Report what you could not run, and why. A test you wrote but did not run is "written, not run". A flaky test is reported as flaky. Never summarize unrun work as passing.
