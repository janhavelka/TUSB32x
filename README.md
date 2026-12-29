# TUSB32x

TUSB32x is a C++17 driver for Texas Instruments USB Type-C configuration-channel
controllers. It reads attachment, orientation and current indications, applies
device settings, and handles interrupts through a cooperative polling API.
The application provides I²C callbacks, time, scheduling and USB power policy.
The driver does not measure load current or negotiate USB Power Delivery.

[Run the simulated example](examples/host/basic/README.md) ·
[Integrate the driver](docs/owner-operations.md) ·
[Browse the documentation](docs/README.md)

## Supported devices

| Configured part | Seven-bit addresses | Implemented scope |
| --- | --- | --- |
| TUSB320LAI / TUSB320HAI | `0x47` or `0x67` | Extended controls, port observations, profile changes, reset and IRQ service. LAI is the primary example target. |
| TUSB320LI / TUSB320HI | `0x47` or `0x67` | Extended controls. TI discourages LI/HI for new DFP or DRP applications. |
| TUSB320 / TUSB320I | `0x60` or `0x61` | Original controls and explicit dead-battery recovery. Refreshing attached-current detection requires an explicit reset. |
| TUSB322I | `0x47` or `0x67` | Partial support. Read identity, port and profile, request supported DFP/UFP changes, or reset. No advertisement writes, `0x09` writes, IRQ acknowledgement or service, or direct apply back to DRP. |

Choose the exact device and seven-bit address. No bus scan or shared ID can
establish the fitted variant. GPIO-only TUSB321 devices are outside this API.
Check the [variant matrix](docs/variant-matrix.md) for enable polarity, revision
and register differences, and the [board requirements](docs/hardware-validation.md)
for supply, VBUS_DET, VCONN and interrupt wiring.

## Build and use

Add the source directory to a CMake 3.16+ project with a C++17 compiler.
Tests default to OFF.

```cmake
add_subdirectory(path/to/TUSB32x)
target_link_libraries(app PRIVATE TUSB32x)
```

Target `TUSB32x` supplies the public include directory and C++17 requirement.
Building the core needs no Python, Git, Doxygen, PlatformIO or framework headers.
The [package guide](docs/development.md#archive-and-clean-consumers) covers archive
consumption. There is no install/export/`find_package()` interface.

This complete function uses application callbacks and a monotonic millisecond
clock. `binding` must select the exact target and provide terminal callbacks whose
aggregate bound includes bus locking, all phases and SDK cleanup. The callbacks
and their borrowed context stay alive through `end()`. `serviceOthers` performs
bounded unrelated owner work without re-entering this driver. The local 128-turn
limit is example policy. A real owner normally returns to its event loop each turn.

```cpp
#include <TUSB32x/TUSB32x.h>
#include <cstdint>

bool observeOnce(const TUSB32x::DriverConfig& binding,
                 std::uint64_t (*nowMs)(), void (*serviceOthers)()) {
  if (nowMs == nullptr || serviceOthers == nullptr) return false;
  namespace t = TUSB32x;
  t::TUSB32x driver;
  bool passed = false;
  if (driver.bind(binding).ok()) {
    t::OperationToken token{};
    const auto start = nowMs();
    auto status = driver.startInitialize({start, start + 1000}, token);
    if (status.inProgress()) {  // IN_PROGRESS means accepted work.
      for (unsigned turn = 0; turn < 128 && status.inProgress(); ++turn) {
        serviceOthers();
        status = driver.poll(token, nowMs(), 1);  // At most one callback.
      }
      if (driver.progress().state == t::OperationState::ACTIVE)
        status = driver.cancel(token);
      t::OperationResult result{};
      const auto delivery = driver.takeResult(token, result);
      const auto observed = driver.configurationSnapshot();  // No I2C.
      passed = status.ok() && delivery.ok() && result.status.ok() &&
               result.hardwareEffect == t::HardwareEffect::NONE &&
               observed.hasObservedProfile;
    }
  }
  const auto ended = driver.end();  // Local unbind; no hardware reset.
  return passed && ended.ok();
}
```

Initialization reads identity and settings without applying defaults, resetting,
acknowledging interrupts or establishing dead-battery recovery history.
`takeResult` reports delivery. Inspect `result.status` and `result.hardwareEffect`
separately. Only `poll` advances managed I²C work. Serialize access to the
instance and have interrupts signal the owner.

The contract suite executes this code block with simulated transport and time.
The [standalone C++ example](examples/host/basic/README.md) also demonstrates
profile changes, observation and reconciliation after an external reset.
See [integration](docs/integration.md) for shared-bus scheduling and lifetimes.

## Examples, console and runners

- [Arduino](docs/arduino-examples.md): shared CLI and two-device owner applications
  for the pinned S2/S3 configuration, with explicit board/timing readiness.
- [Native ESP-IDF](examples/esp_idf/basic/README.md): S2/S3 application,
  audited SDK 5.5.5/6.1.0, bounded UART console and application-owned resources.
- [CLI reference](docs/CLI.md): the authoritative 55-row grammar, aliases, staging,
  operation/result ownership, diagnostics and machine records.
- [Python runner](docs/hil-runner.md): finite readonly/soak and seven explicitly
  selected fixture suites, strict identities/deadlines and streamed artifacts.
  Dry-run performs no hardware I/O and exits 2 with hardware NOT RUN.
- [Hardware validation](docs/hardware-validation.md): exact wiring, fixture,
  supply/attachment prerequisites, conditional cleanup and qualification limits.

CLI staging, desired settings, observed registers and verified settings are
separate. Raw access cannot bypass required device procedures. Host tests and
firmware builds do not qualify physical serial, I2C, CC, INT or supply timing.

## Build and test from source

Use Python 3.10+ for tests. The [validation guide](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md)
lists additional tools for the documentation, package and firmware checks.

```text
python scripts/generate_version.py check
cmake -S . -B build/native -DTUSB32X_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build/native --config Debug
ctest --test-dir build/native -C Debug --output-on-failure
```

For all local software checks, run `python tools/validate.py --checks all`.
On Windows use the managed PlatformIO Core through `scripts/pio.cmd`.
The [development guide](docs/development.md) lists SDK pins and package rules.
[CI results](https://github.com/janhavelka/TUSB32x/actions/workflows/ci.yml)
apply to the specific commit tested. Physical board and timing qualification
remain **NOT RUN**.

## Project

See the [changelog](CHANGELOG.md) for unreleased changes and
[contributing guide](https://github.com/janhavelka/TUSB32x/blob/main/CONTRIBUTING.md)
for maintenance instructions. The development version is defined in
[library.json](library.json). Project code is [MIT licensed](LICENSE) by
THYMOS Solution s.r.o. and maintained by Jan Havelka. Vendor references
retain their original terms and stay outside distribution packages.
