# Python notes

These notes record only where Python changes a design answer. Everything else in the workflow applies as written.

## Structure

- **Functions replace one-method objects.** A strategy, a callback or a policy is usually a plain function, or a callable passed in. Reach for a class when the policy holds state or has several related operations.
- **Modules are namespaces and singletons.** A module already gives one shared instance per process. A class whose only job is to enforce a single instance is rarely needed; create one object at module level and pass it where it is used. Remember that a module-level object under a threaded server is shared mutable state.
- **Structural typing.** A `typing.Protocol` describes what a caller needs without forcing implementations to inherit from anything. Prefer it to an abstract base class when implementations are independent. Use an ABC when shared behavior or registration matters. Either one still needs a ledger row.
- **Data types.** Use `dataclass` for records, with `frozen=True` for values that must not change, and `slots=True` where many instances exist. Use `enum.Enum` for closed sets such as statuses. A transition table can be a dictionary keyed by state and event.
- **Named and default arguments** remove most needs for builders and telescoping constructors.
- **Errors.** Define a small hierarchy of domain exceptions under one base, and raise them at the boundary where a rule is broken. Do not return error codes alongside values.

## Money and time

- Use `decimal.Decimal` built from strings, or integer minor units, never `float`. Quantize with an explicit rounding mode at defined points.
- Use timezone-aware `datetime` values. Use `time.monotonic()` for measuring durations and windows, and keep wall-clock time for timestamps people read. Pass the clock in as a callable so that tests can control it.

## Concurrency

- The global interpreter lock serializes bytecode, not your operations. A check followed by a write can be interrupted between the two, so compound operations still need a `threading.Lock`. A lock is not reentrant; use `RLock` only when re-entry is genuinely required.
- Use `with lock:` blocks, so that the lock is released on every exit path. Keep them short, and never call user callbacks or I/O while holding one.
- A check-then-act under one lock, in full:

<!-- snippet: python/lld_examples/holds.py#hold -->
```python
def hold(self, seat: str, customer: str) -> Hold:
    with self._lock:  # read, decide and write as one step
        now = self._clock()
        current = self._holds.get(seat)
        if current is not None and current.expires_at > now:
            raise SeatTaken(seat)
        new = Hold(seat, customer, now + self._ttl)
        self._holds[seat] = new
        return new
```

- Even a single statement such as an increment of a shared attribute is a read-modify-write and is not safe without a lock.
- `queue.Queue` is thread-safe, and with a `maxsize` it gives bounded confinement: one worker owns the state and others submit requests.
- In `asyncio`, a race can occur across any `await`. Use `asyncio.Lock` there, and never a `threading.Lock` held across an await.
- Free-threaded builds of Python remove the interpreter lock entirely, which makes unprotected compound operations fail even more often. Design as if no interpreter lock exists.

## Testing

- `pytest` with plain `assert` statements and fixtures is the default. Parametrize contract tests to run against each implementation.
- For concurrency tests, start threads together with `threading.Barrier`, run enough of them to contend, and repeat the test several times. Check the invariant after all threads join.
- Use the standard library first, including `unittest.mock` where a double is justified. Do not add a test dependency the project lacks without asking.
- Run tests with the project's own command and configuration, such as its pytest settings, rather than a new invocation of your own.
