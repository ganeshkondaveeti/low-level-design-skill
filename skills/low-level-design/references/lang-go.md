# Go notes

These notes record only where Go changes a design answer. Everything else in the workflow applies as written.

## Structure

- **No inheritance.** Template Method becomes a function that takes the varying step as an argument:

<!-- snippet: go/export/export.go#template -->
```go
// Export fixes the order of steps and takes the varying step as a function,
// where a class hierarchy would use Template Method.
func Export(rows []Row, format func(Row) string) string {
	var b strings.Builder
	b.WriteString("begin\n")
	for _, r := range rows {
		b.WriteString(format(r))
		b.WriteString("\n")
	}
	b.WriteString("end\n")
	return b.String()
}
```

- **Embedding is not inheritance.** An embedded type's methods are promoted, but there is no overriding and no virtual dispatch back into the outer type.
- **Interfaces belong to the consumer.** Declare a small interface where it is used, listing only what is used. Implementations satisfy it without naming it, so producers return concrete types:

<!-- snippet: go/export/export.go#consumer -->
```go
// Sink is declared here, by the code that uses it, and lists only what it uses.
// Any type with a matching Write method satisfies it without naming it.
type Sink interface {
	Write(p []byte) (int, error)
}

// Publish sends an export to any sink: a file, a buffer or a network stream.
func Publish(s Sink, rows []Row, format func(Row) string) error {
	_, err := s.Write([]byte(Export(rows, format)))
	return err
}
```

- **Errors are values.** Return them; wrap with `%w`, and test with `errors.Is` and `errors.As`. Sentinel errors such as `ErrNotFound` form the error contract.
- **Constructors** are plain `New` functions. Make the zero value useful where possible.
- **Functions replace one-method objects,** as in other languages: a strategy is a `func` value.

## Money and time

- Keep money as `int64` minor units. Use `time.Time`, and pass a `func() time.Time` or a clock value in so tests control it.

## Concurrency

- Maps are not safe for concurrent use. Guard shared state with a `sync.Mutex`, and keep the lock next to the data it guards:

<!-- snippet: go/holds/holds.go#hold -->
```go
// Hold claims a seat. The check and the write happen under one lock.
func (h *Holds) Hold(seat, customer string) (Hold, error) {
	h.mu.Lock()
	defer h.mu.Unlock()
	now := h.now()
	if cur, ok := h.holds[seat]; ok && cur.ExpiresAt.After(now) {
		return Hold{}, ErrSeatTaken
	}
	hold := Hold{Seat: seat, Customer: customer, ExpiresAt: now.Add(h.ttl)}
	h.holds[seat] = hold
	return hold, nil
}
```

- Use channels to hand ownership from one goroutine to another, and a mutex to protect state that stays put. A goroutine that owns state and serves requests over a channel is confinement.
- Never copy a value that contains a mutex; `go vet` reports it.
- Pass a `context.Context` to anything that blocks, so it can be cancelled.

## Testing

- Table-driven tests with `t.Run`.
- Run every test with `go test -race`, and repeat concurrency tests with `-count`. The race detector reports unsynchronized access only on paths the test actually runs.
