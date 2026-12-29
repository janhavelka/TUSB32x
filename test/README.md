# Native core, local CLI, console, transcript and version checks

`python tools/validate.py --checks all` is the source-checkout entry point for
local release checks. It owns the Debug/Release CTest runs and extracted firmware
links; focused `--checks native,contracts,python` selects only those groups.
The [validation guide](../docs/validation.md#local-validation-entry-point) lists
tools, exits and evidence paths. All 76 Windows registrations (75 elsewhere)
have finite timeouts and exactly one validation owner. Compile-only header
fixtures remain build evidence. HIL is never selected by this command.

The [seeded fuzz tests](../docs/fuzz-testing.md) inject malformed input, transfer
failures, output stalls and damaged serial/archive data. They run in the normal
native and Python groups, without hardware or added dependencies. A printed seed
and case number let a maintainer repeat a failure.

Prompts 5-8 provide real value/Status, validator and version checks, syntax-only planned
methods/owner examples, compile-time specification arithmetic and a library build.
Prompt 9 adds private terminal transport and exact identity/revision checks.
Prompt 10 adds public supplied-byte decoding, private encoding/comparison and
safe composition tests. Prompt 11 adds the delivered owner facade and read-only
initialization, lifecycle, result ownership and fresh-time behavior. Prompt 12 adds
read-only profile observation/reconciliation and its conservative reset-settling
wait. Prompt 13 adds explicit profile application/verification, literal role
sequences, ambiguous-write effects and independent sub-ms timing fixtures;
software owner-time tests do not prove physical hardware timing.
Prompt 14 adds explicit reset and original TUSB320/TUSB320I recovery, literal
command/procedure scripts, retained sequence history and physical-clock wait checks.
The [recovery cases](test_reset_recovery.cpp) also cross both base variants
with the historical, final recovery and diagnostic 45 bytes. The 16 combinations
check both public termination views. A separate interrupted managed read checks
that a contradictory bit revokes port usability before result publication.
Twelve complete managed observations check that publishing a profile preserves
a matching DISABLED state without clearing an unresolved recovery.
Prompt 15 adds complete port acquisitions, applicability, coherence and historical
freshness through the same public owner engine.
Prompt 16 adds explicit ACK and finite interrupt service, sampled latch evidence,
safe actual-control preservation and retained pre-ACK port observations.
Prompt 17 adds `tusb32x_diagnostics`: bounded raw access, safe-image/sequence
rejection, pre-callback invalidation, all-source/managed accounting, retained
effects and pure health projection. Debug and Release checks stay active.

Prompt 19 adds fixed-capacity external owner scheduling and an isolated linked
public consumer with allocation/failure sentinels. See the
[owner portability matrix](../docs/owner-portability.md) for named cases and limits.

Run from the repository root using CMake 3.16 or newer and a C++17 compiler:

```text
cmake -S . -B build/native -DTUSB32X_BUILD_TESTS=ON
cmake --build build/native --config Debug
ctest --test-dir build/native -C Debug --output-on-failure
```

Prompt 20 also registers `tusb32x_cli`, `tusb32x_console` and `cli_transcript`.
The last runs one persistent `tusb32x_cli_host` process through Python; the fixture
executable has no build-only passing CTest. To run the implemented local subset:

```text
ctest --test-dir build/native -C Debug -R "tusb32x_cli|tusb32x_console|cli_transcript" --output-on-failure
```

All 55 canonical rows, aliases and help topics run through
the real shared example sources. Tests cover zero callback deltas, whole-command
rejection, staged/core separation, cross-family target edits, retained effects,
poison/CRLF/backspace, cumulative input 64/one command, queue 8192/record 512/drain 256,
whole-record loss and fairness, maximum-width formatter paths, unsafe injected
messages, request exhaustion and typed schema/closure negatives. The Python rows
are compared with executed C++ HELP records. See the [implemented CLI](../docs/CLI.md).

Prompt 21 extends these same registrations. `cli/test_cli_operations.cpp` invokes
every managed route and inspects literal callback bytes and fixture registers:
admission/desired adoption, manual/automatic zero/one/255 budgets, immutable and
clipped deadlines, late success, invalid owner clocks, reset/recovery waits, IRQ
ACK versus staged/applied values, W1C-preserving apply, ambiguous writes, failed
readback and cancellation. Core-only result retention, stale tokens, repeated
query, one take, conservative output reservation and lost announcements use runtime
behavior. Request 24 may complete after request 25 and a changed marker. The
existing C++ suite additionally exercises maximum-width result formatting and
continued owner progress after request exhaustion. The persistent transcript uses
the actual shared C++ fixture and separate transport/readback fault sessions.

Prompt 22 completes diagnostics in `cli/test_cli_diagnostics.cpp`: exact raw
callback bounds/status normalization and signed detail, reserved/variant decode,
safe-write effects and exclusion, all-source versus managed counters/health,
idle-only clear and saturation rejection, input availability, invalidation/forget
gates, profile mismatch/time evidence and color/verbosity parity. A failed raw
write under full output retains uncertainty and never retries. Console checks
keep full diagnostic records atomic through zero/short writes and loss recovery.

The same `cli_transcript` registration now covers diagnostics and input/raw fault
sessions. `cli_contract` and `cli_contract_negative` execute the sole checker with
`$<TARGET_FILE:tusb32x_cli_host>` and finite 60-second timeouts. Its help comparison
is reused by the transcript; a broken alias or required record field must fail.
At prompt 22 there were 14 Windows registrations, 13 elsewhere; the current
inventory is stated at the top of this guide. No build-only passing fixture
or second transcript registration is added.

```text
ctest --test-dir build/native -C Debug -R "tusb32x_cli|tusb32x_console|cli_transcript|cli_contract" --output-on-failure
python tools/check_cli_contract.py --host build/native/test/Debug/tusb32x_cli_host.exe
python tools/check_cli_contract.py --host build/native/test/Debug/tusb32x_cli_host.exe --self-test-negative
```

Set `-DCMAKE_BUILD_TYPE=Debug` at configure time for a single-configuration
generator (for example Ninja). Repeat in `build/release` with Release selected
at configure/build/test time. Tests default OFF. Strict GNU/Clang/MSVC warnings
are private; suite checks stay active with NDEBUG, and test targets also undefine
NDEBUG in Release. Tests ON require Python 3.10+ and CTest must run these suites:

- `tusb32x_portable_consumer`: copies public headers, the built library and two
  consumer translation units into a fresh tree; builds/runs without repository or
  framework dependencies. Checks all current public methods, allocation traps and
  deliberate failure exits. See [consumer instructions](consumer/portable/README.md).
- `tusb32x_compile_contracts`: executed passive/Status checks across multiple TUs,
  plus the exact README quick start extracted by CMake. Simulated callbacks
  exercise successful initialization, failed transport/identity, deadline expiry
  and bus-silent input rejection in Debug and Release.
- `tusb32x_validators`: variant/address/callback/timeout checks, exhaustive valid
  profile combinations, invalid enum bytes, input preservation and zero counting
  callbacks; unavailable valid fields return UNSUPPORTED_FEATURE.
- `tusb32x_protocol`: fixed scripted exact address/kind/bytes/length/timeout and
  extra-call expectations; variant/register/range gates, pointer every read,
  scratch publication, legal/illegal callback status/detail, write acceptance,
  saturating all/managed accounting, independent instances and TI-derived
  identity/revision cases. Independent codec tables cover every byte and variant,
  all small typed domains, reserved/absent validity, complete error-output
  preservation, settings comparison and actual-versus-staged write composition.
  Literal frames verify ACK/settings/reset at the transport boundary. Mode and
  recovery checks prove composition prerequisites, not executed/timed procedures.
  The public decoder is also linked by the standalone consumer without private includes.
- `tusb32x_operations`: lifecycle/profile/reset/recovery owner methods are compiled,
  linked and called.
  Exact read-only initialization scripts cover all seven variants, 5/6-callback
  ceilings and absence of writes. Each callback boundary exercises backend
  failures, cancellation, end, invalidation, owner expiry and failed
  reinitialization. Tests cover atomic binding, copied inputs, token precedence,
  unchanged outputs, retained results, exact take, association changes including
  null contexts/both callbacks, independent instances on one serialized fake bus,
  separate configuration/termination/reset facts and transport-statistics clearing.
  A complete clear-register reinitialization after observed reset, end and same-target
  bind must retain pending reset evidence on all seven variants.
  Budgets 0/1/larger, fresh pending completion, late success versus original backend
  failure, timestamp validity, rollover, backward/half-range rejection and clipped
  callback timeouts are executed. A bounded private token-arithmetic fixture
  reaches exhaustion without a public seed API or an exhaustion loop.
  `test_profile_observation.cpp` extends the same executable with exact P/F plans
  for all seven variants: scalar 08/09/0A and applicable 45, plus identity/revision
  only for reconciliation. P uses 3/4 callbacks and 3/4 received bytes; F uses
  5/6 callbacks and 12/13 received bytes. Both permit at most one callback per
  poll, including with larger budgets, and perform no writes. Tests exercise
  reconciliation without/after failed initialization, external invalidation,
  observation without desired adoption/trust promotion, repeated verified
  generation increments, persistent contradiction, historical-image preservation,
  reserved typed fields with complete raw evidence, both independent termination
  controls, reset evidence and semantic TUSB322I DRP00/11 equivalence. RO/W1C bits
  do not create persistent mismatches. Matching signature followed by failed
  revision acquisition preserves earlier valid identity/configuration evidence.
  Four literal full-profile vectors per variant and operation check publication
  of every valid current, duty, mode, preference, debounce and disable value,
  complete raw-byte preservation and absent-control validity. Profile observation
  creates no desired image, verified generation or configuration trust.
  Every required read exercises all six terminal transport errors; cancellation,
  end and expiry cover every read and the final fresh-time boundary. Partial
  acquisitions preserve the complete old observation, and immediate adverse
  evidence survives cancellation. First error/detail, retained result delivery,
  rollover, invalid owner time and clipped callback timeout are checked.
  Separately established termination evidence from P is invalidated immediately
  when a later partial P contradicts either disable control, including when an
  unrelated reserved field prevented a complete typed profile or trust.
  Reset first discovered during F ends UNKNOWN with no extra F; a later explicit
  reconciliation waits 96 ticks from its first fresh sample and performs one F.
  Wait rollover, cancellation/expiry and each incomplete post-wait F boundary
  cannot claim reset completion. Read-only results retain
  HardwareEffect::NONE and port invalidation.
  `test_profile_application.cpp` adds linked public apply/verify coverage for all
  seven variants. Literal scripts check no-op F without writes, whole-candidate
  rejection and desired-copy/generation preservation, nonzero actual fields,
  base detached precheck before any write, attached current-only updates,
  independent early/late 45 controls and separate disable/mode/enable writes.
  Initial and requested-final disabled states are covered. Literal UFP role
  writes execute on all seven variants. Ordinary 0A debounce and
  termination-only changes execute one write plus F, finishing at equal fresh
  owner ticks without a role sequence or wait; both termination directions are
  checked where supported. TUSB322I changes to
  advertisement/duty/accessory and direct return to DRP reject locally; DRP00
  equivalence and independent raw fault evidence remain observable.
  Six terminal backend errors are injected at every write and following F read
  of a complete six-write plan, both before acceptance and after possible
  acceptance. Every callback/final-time boundary exercises cancel, end, external
  invalidation and expiry, retaining the first error/detail, desired input,
  hardware effects, old complete observation and exact callback accounting.
  Callback entry checks configuration/port invalidation before mutation.
  An independent microsecond clock floors owner samples: mode completion at
  108.1/108.9 cannot enable at 113, a fresh108 sample permits114, and a fresh110
  sample permits116. Requested-disabled L/A also waits before F; TUSB322I adds
  no 5ms wait. Exact deadline equality prevents enable, and a late final read
  cannot publish success. Budgets0/1/larger retain the one-callback ceiling.
  Complete mismatching F publishes KNOWN actual settings independently of desired
  and returns CONFIGURATION_MISMATCH. Read-only verify/reconcile never write;
  reconciliation after an ambiguous mode write can establish different actual
  controls and a later explicit apply makes progress. No desired setter, private
  state seed, automatic rollback, cleanup or replay is used.
  Interrupted original-part mode writes retain transition uncertainty after both
  successful and failed callbacks. Complete read-only F clears it, with no added
  mode wait; differing actual controls can still be KNOWN with mismatch.
  Active apply retains the previous terminal diagnostic effect/kind/status while
  separate flags expose live configuration uncertainty; termination updates the
  diagnostic history with the new result.
  `test_reset_recovery.cpp` links both delivered public starts. Reset scripts
  exercise all seven variants with exact E8/EA command composition, a single
  command attempt, 96 elapsed ticks and one complete F. Bounds are B7/L/A8/V7
  callbacks, 8/9/8 TX bytes and 13/14/13 RX bytes. Live prechecks differing
  from cached proof on every variant supply the reset command's actual controls.
  Contradictory post-reset identity or revision immediately invalidates readiness
  and retains partial effects.
  Reset and recovery callbacks also verify deadline-clipped timeout arguments.
  A staged desired profile survives reset with different actual controls and is
  never replayed or used as reset's success comparison. TUSB322I semantic
  DRP00/11 succeeds; UFP/DFP readback gives CONFIGURATION_MISMATCH. An asserted
  reset bit gives bounded CONFIGURATION_UNKNOWN with no second command or read loop.
  Reserved advertisement together with non-DRP mode cannot certify TUSB322I
  reset completion; asserted reset also takes precedence over role mismatch.
  Recovery scripts run only on original TUSB320/TUSB320I and require identity.
  Initial internal45 values01/02/03 reject before writes. Qualified scripts
  execute literal R45/W4504/wait31/W4500/R45 with four callbacks, six TX and
  two RX bytes. Final low-three-bit mismatches fail without successful sequence
  proof. No transient port observation is read or published. Six backend errors
  are injected at each callback; each write runs both possible acceptance cases.
  Cancellation, end, external invalidation and owner expiry cover every callback,
  anchored wait and final fresh-time boundary. Effects, first error/detail,
  callback accounting, retained results and bus-silent rejection are checked.
  Independent microsecond completion at 200.1/200.9 or 300.1/300.9, with delayed
  fresh owner samples, cannot advance the 31/96-tick wait early; stalled ticks,
  zero budget, wait rollover and deadline equality do no early transport work. End/rebind and
  read-only reconciliation retain ambiguous reset acceptance and interrupted
  recovery history. Clear controls alone cannot certify the older recovery;
  a new explicit recovery can resolve it while configuration awaits full proof.
  A newer successful reset preserves that older unresolved recovery history.
  Later reset success also preserves earlier ambiguous command acceptance,
  while its complete waited F can resolve an interrupted mode transition.
- `tusb32x_port`: linked public `startRefreshPort` and cached `portSnapshot`,
  with literal 09/08/09 scripts on all seven variants. Independent expected
  tables cover 14,336 complete acquisitions across all 256 register08 values,
  all four attachment states and both directions, including reserved
  advertisement/accessory codes. Another 1,792 observations cover every final09
  byte, IRQ levels, raw fault/reserved/control preservation and low-bit changes
  excluded from E0 coherence comparison. Every unequal pair of attachment/direction
  bookends clears cross-register validity while preserving complete raw evidence
  and independently valid final09 fields. No production decoder supplies expected
  values. Current indication, local/peer role, detached inapplicability,
  charge-through and variant-specific debug meanings remain separate.
  An explicit CC/VBUS fixture varies both independently: only the combined
  condition reports sink attachment. Current/cable bits alone imply no attach;
  this fixture assumption does not qualify physical Type-C behavior.
  Each required read injects all six terminal backend errors. Every callback and
  final fresh-time boundary exercises cancellation, end, external invalidation
  and owner expiry, preserving the old complete snapshot, acquisition time,
  sequence, configuration provenance and prior invalidated state. No failed
  partial receive fabricates a detach. Delayed publication retains the first
  read's owner timestamp; rollover, backward time, clipped timeout, budgets0/1/
  larger and retained result ownership are checked. A private arithmetic fixture
  tests sequence saturation without a public state seed.
  Public earlier operations prove that read-only configuration verification,
  reconciliation and no-op apply never refresh port data. Possible apply/reset/
  recovery writes invalidate before callback entry, including ambiguous errors;
  reset/recovery transient reads preserve historical port data. Admission and
  pre-write cancellation retain valid port evidence. Complete port refresh can
  clear port invalidation while configuration uncertainty remains. Successful
  contrary08/09 evidence downgrades configuration immediately without changing
  an older port image when a later read fails, is cancelled or expires; a complete
  observation retains configuration provenance from before its first read.
  A contradiction first seen in final09 revokes trust before fresh publication,
  cancellation or expiry; rejected backward-time polling preserves that evidence.
  `test_interrupt.cpp` links both public interrupt starts. Six supported variants
  execute exact ACK R09/W09 and service R09/R08/R09/W09/R09 plans: respectively
  two/five callbacks, three/six TX bytes and one/four RX bytes. Every poll invokes
  at most one callback, including larger budgets; zero budget permits fresh
  pending-data processing but no callback. TUSB322I rejects both starts locally
  because its separate raw fault bit3 has unresolved write access semantics.
  Independent literal vectors cover B4->14, B5->15 despite staged02, actual50
  versus staged30, 06->16, all256 fresh09 values and already-UNKNOWN trust.
  Service bookends with differing RW controls require final06/07->ACK16/17,
  including independent IRQ changes in both directions. Changed attachment/
  direction bookends retain final raw/role evidence and withhold dependent
  current/accessory/cable validity through successful service or ACK/recheck errors.
  Complete pre-ACK data retains acquisition time, sequence and configuration
  provenance through ACK/recheck failure; a final64 recheck cannot replace the
  complete prior sink observation. A contradiction first seen only in recheck
  immediately revokes configuration trust while preserving the complete port
  publication through success, cancellation, expiry and rejected backward time.
  Every callback injects six terminal transport errors; failed ACKs run both
  before and after simulated latch clearing. Truncated failed reads cannot
  publish complete observations. Cancellation, end, external invalidation and
  deadline equality cover every callback/final-fresh-time boundary. Tests keep
  NONE/PARTIAL/INDETERMINATE/CONFIRMED effects, original errors/details, retained
  results, diagnostic IRQ history and per-operation empty/partial IRQ records
  separate. Public profile changes for every individual field, including all
  role-stage writes, preserve a pending latch rather than accidentally ACK it.
  An explicit coalescing fake schedules reassertion between observation and ACK,
  during ACK, before recheck and after its sample, plus stuck-latch and no-pin
  polling cases. It assumes non-consuming reads and explicitly scheduled events;
  the TI RU-change/CSR wording is not treated as every-write IRQ behavior or as
  evidence for fault clearing, physical GPIO timing or lossless edge counting.
- `tusb32x_diagnostics`: public raw safety, all-source/managed accounting and pure
  health projection. See the [diagnostics cases](#raw-diagnostics-and-passive-health)
  below for retained effects, safe images, saturation and projection boundaries.
- `tusb32x_version_sync`: 18 isolated Python fixture tests for version truth,
  drift/CLI exits, alternate-form duplicate rejection, no-op bytes/mtimes,
  no Git or enclosing identity, and dirty example independence. The suite cannot
  alter checkout metadata.
- On Windows, `tusb32x_pio_launcher`: two temporary CMD fixtures check child
  exit codes with inherited ERRORLEVEL shadows and missing-install diagnostics.
  No PlatformIO installation is needed for these fixtures.

The build separately compiles each public header as the only include and the
three contract fixtures as objects. Their delivered signatures and owner examples
are compile checks, with no behavioral CTest entry or stub driver definitions. The
[ordinary multi-file consumer](../examples/host/basic/README.md) must also build
and run separately with tests OFF. It links real validators/decoder/health and needs no Python,
Git, Doxygen, PlatformIO, framework headers or sibling include paths.

The direct compiler commands below check independent headers and signature/time
fixtures. Use CMake/CTest above for the linked contracts and README simulation.

Run from the repository root with a C++17 compiler. These PowerShell commands
use GCC without producing executable files:

```powershell
$contractFlags = @('-std=c++17', '-Wall', '-Wextra', '-Wpedantic',
             '-Wconversion', '-Wsign-conversion', '-Werror', '-I', 'include')
foreach ($header in @('Status.h', 'Config.h', 'TUSB32x.h', 'CommandTable.h', 'Version.h')) {
    "#include <TUSB32x/$header>" | & g++ @contractFlags -x c++ -fsyntax-only -
    if ($LASTEXITCODE -ne 0) { throw "Header failed: $header" }
}
& g++ @contractFlags -fsyntax-only test/contract/planned_api.cpp `
    test/contract/owner_examples.cpp test/contract/time_arithmetic.cpp
if ($LASTEXITCODE -ne 0) { throw 'API contract compilation failed' }
```

The registered contract executable checks all 23 error names/order across translation units,
constant evaluation, explicit success conversion, invalid error names, full
int32 backend details, callback shapes, exact addresses and fixed passive values.
Runtime checks remain active with NDEBUG. Defaults preserve raw and interpreted
validity separately. The same suite runs the literal README function against
explicitly simulated LAI initialization callbacks; it proves no physical traffic.

The historical `planned_api.cpp` filename now checks only delivered public
signatures. The former future-declaration header and derived fixture facade were
removed when the final raw/health methods gained definitions. These compile-only
checks are never registered as behavioral CTests or packaged with the library.

`owner_examples.cpp` type-checks passive observation, explicit apply, cancellation
after a possible write and two devices on one external fake owner. Each owner
turn samples time and advances at most once, then exact-takes only a terminal
result. The fake callbacks return I2C_ERROR; nothing pretends to initialize real
hardware. `time_arithmetic.cpp` evaluates 60 independent static assertions for
unsigned half-range comparisons, equality, rollover, deadline/callback caps,
wait margins and checked 32-bit clock extension. These validate specification
arithmetic and example syntax; runtime owner behavior is exercised separately by
`tusb32x_operations`. Neither proves adapter timing or hardware waits.
Future transition/fault requirements O01–O25 are in the
[API guide](../docs/api-contracts.md#required-future-behavioral-checks).

Run current version/documentation checks with `python scripts/generate_version.py check`
and `doxygen Doxyfile`; output stays under build/doxygen. Inspect XML/HTML for all
17 public structs, the owner class and methods, binding/profile/health validators, projectHealth, decodeRegister and
four generated version constants.
The complete omission guard is `python tools/check_doxygen.py`; its actual-parser
negative fixtures and public/helper/HTML/XML visibility checks run through the
doxygen validation group. Missing required tools leave validation incomplete.

For source documentation, prompt 5 also ran Doxygen directly with a temporary
configuration: INPUT=include/TUSB32x, RECURSIVE=YES, EXTRACT_ALL=NO,
WARN_IF_UNDOCUMENTED=YES, WARN_IF_DOC_ERROR=YES, WARN_IF_INCOMPLETE_DOC=YES,
WARN_NO_PARAMDOC=YES, WARN_IF_UNDOC_ENUM_VAL=YES, WARN_AS_ERROR=YES,
GENERATE_XML=YES and GENERATE_LATEX=NO. Inspect generated XML for all 17 public
structs; no warning alone would not prove their visibility. The retained evidence
and exact command are in [validation](../docs/validation.md).

These checks prove current portable values, pure validators, private register
transport/identity/codecs, owner lifecycle/profile/port/IRQ/raw behavior, passive
health, linkage and signature syntax. Framework builds, complete
package qualification and physical hardware tests remain separate work.

## Raw diagnostics and passive health

Run the focused registered suite with:

```text
ctest --test-dir build/native -C Debug -R tusb32x_diagnostics --output-on-failure
```

`test_diagnostics.cpp` links the real public raw and health functions. It checks
all variant/map cases, exact one-callback frames, unchanged failed-read output,
active/result backpressure, complete safe-image requirements, same-value writes,
possible applied-then-error effects, staged/actual disagreement and unsafe-sequence
rejection. Protected45 observations revoke raw and typed45 writes independently
of current-only changes; only complete proof renews permission. Reset observed
through raw reads still requires reconciliation's fresh96-tick anchor.

Both raw directions exercise every uint8 callback code with full backend detail.
Raw callbacks contribute once to all-source totals and never managed health.
Private protocol-context fixtures exercise saturation and unusable timestamp
storage at arithmetic limits without exposing a public state seed. Projection
tests cover thresholds1/3/UINT32_MAX, invalid0 unchanged output, all state rows,
independent instances and initialized READY with UNKNOWN settings. Runtime cases
prove OFFLINE allows explicit work and managed success clears the streak while
raw success/failure, detach and source-stat clearing do not. Result delivery and
clearing preserve unresolved recovery, trust, port age and active/retained slots.
The suite is behavioral CTest evidence; it does not qualify physical adapters.

## Protocol conformance

The [requirement matrix](../docs/protocol-conformance.md) maps TI/software rules
to real runtime functions and registered suites. `test_protocol_conformance.cpp`
is part of `tusb32x_operations`; it checks public initialization, refresh, ACK
(or the 322I gate) and raw reads at both legal addresses for all seven variants.
Expected addresses, identity bytes and frames are independent literals.

The scripted transport rejects short receives falsely marked OK; a Status-only
callback cannot tell the core how many bytes arrived. Existing failed-receive
tests separately check unchanged outputs and complete observation retention.
Diagnostics tests cover both hardware outcomes of every supported failed raw
write and ACK. A later successful identity-byte read cannot repair write trust
or erase the original transport failure. These cases reuse the existing fixed
fake and counters without another engine or simulation framework.

The independent prompts 16-18 audit adds
`equivalentModeObservationsRevokeStaleWriteImages` for 322I raw/partial profile
observations in both DRP encoding directions. It preserves semantic KNOWN state
while rejecting stale raw/typed 0A writes until complete proof. The operations
suite also runs `tusb322ModeWriteFailures` and
`tusb322ModeInterruptionBoundaries`: literal DFP/UFP sequences, both failed-write
acceptance outcomes, cancel/deadline after every callback and final fresh time,
retained original failure/effects and no hidden retry or borrowed L/A delay.

## CLI audit regressions

`setupAndAppearanceContracts` checks one heading per topic and contiguous actual
HELP records. `unannouncedCompletionTakeReservation` covers both capacity outcomes
when a core result is ready before the CLI's next completion announcement. The
persistent transcript injects schema-valid duplicate/contradictory terminal and
late payload records captured from the real fixture; request closure is separate
from operation-token completion order. Existing alias/schema negatives remain in
the same registered checker. See `docs/validation.md` for current results.

## Arduino adapter checks

The fresh prompts 23–25 audit adds ten actual application scenarios under
[arduino_app](arduino_app/README.md). Run them with
`ctest --test-dir build/p25 -C Debug -R tusb32x_arduino_app --output-on-failure`.
They compile the real application and adapter with recording SDK boundaries;
the separate four firmware builds remain the SDK linkage evidence.

The registered tusb32x_arduino_wire_1000 and tusb32x_arduino_wire_100 suites compile
the actual example adapter against recording SDK headers at two tick rates.
See [fixture details](arduino_wire/README.md). The Windows host total is now 32
registered suites; Release checks remain active. Real framework links are separate:

    scripts/pio.cmd run -d test/arduino_sdk -e arduino_s2 -e arduino_s3

The pinned fixtures link all adapter entry points with the core. They do not begin
a bus, run a device demo or flash hardware. Application prerequisites and deadline
qualification are in [the integration guide](../docs/arduino-transport.md).

## Arduino application checks

`tusb32x_example_owner` links the real core to a fixed application-owned fake bus
and tests startup, exact take, failure without retries, periodic/IRQ service,
two-device fairness and bus-silent shutdown. `tusb32x_example_integration` links
the same helper and real shared CLI; a full/stalled output queue cannot stall
startup, cause a second poll or consume a CLI-owned result.

`tusb32x_output_mailbox` tests copied lifetime, 256-byte bounds, partial output
and a real worker thread blocked in its backend while the owner makes progress.
The worker has a bounded test watchdog; no SDK is faked into a firmware claim.
`tusb32x_arduino_examples_config` executes actual compiler positive/negative
BoardConfig cases and checks firmware identity in temporary real Git repos,
unrelated parent repos and with Git unavailable. Pass the active compiler when
running it directly: `python tools/test_arduino_examples.py --compiler g++`.

Run the focused tests with:

```text
ctest --test-dir build/native -C Debug -R "tusb32x_(example|output|arduino_examples|cli|console)" --output-on-failure
```

The four real SDK builds are in [Arduino examples](../docs/arduino-examples.md).
Default images are diagnostic-only until board qualification is supplied.
Separate build-only enabled configurations exercise setup/IRQ/shutdown linkage;
their synthetic compile settings are never physical timing qualification.

## Native IDF adapter checks

`tusb32x_idf_transport_1000` and `tusb32x_idf_transport_100` compile the real
native adapter against recording SDK calls at 1ms and 10ms ticks. These test
setup/address/async denial, exact STOP-separated calls, gate lifetime, error
detail, divided deadlines, failed-receive retirement, output preservation,
64-bit time and counters. See [fake limits](idf_transport/README.md).

```text
ctest --test-dir build/native -C Debug -R tusb32x_idf_transport --output-on-failure
scripts/pio.cmd run -d test/idf_sdk -e idf_s2 -e idf_s3
```

The native adapter stage had 32 Windows host suites. The independent
[native component consumer](idf_sdk/README.md) uses actual IDF5.5.5 headers,
libraries and target linkers, with separate target configuration/build outputs.
It links all adapter functions and the core without Arduino or CLI sources.
Neither fake tests nor linked images prove physical timing or a qualified board.

## Native IDF application checks

The complete matrix registers 76 tests on Windows (75 elsewhere). Twenty-eight
application scenarios compile and execute the actual native lifecycle, core,
adapter, shared CLI and startup owner through recording SDK boundaries. They
cover default/qualified setup, absent/configured/failed IRQ, owned versus borrowed
handles, exact startup takes, runtime/cancel/result shutdown, source/backend
errors, short/zero UART writes, retained input suffixes, RX loss/saturated events,
FIFO completion and failed cleanup without retry. See [fixture limits](idf_app/README.md).

The four-case `tusb32x_idf_example_config` uses real host CMake compilation to
check directory-derived component resolution, separate SDKCONFIG/dependency lock,
propagated settings and clean/incremental firmware identity without borrowing
parent Git metadata. It uses an isolated configuration fixture, not an SDK image.
The actual S2/S3 application builds are separate evidence described in the
[native guide](../examples/esp_idf/basic/README.md).

```text
ctest --test-dir build/native -C Debug -R "tusb32x_idf|tusb32x_cli|tusb32x_console|cli_transcript|cli_contract" --output-on-failure
```

## Plain C++ owner checks

`tusb32x_host_basic` builds and runs the same two translation units shipped under
examples/host/basic. Its always-active checks exercise explicitly simulated
binding/admission, one-callback turns, exact-token delivery, payload/effect
inspection, external reset invalidation, unrelated raw-read limits, separate
read-only reconciliation and copied/fresh port evidence. The standalone tests-OFF
CMake/native PlatformIO commands remain in the [host README](../examples/host/basic/README.md).

The existing `tusb32x_operations` suite additionally runs four generic two-device
integration cases in test_owner_scheduling.cpp: stale requests preserve both
owners, cancellation/result fences with separately chosen reconciliation, external
power-event proof/freshness and explicit ended-owner result delivery while the
bus remains live. Earlier cases retain queue/backpressure/fairness, uncertain
write outcomes and caller-selected base recovery. No private driver hooks or
FieldCore/framework include paths enter these owner cases. Each public header
still compiles independently, and the isolated portable consumer retains its
allocation/failure sentinels. See [integration](../docs/integration.md).

```text
ctest --test-dir build/native -C Debug -R "tusb32x_host_basic|tusb32x_operations|tusb32x_portable_consumer|tusb32x_example" --output-on-failure
```

## Python session and evidence checks

The single `hil_runner` CTest runs tools/test_tusb32x_hil_runner.py, including the
separate artifact helper's failure cases and planning/pre-open/dry-run checks.
The production readonly/soak plans execute against reactive fake serial/time;
invalidation, counter/budget failures, local restoration, result fences and whole
run/stage limits have negative tests without physical I/O. Injected tests also cover
fragments, schemas, marker/request/token ownership, older original completion,
failed payload versus successful delivery, immutable deadlines, caps, atomic
reports, verified local restoration and saved interruption. They need no pyserial
or wall-clock sleeps. The existing `cli_transcript` also runs the actual Session
against the built persistent C++ fixture, including a real fixture-injected
I2C_TIMEOUT payload under delivery OK and good local cleanup. It executes the
complete readonly plan against one persistent process in normal, transport-failure
and output-full take modes. Controlled fixture turns separately prove cached/
malformed zero handler callbacks with auto progress, older completion after newer
query, BUSY take reservation and exact result retention. Original fixture mode
and all prior transcript cases remain enabled; no firmware grammar was added.

```text
python tools/test_tusb32x_hil_runner.py
ctest --test-dir build/native -C Debug -R "hil_runner|cli_transcript|cli_contract" --output-on-failure
```

Both registrations have finite timeouts; the transcript receives the explicit
built executable path. See [session contracts](../docs/hil-runner.md). These are
host software checks, not serial hardware or physical Type-C qualification.

Prompt30 extends those same registrations with strict fixture setup/operator
input, all four complete production fixture plans and mutation/cleanup failures.
The [orientation regression](../tools/test_cli_transcript.py) replaces only
the first known CONFIG `raw45` value before session fragmentation. It compares
the saved verdict, requests and independent write trace. The control completes
two mutation requests and six simulated writes. Missing and contradictory
bytes must stop with zero writes and distinct exits 2 and 1, respectively.
The [fixture](../tools/test_tusb32x_fixtures.py) and
[recovery](../tools/test_tusb32x_recovery.py) suites also cover per-variant
field encodings, incomplete history and one-response faults during staging,
verification, reset, reconnect and cleanup. Mixed missing and contradictory
fields exercise verdict precedence. Local-only edits must preserve observed
settings even when a changed raw byte and decoded field agree with each other.
The combined reset and console case injects a conflict into the closing
session before a new connection can replace the evidence.

The persistent C++ fixture has launch-only modeled physical observations and
test identity; production CLI grammar is unchanged. It proves actual core ACK
preservation and pending-latch effects, not physical INT/CC behavior. hil_runner
has a finite 180s limit for the expanded atomic-artifact tests; cli_transcript
has a 60s suite limit with phase progress after completed assertions. Its command
and operation deadlines remain independently checked. No ordinary test opens a
physical port or needs pyserial.

Prompt31 completes all nine families using those same registrations. The recovery
test module covers exact predeclared outcomes, action/identity/epoch guards, each
finite transition, changed targets, uncertain writes, capture loss, interruption,
cleanup and real command-line reconnect ownership. Run it alone with:

```text
python tools/test_tusb32x_recovery.py
```

The native transcript also executes complete reset plans for LAI/320/320I, fault
and console plans, independent literal write/wait traces, failed/accepted writes,
retained timeout/cancel effects, output-full take and fresh-session rejection of
stale successes/boots. Two actual zero-output writes preserve a full response;
64 force real whole-record LOSS and failed/unrestored evidence. No physical USB,
power, CC or electrical timing claim follows. All previous registrations remain.

## Package archives and clean consumers

```text
ctest --test-dir build/native -C Debug -R tusb32x_package --output-on-failure
python tools/test_check_package.py -v
scripts\pio.cmd pkg pack . --output build/TUSB32x.tar.gz
python tools/check_package.py --archive build/TUSB32x.tar.gz --out build/package-check
```

tusb32x_package_safety (60s) executes bounded synthetic hostile archives before
accepting ordinary files; outside sentinels and the absence of extracted payloads
prove early failure. tusb32x_package_consumer (120s) builds a real temporary tar
from the literal trusted export list, validates/extracts it and runs the copied
public-API consumer. It needs the existing maintainer Python/CMake/toolchain,
while the child build has tests OFF and no Git/Python/Doxygen/PlatformIO on PATH.
No PIO installation or hardware is required for those registrations. The explicit
managed-Core pack/check above verifies the actual distributable archive.

The fixture directly includes every public header, checks bus-silent admission,
zero/one callback budgets, six ordered simulated initialization reads, exact-token
take, operation status/effect and independent copied snapshots. CMake and compiler
provenance must remain under the renamed extraction/workspace. Builds live outside
the source checkout, even when --out points into build/. See printed absolute
paths and package-report.json; temporary evidence is preserved. No install/export
contract is added. Extracted firmware links remain a separate explicit check.


The prompts31/32 independent regressions also run through the same hil_runner and
cli_transcript registrations. Both base variants exercise fault UFP completion
followed by a source-capable suite, combined plans and explicit new recovery.
Persistent actual C++ processes prove the later suite rejects before callbacks;
the retained UFP fixture image is not a claimed power-on register image.

`tusb32x_package_origins` (120s) invokes
`python tools/test_check_package.py --consumer-origins` with explicit registered
CMake/compiler/build-tool/generator/config arguments. It runs the complete checker
once on a valid copied package, then on packages with an absolute checkout header
and an unrelated sibling header. Both negatives must fail specifically at the
compiler dependency guard. The positive consumer must still compile/link/run.
The standalone default package unit tests require no build tools; dependency
parsing cases accompany the archive negatives. Compiler and dependency reports
are retained in the printed private workspace for review.

The dedicated CI workflow runs native/contracts once in each GCC 14/Clang 18
Debug/Release row and in Clang 18 Debug with ASan/UBSan. Python, documentation and
package suites each have one separate Release owner. `validate_runner` also owns
the CI structure/pin/matrix negative fixtures; there is no second test registration.
`python tools/check_ci.py --ctest-json <saved-inventory.json>` checks actual YAML
and registration with PyYAML 6.0.3. Remote jobs save verbose CTest logs, inventories
and JUnit; required test counts and timeouts are checked before accepting results.
