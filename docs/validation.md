# Software validation

Use the [test inventory](../test/README.md) for individual suites,
[development guide](development.md) for pinned tools and
[optional setup instructions](software-validation-setup.md) for SDK and
Linux sanitizer environments. For hardware work, first read the
[qualification requirements](hardware-validation.md) and
[runner guide](hil-runner.md).

## Local validation entry point

Run these commands from a source checkout.

```text
python tools/validate.py --checks all
python tools/validate.py --checks native,contracts,python --configs Debug
```

The first command requests all local software checks. The second runs
selected Debug checks only. The validator requires CMake and CTest 3.21+
for JUnit output, Python 3.10+, a C++17 compiler and a generator with a
matching build tool. Ordinary C++ consumers with tests off need CMake
3.16+ and the compiler toolchain.

| `--checks` selection | Coverage |
| --- | --- |
| `native` | Core, protocol, owner, port, diagnostics, CLI, console, fuzzing and recording backends |
| `contracts` | Public consumers, allocation checks, CLI parity and source boundaries |
| `doxygen` | Public API visibility, helper comments, links and negative fixtures |
| `python` | Version, runner, compiled CLI transcript, example configuration, validator and firmware guard tests |
| `package` | Archive safety, external consumer and compiler dependency checks |
| `arduino` | Basic and owner service on S2 and S3 with pioarduino 55.03.311 and Arduino 3.3.11 |
| `idf-s2`, `idf-s3` | Native CLI for the selected target with an audited ESP-IDF 5.5.5 or 6.1.0 installation |

Use comma-separated names or `all` by itself. Host checks default to Debug
and Release. Each registered CTest has one validation label and a finite
timeout. The validator compares the inventory with the executed JUnit cases
and rejects absent, disabled, duplicate or empty selections. The single
`hil_runner` registration includes fixture and recovery tests. The
`cli_transcript` registration receives the built host executable explicitly.
The separate header target compiles public signatures without running them.

### Framework checks

On Windows the validator packs once through `scripts/pio.cmd` and tests the
external consumer before linking firmware from the renamed extraction.
Use `--core-dir` or `PLATFORMIO_CORE_DIR` to select the installed package
store. Use `--idf-path` and `--idf-python` for a matching SDK and interpreter.
No second PlatformIO installation is needed. The validator checks artifacts,
linked symbols, compiler dependencies, archive identity and isolated native
configuration paths.

Missing SDK constraints default to INCOMPLETE. The explicit
`--accept-missing-idf-constraints` option records a waiver for the missing
cache and still checks the SDK's Python requirements. A local run uses the
chosen SDK. The remote matrix separately exercises both supported versions.

### Logs and exit status

Each invocation writes command logs, the selected inventory, JUnit files
and an atomically updated `report.json` beneath `build/validation/run-*/`
or a chosen `--out` directory. The default host child timeout is 900 s.
Inventory commands have 60 s. Firmware build commands have 1,800 s and
the aggregate firmware child has 7,200 s. A retained command log over
16 MiB fails the check. Individual CTest deadlines still apply.

| Exit | Meaning |
| --- | --- |
| 0 | All requested checks passed |
| 1 | Failure, including a timeout or excessive output |
| 2 | Invalid invocation or incomplete scope, including missing tools |
| 130 | Interrupted with available evidence retained |

The validator does not open serial ports, flash boards, publish packages
or start CI. A focused run establishes only the requested checks.

## Evidence boundaries

| Evidence | What it establishes |
| --- | --- |
| Host tests | Behavior with scripted transports, clocks, firmware peers and application backends |
| Compiled CLI transcript | The real shared CLI and core executed against simulated I²C callbacks |
| Package consumer | The checked archive supplies the files and headers used to build and run a separate C++ consumer |
| Firmware link | The extracted examples link with the specified target, framework and toolchain |
| [CI](https://github.com/janhavelka/TUSB32x/actions/workflows/ci.yml) | Completed jobs on the identified commit, with the [declared matrix](development.md#declared-ci-matrix) |
| Physical qualification | **NOT RUN**. Requires the exact part, board, supply, firmware, fixtures and measured traces |

## Regression evidence, 2026-12-29

[CI at `73673c2`](https://github.com/janhavelka/TUSB32x/actions/runs/52561408506)
passed all 14 jobs including sanitizers and extracted firmware for Arduino
and native IDF 5.5.5 and 6.1.0. The local recheck passed 76 CTests per
Windows configuration and linked four Arduino and two IDF 5.5.5 images.
A PlatformIO SPDX list download failed on the first attempt. The focused
package and firmware retry passed without changing the manifest or pins.
Earlier Debug runs at `b407b51` hit the 60 s transcript and 180 s runner
limits. Both registered suites subsequently passed under those same limits.

The original base recovery matrix reproduced eight incorrect outcomes in
16 cases at `f4b3655`. All 16 now pass. Twelve additional cases cover
publication and reconciliation after recovery mismatch. The fixture
regression injected only `CONFIG.raw45` into a simulated LAI orientation
session while the observed profile still reported enabled Rd/Rp.

| Injected byte | Verdict and exit | Mutation requests | Python modeled writes | Compiled CLI trace writes |
| --- | --- | ---: | ---: | ---: |
| `0` | PASS, 0 | 2 | 2 | 6 |
| `unknown` | BLOCKED, 2 | 0 | 0 | 0 |
| `4` | FAIL, 1 | 0 | 0 | 0 |

The conflicting byte previously passed. The runner also checks partial
evidence, local staging and restoration, session changes and final cleanup.
The [design decisions](design-decisions.md) explain the distinction between
historical profiles and current termination proof.

## Maintenance checks, 2026-12-29

The documentation review checked 509 local and source-repository links in
60 Markdown files, and all eight archived TI PDFs matched their original
sizes and hashes. The CLI guide matched the 55 commands and 33 record
schemas. Seven example records passed the parser. The documented dry runs
covered all nine suite families and returned exit 2 with hardware NOT RUN.

The package boundary suites passed 41 contract tests and 42 archive tests.
The new negative case modifies both manifests together and verifies that
a repository-only engineering contract still cannot enter a package.

The Windows cleanup run passed 76 distinct CTests in each of Debug and
Release, including 325 runner cases per configuration. After the last
register simplification, both builds passed all 67 native, contract,
Doxygen and package cases again, plus the compiled CLI transcript.
A separate Release build with tests off ran the simulated host example.
The CLI comparison produced identical output and callback counts for
31 requests. All 77 files in the local archive matched the source tree,
and the extracted C++ consumer passed. No physical hardware was used.
