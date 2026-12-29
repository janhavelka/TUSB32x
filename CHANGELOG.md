# Changelog

This project follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/)
and [Semantic Versioning](https://semver.org/spec/v2.0.0.html).
[library.json](library.json) contains the development version.

## [Unreleased]

### Added

- Portable C++17 driver for six TUSB320 variants and a [documented subset of
  TUSB322I](docs/variant-matrix.md). The application supplies the bus and clock.
- Cooperative initialization, profile reads and verified changes, read-only
  reconciliation, port observations, IRQ handling, reset and explicit
  dead-battery recovery on the original parts. One instance owns one operation
  and retains its result until delivery.
- Bounded register diagnostics, transfer counters and passive health reporting.
- [Simulated C++ example](examples/host/basic/README.md), Arduino Wire and native
  ESP-IDF examples for ESP32-S2/S3, and a [shared CLI](docs/CLI.md).
- [Python runner](docs/hil-runner.md) with read-only and soak checks plus seven
  fixture suites. Reports separate the operation outcome, cleanup and uncertainty.
- Repeatable host fault injection, sanitizer coverage, Doxygen checks, version
  synchronization and package validation. Firmware checks link examples from
  the same extracted package tested by an external C++ consumer.

### Changed

- Replaced completed implementation instructions and obsolete audit inventories
  with [current guides](docs/README.md), engineering contracts and a focused
  [validation record](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md).
- Clarified device selection, hardware limits and SDK prerequisites. Repository
  links in packaged guides now follow the maintained branch.

### Removed

- Removed redundant register checks and masking, duplicate CLI step state,
  unused runner arguments and redundant test bookkeeping. Public driver
  interfaces and CLI records are unchanged.

### Fixed

- A matching register `0x45` read preserves the latest TUSB320/I termination
  evidence after recovery. A contradiction revokes it immediately. Neither
  observation clears an unsuccessful recovery.
- Fixture plans reject contradictory register, profile or termination evidence
  during setup, staging, verification, reconnect and cleanup. An unrelated
  missing field cannot conceal a conflict.
- Failed writes retain backend details and possible hardware effects through
  cancellation, timeout and shutdown. Silicon waits use a fresh time sample
  after the callback without extending the operation deadline.
- Profile writes and IRQ acknowledgement preserve observed controls. Unchanged
  gated TUSB322I settings allow independent supported changes. Port coherence
  checks invalidate dependent fields when readings disagree.
- Malformed commands, lost records, changed firmware identity and late results
  cannot produce successful evidence. Output backpressure preserves undelivered
  results. A planned power cycle invalidates base-part recovery readiness.
- Arduino rejects commands after suspected USB receive loss. Both embedded
  adapters report callback kinds for the read-only and soak checks.
- Package checks reject unsafe archive paths and verify which headers were
  compiled. Validation rejects late child completion and hidden public APIs.
