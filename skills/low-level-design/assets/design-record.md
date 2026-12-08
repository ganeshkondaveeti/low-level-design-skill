# Design: <name>
Mode | Tier | Scope | Language

## Scope and exclusions
What is designed, and what is deliberately left out. For an HLD request, the in-process slice chosen and the parts excluded.

## Assumptions (costly ones flagged)
Each default applied in place of an answer. Mark with **costly** any that would be expensive to reverse once code exists.

## Model
Entities and value objects: what each owns, the invariants it protects, and where each behavior lives.

## Lifecycle and flows
For each stateful entity, its states, legal transitions and rejected transitions, as a `stateDiagram-v2` at Full tier. The key runtime flows, step by step, including the failure branch.

## Decisions and rejected alternatives
Each significant decision, the option not taken, and why.

## Abstraction ledger
| Abstraction | Evidence type | Evidence | Source | Removal cost |
|---|---|---|---|---|

An empty ledger is a valid result: write "None", and say why no abstraction was needed.

## Concurrency
| State | Invariant | Race | Strategy | Reason | Test |
|---|---|---|---|---|---|

State whether guarantees are per process, and what would carry them across instances.

## Failure semantics
| Operation | Error contract | Retry? | Idempotency | Partial failure | Cleanup |
|---|---|---|---|---|---|

## Test plan
Tests for invariants, illegal transitions, failure rows and races, and substitutability tests for interchangeable implementations.

## Change simulation
For each simulated change: the change and its source; the existing functions, methods and tables edited, the new code, broken public signatures, and edited existing tests; the verdict (Absorbed, Contained or Poor, judged by edits to existing code); and any revision made.

## Self-review
What was checked for under-design and for over-design, what was found, and what was changed.

## Verification (what ran, what did not)
Each command run and its result. Each check not run, and why.

## Implementation plan
Extend mode only: ordered steps, each small enough to test on its own. Omit this heading in other modes.
