# Validate domain boundaries before handling input

A typed input can still be out of range. Validate before calculating a result and test both the lower and upper bounds.

**Avoid:** Treating every Int as a valid order quantity.

[Executable source](validation.thirsty)

## Verified behavior

- `validation-bounds`: exit 0, stdout `invalid quantity / accepted / accepted / invalid quantity`.
