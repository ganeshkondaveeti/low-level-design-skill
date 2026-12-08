# Failure semantics

Every operation that crosses a boundary, moves money, depends on time, or accepts outside input can fail in ways the happy path never shows. Decide those behaviors on purpose and write them down, one row per operation.

## The six questions

1. **Error contract.** Which failures can the caller see, as named error types or results, and which are internal? Callers should be able to tell "you asked for something invalid" from "try again later". Give each distinction a caller acts on its own type, and no more: errors that callers handle the same way share one type, with a reason or kind field, rather than a class each.
2. **Retry.** Which failures are safe to retry, by whom, how many times, and with what backoff? Retrying a non-idempotent operation repeats its effect.
3. **Idempotency.** Can the same request arrive twice, from a client retry, a redelivered message or a double click? If so, give it a key and record the outcome under that key, so that a repeat returns the first result instead of acting again. The store of seen keys is shared state, and two concurrent repeats must not both pass the "seen?" check.
4. **Partial failure.** If a multi-step operation stops halfway, what state remains? Name each intermediate state, and make sure it is either valid on its own or detectable and repairable.
5. **Cleanup.** What releases resources, reverses earlier steps, or compensates when a later step fails? Compensation runs in reverse order and must itself tolerate failure.
6. **Ordering.** When external effects happen, such as a charge, a message or a write, does the local state change before or after? Choose the order whose failure is easier to repair, and state it.

## Recurring hazards

**Money and other conserved quantities.** Use exact decimal or integer minor units, never binary floating point. When an amount divides unevenly, state the rule for the remainder, such as assigning leftover cents in a fixed, deterministic order, and add a test that the parts always sum to the whole. Rounding happens at defined points, once, not at every step.

**Time.** Store instants in one zone and convert only for display. Make the clock an input, so that expiry and windows are testable. Decide whether durations follow wall-clock time, which can jump, or a monotonic clock, which cannot, and use the right one for each purpose. State what happens exactly at a boundary: whether a hold that expires at 10:00 is still valid at 10:00.

**Deterministic tie-breaks.** Whenever ranking, matching or selection can tie, define the order explicitly, such as by time then by identifier. Unordered collections and unstable sorts produce results that differ between runs and between tests.

**Bounded growth.** Every queue, cache, history and per-key map needs a bound or an eviction rule, and a stated behavior when the bound is reached: reject, drop the oldest, or block. Unbounded structures fail slowly and in production.

**Untrusted input.** Validate at the boundary where data enters, and pass only validated values inward. Bound sizes, lengths and nesting depth, and state the error for input that exceeds them. Never let input select code to run or files to read without an allow-list.

## Writing the error contract

Prefer a small set of domain errors that name the business reason, such as "already taken", "not found" or "limit reached", over generic failures. Map lower-level errors into these at the boundary, and keep the original as the cause. A rejected request should leave state exactly as it was. Write a test for each error the contract names.
