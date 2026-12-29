# Documentation

Start with the [project overview and compiling example](../README.md), then read
the owner guide for application flow. These guides describe implemented behavior
and its limits. TUSB322I support is partial. Physical board and
timing qualification remain NOT RUN.

## API and ownership

| Guide | Use it for |
| --- | --- |
| [Architecture](architecture.md) | Core, adapter, application, CLI and runner responsibilities |
| [API and Status contracts](api-contracts.md) | Exact methods, error meanings, output preservation and passive values |
| [Owner operations](owner-operations.md) | Bind, accepted admission, bounded poll, exact result take, timing, effects, cancellation and shutdown |
| [Transport](transport.md) | Terminal borrowed callbacks, aggregate timeout, framing, access and identity |
| [Diagnostics and health](diagnostics.md) | Raw access, all-source versus managed counters, retained evidence and passive health |
| [Integration](integration.md) | Ordinary C++ and FieldCore-style ownership, shared-bus fairness and lifetimes without product dependencies |

## Device interpretation and electrical limits

| Guide | Use it for |
| --- | --- |
| [Variant matrix](variant-matrix.md) | Configured generations, seven-bit addresses, revision evidence, enable polarity and capability gates |
| [Register map](register-map.md) | Exact TI register meanings, read/write access and persistent/IRQ/reset masks |
| [Register vectors](register-vectors.md) | Independent byte examples and reserved/unknown encodings |
| [Device behavior](device-behavior.md) | Profile changes, reset/recovery waits, port applicability and bounded interrupt service |
| [Feature coverage](feature-coverage.md) | Feature-to-API/CLI/source/test mapping, exact TI evidence and unresolved restrictions |
| [Hardware validation](hardware-validation.md) | Supply/straps/VBUS_DET/INT, fixture prerequisites and physical NOT RUN criteria |

## Applications, commands and tests

| Guide | Use it for |
| --- | --- |
| [Examples index](../examples/README.md) | Runnable simulated host consumer and Arduino/native-IDF applications |
| [Arduino examples](arduino-examples.md) | CLI and two-device owner setup, board readiness, USB isolation and shutdown |
| [Arduino transport](arduino-transport.md) | Qualified Wire configuration, SDK blocking/cleanup and borrowed callback limits |
| [Native IDF transport](idf-transport.md) | Synchronous handles, shared serialization and audited SDK configuration |
| [Native CLI application](../examples/esp_idf/basic/README.md) | SDK 5.5.5/6.1.0 S2/S3 builds with separate absolute build/SDKCONFIG paths |
| [CLI reference](CLI.md) | One authoritative command/alias grammar, staging, machine records and output-loss rules |
| [HIL runner](hil-runner.md) | Readonly/soak and seven explicit fixture plans, identities, deadlines, artifacts, verdicts and conditional cleanup |
| [Development and packages](development.md) | Stable version truth, sync/check/bump/set, supported tools and clean archive consumption |

## Source checkout

The following guides live in the repository. Their checks, references and
engineering notes are excluded from the library archive.

- **Build and verify** with the [test inventory](https://github.com/janhavelka/TUSB32x/blob/main/test/README.md),
  [validation commands and results](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md)
  and [optional SDK and sanitizer setup](https://github.com/janhavelka/TUSB32x/blob/main/docs/software-validation-setup.md).
- **Review coverage** in [protocol conformance](https://github.com/janhavelka/TUSB32x/blob/main/docs/protocol-conformance.md),
  [owner portability](https://github.com/janhavelka/TUSB32x/blob/main/docs/owner-portability.md)
  and [fuzz testing and fault injection](https://github.com/janhavelka/TUSB32x/blob/main/docs/fuzz-testing.md).
- **Prepare hardware** with the [board design checklist](https://github.com/janhavelka/TUSB32x/blob/main/docs/board-design-checklist.md),
  [bring-up plan](https://github.com/janhavelka/TUSB32x/blob/main/docs/bring-up-plan.md)
  and [open TI questions](https://github.com/janhavelka/TUSB32x/blob/main/docs/ti-clarification.md).
- **Maintain the library** using the [contribution guide](https://github.com/janhavelka/TUSB32x/blob/main/CONTRIBUTING.md),
  [engineering contracts](https://github.com/janhavelka/TUSB32x/blob/main/docs/contracts/README.md),
  [design decisions](https://github.com/janhavelka/TUSB32x/blob/main/docs/design-decisions.md)
  and [technical sources](https://github.com/janhavelka/TUSB32x/blob/main/docs/reference/README.md).
