# Design decisions

These decisions explain the constraints behind the [public API](api-contracts.md),
[CLI](CLI.md) and [fixture runner](hil-runner.md). Update the relevant decision
when changing behavior. Put commands and results in [validation](validation.md).

## One owner and one operation

- The application owns the bus, serialization, monotonic clock, interrupt
  signaling and power policy. Callbacks borrow buffers synchronously. A
  terminal callback can contain several bus phases under one aggregate
  timeout. Core code cannot prove bounds for an arbitrary backend.
- One active operation and one retained terminal result avoid a hidden
  queue. Admission returns `IN_PROGRESS`. An instance-local token prevents
  delayed commands from operating on replacement work. Taking a result
  reports delivery, while the copied status and effect describe the operation.
  Diagnostic reads and writes have a separate single-callback limit.
- `poll` bounds the number of callback attempts. A successful callback
  provides no elapsed time, so the owner supplies a fresh timestamp before
  successful publication or a new wait. Keep the 1 ms clock margin separate
  from the TI minimum and the immutable operation deadline. A failed
  callback retains the backend detail even when completion time is unknown.
- The [shared-bus example](integration.md) demonstrates independent device
  owners. Only one configuration owner may rely on cached controls for a
  given device. Another writer, power loss or target replacement requires
  explicit invalidation and a fresh observation.

## What a successful read proves

- Binding validates inputs locally. Initialization identifies and observes
  without writes. The selected variant determines addresses, identity checks
  and register access. A matching signature can be shared by multiple parts.
- Keep desired, observed and verified settings separate. A verified mismatch
  can establish the actual configuration while reporting that it differs
  from the requested one. Reconciliation reads and compares. It never replays
  a role change, reset or recovery sequence.
- Apply changes only where actual and requested settings differ. Compose
  mixed-access writes from proven controls. Preserve the observed duty and
  accessory settings during IRQ acknowledgement. A no-op apply still verifies.
- A failed write, cancellation, timeout or shutdown may leave hardware changes.
  Track uncertain writes, mode settling, reset acceptance and recovery history
  independently. A later unrelated read cannot settle any of them.
- Use one fixed `09/08/09` port observation. A changed bookend invalidates
  dependent interpretations. Preserve raw bytes and acquisition time. The
  caller checks validity and age. Reading a latch does not acknowledge it,
  and a coalescing latch cannot count every event.
- Transport counters include diagnostics. Managed health filters that evidence
  and never starts retries or prevents a legal operation. Resetting statistics
  cannot change configuration trust or consume a result.

The [device guide](device-behavior.md) and [register map](register-map.md)
explain exact sequences and write restrictions. The [variant matrix](variant-matrix.md)
identifies unresolved TUSB322I controls. Equivalent DRP codes describe a
mode but do not grant permission to write an unproved encoding.

## Application and console boundaries

The shared CLI uses the same operation engine as ordinary C++ callers.
Local staging does not publish device settings. Each owner turn permits one
poll, including an explicit step with automatic stepping enabled. A marker
has its own acknowledgement. A retained result is released only after
the required output can be reserved. Output loss invalidates session evidence.

The [Wire](arduino-transport.md) and [native IDF](idf-transport.md) adapters
have different SDK locking and failure behavior. Their pinned configurations
require serialization covering the entire controller. When a failed receive
may leave backend state unsafe, retire the controller. An elapsed-time check
after return cannot bound a preceding indefinite wait. Host recording backends
exercise these decisions without establishing physical timing.

Primary adapter counters distinguish writes from combined callbacks. They
exclude initialization of the underlying bus and work on a secondary device.
The Arduino application closes command input on suspected USB receive loss.
It can still service existing work and drain output. A saturated queue
cannot establish that a complete command was received.

## Session and fixture boundaries

The runner verifies firmware identity and correlates each command, marker,
operation token and terminal record. A host checkout cannot identify flashed
firmware. A reconnect starts a new framing domain without old tokens or
permission to replay local settings. One deadline covers the run.

Negative fixture cases choose an expected terminal status before admission.
Save the original result, hardware effects and cleanup obligation even when
the expected failure is observed. A planned power cycle invalidates base-part
recovery readiness across sessions. Only a new qualified recovery clears
that obligation. Console reboot tests on base parts require continuous VDD.

## Distribution and verification

- `library.json` owns version metadata. Consumers build the C++17 target
  without invoking Git, Python or a framework. Firmware identity is generated
  separately and remains unknown for an extracted archive.
- Two explicit manifest allowlists define package contents. The trusted
  checkout decides what may be extracted. Validate paths, types, sizes and
  content before extraction. Build a consumer in a renamed directory and
  inspect actual compiler dependencies, since declared search paths alone
  cannot exclude an accidental checkout header. This check runs trusted
  CMake code and does not sandbox arbitrary archives.
- Use one CTest registration and one validation label per suite. Compare
  the test inventory with executed JUnit results. Require visible API
  documentation and negative fixtures as well as a warning-free Doxygen run.
  A linked image, a host model and an electrical measurement answer different
  questions and require separate evidence.

## Termination evidence after base recovery, 2026-12-29

The base TUSB320/I has one disable bit, so a known termination state already
identifies the expected 45 bit 2. Compare against that state after recovery.
Keep the last complete profile intact for history and the protected-bit
write permission separate. Extended 320 parts still need both profile bits
because either control can produce DISABLED. No extra cached image is needed.
Publishing a matching profile preserves an existing base DISABLED proof
even when recovery remains unresolved. In that case the observation cannot
establish a new proof, clear the recovery obligation or enable writes.

## Fixture evidence from one response, 2026-12-29

Each fixture decision uses the CONFIG and observed PROFILE in one correlated
reply. Compare applicable settings with the selected part's encodings.
Preserve legitimate differences from staging, desired and applied settings.
A complete historical image must be internally consistent, but recovery may
have established a newer termination state. Require the aggregate to agree
with the controls when evaluating a current profile. Keep the failing reply
and stop on a known contradiction. A second query could hide it.

Check known fields before classifying missing proof. Even a partial reply
can disprove a setting. Compare the aggregate with the controls whenever
configuration is KNOWN. Only fixture sessions check the observed records
that accompany local staging. The session still owns framing and staged
readback. A failing reply stays in the report through error cleanup.
