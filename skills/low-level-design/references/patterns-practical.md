# Practical patterns

Patterns that everyday application code needs and the classic catalog lacks. Each still needs a ledger row.

### Repository
- **Forces:** domain code loads and saves aggregates without knowing the storage, and tests need a fast in-memory version.
- **Skip it when:** one store and a few queries exist, and the data layer already serves; a repository that only forwards calls is a pass-through.
- **Failure modes:** one generic repository for every type; leaking query details to callers; one per table instead of one per aggregate.

### Dependency injection
- **Forces:** a class needs collaborators chosen elsewhere: the real one in production, a fake for a slow or nondeterministic dependency in tests.
- **Skip it when:** the collaborator is fast and deterministic; construct it directly.
- **Failure modes:** injecting everything, since each one-implementation interface needs a ledger row; service locators that hide dependencies. Pass dependencies through constructors and wire them in one place at startup. A container is optional.

### Unit of Work
- **Forces:** one business operation changes several records that must commit or roll back together.
- **Skip it when:** each operation touches one record, or the framework's transaction already scopes it.
- **Failure modes:** a unit held open across user think time; nested units with unclear commit rules.

### Transactional outbox
- **Forces:** a state change and a message to another system must both happen or neither, with no distributed transaction.
- **Skip it when:** a lost or repeated message is acceptable.
- **Failure modes:** consumers that are not idempotent, because delivery is at least once. Write the message to an outbox table in the same transaction, and let a relay publish it.

### Idempotency key
- **Forces:** a client may retry a request whose effect must happen once, such as a payment.
- **Skip it when:** the operation is naturally idempotent, such as setting a value.
- **Failure modes:** recording the key apart from the effect, so a crash between them repeats it; keys that never expire. Store the key and the outcome atomically with the effect, and return the stored outcome on retry.
