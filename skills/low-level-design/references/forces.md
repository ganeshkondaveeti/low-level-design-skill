# Forces

Start from a symptom you can point to in the requirements or the code, never from a pattern. Doing nothing is always the first option. Move right only when the question in the second column has an answer that demands it, and record that answer as ledger evidence.

## Symptom lookup

| Symptom you can point to | Ask first | Simplest response | Earned structure |
|---|---|---|---|
| The same branch on a kind appears in several places | Will the kinds grow, from a named source? | One branch in one place | Polymorphism or a map of kind to function; Visitor if kinds are fixed and operations grow |
| Behavior depends on a status, and transitions keep growing | Does each state have real behavior of its own? | An enum and a transition table | State |
| One algorithm varies, and callers choose | Is a second implementation real or named? | A parameter or a function passed in | Strategy |
| Steps run in a fixed order, and one step varies | Are functions first-class here? | Pass the varying step in | Template Method |
| A dependency is slow or nondeterministic: clock, network, randomness, files | Must tests control it? | Pass the value in, such as the time | An injected interface |
| A constructor takes many optional arguments | Are there named or default arguments? | Defaults, or one options record | Builder |
| Code must choose which kind of object to create | Is the choice made in more than one place? | A function returning the right object | Simple factory; Factory Method if a variant decides; Abstract Factory for matching families; Prototype for copies of configured instances |
| Exactly one instance must exist | Is it required, or only shared? | Create one and pass it in | Singleton, rarely |
| Expensive objects are created constantly | Is the cost measured, and reuse safe? | Create on demand | Object Pool, bounded and hidden |
| Very many similar small objects strain memory | Is the memory problem measured? | Share immutable values | Flyweight |
| Callers must know a subsystem's call order | Is there more than one caller? | One plain function | Facade |
| Two interfaces do not fit together | Is the foreign side stable and outside your control? | Convert at the call site | Adapter, one per foreign system |
| Two dimensions vary independently | Do both vary now? | Compose one into the other | Bridge |
| Behavior is needed around calls: logging, retries, caching, access checks | Do combinations differ by caller? | Do it in the one calling place | Decorator; Proxy when it controls access or loads lazily |
| Several handlers might handle a request, in a varying order | Is the order configured, not fixed? | Ordered checks in one function | Chain of Responsibility |
| Many parts react when one thing changes | Do listeners change at run time? | Direct calls | Observer, with a stated order and error rule |
| Many peers coordinate in tangled ways | Do the rules change more than the peers? | One coordinating function | Mediator |
| Requests must be queued, undone, logged or replayed | Is undo or replay a requirement? | Call the operation directly | Command; Memento when undo restores saved state |
| A part-and-whole tree is treated uniformly | Do callers need one interface for both? | Two types, and code that knows which | Composite |
| A small rule language is evaluated often | Is the grammar small and stable? | A table of rules | Interpreter |
| Clients traverse a custom structure | Does built-in iteration fit? | A generator or the iteration protocol | Iterator |
| Callers repeat "if missing, do nothing" | Is absence an error the caller must see? | An optional type or a default | Null Object |

## Reading a symptom correctly

- **One occurrence is not a pattern.** The same switch in three places is a symptom; in one place it is a switch.
- **A future you cannot source is not a force.** It counts only if a requirement, the user, the repository's history or the problem's known hard parts say so.
- **The language may already answer it.** A function value, a sum type, a named argument or a generator often absorbs the force with no new type.
- **Local convention can decide the form.** Follow the repository's existing solution, and cite it as the source.

Responses compose, and each piece needs its own ledger row. When nothing fits, write the force in plain words and choose the smallest response that resolves it. A pattern with no force is decoration.
