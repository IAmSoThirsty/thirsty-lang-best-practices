# Keep calculation separate from effects

Return a value from an effect-free typed function. Keep the output operation at the entrypoint so the logic can be reused without stdout authority.

**Avoid:** Printing from every helper; it couples logic to ambient authority.

[Executable source](pure-transform.thirsty)

## Verified behavior

- `pure-transform-known-value`: exit 0, stdout `750`.
- `pure-transform-denied-output`: exit 2, stdout `(empty)`.
