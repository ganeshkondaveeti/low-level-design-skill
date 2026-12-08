# Kinds of problem

Most design prompts are one of these kinds, or a blend of two. Recognizing the kind gives you its hard parts. Use them as a checklist when you write requirements, and as a source of likely change only when a hard part applies to what was asked.

| # | Kind | Recognize it by | Hard parts to check |
|---|---|---|---|
| 1 | Resource allocation and reservation | Seats, rooms, parking, slots, rentals, lockers | Two claims on one unit at once; holds that expire, and a confirmation racing the expiry; fit rules such as size or adjacency; cancellation returning capacity |
| 2 | Lifecycle and workflow | Orders, tickets, applications, machines with modes | Illegal transitions; who may trigger each one; history of who changed what and when; events arriving twice or out of order |
| 3 | Matching and ranking | Ride matching, order books, bidding, recommendations | Deterministic results and tie-breaks; fairness; the cost of matching as volume grows; a match accepted twice |
| 4 | Ledger and money | Shared expenses, wallets, billing, payments | Exact decimal amounts and a rule for the leftover cent; totals that must always balance; a retried payment taking effect once; currency |
| 5 | Messaging and delivery | Queues, notifications, webhooks, subscriptions | Retries and duplicates; ordering; slow consumers and back-pressure; what happens to messages nobody can deliver |
| 6 | Bounded resources and policies | Caches, rate limiters, pools, quotas | Swapping the eviction or limiting policy; constant-time operations; the bound under concurrent callers; clock behavior at window edges |
| 7 | Rules and pricing | Coupons, discounts, filters, rule engines | Precedence when rules conflict; how rules combine; explaining which rule applied; adding a rule without editing others |
| 8 | Parsing and interpretation | Expression evaluators, file formats, query languages | Malformed and hostile input; error positions and messages; depth and size limits |
| 9 | Editors and undo | Text editors, drawing tools, collaborative documents | Undo and redo that stay correct across mixed operations; the memory cost of history; concurrent edits |
| 10 | Games and simulations | Board games, card games, turn-based play | Rules that grow; board invariants after every move; turn order; determinism for replay and tests |
| 11 | Scheduling and time | Calendars, job schedulers, reminders | Time zones and daylight-saving shifts; overlaps; recurring events; a job running twice or not at all |
| 12 | Hierarchies and catalogs | File systems, inventories, org charts, threaded comments | Treating items and groups alike; moving subtrees; search; cycles |
| 13 | Cross-cutting libraries | Loggers, test frameworks, chart libraries | The public API and its stability; extension points users actually need; configuration; zero cost when unused |

## Undo, in detail

Undo is the hard part most often designed wrong. Keep a history of operations and an index to the current position. Running a new operation discards anything after the index. Each operation either knows its inverse, or saves the state it is about to change. Test undo and redo across mixed operation types, not one type at a time.

## Out of scope: systems across machines

Prompts naming a distributed system, such as a message broker, a database engine, a coordination service or a large consumer platform, are mostly high-level design. Do not design the whole system. Name one in-process slice that can be built and tested, such as a log segment with an offset index, a write-ahead log, or a consistent-hashing ring. List what the slice excludes, such as replication, consensus and networking, and say that those are outside this workflow.

Three ways an honest slice goes wrong:

- **Building everything anyway.** Several small in-process stand-ins for the whole system (a hash ring, shard classes, a fake replica set) are still the whole system. Build the slice; leave the rest as named exclusions.
- **Promising what an excluded part would provide.** "The global limit holds once a consistent shared store is plugged in" is a promise about code that does not exist. Say what the slice guarantees on its own, and state what the excluded part would have to provide as a requirement on it, not as a guarantee.
- **Claiming the request's targets.** Throughput, latency, scale and durability after power loss are properties of the full system under real load and real faults. A run on one machine, or a simulated crash, does not meet them. Report what was measured, and say the target was not tested. This holds even for an embedded engine that does run in one process.
