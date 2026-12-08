# Refactor mode

Restructure without changing behavior. Tests are the proof, so they come before the first structural change.

## Steps

1. **Goal.** State the target shape and the behavior that must not change.
2. **Baseline.** Run the existing tests on the unchanged code. Record failures that were already there; do not fix them.
3. **Characterization tests.** Cover the behavior your steps will touch, including odd behavior: pin what the code does today, and report anything that looks wrong separately. These tests must pass on the unchanged code before any structural change.
4. **Plan small steps,** each one named, behavior-preserving move: extract a function, move a method to its data, replace a type switch with a table, introduce a parameter. Put the safest first. Write the list before you start.
5. **One step at a time.** Apply one move, run the tests, and continue only when they pass. If they fail, undo the step rather than fixing forward. Never replace a function wholesale in one edit, even when you can see the final shape: reach it through the moves, each tested. A step log with a single structural step means the refactor was a rewrite.
6. **Keep behavior and structure apart.** A bug you find is reported, not fixed, unless the user asks; a fix is a separate step with its own test.
7. **Keep public signatures.** Where one must change, keep the old one as a thin wrapper and say so.

## If tests cannot run

Stop after the plan. Write the steps, the tests you would add, and why they could not run. Do not restructure code you cannot verify.

## Report

A step log: each step, the files it touched, and the test result after it. End with the characterization tests added and anything found but deliberately left alone.
