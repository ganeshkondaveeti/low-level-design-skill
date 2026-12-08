# Interview mode

Working code beats a complete design that does not run. Plan against the time limit, or against checkpoints when there is no clock.

| Checkpoint | Share of time | Deliver |
|---|---|---|
| 1. Clarify | 10% | Up to 3 questions, then stated assumptions |
| 2. Model | 15% | Entities, states and the one or two key flows |
| 3. Working core | 50% | The main path end to end, run once |
| 4. Tests | 15% | The core invariant, one illegal transition, one edge case |
| 5. Extension | 10% | One change simulation, as a short trace |

At each checkpoint, summarize in two or three lines and say what comes next, so the user can redirect.

- Say the trade-off behind each decision as you make it; that is what an interviewer listens for.
- Keep patterns out until a force appears; name the simpler option you chose instead.
- If time runs out, stop at working code and list what you cut.
