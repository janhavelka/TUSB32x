# Python observation/fixture plans, sessions and evidence

The executable `tools/tusb32x_hil_runner.py` runs finite `readonly` and `soak`
plans from `tools/tusb32x_hil_plans.py`, using the existing Session and pure CLI
contract. `tools/tusb32x_hil_artifacts.py` owns streamed capture and atomic reports.
Explicit `orientation`, `accessory`, `role-current`, `interrupt`,
`reset-termination`, `fault` and `console` suites use
`tools/tusb32x_hil_fixtures.py` and its bounded setup/operator helper. Native/fake-serial tests
prove software behavior; physical serial, I2C timing, CC, VBUS and IRQ
qualification remain separate and NOT RUN. Read the
[hardware prerequisites](hardware-validation.md) before opening a physical port.
The runner is source-checkout tooling; normal library packages exclude tools and
tests. Their shipped documentation does not add Python to C++ consumption.

## Read-only serial entry point

```powershell
python tools/tusb32x_hil_runner.py --help
python tools/tusb32x_hil_runner.py --dry-run --variant tusb320lai --address 0x47 --suite readonly --out build/readonly-plan
```

A dry-run needs no port or pyserial. It saves the selected target, normalized
suites, mapped register list, actions, count and timing in `metadata.plan`, plus
`report.json`, `summary.md` and an empty transcript. Plan validation is PASS;
primary and hardware remain NOT RUN, so the exit code is 2. A plan alone cannot
prove firmware identity or physical behavior. Use a fresh output directory.

The following is an operator-edited recipe, not an executed hardware result.
Install the optional serial dependency only for physical serial work, and enter
the authorized port and expected flashed-firmware identity yourself:

```powershell
python -m pip install -r tools/requirements-hil.txt
$observationPort = Read-Host 'Explicit authorized physical serial port'
$observationCommit = Read-Host 'Expected flashed firmware Git commit (40 hex characters)'
$observationFramework = Read-Host 'Expected firmware framework name'
$observationTarget = Read-Host 'Expected firmware target'
$observationDtr = Read-Host 'DTR on/off/unchanged (Arduino S2: on; S3: off)'
$observationRts = Read-Host 'RTS on/off/unchanged (Arduino S2/S3: off)'
python tools/tusb32x_hil_runner.py --port "$observationPort" --variant tusb320lai --address 0x47 --expect-commit "$observationCommit" --expect-framework "$observationFramework" --expect-target "$observationTarget" --suite readonly --out build/readonly-hardware-001 --command-timeout 5 --write-timeout 1 --dtr "$observationDtr" --rts "$observationRts"
```

The runner compares the selected variant/address with firmware records. It
does not change the target to make a plan fit; a mismatch blocks the run. It may
bind an ended, idle owner to its already selected target, then explicitly run
read-only initialization. A foreign active operation or retained result blocks
work. Readonly/soak never apply settings, reset, acknowledge IRQ or perform dead-battery
recovery. Firmware can advance already admitted work while handling cached input.

Physical serial uses the optional pinned dependency `pyserial==3.5`, checked against its
[official release](https://pypi.org/project/pyserial/3.5/) and
[API documentation](https://pyserial.readthedocs.io/en/latest/pyserial_api.html).
Parser/artifact tests and the actual C++ fixture need only the Python standard
library. There is no new Python/Git/serial dependency for C++ consumers.

All arguments, expectations, variant/address pairs, arithmetic and capture limits
are validated before serial open. Decimal unsigned fields reject signs, spaces
and suffixes; address additionally accepts a complete `0x` hexadecimal token.
`--out`/`--output`, `--command-timeout`/`--timeout` and
`--expect-commit`/`--expect-git` share their respective meanings. Command/write
timeouts must be finite positive seconds, at most 3600. DTR/RTS accept on/off/unchanged;
explicit values are assigned to the closed handle before open. Requested values
are checkpointed before open; successful open also records the observed pre-open
properties. Unchanged makes no setter call, but does not guarantee the OS preserves
an existing electrical level. The driver may pulse or ignore these lines. Port
open has no portable deadline and can reset a board. No scan, enumeration, URL
backend, automatic retry/reconnect, flashing, buffer flush or hidden reset is
performed. The separately selected console plan can explicitly close and reopen
the same authorized port after its declared reconnect/reboot transitions.
Real serial timeout/close behavior still needs backend and board qualification.

Select line values for the actual console: the Arduino S2 TinyUSB CDC example
requires `--dtr on --rts off` for transmission; S3 defaults use
`--dtr off --rts off`. Use the prompted line values in every invocation;
`unchanged` is not a portable working default for either board. Native-IDF uses UART0 through
a bridge whose reset/boot wiring must be inspected separately. Close any serial
monitor before the runner opens its port. See [console wiring](arduino-examples.md).

## Readonly, soak and register observation

With no `--suite`, the runner selects `readonly`. Repeat `--suite readonly` and
`--suite soak` to select both; duplicates are removed in first-selection order.
Only selected suites execute. Both require initialization, exact owned results
and finite register observation. When both are selected, readonly runs before soak.
The readonly suite additionally checks cached
queries and malformed-input fences with automatic stepping disabled, changes
only CLI staging, validates it without apply, and checks verify/selfcheck/selftest
against an existing core desired profile or their CONFIGURATION_UNKNOWN rejection.
It reads the profile and complete port, checks zero/one-callback poll budgets,
queries retained results and explicitly takes each matching token. Separately,
already admitted read work progresses under cached queries with auto enabled.

Callback deltas use all-source counters with `job auto 0` for exact comparisons.
Initialization/profile observation/verification pass the existing optional
firmware timeout in milliseconds, clipped to the remaining command/run deadline;
the host still enforces its original deadline. Port read/status has a fixed
1000 ms firmware timeout and accepts no override. Slow serial/adapter/owner turns
can exhaust that bound; this is a failure with retained evidence, not a retry.
Port/soak reads use automatic finite polling so their owner deadline is not spent
on manual serial exchanges; initialization separately proves explicit zero/one
budgets. Scheduler settings are still captured and restored locally.
Handler callbacks, cooperative operation callbacks, adapter data-write callbacks
and backend physical transactions are separate quantities. A combined pointer/read
callback is one callback, even though it transfers a register pointer. The plan
requires adapter counter availability, checks that no data-write callback occurs,
and blocks rather than inventing that proof when the adapter cannot supply it.
The Arduino and native-IDF front ends supply saturating callback-kind counts for
the CLI's primary driver, including failed or locally rejected callback invocations.
They exclude setup prewarming and Arduino's secondary device. A combined
pointer/read increments write-read only; SDK transmit/receive totals are separate.
These counts provide the plan's no-data-write evidence without claiming physical
transaction or byte counts. Board readiness and session/identity checks still apply.
Saturated adapter-write or all-source counters cannot prove exact deltas; regressed
or inconsistent totals fail. Exact staging/validation and rejected verify aliases
also require zero callback deltas.

Soak performs repeated complete port observations; count includes the immediate
first sample. Detached is a valid result. Each publication requires advancing
sequence, non-regressing acquisition time, valid raw and relevant interpreted
fields, and `invalidated=0`. A recent historical timestamp alone does not qualify.
Acquisition milliseconds use the firmware's uint64 forward/equal half-range rule,
including natural rollover; backwards or ambiguous half-range differences fail.
The host retains bounded counts and the last complete sample, with streamed
transcript evidence. No firmware bulk scheduler or second run token is added.
Useful attachment/local/peer fields must be known and mutually consistent with
their validity bits; optional fields may remain unknown. Fixed-read coherence
must be BOOKENDS_MATCH or CHANGED_DURING_READ, and raw bytes must be present.
Sequence saturation or non-advancement cannot establish this plan's freshness proof.
The hardware label in metadata.plan describes the saved input plan, not an
execution verdict; named checks and the primary/cleanup outcomes describe execution.

| Option | Default | Valid bound and meaning |
| --- | --- | --- |
| `--count` | 10 | 1..100000 soak observations |
| `--interval-ms` | 1000 | 1..3600000 ms; minimum gap after the preceding observation completes |
| `--duration-ms` | Unset | Optional soak-stage ceiling, 1..86400000 ms |
| `--run-timeout` | 60 | Finite positive seconds, at most 86400; includes handshake, operations, waits, result delivery and local cleanup |
| `--command-timeout` | 5 | Finite positive seconds, at most 3600 and no larger than the run deadline |
| `--write-timeout` | 1 | Finite positive seconds, at most 3600; additionally clipped to remaining exchange time |

For selected soak, `(count - 1) * interval_ms` must be strictly below both the
whole-run milliseconds and any explicit duration. Duration must not exceed the
whole-run ceiling. This leaves room for observation but does not guarantee the
chosen timeout can accommodate the work: actual command time and setup also
consume it. Unselected soak values still receive type/range checks. No interval
catch-up burst or renewed operation deadline is used. Waits use at most 50 ms per
sleep, clipped to the immutable stage/run deadline. Port opening itself has the
separate portability limit described above.

For example, after choosing the same explicit operator values above:

```powershell
python tools/tusb32x_hil_runner.py --port "$observationPort" --variant tusb320lai --address 0x47 --expect-commit "$observationCommit" --expect-framework "$observationFramework" --expect-target "$observationTarget" --suite readonly --suite soak --count 20 --interval-ms 1000 --duration-ms 30000 --run-timeout 90 --out build/observation-hardware-002 --dtr "$observationDtr" --rts "$observationRts"
```

Register observation issues individual ordinary `reg` commands over this finite
variant allowlist. Each successful read must count exactly one callback.

| Selected variant | Ordinary register offsets |
| --- | --- |
| TUSB320, TUSB320I | 00..0A, 45 |
| TUSB320LI, TUSB320HI, TUSB320LAI, TUSB320HAI | 00..0A, 45, A0 |
| TUSB322I | 00..0A, A0; never 45 |

The [register contract](register-map.md) describes access effects. Status reads
are not an implied IRQ ACK on the six 320 parts. TUSB322I 09 includes an RCU fault
field whose clearing transaction remains unresolved; reading it is not claimed
non-destructive. Initialization and port observation also read 09. Ordinary raw
reads do not publish new profile/port snapshots. Contrary control evidence can
invalidate configuration trust and dependent port validity; see
[raw diagnostics](diagnostics.md). Read-only means no requested register-data
writes, reset, ACK or apply; it does not promise that reads leave silicon or
cached evidence unchanged.

Every admitted operation must reach its original matching terminal records and
have its result taken before the next admission. Repeated queries are copies,
not additional completions. Unexpected failure stops the run and retains the transcript,
unexpected effects, incomplete results and restoration uncertainty. Only saved
local staging, auto stepping, color and verbosity may be restored in a verified
idle session. Lost identity/session evidence prevents replay; no later apply or
hardware rollback is scheduled.

## Reusing a session

Session borrows an I/O object providing `read(size, timeout_seconds)` returning
bytes and `write(data, timeout_seconds)` returning the exact written count. Inject
a monotonic clock returning finite non-regressing seconds. The owner closes I/O
after handling the outcome; Session does not retain backend buffers or reconnect.

`begin(expected=...)` establishes fresh framing and firmware identity, rejects
foreign active/retained work and snapshots staging, automatic stepping, color
and verbosity, together with the target's reported profile capability mask.
Every Session registers required end-marker proof as NOT RUN, including reusable
API sessions. A successful begin alone cannot produce a complete PASS.
`command(text)` returns a bounded Exchange with ack/records/end.
An admitted exchange has `admitted=True`, IN_PROGRESS and no terminal END yet.
`wait_operation()` requires original JOB evidence and verifies terminal
RESULT/RESULT_DETAIL/END without taking
the result. `take_result()` sends the exact owned token, verifies the copied
payload and consumes the slot only on delivery OK. Inspect payload code/state,
signed detail, effect and configuration independently of delivery. Failed owned
payloads that differ from the preregistered expected terminal code set a sticky
failed check even when result delivery and cleanup succeed. Ordinary operations
expect OK; the explicit negative-test exception is described under
[reset, fault and console setup](#reset-fault-and-console-setup).

Only this run's admitted token can be queried, stepped, cancelled or consumed.
No replacement admission occurs before explicit consumption. Generic cancel,
job step and result aliases use the same ownership fences. Scheduler edits and
other local lifecycle commands refresh the idle prerequisite when no owned token
exists. Target queries remain available; target edits require a separately
established session rather than a hidden variant/address change during a run.
No device operation or safe-write composition is implemented again in Python.

Profile staging edits require an available saved baseline for the selected
variant. Its valid_fields must match CAPABILITIES.profile_fields, and every
applicable value must be known. Unavailable or contradictory staging still permits
read-only inspection; it cannot support an edit that would need later restoration.

Each top-level exchange has one absolute deadline covering logging, write,
fragments and closure. Per-write time is additionally clipped to its configured
ceiling and checked after return. An admitted operation retains its original
host deadline through later wait/query/marker calls; they cannot renew it. This
host deadline is distinct from firmware owner deadline_ms. Explicit later result
delivery may use a new deadline once the original completion was proved on time.
Pass the same explicit deadline to several calls when the application wants one
larger frame bound. Every I/O is checked before/after; received late bytes remain
in capture but cannot establish success. Serial reads use at most a 50ms backend
wait clipped to remaining time, with no new command timeout for each fragment.
An expired public deadline in an established session invalidates and checkpoints
the session before another write. Unconsumed tokens and unrestored local settings
remain recorded; a later call cannot renew the lost operation's evidence.

## Framing, schemas and provenance

The [CLI contract](CLI.md) and `SCHEMAS` in the pure CLI contract module define
required keys and typed values. Records are newline-delimited ASCII, schema=1;
duplicate/missing keys, invalid enums, oversized values and ANSI inside records
reject. CRLF is accepted. Bounded human/ANSI noise and echoes, including OK/PASS,
are never evidence. Unknown extension fields are retained without replacing
required fields, controlling singleton detection or becoming profile/result
equality requirements. Session owns immutable known-field result comparisons.
Profile responses require
all four explicit staged/desired/observed/applied sources, including unavailable
values; unknown values do not become verified defaults.

Fresh begin/end nonces use 128 random bits, encoded as 32 ASCII hex characters.
MARK replaces ACK and still requires its matching END. Before the begin marker,
bounded stale records/boot noise are discarded; they cannot establish this run.
New-input ACK/MARK request IDs must increase without reuse. An older admitted
request's JOB/RESULT/END may follow a newer query or marker: original request,
nonce, command, kind and token stay associated. Query copies are compared with
the original payload and never counted as another completion. Nonce=none,
command=invalid and counter exhaustion keep their explicit protocol meanings.
Malformed arguments to a known route may receive command=invalid. The session
accepts only the exact bus-silent INVALID_PARAM rejection: an unchanged zero-token
ACK and matching failed END with zero callbacks, without payload records. It uses
the firmware rejection rather than duplicating the firmware's argument parser.
Original duplicate terminal pairs, wrong tokens, contradictory closures, LOSS,
SESSION exhaustion, regressed new-input IDs, new boot banners and identity changes
invalidate the session. Already received trailing/partial framing is checked
before another write and before successful finish. Notify reconnect explicitly
with invalidate, then create a fresh Session; no old restoration is replayed.

Host Git/tree metadata is read only for this exact checkout, not an enclosing
repository. It never substitutes for firmware library/version, Git/tree/build,
framework/version or target. All firmware identity fields must be known to meet
an expectation or authorize device mutations. Read-only framing can still record
unknown identity. Optional --expect-library/--expect-commit/--expect-tree/
--expect-build/--expect-framework/--expect-framework-version/--expect-target compare
explicit expectations. Variant/address, trust/generations and port masks,
invalidation, applicability and acquisition time remain separate record facts.

## Limits and artifacts

| Limit | Default | Finite ceiling |
| --- | --- | --- |
| Response payload bytes per exchange | 256KiB | 4MiB |
| Response machine records | 4096 | 65536 |
| Human/boot/ANSI noise bytes | 8192 | 65536 |
| Assembled line bytes | 1024 | 4096; machine schema remains at most 511 normalized bytes including newline |
| Read calls per exchange | 16384 | 262144 |
| Encoded transcript bytes | 32MiB | 128MiB |
| Retained transcript tail | 64KiB | 1MiB, no larger than transcript |

The original operation's byte/record allowance also persists across admission,
waits and interleaved queries; a new query does not restart that allowance.

CLI overrides exist for response/transcript/tail bytes; Limits and CaptureLimits
validate the other explicit API limits. Reaching a cap fails/incompletes evidence.
The transcript contains timestamped escaped TX/RX bytes streamed directly to disk.
RAM retains only the fixed tail, counters, current bounded response, one owned
operation and local snapshots; it contains no full transcript journal or growing
token/request history. TX/RX counters measure captured payload bytes, not I2C
bytes/physical transactions. Capture records count logging calls, not commands.

Use a fresh output directory: transcript.log is created exclusively. Each
checkpoint validates bounded metadata/checks and atomically replaces report.json
then summary.md using flushed same-directory temporary files. Each file is atomic;
JSON is authoritative if replacing the summary fails. Temporary files are removed
on failure. At most 1024 required checks, 64 residual facts and a 512KiB JSON report
are accepted. Reports include at most 64KiB of the retained tail and count omitted
bytes. Capture loss is sticky; later checkpoints can still save that failure.
The bounded save_error field preserves the first checkpoint I/O failure and
prevents exit zero. If summary replacement fails after JSON was published, one
best-effort corrective JSON replacement records the save error and nonzero outcome.
The summary is not retried. Failed first or corrective JSON replacement preserves
the existing bytes and raises the save failure; unavailable storage may prevent
persisting the newest failure. The tool reports that limitation and returns a
nonzero exit instead of claiming a successful final save.

Primary outcome, cleanup outcome and residual uncertainty are independent.
Declare required checks NOT RUN before attempting them. Every required check
must PASS; an empty proof set, unknown proof, failed cleanup or residual uncertainty
prevents complete PASS. Intent is checkpointed before local/device mutations and
exceptions/Ctrl-C are saved. Close failures are saved after attempting both serial
and transcript teardown. Failed work plus good cleanup stays failed.
Ctrl-C during the final checkpoint marks interruption and makes one further save
attempt, returning 130. A second interruption or storage failure can prevent that
interruption from being saved and is reported explicitly.

`restore_local()` rechecks identity and restores only saved staging/output/auto
values in the still verified idle session, verifying returned values rather than
trusting OK alone. Profile restoration verifies availability, variant, the complete
applicable validity mask and all saved applicable values in a final profile query.
An individual setter requires its own saved field bit. A contradictory cleanup
response invalidates the session; a later attempt cannot turn that loss into PASS.
Public API checkpoints also save late interruptions, including after result take
or final-marker closure. It never applies a hardware profile. Generations can advance;
restoring values does not roll history back. Session loss preserves unconsumed
tokens, uncertain device intent and unrestored local facts; it does not replay
them against a rebooted/reconnected target. `finish()` requires owned results to
be consumed, restores local values and verifies a fresh end marker.

| Exit | Meaning |
| --- | --- |
| 0 | Complete PASS with all required proof and no residual uncertainty |
| 1 | Test/protocol failure, including an unexpected owned payload outcome or session capture loss |
| 2 | Dry-run without hardware proof, invocation, missing tool, blocked prerequisite, incomplete capture/report/cleanup |
| 130 | Saved interruption |

## Host checks

Build the [shared CLI fixture](CLI.md#verification-and-evidence) first.
CTest supplies its generated executable path. The direct transcript command
below uses the Windows multi-configuration Debug path. For a single-configuration
build omit `Debug/`, and on Unix omit `.exe`.

```text
python tools/test_tusb32x_hil_runner.py
python tools/test_tusb32x_observation.py
python tools/test_cli_transcript.py --host build/native/test/Debug/tusb32x_cli_host.exe
ctest --test-dir build/native -C Debug -R "hil_runner|cli_transcript|cli_contract" --no-tests=error --output-on-failure
```

The single hil_runner registration includes planning/pre-open/dry-run guards,
fake serial/clock and artifact faults without pyserial or real sleeps. The
existing cli_transcript registration runs complete plans against persistent
compiled C++ CLI processes with scripted hardware, covering local restoration,
retained-result query/take, callback budgets and observation validity. Malformed
requests, failed callbacks, output-full result take and a legal original
completion following a newer query retain executable protocol coverage. A
fixture-injected I2C_TIMEOUT retains INT32_MIN detail and a failed payload under
delivery OK and good cleanup. This is simulated software evidence; physical
serial/I2C/CC/IRQ/VBUS qualification remains NOT RUN.

## Explicit physical fixture suites

Repeat `--suite` with the desired fixture names. The seven choices are
`orientation`, `accessory`, `role-current`, `interrupt`, `reset-termination`,
`fault` and `console`. There is no `--all` or implicit mutation.
Selection authorizes the listed ordinary CLI mutations, not power control,
flashing, a VBUS switch, autonomous retries or a change to board USB policy.
Readonly remains the default. Consecutive observation and fixture groups retain
selection order and one immutable whole-run deadline. Each
group finishes and restores local values before establishing the next session.
Reset-termination, fault and console each use a separate group. Console explicitly
closes/reopens only the selected port after authorized reconnect/reboot steps.
The command-line owner passes the same absolute monotonic run deadline into each
plan. Session construction and group entry consume that allowance; neither starts
a new interval. A requested soak duration stays a ceiling, clipped to the original
deadline rather than rejected because a previous group consumed time. Direct
run_plan/run_fixture_plan callers can supply the optional run_deadline in absolute
monotonic seconds; a nonfinite or nonnumeric explicit bound rejects before I/O.

Every fixture run requires `--fixture <id> --fixture-config <path>` and expected
flashed `--expect-commit`, `--expect-framework`, `--expect-target`. Unknown firmware
identity blocks physical transitions and writes. Missing equipment or operator
input reported as skip/EOF is NOT RUN; unsupported variant/setup is BLOCKED.
Contradictory observations, late input or unexpected failed operation payloads FAIL. These
outcomes cannot become PASS through cleanup.

Setup is strict UTF-8 JSON, at most 16KiB, with no duplicate/extra/missing keys.
The example below is an operator-edited declaration, **not executed evidence**.
Replace each identity, wiring/strap, measured supply and capability with the
actual authorized setup; save it outside shipped core as a local JSON file.

```json
{
  "board": "operator-supplied exact board and revision",
  "part": "operator-supplied full assembled part number",
  "variant": "tusb320lai",
  "adapter": "operator-supplied adapter and firmware identity",
  "wiring": "exact SDA/SCL/INT/CC and resistor-coupled VBUS_DET connections",
  "addr_strap": "actual ADDR strap selecting 0x47",
  "enable": "actual EN_N active-low wiring and asserted level",
  "supply_mv": 5000,
  "partner": "identified controlled reversible dual-role partner/fixture kit",
  "operator": "responsible operator and declared power/fixture assumptions",
  "capabilities": ["orientation", "audio", "debug", "role-current", "interrupt"],
  "startup_ready": true,
  "base_recovery_complete": false
}
```

Strings are printable ASCII, at most 256 characters (wiring 1024). Fixture IDs
use 1..64 letters/digits/`_.-`. Capability names are exactly `orientation`, `audio`,
`debug`, `charge-through`, `debug-local-dfp`, `debug-local-ufp`, `role-current`,
`interrupt`, `reset-termination`, `fault`, `console`; no duplicate names. Readiness booleans
are optional in JSON
but startup_ready must be true to run. Original TUSB320/I also requires the
application's base_recovery_complete declaration after stable VDD and identity;
except reset-termination, which explicitly performs typed dead-battery recovery
with additional readiness/authorization. A cleared register cannot prove its history.
Wiring must explicitly describe VBUS_DET; parsing that text cannot prove safety.
See [electrical prerequisites](hardware-validation.md) for the actual pad limits.

All TUSB320 VDD is 2700..5000mV; HI/HAI's 1050..3650mV range describes EN,
not VDD. TUSB322I VDD is 4500..5500mV. Role-current setup requires at least 3500 mV
because it includes local 3 A advertisement. Every source-capable apply,
including cleanup, separately checks the candidate current and measured VDD;
an existing sink profile with 3 A cannot bypass this check by changing mode.
Remote current detection has no local 3 A advertisement prerequisite.

This saves a concrete plan without opening a port; exit 2 and hardware NOT RUN are
expected, including when equipment/setup is missing:

```text
python tools/tusb32x_hil_runner.py --dry-run --variant tusb320lai --address 0x47 --suite orientation --suite accessory --suite role-current --suite interrupt --out build/fixture-plan --run-timeout 1800
```

For real work add the operator-selected port, actual setup/fixture ID and expected
firmware values using the variables in the earlier recipe. Use a fresh output
directory. Set --run-timeout for the entire finite plan, including physical
transitions and cleanup (maximum 86400 s). Each operator prompt has at most 300 s,
clipped to that immutable deadline. The plan checks the exact transition deadline
after any injected fixture callback returns, including a false/missing reply;
remaining whole-run time cannot rescue a late reply. On a local TTY, type exactly `ready` only
after performing and externally observing the displayed transition; it attests
the same declared target, partner and measured supply. Type `skip` to leave proof
NOT RUN, or Ctrl-C to save interruption 130. There is no unbounded input/readline
thread: Windows key polling and POSIX ready reads accept at most 64 characters,
with at most 50 ms waits and checked monotonic time. Local prompt output assumes
the host output sink returns; OS console/serial-open blocking still needs host
qualification. A host or firmware report cannot replace physical CC/INT evidence.

| Suite | Required fixture and finite work |
| --- | --- |
| orientation | Identified reversible source partner; detached baseline, UFP apply/verify, both CC1 and CC2 with valid local-sink/peer-source fields, then detach |
| accessory | Each explicitly declared exact accessory type/wiring; detached DFP apply (UFP for debug-local-ufp), valid typed accessory/raw bytes, detach after each. Base audio/debug/charge-through supported; base debug-local variants denied before traffic |
| role-current | Controlled same dual-role peer and selected safe power capability; sink detects externally varied default/1.5A/3A while attached; detach, source advertises each category through stage/apply/verify and external CC observation; detach, DRP resolves as sink; detach |
| interrupt | Wired, opt-in application INT input checked before I2C; applied 50/staged 30 ACK preserves 50; explicit reassertion; unrelated duty 30 apply leaves latch pending; multiple physical events show coalescing; one service proves ACK/recheck and INT deassertion; detach |
| reset-termination | Explicit authorized reset, fresh COMPLETED timing, unchanged desired state, unrelated raw-read/trust fence and read-only reconcile; pre-callback cancel and owner timeout; independently disable each applicable termination control and prove aggregate state. Base-only typed recovery after stable-VDD/source-startup attestation; later parts reject it without traffic |
| fault | Separately authorized NACK, target disconnect and power cycle; exact predeclared backend errors and counters; explicit local invalidation; cached responsiveness, unrelated read fence and fresh identity/reconcile. Never apply an old profile after power loss |
| console | Arm bounded physical output backpressure for help; record loss counters; restore old local state before each authorized reconnect/MCU reboot; explicitly reopen selected port, create fresh nonces/identity/target and initialize read-only. No old token or profile replay |

Original TUSB320/I uses **explicit reset operations** after each attached peer
advertisement change (SLLSEN9F section 7.3.1.2, printed page 11), followed by
identity, reconciliation, profile and port evidence. A read alone cannot prove that current update.
Later variants do not inherit these resets. Their successful register observation
still does not resolve all TI wording about physical attached-current tracking.
CC categories are neither measured load nor PD contract nor authorization to draw
power. TUSB322I mutation fixture plans are BLOCKED before initialization/I2C: advertisement,
mixed 0x09/fault-clear and return-to-DRP gates prevent this complete mutation/cleanup
plan. Its read-only observation and console plans remain separately available with access context.

Each operation admits once, uses at most 512 explicit `job step 1` exchanges with
at most 5 ms sleeps, and takes the exact owned original result once. The command
deadline includes admission, waits and take. Rejected admission, late callback,
unexpected cancellation/payload outcome or BUSY take stops the plan; no uncertain write,
ACK, reset, cancel or take is automatically retried. Port reads retain the CLI's
fixed 1000 ms owner timeout. Up to 64 physical steps save bounded attestation plus
raw/typed/validity/sequence/time evidence; no growing transcript journal is added.

Before writes, capture firmware, configured target, observed profile/trust and
generations, current coherent attachment and supply assumptions. Stage from the
proved actual profile, not CLI defaults. Generations remain history.
Use CONFIG, CONFIG_DETAIL and PROFILE `source=observed` from the same
response. The runner checks capability and validity masks for the selected
part, including after reconnect. The [register map](register-map.md) gives
the comparison masks. Only persistent settings count. IRQ, live status,
fault, reset-command and protected internal bits have separate meanings.
The two TUSB322I DRP encodings are equivalent. TUSB322I has no 45.

For example, `CONFIG.raw45=4` disagrees with `rd_rp=on disable_rd_rp=0`.
That contradiction fails the fixture (exit 1). An unknown required byte
blocks it (exit 2). Neither case authorizes an apply. Inspect
`metadata.fixture_profile` for the raw, observed and detail records and
the failed check for the reason. A later clean query cannot replace this
evidence. The pre-recovery snapshot may be incomplete. It records history
and cannot serve as the verified baseline for a new apply. Every known
setting must agree with its register and disable flag where available.
For example, missing raw08 cannot hide a known raw45 conflict. A KNOWN
configuration must also agree with its reported termination state. After
base recovery, an untrusted historical profile can legitimately predate
the current termination evidence.

The fixture checks the initial session snapshot and each reconnect for
conflicting observations of the selected target. A prior unbound target's
retained profile cannot establish the new target's settings. During staging,
validation and local restoration the observed settings must stay unchanged,
even when the staged settings differ. The checks use the existing replies.
They add no device transfers. On failure, local cleanup can still restore
saved CLI settings without replacing the original fixture evidence.

Successful local validation must report the complete intended
staging, including consistent raw disable flags, before apply or the staged 30/
actual 50 ACK experiment. Verify the complete candidate after apply, including
unchanged fields; status OK alone is insufficient. The same current-edit proof
applies to readonly staging, which still never writes the device. On successful
plans only, cleanup requires a new original-partner/supply attestation, fresh
identity/target, detached port and known profile; restore the original actual
profile through apply/verify. This restores settings, not past USB events or the
original desired-profile generation. The original desired snapshot is preserved
in the report; cleanup never blindly reapplies it. Refuse cleanup if the partner,
target or power assumptions changed. Never restore an old source role on another
partner. Device failure/uncertainty stops without automatic hardware restoration.
Fault and console never restore an old device profile, including after successful
power/reboot transitions. Their cleanup proves current identity/known enabled
controls and attested detach. It cannot undo an earlier USB event.
For every fixture, the final proof requires all applicable termination
controls on and overall ENABLED in the same checked response. A disabled
control paired with ENABLED is a contradiction even when the profile
agrees with the register. A conflict after a mutation stops further device
writes and leaves cleanup blocked. The transcript retains the earlier effect.

`metadata.hardware_cleanup`, primary outcome and local restoration are separate.
`fixture_progress` counts confirmed transitions, consumed operations and
mutation_requests (including no-op/rejected requests), not writes or bus transactions.
Successful Session.finish restores staging/auto/color/verbose and cannot overwrite
BLOCKED device cleanup. Residual effects, owned tokens and historical observations
remain saved; an explicit later owner decision must resolve them. Missing cleanup
proof prevents overall PASS. Transcript fixture reports label modeled observations
and physical hardware NOT RUN; real connector/INT/electrical evidence is separate.

## Reset, fault and console setup

Select these suites explicitly; no all-mutating option exists. Extend only the
actual local setup declaration with the needed capability and separately authorized
actions. The loader accepts a unique `authorized_actions` list drawn from `reset`,
`recover-dead-battery`, `nack`, `disconnect`, `power-cycle`, `console-backpressure`,
`console-reconnect`, `console-reboot`. An action name never operates board hardware.

Reset-termination requires `reset`. Original TUSB320/I additionally requires
`recover-dead-battery`, `stable_vdd: true` and `source_startup: true`. It starts with
read-only identification returning OK; it is not a general repair entrypoint for
an already unresolved sequence. The pre-recovery raw/configuration/profile,
target and supply evidence is saved before the readiness step and first write.
That step also requires a fresh coherent detached-port observation before the
first 0x45 write; supply readiness cannot substitute for current fixture evidence.
The operation uses the core's qualified 0x45=0x04, at least 30 ms plus 1 ms scheduling
margin, 0x45=0x00 and readback; the host requires confirmed typed completion and
fresh elapsed evidence. Reset requires COMPLETED and at least 95+1 owner ms.
Native traces check individual write ordering; host timestamps alone cannot prove
electrical timing. No runner raw write implements either sequence.

The normal reset plan cancels and expires a 1 ms owner deadline before any callback,
requiring NONE and zero callbacks. The host command deadline remains separate so
the exact terminal result can be taken. Failed/cancelled/late writes after possible
effect are failure paths: stop, preserve UNKNOWN/PARTIAL/INDETERMINATE and do not
retry reset/recovery/apply. Observing only one enabled termination control does not
prove aggregate ENABLED. Historical reset acceptance remains separate from current
read-only reconciliation proof and cannot be erased by an unrelated read.

Fault requires `nack`, `disconnect`, `power-cycle`, and exact `nack_code` and
`disconnect_code` values from `I2C_ERROR`, `I2C_NACK_ADDR`, `I2C_NACK_DATA`,
`I2C_TIMEOUT`, `I2C_BUSY`, `I2C_BUS`. Declare what the adapter actually reports;
generic errors do not identify a physical failure phase. The operator performs and
then removes each bounded fixture fault. The runner takes the failed result once,
invalidates locally and explicitly identifies/observes the restored target. It
never switches supplies or automatically retries a failed transaction.
After a source-capable original-part power cycle, previous base recovery readiness
is invalid: cleanup stays BLOCKED with manual typed-recovery facts. A clear 0x45 byte
and fresh identity cannot prove the historical procedure. This limitation cannot
be overridden by the initial base_recovery_complete declaration.
Before a base power-cycle action, the report checkpoints
`metadata.base_recovery_required=true`. That run fact survives new Session and
suite groups even if the fault plan safely finishes in sink-only UFP. A later
source-capable apply, including combined-plan work, cannot use old startup proof.
Only a separately selected, qualified typed recovery with the required wait and
completion/termination evidence clears it. Fresh identity, reads, reconciliation
and reset do not. Completed recovery can also establish proof absent from the
initial declaration; operator readiness and authorization remain required.

Console requires all three console actions and an application/backend arrangement
that can arm finite backpressure for the next help response. Release it within
the command deadline. Dropped output, stale frames, a new boot banner or changed
identity is failed evidence, not a reconnect success. MCU reboot is explicit; on
original parts `target_vdd_continuous: true` is additionally required and the
operator must attest continuous chip VDD at each step. If chip power also changed,
stop and select the separate original-part startup/recovery procedure.
Each old session restores its own local values and ends before the physical
transition. A new Session uses fresh begin/end nonces, expected firmware identity
and exact variant/address. It inherits no requests, tokens or local baseline.
Native zero-write callbacks and new host subprocesses model this behavior without
qualifying USB hardware. The serial backend has no portable bounded-open primitive;
late return fails, and its open/reset limits remain reported.

The Session command API's optional keyword `expected_code` preregisters one exact
managed terminal outcome before admission, including deliberate TIMEOUT/CANCELLED,
I2C faults or read-only reconciliation mismatch/unknown. It is not available on
step/cancel/result/take. The actual failed payload/detail/effect are saved unchanged
beside the expectation. A matching expected rejection is successful negative-test
evidence; unexpected OK/error, protocol loss, effects, timing or cleanup defects
still prevent PASS. Existing commands default to required OK. No prior FAIL check
can be replaced by passing cleanup or a fresh session.

Portless planning remains incomplete hardware evidence (exit 2):

```text
python tools/tusb32x_hil_runner.py --dry-run --variant tusb320lai --address 0x47 --suite reset-termination --suite fault --suite console --run-timeout 1800 --out build/recovery-plan
```

For real execution use the earlier operator-supplied port/identity variables and
the actual fixture declaration. No port, COM name, SHA, supply measurement or trace
in these examples is claimed as executed. Every mutation/physical-action intent
is checkpointed before work. `manual_reconciliation` gives current owner facts
when cleanup is blocked; saved failure, residual effects and interrupted cleanup
remain independent (exit 1 failure, 2 incomplete, 130 interruption).
