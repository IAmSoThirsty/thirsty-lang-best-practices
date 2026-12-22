# Thirsty-Lang Best Practices

An executable handbook for 0.9.25. Each entry pairs a design recommendation with a tested program and a known result.

## Handbook

- [Keep calculation separate from effects](examples/pure-transform.md)
- [Create shared state once, then pass it explicitly](examples/single-instance.md)
- [Use a factory for independent records](examples/factory.md)
- [Notify explicit observers in order](examples/observer.md)
- [Validate domain boundaries before handling input](examples/validation.md)
- [Recover from ordinary errors without swallowing denial](examples/recovery.md)
- [Test boundary cases in the language](examples/testing-contracts.md)
- [Measure consumed work before claiming faster execution](examples/bounded-work.md)

## Run the examples

In a Python 3.11+ virtual environment, install the published Thirsty-Lang testing framework at its pinned rebuild:

```sh
python -m pip install 'tl-test-runner @ git+https://github.com/IAmSoThirsty/thirsty-lang-testing-framework.git@092b8f2f1033590c6213bebae2791c1344c3c4e2'
tl-test examples --jobs 4 --format json
```

All examples run locally. The framework installs the pinned 0.9.25 runtime. To compare reference builds, pass a verified executable with `--runtime`. In the examples, an effect-free function may still change a mutable guest record explicitly passed into it; the declared effect bound addresses governed effects, not immutability.

## Verification

The receipts record observed behavior under both the published wheel and tagged source on Linux. They do not establish Windows or Node results, wall-clock performance gains, or security guarantees for a larger application.

## License

Code and documentation in this repository are licensed under the [MIT License](LICENSE).
