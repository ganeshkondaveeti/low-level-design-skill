# Structural pattern cards

Cards help you decide; they do not define. If a card's forces do not hold, the simpler response wins.

### Adapter
- **Forces:** code you cannot change has the right behavior behind the wrong interface.
- **Skip it when:** you own both sides, or structural typing already fits.
- **Failure modes:** an adapter growing logic of its own. Keep the roles straight: the client calls the target interface, and the adapter implements it by delegating to the adaptee.
- **Lookalikes:** Facade (a new, simpler interface over many parts); Decorator (same interface, more behavior); Proxy (same interface, controlled access).
- **Language notes:** often one function or a small wrapper.

### Bridge
- **Forces:** two dimensions vary independently, such as what an operation does and which platform does it, and subclassing both would multiply classes.
- **Skip it when:** only one dimension varies; that is Strategy or plain composition.
- **Failure modes:** a second dimension designed for but never arriving; a platform interface that leaks one platform.
- **Lookalikes:** Strategy (one varying algorithm); Adapter (repairs a mismatch later; Bridge is chosen up front).
- **Language notes:** the platform side is usually an injected interface or function.

### Composite
- **Forces:** clients treat single items and groups alike, in a tree.
- **Skip it when:** the structure is flat, or clients must tell leaves from groups anyway.
- **Failure modes:** the uniformity trade-off. Child operations on the shared type force leaves to implement methods that mean nothing to them; child operations only on groups force clients to check types. Choose deliberately. Also cycles and unbounded depth.
- **Lookalikes:** Decorator (one child, added behavior); Interpreter (a tree of grammar rules).
- **Language notes:** a union of leaf and group is often clearer than a class hierarchy.

### Decorator
- **Forces:** responsibilities are added to individual objects, in combinations, without changing their class or callers.
- **Skip it when:** one fixed combination exists; write it directly or wrap a function.
- **Failure modes:** stacks whose order matters but is not visible; broken identity checks. Two kinds behave differently: one wraps calls with behavior (logging, retry) and keeps the interface; the other adds state, which tempts callers to reach for fields the interface lacks.
- **Lookalikes:** Proxy (controls access); Adapter (changes the interface); Chain of Responsibility (may stop the request).
- **Language notes:** higher-order functions and language decorators cover most cases.

### Facade
- **Forces:** clients would otherwise need to know a subsystem's parts and their order.
- **Skip it when:** there is one client; a plain function is enough.
- **Failure modes:** a facade that becomes a god object; hiding operations some clients need, so keep the subsystem reachable.
- **Lookalikes:** Mediator (peers talk through it both ways; a facade is one-way and the subsystem does not know it); Adapter.
- **Language notes:** often a module with a few functions.

### Flyweight
- **Forces:** very many small objects share most of their state, and memory is measured to matter.
- **Skip it when:** counts are small or no memory problem is measured.
- **Failure modes:** shared state that is mutable; lazy creation of shared instances that is not thread-safe (create eagerly or under a lock); per-use state passed inconsistently.
- **Lookalikes:** Object Pool (exclusive loans); interning; caches.
- **Language notes:** immutable values and interning often give this for free.

### Proxy
- **Forces:** access needs control behind the same interface: lazy loading, permission checks, remote calls, caching.
- **Skip it when:** the control is one line at one call site.
- **Failure modes:** a virtual proxy that reloads on every call instead of keeping what it loaded; clients creating or checking access to the real object themselves, when the proxy should create it on demand and do the checks; a remote proxy hiding latency and failure from callers who must handle them.
- **Lookalikes:** Decorator (stackable behavior); Adapter (different interface); Facade.
- **Language notes:** prefer an explicit wrapper to dynamic proxies when few methods matter.
