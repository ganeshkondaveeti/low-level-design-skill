# Java notes

These notes record only where Java changes a design answer. Everything else in the workflow applies as written.

## Structure

- **Lambdas replace one-method objects.** A strategy, command or callback is usually a functional interface and a lambda. A class earns its place when it holds state or groups operations.
- **Closed sets.** A sealed interface with records, and a `switch` with pattern matching, often replaces both State and Visitor: the compiler reports a missed case. An enum can carry behavior per constant.
- **Builders earn their keep here,** because Java has no named or default arguments. Prefer the fluent form ending in `build()`, validate in `build()`, and return an immutable object. Never share a builder between builds.
- **Copying.** Avoid `Cloneable` and `clone()`; their contract is easy to break. Use a copy constructor or a static copy method.
- **Values.** Records give immutable values with `equals` and `hashCode`. Compare strings and other objects with `equals`, never `==`.
- **Generics.** Never use raw types. To get an array from a collection, call `toArray(new Shape[0])`, not a cast of `toArray()`.
- **Data access.** Use a `PreparedStatement` with parameters, never SQL built by concatenation.

## A single instance

Prefer passing one instance in. When a lazily created global is truly needed, the holder idiom is thread-safe without locks:

<!-- snippet: java/src/main/java/lld/Registry.java#holder -->
```java
public final class Registry {
    private Registry() {}

    private static final class Holder {
        static final Registry INSTANCE = new Registry();
    }

    public static Registry instance() {
        return Holder.INSTANCE; // the JVM initializes Holder once, on first use
    }
}
```

An enum with one constant also works. If double-checked locking is used at all, the field must be `volatile`:

<!-- snippet: java/src/main/java/lld/Settings.java#dcl -->
```java
private static volatile Settings instance; // without volatile, another thread may see a half-built object

public static Settings instance() {
    Settings local = instance;
    if (local == null) {
        synchronized (Settings.class) {
            local = instance;
            if (local == null) {
                instance = local = new Settings();
            }
        }
    }
    return local;
}
```

## Concurrency

- Use `java.util.concurrent` first. `ConcurrentHashMap.compute` and `merge` make a per-key check-then-act atomic:

<!-- snippet: java/src/main/java/lld/SeatHolds.java#hold -->
```java
public Hold hold(String seat, String customer) {
    Instant now = clock.instant();
    // compute() runs the check and the write atomically for this key
    return holds.compute(seat, (s, current) -> {
        if (current != null && current.expiresAt().isAfter(now)) {
            throw new SeatTakenException(s);
        }
        return new Hold(s, customer, now.plus(ttl));
    });
}
```

- Several values that change together need one lock, `synchronized` or a `ReentrantLock`. Never call out to unknown code while holding it.
- `final` fields of an immutable object are safely visible to other threads once it is constructed.
- A concurrent collection makes each call safe, not a sequence of calls.

## Testing

- JUnit 5, with `assertThrows` for error contracts and `@RepeatedTest` for concurrency tests.
- Start threads together with a `CountDownLatch`, run enough to contend, then check the invariant.
