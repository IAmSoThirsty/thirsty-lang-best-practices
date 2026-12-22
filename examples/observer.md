# Notify explicit observers in order

Pass an ordered list of callbacks into the dispatcher. This example transforms only the supplied data and returns results; it does not set up subscriptions, send messages, or share mutable listener state.

**Avoid:** Hiding notification side effects inside an unordered global list.

[Executable source](observer.thirsty)

## Verified behavior

- `observer-ordered`: exit 0, stdout `5 / 40`.
