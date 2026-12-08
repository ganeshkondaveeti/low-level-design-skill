# Behavioral pattern cards

Cards help you decide; they do not define. If a card's forces do not hold, the simpler response wins.

### Chain of Responsibility
- **Forces:** several handlers may handle a request, their set and order vary, and the sender should not know which acts.
- **Skip it when:** the order is fixed and short; a list of checks in one function will do.
- **Failure modes:** a request falling off the end unhandled; a handler that must pass on explicitly to the next handler, not to an abstract parent method. Sending to every handler is a different design.
- **Lookalikes:** Decorator (always delegates); a pipeline (every stage runs); Observer.
- **Language notes:** a list of functions tried in order.

### Command
- **Forces:** requests must be queued, logged, retried or undone apart from when they run.
- **Skip it when:** a callback suffices and nothing is stored or undone.
- **Failure modes:** undo with no way to invert; commands holding references that change before they run.
- **Lookalikes:** Strategy (how, not what or when); Memento (stores state, not operations). A producer-consumer queue may carry commands, but it is a concurrency structure, not this pattern.
- **Language notes:** a record plus a function; keep queued commands serializable.

### Interpreter
- **Forces:** a small, stable language of rules or expressions is evaluated often, and its grammar maps to a tree.
- **Skip it when:** the language is large or changing; use a parser, or a table of rules.
- **Failure modes:** unvalidated untrusted input; deep recursion; a class tree growing into a compiler.
- **Lookalikes:** Composite (the shape); Visitor (operations over the tree).
- **Language notes:** sum types with pattern matching keep it compact.

### Iterator
- **Forces:** clients traverse a collection without knowing its structure.
- **Skip it when:** built-in iteration or generators cover it, which is almost always.
- **Failure modes:** changing a collection during traversal; an internal iterator, where the collection drives, chosen when the client must stop early or interleave. An external iterator is driven by the client.
- **Lookalikes:** Visitor; generators and streams.
- **Language notes:** implement the language's iteration protocol.

### Mediator
- **Forces:** many peers interact in tangled ways, and the coordination rules change more than the peers.
- **Skip it when:** there are two or three peers, or interaction is one-way.
- **Failure modes:** the mediator becoming a god object; peers bypassing it.
- **Lookalikes:** Facade (one-way and structural); Observer (broadcast with no central rules).
- **Language notes:** usually one coordinating class or function.

### Memento
- **Forces:** state must be saved and restored for undo or rollback without exposing internals.
- **Skip it when:** the state is an immutable value; keep the old value.
- **Failure modes:** snapshot memory cost; snapshots sharing mutable parts; restores that break linked invariants.
- **Lookalikes:** Command undo (inverse operations); Prototype (copies to create).
- **Language notes:** immutable records make snapshots nearly free.

### Null Object
- **Forces:** callers repeat "if missing, do nothing" checks for an optional collaborator.
- **Skip it when:** absence is an error the caller must handle, or an optional type makes it explicit.
- **Failure modes:** hiding a real failure; a do-nothing object that surprises.
- **Lookalikes:** default arguments; optional types.
- **Language notes:** a no-op function is often enough.

### Observer
- **Forces:** one change must notify an open set of dependents the source should not know.
- **Skip it when:** there is one known dependent; call it.
- **Failure modes:** relying on notification order; a slow observer blocking the source; observers keeping the source alive; notifying while holding a lock.
- **Lookalikes:** Mediator; publish-subscribe across processes, which needs delivery guarantees.
- **Language notes:** callbacks or events; copy the listener list before notifying.

### State
- **Forces:** several operations change with status, and transitions keep growing.
- **Skip it when:** states are few; use an enum and a transition table.
- **Failure modes:** transitions scattered across state classes, so no one sees the whole machine.
- **Lookalikes:** Strategy (the client chooses; a state object switches itself); a transition table.
- **Language notes:** enums or discriminated unions with a table often beat a class per state.

### Strategy
- **Forces:** one algorithm varies independently of its callers and can be swapped between calls while the caller's interaction stays the same.
- **Skip it when:** one implementation exists, or only a parameter differs.
- **Failure modes:** an interface shaped by one implementation's needs.
- **Lookalikes:** State (switches itself); Template Method (inheritance fixes the skeleton); Bridge (two dimensions).
- **Language notes:** usually a function passed in.

### Template Method
- **Forces:** steps run in a fixed order, and only some vary.
- **Skip it when:** functions are first-class; pass the varying step in.
- **Failure modes:** deep hierarchies; subclasses overriding the skeleton. It is inheritance-based, which composition avoids.
- **Lookalikes:** Strategy (composition); Factory Method (a creating step).
- **Language notes:** a function argument where inheritance is absent.

### Visitor
- **Forces:** a stable set of element types needs a growing set of operations kept out of the elements.
- **Skip it when:** element types change often, or the language matches over closed types.
- **Failure modes:** each new element type edits every visitor; reflective dispatch must look up the visitor's method for the element's run-time type, or every call reaches the default.
- **Lookalikes:** Iterator; Interpreter; pattern matching.
- **Language notes:** double dispatch through an accept method, or a match over a sum type.
