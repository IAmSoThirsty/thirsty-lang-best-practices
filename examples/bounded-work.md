# Measure consumed work before claiming faster execution

The producer increments a counter when it supplies a value. Asking for three values from a hundred-value producer produces exactly three. The receipt measures pulls; it is not a wall-clock benchmark.

**Avoid:** Claiming a speedup from a small timing sample, or needlessly materializing unused rows.

[Executable source](bounded-work.thirsty)

## Verified behavior

- `bounded-work-three-of-hundred`: exit 0, stdout `6 / 3`.
