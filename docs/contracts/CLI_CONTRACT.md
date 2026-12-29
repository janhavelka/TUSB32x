# Concrete CLI and runner contract

The [CLI guide](../CLI.md) lists the supported commands and wire format.
Keep help, the C++ command table, [Python schemas](../../tools/tusb32x_cli_contract.py)
and executed transcript tests in agreement. Use the same processor for
Arduino and ESP-IDF. The [runner guide](../hil-runner.md) defines session
ownership, evidence and verdicts.

## Files and ownership

`examples/common/Tusb32xCli.cpp` parses and dispatches commands.
`Tusb32xCliOutput.cpp` formats records and help. `ConsoleBuffer.h` owns
bounded input and output storage. The Arduino and IDF applications supply
their own `BoardConfig.h`, serial I/O, clock, board resources and backend
counters. Keep `tusb32x_cli::Cli` shared and host-buildable. The
[Python contract](../../tools/tusb32x_cli_contract.py) checks the real
processor against independently maintained command and record definitions.
The C++ command rows name payload record types. The schemas define their
keys. Callback limits apply per poll or raw handler. TX/RX byte limits
apply per callback.

## Grammar and routing

Follow the [command and alias table](../CLI.md#implemented-commands).
Names are lowercase ASCII. Commands that read the cache, stage local values,
perform raw I²C or start managed work have distinct effects. Opening the
console does not apply settings.

Staging validates applicable fields and documented
values; write permission is a separate apply check against proved actual state.
Thus TUSB322I may stage a valid current category, including its observed category
so other supported changes can proceed; changing that advertisement still rejects
at apply while its access wording is unresolved. Missing or reserved actual
evidence cannot be assumed equal. Address discovery and bus scans
are outside this CLI. Do not import general-call reset, sensor calibration or
USB PD rows.

Repeated watch/stress sampling, register dumps and fixture suites belong to the
host runner. It issues bounded sequences of the ordinary commands above, consumes
each matching terminal result explicitly, and records run statistics on the host.
Before a plan, require no active or retained operation owned by someone else;
report that prerequisite instead of cancelling or taking another owner's result.
Capture local staging, automatic stepping and output settings before changing
them, and restore those local values after the plan when the session is still
valid. Local restoration never applies a hardware profile. A lost session records
unrestored state rather than replaying commands against an unverified session.
Firmware has no bulk diagnostic scheduler, second run ID, aggregate
result slot or hidden child-result consumption. This keeps every device feature
available through the same one-operation routes used by ordinary C++ owners.

Hardware-changing command names already express the requested action. Do not add
repeated `confirm`, arm/confirm cycles or conversational permission gates to normal
`apply`, `reset`, `irq ack` or register commands. Help identifies their effects;
automated mutation suites require explicit fixture/suite selection. Board-power
and bus-recovery actions need their own explicit application contract and are not
implied by these commands.

The CLI formats the return value of the shared `decodeRegister` function.
Single-byte decoding describes field encodings; it cannot establish cross-register
attachment, current/accessory applicability or a complete configuration snapshot.
Do not duplicate silicon field conversion in the CLI, include private `src/`
headers, or construct a fake transport merely to interpret a supplied byte.

## Staging, applied state and IRQ acknowledgement

Maintain separate CLI staging, core retained desired and driver-observed/applied
evidence. Name their generations in output. There is no second CLI committed
profile and no profile commit command. Successful staging means local acceptance
only; accepted startApplyProfile captures the candidate as core desired. An
admitted job means ACTIVE, not hardware completion. Report hardware success only
from the matching terminal result and verification evidence.

Example: applied duty is 50%, staging changes it to 30%, and an IRQ is pending.
`irq ack` must preserve the observed/trusted applied RW fields in register 0x09;
it must not copy 30% out of staging or desired settings into the ACK write. An
unrelated settings write must compose W1C=0 and must not clear the latch. If a
safe applied/observed value is unavailable, perform the documented bounded read
or reject the write; never guess. Test desired!=applied, trust unknown, an IRQ
arriving between read/write, and failure after the ACK write. TUSB322I VCONN-fault
RCU means Read/Clear/Update; it does not establish read-to-clear behavior. Verify
clear/update semantics independently and gate unsupported actions while wording
is unresolved. Preserve raw fault evidence without promising a read clears it.

Invalid syntax, unsupported feature, busy owner or stale token leaves staging,
desired/applied generations, caches, retained result and callback counters unchanged
by that command handler. Already-admitted work may independently advance through
the turn's automatic poll. Cached/pure handlers have the same no-I2C scope; they
do not suspend existing work. Zero-delta handler tests use an idle driver or
disable automatic stepping, and separate tests prove automatic work still
progresses under cached/rejected command traffic. A raw
write can invalidate trust even when its callback reports failure. Subsequent
successful unrelated reads do not restore profile trust.

## Bounded parser, console and appearance

Use fixed storage: 192-byte line including terminator, at most 12 tokens, maximum
32 payload bytes per token plus storage for its terminator; help output is
incremental. Timeout arguments are
decimal 1..2147483647 ms, default 1000 ms, translated once into the chosen
uint64_t owner deadline using its validated half-range/modulo arithmetic,
including natural rollover. Callback timeout remains clipped
to remaining time. Host-runner counts are 1..100000 and intervals 1..3600000 ms;
validate a finite whole-run host deadline with checked arithmetic. Byte/address
values accept decimal or `0x` hex; other numbers have documented bases. Reject signs on unsigned values,
overflow, octal assumptions, NaN/infinity, junk suffixes, extra tokens, empty
required values and nonexact booleans/enums.

CRLF is one terminator. Backspace edits valid bytes only. Overflow, NUL or illegal
control bytes poison the entire line until newline: deleting the bad byte must
not turn malformed input into a mutation. Feed at most 64 input bytes and execute
at most one complete command per owner turn; stop remains responsive. Keep no
unbounded line queue. Report rejected complete commands rather than silently
overwriting a pending command.
Use one owner-poll call site per turn. Dispatch selects an explicit job-step
budget or the automatic budget, then that call site polls at most once. An
explicit zero budget suppresses automatic callbacks for the same turn.
Local-command callback counts describe the handler; core JOB/RESULT counts
describe its operation. Do not attribute an older automatic job's transfer to
the cached or rejected command merely because they share a loop turn.

The output queue holds 8192 bytes. Each formatted record uses up to 512
bytes including its final NUL. Each owner turn may offer at most 256 bytes
in one nonblocking backend write. Drop whole records on overflow, increment
saturating dropped-byte/record counters, and emit an output-loss marker when
space returns. A machine record is never truncated into plausible success.
Terminal results remain queryable even when their announcement is dropped.
Before `result take`, reserve space for its complete bounded response, including
the copied RESULT and END, before releasing the core slot. If that space is not
available, leave the slot intact and report output loss/rejection when space
returns; do not defer a destructive take or add a second retained result cache.
Output loss inside a runner response invalidates that response. A disconnected
USB host must not stall polling, cancellation, transport deadlines or teardown.

See [presentation rules](../CLI.md#bounded-console-and-presentation) for
formatting and color. The machine format is independent of these settings.

## Machine records and result ownership

Use newline-delimited ASCII `TUSB <TYPE> key=value ...` records, schema version 1,
fixed keys per type, no duplicate keys, no ANSI within records. Symbolic error
names match `Err` exactly; signed detail is preserved. Avoid arbitrary strings in
values: use bounded fixed tokens or separate human messages. The host strips ANSI
only around human output. Check the schema for each type. Missing required keys,
duplicate keys and contradictory terminal records fail schema validation.

Every complete input line, including rejected commands, receives an increasing
nonzero uint64 `request` within the example session. Unknown commands, malformed
commands and poisoned lines use `command=invalid`; never echo arbitrary input
as a canonical command ID. Use the reserved `nonce=none` before the first marker.
At request-counter exhaustion, stop accepting commands, preserve current work
and results, and report session exhaustion; never wrap or silently reset IDs.
`hilmark <nonce>` echoes exactly the validated nonce and associates it with later requests until
the next mark; it does no I2C. An admitted job retains its original request/nonce
even when later input changes the marker. A runner uses
fresh begin/end markers and verifies the expected request, canonical command and
operation token within that frame. Cache queries receive their own request IDs;
result payloads also carry `origin_request` to identify the operation being
reported. Check request monotonicity on ACK/MARK records that acknowledge new
input lines. JOB/RESULT/END for an older admitted request may follow a newer
request's response: for example, apply request 24 may finish after job status
request 25. Correlate those records with the saved origin/token instead of
calling them request regression. A regressed new-input ACK/MARK, new boot banner,
identity change, session exhaustion or framing loss invalidates the runner
session. Do not claim the host revision proves firmware.

See [machine records](../CLI.md#frozen-machine-records) for required fields,
order and limits. Test each record's maximum with
32-character nonces, full-width integers and longest legal enum names, including
the newline and C terminator in its storage bound. Split an oversized schema
into explicit record types instead of truncating values. An admission ACK is sent
before owner stepping; later JOB/RESULT describe the evolving configuration. Preserve the
start API's `IN_PROGRESS` on admission: it is expected progress, not a runner
failure. An `OK` staging ACK means local acceptance only. `HardwareEffect`
NONE/CONFIRMED/PARTIAL/INDETERMINATE, configuration
state and terminal operation state remain separate. A cancelled result may still
have CONFIRMED or INDETERMINATE effects. Callback failures and whole-job deadline
expiry preserve their distinct `I2C_TIMEOUT` versus `TIMEOUT` statuses.

PORT uses the baseline's raw/typed validity masks and exact enum names; there is
no whole-snapshot `valid` shortcut. NOT_APPLICABLE is a valid interpretation of a
detached observation. Use `observed_time_valid=0 age_ms=unknown` when no supported
observation time exists; do not calculate age from a default zero timestamp.
Include the snapshot's `invalidated` flag. Historical valid fields/time may
remain visible after invalidation; consumers require `invalidated=0` plus each
field's validity bit before using them as current port evidence.

ACK is an input-action response; END closes that request. Each input line has
one ACK, except hilmark uses MARK as its acknowledgement; do not emit both for
the same marker request. A local staged command has ACK/END immediately.
Raw Sync handlers use ATTEMPTED whenever a terminal callback was invoked, including
I2C_* failure, and report END callbacks=1. Local raw rejections use UNCHANGED and
callbacks=0. A failed raw write can change hardware/trust; it is not unchanged.
Admitted work has an IN_PROGRESS ACK and its END only
at terminal completion, after RESULT. A failed admission has a typed END and no
token or terminal operation result. A later cancel/status/result request has its
own END and cannot close another request by accident. All aliases normalize to
the same command ID; use fixed dotted IDs for subcommands where needed, such as
`job.step` and `result.take`. `result.take` END with OK reports successful result
delivery; its copied RESULT may still contain FAILED/I2C_TIMEOUT. Runner verdicts
read the payload outcome rather than treating delivery success as hardware success.

One admitted operation produces exactly one spontaneous terminal RESULT and one
END for its original request. A `result` query may repeat the retained payload,
with its own request and the same origin/token, and is not another completion.
`result take <token>` emits the copied payload and releases that exact slot;
wrong/stale tokens do neither. The runner consumes results explicitly before
the next operation; firmware never clears a result to make room. Record no bus
transaction/byte count unless the backend supplies it; tracked callback attempts
always include diagnostic and initialization traffic.

## Required execution tests

Use `test/cli/test_cli.cpp`, `test/console/test_console.cpp` and a persistent
`test/cli/cli_host.cpp` fixture linked to the actual shared sources and scripted
transport. Test each canonical/alias/help route against state, output and exact
callback deltas; execute Arduino/IDF adapters against that same contract. Use
`tools/test_cli_transcript.py` for the Python-to-live-C++ path. Validate positive
and deliberately broken records, malformed lines, output backpressure, token
reuse, interleaved old-job completion/new-query responses, request exhaustion,
pre-marker/invalid-command records, zero/one/N callback budgets, retained results
and failed take-response reservation, manual step with auto enabled without a
second poll, staged-versus-applied IRQ
ACK, unsupported variants and cancellation with uncertain effects. Static guards
supplement these tests; a matching command string is not proof of behavior.
Test explicit evidence forgetting versus denied/implicit target changes, borrowed
handle/address mismatch, foreign-result protection and local runner restoration.
Test atomic LAI/0x47 to base/0x60 and reverse changes, candidate staging reset only
on variant change (including old extended 118 ms/base 133 ms selections),
incompatible address omission, retained-evidence gates and
complete state preservation when any validation fails.

Document every C++ CLI/console/helper public contract with Doxygen in the source,
including bounds, output callbacks, cached/live effects, lifetime and thread/owner
requirements. Add Python module/function docstrings for grammar and evidence
validation. Keep README links, CHANGELOG, the CLI reference, command
coverage and validation evidence current.
