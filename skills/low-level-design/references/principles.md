# Principles as review lenses

Principles are questions to ask of a design, not goals to maximize. They disagree, so a deciding rule is needed, and it is the ledger: a principle that pushes toward more abstraction wins only when the abstraction has evidence, meaning a second implementation that exists now, or a specific named change with a source. Without that evidence, the principles that push toward less structure win.

## The lenses

**Single responsibility.** Ask whether a unit has more than one reason to change, in terms of the actors or requirements that would change it. Split along those lines only when the reasons are real and different. Over-splitting a cohesive unit fails this lens too.

Separation does not remove dependency. Two classes split for different responsibilities often still call each other, and that link is fine as long as it is explicit and runs one way. The goal is that a change for one reason does not ripple into the other.

**Open-closed.** Ask whether a likely change, with a source, would force edits to tested code that should stay stable. If so, a seam at that point lets the change arrive as new code. If no such change is sourced, the seam is speculative, and editing the code later is cheaper than carrying an unused extension point now.

**Substitutability.** A subtype must keep every promise its parent makes: the same accepted inputs or more, the same guarantees or stronger, the same invariants. The classic failure is a subtype that narrows a mutator. A square that is a rectangle breaks callers that set width and height independently. Instead of a cleverer override, make the two types siblings under a shared parent that promises only what both can keep, such as reading the area, and give each type its own way to change its size. Test substitutability directly: run the parent's contract tests against every implementation.

**Interface segregation.** Ask whether any client depends on methods it never calls. If one interface serves clients with different needs, split it by client. A single implementation with a single client needs no interface at all.

**Dependency inversion.** When high-level policy calls low-level detail directly, a change in the detail ripples upward. Inverting the dependency means the policy owns an interface stated in its own terms, and the detail implements it. The arrow that once ran from policy to detail now runs from detail to the abstraction. It pays when the detail is volatile, slow or nondeterministic, and that reason is the ledger evidence.

**Don't repeat yourself.** Remove duplicated knowledge, meaning a rule or fact stated twice, not duplicated text. Code that looks alike but changes for different reasons is not duplication.

**Keep it simple; you aren't going to need it.** Prefer the design a newcomer can follow in one reading, built for the requirements in hand and the changes with a source. Everything else waits until it is needed.

## Settling a conflict

1. Name the two principles and the specific code they disagree about.
2. Look for ledger evidence for the abstraction one of them wants.
3. With evidence, add the abstraction and record the row. Without it, choose the simpler design, and note the seam you would add if the change arrives.
4. Record the decision under rejected alternatives.

## Applying the lenses in a review

Use each lens to find a concrete failure: a change that would ripple, a caller that a subtype would break, a client forced to depend on what it does not use. A lens with no failure scenario produces a style note at most, never a finding.
