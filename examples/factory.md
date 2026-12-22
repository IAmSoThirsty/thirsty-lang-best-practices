# Use a factory for independent records

Choose defaults once in a constructor function, but create a separate record for each caller. Changing one record does not change the other.

**Avoid:** Reusing the same mutable prototype for every object.

[Executable source](factory.thirsty)

## Verified behavior

- `factory-independent`: exit 0, stdout `ready / new`.
