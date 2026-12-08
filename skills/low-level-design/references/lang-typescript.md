# TypeScript notes

These notes record only where TypeScript changes a design answer. Everything else in the workflow applies as written.

## Structure

- **Functions replace one-method objects.** A strategy or callback is a function type. A class earns its place when it holds state.
- **Discriminated unions replace State and often Visitor.** Each state carries only its own data, so illegal combinations cannot be built, and an exhaustive `switch` shows every transition in one place:

<!-- snippet: typescript/src/order.ts#state -->
```typescript
export type Order =
  | { status: "placed"; id: string }
  | { status: "paid"; id: string; paymentId: string }
  | { status: "shipped"; id: string; paymentId: string; tracking: string };

export function ship(order: Order, tracking: string): Order {
  switch (order.status) {
    case "paid":
      return { ...order, status: "shipped", tracking };
    case "placed":
    case "shipped":
      throw new Error(`cannot ship an order that is ${order.status}`);
  }
}
```

- **Structural typing.** Any object with the right shape satisfies an interface, so many adapters and explicit `implements` clauses are unnecessary.
- **Modules are singletons.** A module-level object is created once per process; pass it in rather than importing it everywhere when tests need to replace it.
- **Types vanish at run time.** Validate untrusted input at the boundary, and type it as `unknown` until it is checked. Avoid `any`.
- **Values.** Use `readonly` fields and `as const` for data that must not change.

## Money and time

- `number` is a binary float. Keep money in integer minor units, or use a decimal library the project already has.
- Store instants as UTC timestamps, and convert to a time zone only for display.

## Concurrency

- JavaScript runs one task at a time, but any `await` lets another task run. A check before an `await` and a write after it is a race. Keep the check and the write together, before the slow call, and undo on failure:

<!-- snippet: typescript/src/stock.ts#await -->
```typescript
async reserve(sku: string, quantity: number): Promise<void> {
  // Check and write with no await between them, so no other task runs in the gap.
  const left = this.levels.get(sku) ?? 0;
  if (left < quantity) throw new Error(`only ${left} of ${sku} left`);
  this.levels.set(sku, left - quantity);
  try {
    await this.audit.record(sku, quantity); // slow I/O after the state change
  } catch (err) {
    this.levels.set(sku, (this.levels.get(sku) ?? 0) + quantity); // undo on failure
    throw err;
  }
}
```

- When the check genuinely needs the slow call's result, serialize per key: chain each operation onto the previous promise for that key.
- Never leave a promise unhandled; an unawaited rejection is a lost error.

## Testing

- Use the project's runner, or `node:test` with `node:assert/strict`.
- For races, start the operations together with `Promise.all` or `Promise.allSettled`, then check the invariant.
