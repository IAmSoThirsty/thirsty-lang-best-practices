# Test boundary cases in the language

Use native assertions before emitting a named result. The named report has a grant distinct from raw stdout; the policy does not widen that grant.

**Avoid:** Printing a passing label before the assertions finish.

[Executable source](testing-contracts.thirsty)

## Verified behavior

- `testing-contracts-assertions`: exit 0, stdout `✓ checked`.
