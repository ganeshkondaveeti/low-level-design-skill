# Creational pattern cards

Cards help you decide; they do not define. If a card's forces do not hold, the simpler response wins.

### Singleton
- **Forces:** exactly one instance is required for correctness, such as one device handle, and distant callers need it.
- **Skip it when:** one instance merely suffices: create it at startup and pass it in.
- **Failure modes:** hidden coupling; tests sharing state; unsafe lazy creation under threads; one instance per loader or process, not per system.
- **Lookalikes:** a module-level object; dependency injection with one binding. Both are usually better.
- **Language notes:** lazy creation needs the language's safe idiom, never a hand-written double check without the memory guarantee.

### Simple factory
- **Forces:** callers should not choose the concrete type, and the choice from a key lives in one place.
- **Skip it when:** there is one product, or the caller knows the type.
- **Failure modes:** a growing if-chain every new type edits; keys compared by identity instead of value.
- **Lookalikes:** Factory Method (a variant decides); a registry where types register themselves.
- **Language notes:** a map from key to constructor replaces the switch.

### Factory Method
- **Forces:** a fixed workflow creates an object whose type a variant decides.
- **Skip it when:** a constructor argument or a passed-in function does it.
- **Failure modes:** an if-chain inside the factory method, which defeats it; parallel hierarchies growing together.
- **Lookalikes:** Template Method (this is one, for a creation step); Abstract Factory (a family, not one product).
- **Language notes:** pass a constructor or function instead of subclassing.

### Abstract Factory
- **Forces:** related products must be created as a matching family, and families are swapped whole.
- **Skip it when:** one family exists, or products need not match.
- **Failure modes:** a new product kind edits every factory. The concrete factory creates the products; products never create themselves.
- **Lookalikes:** Factory Method (one product); Builder (one complex product); Prototype (copies).
- **Language notes:** often a record of functions or a module per family.

### Builder
- **Forces:** construction has many steps or optional parts, must be validated before the object exists, or one process yields different representations.
- **Skip it when:** named and default arguments, or an options object, cover it.
- **Failure modes:** a builder shared between builds, since it holds per-build state (never a singleton); a mutable result; validation outside `build()`.
- **Lookalikes:** the fluent builder (chained setters ending in `build()`, the common form today) versus a director driving the steps; Abstract Factory.
- **Language notes:** Java favors the fluent form; Python and TypeScript rarely need either.

### Prototype
- **Forces:** new objects are best made by copying configured instances, and kinds are added at run time.
- **Skip it when:** a constructor or factory function is simple.
- **Failure modes:** shallow copies sharing mutable parts; copies that miss new fields; built-in clone mechanisms with surprising contracts.
- **Lookalikes:** Abstract Factory; Memento (copies state to restore, not to create).
- **Language notes:** prefer explicit copy constructors or copy functions.

### Object Pool
- **Forces:** creation is expensive, reuse is safe, and the number in use must be bounded.
- **Skip it when:** creation is cheap, or the library already pools.
- **Failure modes:** pooled objects carry state between users and must be reset on return; leaks when callers forget to return; no bound; waiting with no timeout.
- **Lookalikes:** Flyweight (shared and immutable, never lent); a cache (keeps results).
- **Language notes:** keep one pool per resource, created where the application is wired, and hand out a wrapper whose close returns the real object, so callers never see the pool.
