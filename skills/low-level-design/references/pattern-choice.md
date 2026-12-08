# Choosing between patterns

Read this when two or more candidates remain. Decide by the force, never by the name.

## Lookalikes

| Pair | Ask | Choose |
|---|---|---|
| Strategy or State | Who switches the behavior? | The caller picks: Strategy. The object switches itself as events arrive: State |
| Strategy or Template Method | Does the whole algorithm vary, or one step? | The whole, by composition: Strategy. One step in a fixed skeleton: Template Method, or a function argument |
| Strategy or Bridge | How many dimensions vary? | One: Strategy. Two, independently: Bridge |
| Adapter, Facade, Decorator or Proxy | What happens to the interface? | Changed to what the client expects: Adapter. A new, simpler one over many parts: Facade. Kept, with behavior added: Decorator. Kept, with access controlled: Proxy |
| Facade or Mediator | Which way do calls flow? | One way, into a subsystem that does not know it: Facade. Peers talking through it: Mediator |
| Factory Method, Abstract Factory or Builder | What is created? | One product a variant decides: Factory Method. A matching family: Abstract Factory. One complex product in steps: Builder |
| Command or Memento, for undo | Is reversing the operation cheaper than restoring the state? | Yes: a command with an inverse. No, and the state is small: a memento |
| Chain of Responsibility or Decorator | May a link stop the request? | Yes: Chain. Every wrapper always passes on: Decorator |
| Observer or Mediator | Is there coordination logic? | Broadcast only: Observer. Rules about who reacts to whom: Mediator |
| Composite or Decorator | How many children? | Many, treated alike: Composite. One, wrapped: Decorator |
| Flyweight or Object Pool | Shared, or lent out? | Shared immutable state: Flyweight. One user at a time: Object Pool |
| Visitor or pattern matching | Can the language match over a closed set of types? | Yes: match. No, and operations keep growing: Visitor |

## Combinations that occur

- **Creational patterns build on each other.** An abstract factory is often a set of factory methods, or holds prototypes it copies. A factory method is a template method whose varying step creates something. A builder may copy prototype parts, often assembles a composite, and acts as a strategy for whatever drives it: swap the builder, and the same steps yield a different result.
- **Undo** is Command plus history. Keep the executed commands in a list with an index to the current position. Executing appends at the index and drops anything after it; undo applies the current command's inverse and steps back; redo steps forward and executes again. When an operation has no cheap inverse, the command saves a memento before it runs and restores it on undo.
- **Composite with Visitor or Iterator** keeps traversal apart from the operations on a tree.
- **Decorator around a Strategy** adds cross-cutting behavior to whichever algorithm runs.

## Behavioral patterns by purpose

Grouping by the job narrows the choice quickly.

| Purpose | Patterns |
|---|---|
| Hand a task to whichever object should do it | Chain of Responsibility, Command |
| Hand over an algorithm, or one step of it | Strategy, Template Method, Visitor, Interpreter |
| Manage state over time | State, Memento |
| Manage communication between objects | Observer, Mediator |
| Traverse a structure | Iterator |

Null Object fits none of these; it removes repeated checks for absence. The original catalog has eleven behavioral patterns, and Null Object is a later addition. Template Method and Interpreter rely on inheritance, Template Method by design; the rest compose objects.
