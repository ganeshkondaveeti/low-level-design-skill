# Concurrency

Correctness under concurrency comes from naming each invariant and protecting it as a unit. Most real defects are check-then-act sequences: code reads some state, decides, and writes, while another caller changes the state in between.

## Finding shared state

List every piece of state that more than one caller can reach at the same time. Include state the framework makes shared without saying so: module-level variables under a threaded server, singleton services, class attributes, caches, and registries. For each one, write the invariant in a single sentence, such as "a unit is assigned to at most one holder" or "the counts never exceed the limit". If you cannot write the invariant, you do not yet understand what needs protecting.

Then find the compound operations that read and write it. Typical shapes:

- check availability, then reserve;
- read a count, compare it to a limit, then increment;
- look up whether a key was seen, then process and record it;
- read the current status, then move it to the next one.

Every step of the sequence that the invariant depends on must happen inside the same protected region.

## Choosing a strategy

Consider these in order, and stop at the first that fits, because earlier options remove the problem while later ones manage it.

1. **Immutability.** If state can be replaced whole, build a new value and publish it in one step. Readers then never see a half-made state. The cost is copying.
2. **Confinement.** If one owner can process all requests for a piece of state in sequence, such as a single worker per key, no lock is needed inside. The cost is a queue, which must be bounded.
3. **Atomics.** If one variable carries the whole invariant, an atomic compare-and-set or increment is enough. This fails as soon as two variables must change together.
4. **Locking.** If several values change together, guard them with one lock for the whole compound operation. Keep the region short; never call external services, callbacks, or user code while holding it; and when more than one lock is needed, always take them in one fixed order. Lock per independent unit, such as per account or per key shard, when contention matters, and say why the units are independent.
5. **Optimistic control.** If conflicts are rare and the operation can be retried safely, read a version, compute, and write only if the version is unchanged. Bound the retries, and make sure retrying cannot repeat a side effect.

Record the choice, its reason, and why the earlier options did not fit.

## Runtime notes

- An interpreter lock that serializes bytecode does not make a compound operation atomic. Threads can switch between any two steps.
- In async code, every await is a point where another task can run. A check before an await and an act after it is a race even on one thread.
- Lazy initialization of shared objects is a check-then-act, and needs the same care.

## The process boundary

Everything above protects one process. If several instances of the service may run, an in-process lock guarantees nothing across them. Unless one instance is certain, state that guarantees are per process, flag the assumption as costly, and name the mechanism at the storage boundary that would carry the invariant: a unique constraint, a conditional write, a compare-and-set on a version column, or a transaction at the right isolation level. Designing cluster-wide coordination is outside this skill.

## Testing for races

A concurrency test starts many callers at the same moment, using a barrier or latch, against the same piece of state, then checks the invariant: exactly one winner, a total that is conserved, a count within its limit, a history with no illegal step. Run it many times, because a race may appear on one run in many. A single failure is a real failure, and a test that sometimes fails is reported as flaky, never as passing. A passing test shows only that no known scenario failed. It does not prove the absence of races, so state results that way.
