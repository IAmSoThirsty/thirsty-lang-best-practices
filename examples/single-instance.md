# Create shared state once, then pass it explicitly

Create one per-run inventory record and pass it to consumers. Both see the same record. A second run starts fresh; this pattern does not create a cross-process singleton.

**Avoid:** Using a hidden persistent global to share a scratch counter between runs.

[Executable source](single-instance.thirsty)

## Verified behavior

- `single-instance-shares-instance`: exit 0, stdout `7 / 5 / 5`.
