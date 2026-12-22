# Recover from ordinary errors without swallowing denial

Use a narrow recoverable handler for a domain error. A denied I/O operation has a different outcome: it stops the program without running this handler.

**Avoid:** Treating a policy denial as an ordinary exception or turning it into success.

[Executable source](recovery.thirsty)

## Verified behavior

- `recovery-domain-error`: exit 0, stdout `cannot accept input / ready`.
- `recovery-output-denied`: exit 2, stdout `(empty)`.
