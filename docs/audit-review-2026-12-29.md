# TUSB32x audit review, 29 December 2026

**Two software issues were reproduced at [`b407b51`](https://github.com/janhavelka/TUSB32x/tree/b407b5121524ff45b1e74867d7bda553846a3bcb).**
Both surfaced while checking the limits of earlier fixes. The first can give
an application stale termination information. The second can give an operator
a false PASS. Neither reproduction involved a physical device.

The [December functional audit](functional-audit-2026-12-25.md) listed **zero**
defects. Its 57 directly launched native tests were a subset of the 76 Windows
registrations. Only that report and AGENTS.md changed between its `e500b7f`
and the reviewed tree. Its conclusion describes what that review found.

The four October implementation reports contain **27 findings**. Of these,
19 describe failures that have been fixed, 3 identify gaps in test coverage
that have been filled, and 4 concern documentation. The remaining finding
concerns hardware qualification, which is still open. The tables below follow
the original order.

The review also covers 120 entries in the execution records and 37 items
from the preparation reviews. These include repeated concerns, reviews with
no defect and test improvements. Adding the counts would overstate the
number of distinct problems.

- [Software issues, reproductions and corrections](#open-software-issues)
- [The 27 published findings](#published-implementation-findings)
- [Additional findings in the execution records](#additional-findings-in-the-execution-records)
- [Preparation findings](#preparation-findings)
- [Silicon claims and outside implementations](#silicon-claims-and-outside-implementations)
- [Local verification](validation.md#review-of-audit-findings-2026-12-29)

<a id="open-software-issues"></a>

## Software issues and corrections

Both corrections were implemented on 29 December 2026. See the
[validation record](validation.md#audit-corrections-2026-12-29) for the later
checks. The following reproductions describe the entry revision.

### 1. A diagnostic read can preserve the wrong termination state after recovery

**Fixed on 29 December 2026.** The [permanent regressions](../test/test_reset_recovery.cpp)
now pass all 16 combinations and check cancellation before publication.
The independent recheck on 29 December also corrected loss of DISABLED
when a matching managed profile was published after a recovery mismatch.
The recovery obligation remains open until explicit success.
The table below preserves the original failing observations.

**Reproduced with simulated TUSB320 and TUSB320I callbacks.** After a successful dead-battery
recovery the application can read `0x45 = 0x04` and still see `ENABLED` in
both `configurationSnapshot()` and `diagnostics()`. Even an unchanged device
can lose valid evidence when a repeated `0x00` read yields `UNKNOWN`.

[Recovery verification](../src/TUSB32xOperations.cpp) (lines 827–835) records
the current state from bit 2. It correctly preserves the older complete
profile. Later, `readRegisterSync` calls `observeControl` (lines 555–566),
which compares the new bit to that **older profile**. The two references can
differ. The [procedure](device-behavior.md) requires contrary evidence to
revoke the current conclusion immediately. The earlier
`partialTerminationContradictionWithoutTrust` regression starts with a
complete profile and misses this separate source of evidence.

| Last complete 45 | Recovery readback | Next raw 45 | Actual state | Expected state |
| --- | --- | --- | --- | --- |
| 04 | 00, OK | 04 | ENABLED | UNKNOWN |
| 04 | 00, OK | 00 | UNKNOWN | ENABLED |
| 00 | 04, CONFIGURATION_MISMATCH | 00 | DISABLED | UNKNOWN |
| 00 | 04, CONFIGURATION_MISMATCH | 04 | UNKNOWN | DISABLED |

These are hexadecimal bytes. Each row failed on each base variant. All eight
controls with identical historical and recovery bytes behaved as expected.
Four cases kept a stale state despite contrary evidence. Four lost valid
evidence despite a matching read.
Configuration remained untrusted. No forbidden write or physical change was
demonstrated.

To reproduce, use a fresh [reset fixture](../test/test_reset_recovery.cpp)
for each combination of `PARTS[0]` and `PARTS[1]`, and each of `00` and `04`
for the three inputs. The following is the body of one case inside that fixture's
translation unit. The scripted writes are `04` then `00`, with the existing
owner wait between them.

```cpp
Fixture f(part);
f.initialize(0x30, initial);
f.recoveryScript(initial, finalByte);
const auto token = f.start(true);
CHECK(f.finish(token).is(finalByte == 0 ? t::Err::OK : t::Err::CONFIGURATION_MISMATCH));
const auto result = f.take(token);
CHECK(f.bus.complete());
f.clearBus();
f.bus.read(part.address, 0x45).rx[0] = next;
uint8_t value = 0xff;
CHECK(f.device.readRegisterSync(0x45, value).ok() && value == next && f.bus.complete());
const auto expected = next == finalByte ? result.configuration.terminationState
                                        : t::TerminationState::UNKNOWN;
CHECK(f.device.configurationSnapshot().terminationState == expected);
CHECK(f.device.diagnostics().terminationState == expected);
```

**Correction criterion.** On the two base parts, compare a subsequent
`45[2]` to the latest independent termination proof. Preserve the historical
profile, the existing two-control checks on later parts, and the unresolved
recovery history after a mismatch. A scalar read cannot complete recovery.

### 2. The fixture runner accepts contradictory register and profile evidence

**Fixed on 29 December 2026.** The [fixture tests](../tools/test_tusb32x_fixtures.py)
and [compiled CLI replay](../tools/test_cli_transcript.py) require a conflicting
45 byte to fail with exit 1, no mutation requests and zero data writes.
Missing proof remains BLOCKED with exit 2. The unchanged orientation control
still applies and restores the profile. Both evidence checks and cleanup
now use correlated responses.

**Independent recheck, 29 December 2026.** A known conflict could survive
alongside an unrelated missing field or in a reply used only for local
staging. The runner now rejects both cases, checks termination in KNOWN
post-reset replies and retains the failing response through cleanup.
See the [additional reproductions](validation.md#independent-recheck-2026-12-29).

**Confirmed false PASS on the simulated LAI orientation plan.**
The [runner guide](hil-runner.md) requires known raw CONFIG bytes to agree
with the observed PROFILE before writes. In
[`profiles()`](../tools/tusb32x_hil_fixtures.py) (lines 231–254), the mask,
availability and presence checks work. `_controls_consistent` compares two
fields within PROFILE. It never compares them to `CONFIG.raw45`.
The [decoder](../src/TUSB32xCodecs.cpp) and
[TI SLLSEQ8D, Table 11, p. 20](https://www.ti.com/lit/ds/symlink/tusb320lai.pdf#page=20)
identify bit 2 as the Rd/Rp disable control.

| CONFIG.raw45 sent to the runner | Observed PROFILE | Verdict / exit | Mutation requests | Simulated data-write callbacks |
| --- | --- | --- | ---: | ---: |
| 0, unchanged control | `rd_rp=on disable_rd_rp=0` | PASS / 0 | 2 | 6 |
| unknown | Same | BLOCKED / 2 | 0 | 0 |
| 4, bit 2 set | Same | **PASS / 0 in error** | 2 | 6 |

Replay the orientation case from
[`exercise_fixture_plans`](../tools/test_cli_transcript.py) with
`tusb32x_cli_host --fixture 1 --fixture-state <state> --trace <trace>`.
Use the existing `ScriptedPhysicalFixture` and `SessionFixtureIo`. Before
fragmenting each complete response line for the session, replace
`raw45=0` in CONFIG with the selected value. Keep the profile, masks,
expectations and callbacks unchanged. Count `W` entries in the trace.
Both passing runs executed 12 operations. The two requests were apply and
restoration. No evidence suggests the unmodified C++ CLI emitted the conflict.

A shorter independent replay uses `FixtureExecutionTests.make_session()` in
[the Python fixture suite](../tools/test_tusb32x_fixtures.py). Set the peer's
`response_hook` as below, run `execute(fixture)`, inspect the saved
`fixture_profile` and exit, then run test cleanups. This peer models one
write per changed apply, so its counts are two, zero and two respectively.

```python
def change_config(command, rows):
    return [dict(row, raw45="4") if row["type"] == "CONFIG" else row for row in rows]

fixture[1].response_hook = change_config
```

**Correction criterion.** Require the applicable persistent fields of the
reported bytes to agree with the observed profile before accepting it as a
baseline or cleanup proof. The contradictory case must stop before apply
and preserve the conflicting values. Keep live status bits and equivalent
variant encodings separate from persistent settings.

## Published implementation findings

**Fixed** means a real earlier failure has a correction and supporting
code or tests. **Coverage** identifies missing tests or weak assertions.
**Documentation** identifies a correction to a claim. **Limited** gives
the exact boundary of a valid result. The identifiers in each table refer
to the source report's row order.

### CLI, stages 20–22

[Original four findings](audit/cli-20-22-review.md) · `6d99a29` → `eba12f2`.

| Row | Finding | Disposition and evidence |
| --- | --- | --- |
| 1 | Repeated help headings | **Fixed.** Rows are grouped into nine contiguous topics. `setupAndAppearanceContracts` checks order and membership. This affected presentation. |
| 2 | Extra records after a local request closed | **Fixed in the Python transcript reader.** `PersistentHost` tracks request closure through EOF. `exercise_terminal_ordering` rejects duplicate END and late payloads while allowing a different pending job to finish. No duplicate firmware completion was established. |
| 3 | A manual step could pass without doing the expected read | **Coverage.** `check_cli_contract.py::_route` gives the job time to survive draining, measures exactly one callback and cancels it. A zero-budget step remains legal. |
| 4 | Take before announcing completion lacked a congestion case | **Coverage.** The eight-record reservation already existed. `unannouncedCompletionTakeReservation` verifies that insufficient capacity leaves the result pending. |

### Adapters and applications, stages 23–25

[Original seven findings](audit/review-23-25.md) · `7f23b90` → `4445cdc`.
Evidence comes from the actual [Wire adapter](../examples/arduino/Tusb32xWire.cpp),
[Arduino application](../examples/arduino/ExampleApp.cpp),
[IDF adapter](../examples/esp_idf/Tusb32xIdf.cpp) and their host fixtures.

| Row | Finding | Disposition and evidence |
| --- | --- | --- |
| 1 | Zero Wire budget returned the wrong error | **Fixed.** `localRejections` checks both otherwise valid callbacks return I2C_TIMEOUT without starting a transfer. |
| 2 | A successful Wire begin could adopt an existing bus | **Fixed within the setup contract.** `i2cIsInit(0)` precedes begin. `existing-bus` checks no begin, transfer or end. The check relies on exclusive setup and HAL ownership information. |
| 3 | Failed teardown discarded ownership | **Fixed.** `releaseWire` retains failed cleanup evidence and attempts release once. See `end-failure` and `cleanup-failure`. |
| 4 | GPIO reassignment could disable the USB console | **Fixed for the supported boards.** Compiled SDA 19 and IRQ 20 cases exercise conflict rejection before setup. This does not qualify arbitrary board routing. |
| 5 | Unsupported clock and rate choices | **Fixed, limited to the audited SDK configuration.** S2 REF_TICK at 400 kHz can underflow the timing calculation. Native IDF requires the default clock. Both adapters enforce 100–400 kHz. The lower bound is an adapter restriction. |
| 6 | 400 ms example at 100 Hz | **Documentation.** The stated 10 ms phase and 2 ms overhead give a 522,002 µs envelope at 100 Hz. The [IDF guide](idf-transport.md) uses 600 ms. Both tick fixtures check the boundary. This is a budget calculation. |
| 7 | Portable helper tests missed application setup and cleanup | **Coverage.** The original ten real application scenarios exercise setup, cleanup and console ownership against recording backends. Two later queue tests are separate. |

### Ordinary owner and sessions, stages 27–28

[Original review](audit/review-27-28.md) · `e1e79e6` → `aca4631`.
Stage 27 reported no defect. The [simulated owner](../examples/host/basic/main.cpp)
and [scheduling tests](../test/test_owner_scheduling.cpp) exercise token ownership,
the callback lifetime and separate delivery and payload outcomes.
The ten stage 28 rows refer to the [session](../tools/tusb32x_hil_runner.py),
[artifacts](../tools/tusb32x_hil_artifacts.py) and their
[session](../tools/test_tusb32x_hil_runner.py) and
[storage](../tools/test_tusb32x_hil_artifacts.py) tests.

| Row | Finding | Disposition and evidence |
| --- | --- | --- |
| 1 | Direct caller could omit the final marker | **Fixed.** `end_marker` starts NOT RUN and only verified closure passes it. Session test near line 1267. |
| 2 | Missing original JOB accepted | **Fixed.** Original JOB, RESULT, RESULT_DETAIL and END must correlate with request, origin and token. Test near 1073. |
| 3 | Parser rejected a valid malformed-command reply | **Fixed.** Only the exact zero-token, zero-callback INVALID_PARAM exchange is accepted for the invalid route. Tests near 709 and 735. |
| 4 | Matching text could conceal unusable saved staging | **Fixed.** Check variant, availability, applicable mask and values before editing and after restoration. Tests near 1214 and 1250. |
| 5 | The specific field being edited might be absent | **Fixed.** The setter requires its own saved bit before intent or transmission. Test near 1234. |
| 6 | A second cleanup could hide contradictory readback | **Fixed.** Failed verification invalidates the session and checkpoints the failure. Test near 1277. |
| 7 | Expiry before I/O could leave a session usable | **Fixed.** Expired established calls record the lost session and owned obligations without another write. Test near 854. |
| 8 | Summary failure left a successful JSON verdict | **Fixed with a storage limit.** Save failure remains sticky. One corrective JSON replacement is attempted. If storage rejects both writes, old PASS bytes can survive while the process reports failure. Storage tests near 282 and 355 cover both outcomes. |
| 9 | Interrupt during final save went unrecorded | **Fixed.** Exit 130 and one last save attempt, without replaying serial work. Test near 2080. Persisting the correction still requires working storage. |
| 10 | Interrupt after closure or successful take | **Fixed.** Protected checkpoints preserve completed delivery and invalidate the session on interruption. Tests near 1322 and 1340. |

### Final core review, stage 37

[Original three findings](final-audit.md) · `bdfcc14` → `e12ecb7`.

| Row | Finding | Disposition and evidence |
| --- | --- | --- |
| 1 | Stale peer inventory and FieldCore revision | **Documentation.** [Library comparison](library-comparison.md) dates the refresh and lists the changed scope. A historical local inventory says nothing about today's remote state. |
| 2 | Protocol matrix named `validateBinding` | **Documentation.** [Config.h](../include/TUSB32x/Config.h) and [the implementation](../src/TUSB32x.cpp) use `validateDriverConfig`. The [matrix](protocol-conformance.md) agrees. No alias is needed. |
| 3 | Board timing, attachment and SDK overhead unqualified | **Limited, still open for hardware.** Host callback and synthetic timing evidence cannot establish electrical behavior or a worst-case preemption bound. See [hardware validation](hardware-validation.md). |

### Final integration review, stage 38

[Original three findings](final-audit.md) · `e12ecb7` → `732026b`.

| Row | Finding | Disposition and evidence |
| --- | --- | --- |
| 1 | Missing primary counters blocked readonly and soak | **Fixed.** Both applications supply `callbackCounters`. This is the same gap reported in stages 35–36. [The runner](../tools/tusb32x_hil_plans.py) blocks missing counters or saturated primary writes. Saturated write-read counts alone do not defeat the no-data-write check. Other devices and physical bus traffic remain outside this proof. |
| 2 | A truncated USB command could become executable | **Fixed for modeled SDK queue exhaustion.** The sole reader checks the 256-byte queue before and immediately after dequeue, then fences input on suspected loss. `rx-overflow` and `rx-overflow-after-read` cover both windows. General link loss, disconnect and reconnection remain unqualified. |
| 3 | Stale progress, introductory wording and counts | **Documentation.** The historical 74-test handoff predates `f8a91b6`, which added two fuzz registrations. The current [test guide](../test/README.md) lists 76 on Windows and 75 elsewhere. |

## Additional findings in the execution records

The [implementation log](implementation-progress.md) and
[validation record](validation.md) include reviews that have no separate
findings file. Some corrections landed during development. For those rows,
the named tests or code establish the current behavior. A recorded failure
of a deliberately altered implementation establishes a coverage gap only.

### Core and owner

See the [protocol matrix](protocol-conformance.md), [owner tests](../test/test_operations.cpp),
[profile observation](../test/test_profile_observation.cpp),
[application](../test/test_profile_application.cpp), [recovery](../test/test_reset_recovery.cpp)
and [port](../test/test_port.cpp) cases.

| Stage | Reported issue | Current disposition |
| --- | --- | --- |
| 9 | Terminal callback, scratch receive and identity review | No defect reported. `framingTimeoutsAndScratch` and `normalizedStatusesAndAcceptance` check failure boundaries. |
| 10 | `DE → 56` appeared to permit a write during reset | **Reject that interpretation.** [The codec test](../test/test_codecs.cpp) separates arithmetic from permission. Actual DE returns CONFIGURATION_UNKNOWN. Settled D6 permits 56. |
| 10 | Preserving internal bits seemed to authorize arbitrary 45 writes | **Reject.** The arithmetic examples preserve bits. `internal45QualificationAndStagedControls` checks the independent write gate. |
| 10 | Detached direction from a single byte | **Narrow.** A field code can be decoded without claiming an applicable live direction. `independentStatusEncodings` checks paired meaning. |
| 11 | Unrelated reserved field erased termination evidence | **Fixed** in the initialization path. See `independentTerminationEvidence`. |
| 11 | Matching identity published before a fresh time sample | **Fixed.** `identityPublicationNeedsFreshTime` checks positive proof. Adverse evidence can revoke trust sooner. |
| 11 | Rebind and clear init might erase a pending reset | **Coverage** in `9211324`. `resetEvidenceSurvivesReinitialization` preserves uncertainty even when identity succeeds. |
| 11 | Wrong bind validation error in Doxygen | **Documentation.** Invalid binding configuration yields INVALID_CONFIG. |
| 12 | Changed disable bit followed by interruption | The earlier fix covered the complete profile. Issue 1 adds the post-recovery case. |
| 12 | Matching identity followed by failed revision read | **Fixed.** `failedInitializationAndIdentity` checks preservation of historical evidence. |
| 12 | Reserved field could obscure reset settling | **Fixed.** `resetCompletionWithReservedProfile` keeps those decisions separate. |
| 12 | Decoders tested without checking complete published settings | **Coverage** in `724b766`. `completeProfilePublication` verifies raw values, typed fields and generations. |
| 13 | Interrupted base mode change lost transition evidence | **Fixed.** `interruptedBaseModeEvidence` checks the retained obligation. |
| 13 | In-flight apply overwrote prior terminal diagnostics | **Fixed.** `activeApplyPreservesTerminalDiagnostics` checks effect, kind and status. |
| 13 | Successful UFP transition untested | **Coverage** in `a6bcccf`. `ufpAndSettingsOnlyPlans` checks literal writes. |
| 13 | Ordinary 0A writes without a role change untested | **Coverage** in the same case, including a standalone disable. |
| 14 | Reserved field hid a non-DRP 322I reset outcome | **Fixed.** The reset role check uses its own validity bit. See `boundedPostconditionFailures`. |
| 14 | Cached WAITING missing before the fresh anchor | **Fixed.** The pending interval and a valid ready time are distinct in `independentPhysicalWaits`. |
| 14 | Test used 36 as a reserved preference | **Reject the old vector.** Hex 34 contains the reserved preference. Hex 36 encodes Try.SRC. |
| 14 | Cached debounce would pass fresh-control tests | **Coverage** in `caba75b`. `freshResetControlsAndIdentityContradictions` distinguishes cached and freshly read bits. |
| 14 | Post-reset identity and revision contradiction missing | **Coverage** in the same test. There is no inference of identity from a successful reset write. |
| 14 | Near-deadline clipping missing | **Coverage** in `clippedProcedureTimeouts`. Stale class comments and progress labels were also corrected. |
| 15 | Contradiction first seen in final 09 untested | **Coverage** in `e964fe5`. Checks include interruption before the next time sample. |
| 15 | All three raw samples said to be retained | **Incorrect.** [PortSnapshot](../include/TUSB32x/TUSB32x.h) stores 08 and final 09. The first 09 contributes to coherence. `changedBookends` checks the three reads and invalidated fields. |
| 16 | ACK might use the first 09 rather than the last | **Coverage** in `df0fc22`. [`serviceUsesFinalControlsAndBookends`](../test/test_interrupt.cpp) distinguishes those images. |
| 16 | Changed-bookend validity untested through service failures | **Coverage.** The same case and `everyTransportFailure` check successful service and failures after publication. |
| 17 | Typed 45 write ignored a revoked protected-bit image | **Fixed** in `8507681`. `protected45EvidenceIsIndependent` checks both writer paths. Issue 1 concerns diagnostic state, a separate decision. |
| 18 | Public operations missed the second address | **Coverage** in `91e8eb4`. `publicOperationsUseBothLegalAddresses` exercises both addresses for all seven variants. |
| 18 | Ambiguous raw write and ACK outcomes | **Coverage.** Diagnostics exercise possible acceptance as well as no effect, and an unrelated successful read cannot restore trust. |
| 18 | Fake could return OK after a short receive | **Fixed in the fixture.** [FakeTusb32xDevice](../test/support/FakeTusb32xDevice.h) rejects a short successful fill. This was an invalid test callback. |
| 16–18 | Equivalent 322I DRP codes could leave an obsolete literal write authorized | **Fixed** in `4207107`. After 0A changes from 02 to 32, a raw 42 write is denied before transport. `equivalentModeObservationsRevokeStaleWriteImages` checks both directions. |
| 16–18 | 322I-specific write failures and interruptions missing | **Coverage** in `tusb322ModeWriteFailures` and `tusb322ModeInterruptionBoundaries`. |
| 19 | Late completion tested only in separate pieces | **Coverage.** `literalLateWriteKeepsOutcomeAndEffect` starts at 108 ms, deadline 110, completion 111, and separates success from three errors. |
| 19 | Generation saturation | **Coverage.** Private `nextGeneration` boundary checks include maximum minus one and maximum. |
| 19 | Backpressure and two-owner fairness | **Coverage.** [Scheduling tests](../test/test_owner_scheduling.cpp) exercise independent progress while another result is pending. |
| 19 | Allocation and linking inferred from inspection | **Coverage.** The isolated public consumer runs allocation and failure checks. The CMake fixture also propagates parent compile and link flags. |

### CLI and application integration

These are additional items from the [CLI integration](audit/execution-21-peers.md),
[diagnostics](audit/execution-22-peers.md), [Wire](audit/execution-23-arduino.md)
and [native application](audit/execution-26-peers.md) reviews.

| Stage | Reported issue | Current disposition |
| --- | --- | --- |
| 20 | Local variant change mislabeled core profile evidence | **Fixed.** `stagingAndAtomicTargets` checks the staged target separately from the retained profile. |
| 20 | Base accessory capability overstated | **Fixed.** Variant-specific capability output distinguishes a generic debug code from extended local-role decoding. |
| 20 | Help or status text scanning insufficiently bounded | **Fixed.** The [CLI tests](../test/cli/test_cli.cpp) exercise full-width fields and bounded status text. |
| 20 | Request exhaustion could lose the final notice or admit input | **Fixed.** `outputAndSessionBoundaries` checks the pending notice under queue pressure. |
| 20 | Split CRLF could admit another command | **Fixed.** `malformedAndPoisonedInput` and the console cases exercise framing across calls. |
| 20 | Failed ACK labeled as successful staging | **Fixed.** Failed staging reports UNCHANGED and the schema checks it. |
| 21 | A rejected core poll could yield successful step closure | **Fixed.** `rejectedOwnerClockSamples` checks explicit and automatic polls. Terminal payload failure is a separate outcome. |
| 21 | Missing delivered result payload or inconsistent terminal state | **Fixed.** [`validate_exchange`](../tools/tusb32x_cli_contract.py) requires the result pair and checks token, origin and terminal state. |
| 21 | Step classified as a cached read | **Fixed.** `job.step` can advance a write. The command metadata conservatively allows DEVICE_WRITE. |
| 21 | Refused take counted as lost output | **Fixed.** `outputLossAndTakeReservation` distinguishes BUSY before enqueue from actual lost records. |
| 22 | Missing mismatch and acquisition information | **Fixed.** `CONFIG_DETAIL` and `configurationMismatchDetails` cover four profile spellings. |
| 22 | Read routes needed a separate no-write assertion | **Coverage.** `check_cli_contract.py` compares the adapter data-write counter, independently of total callbacks. |
| 22 | Failed raw write with a congested output queue | **Coverage.** `failedRawWriteUnderBackpressure` checks retained effects without replay. |
| 23 | A late timeout could follow copying output | **Fixed.** `publicationAtDeadline` checks the last fallible step precedes publication. |
| 23 | Arduino DEFAULT and INTERRUPT macros collided with names | **Fixed at the include boundary.** The Wire fixture and application avoid exposing those macros to core declarations. |
| 26 | Event queue saturation could hide UART input loss | **Fixed in the modeled path.** [Native application](../examples/esp_idf/ExampleApp.cpp) checks events around reads. Cases include `rx-event-flood` and `rx-overflow-after-read`. |
| 26 | Cleanup failure could trigger repeated deletion | **Fixed.** `releaseDevice` and `releaseConsole` track attempts. A failed deletion leaves ownership uncertain. |
| 26 | UART teardown could truncate accepted FIFO bytes | **Fixed within a bound.** Pending and stalled TX tests check the completion probe and explicit loss reporting when the drain limit expires. |

### Observation and fixture plans

The [session](../tools/tusb32x_hil_runner.py), [observation](../tools/tusb32x_hil_plans.py)
and [fixture](../tools/tusb32x_hil_fixtures.py) paths use the same result
ownership rules. The independent stage 29–30 review changed `770e4f6` in
`b8eb52f`. The stage 31–32 review changed `c76e101` in `c71e7ca`.

| Stage | Reported issue | Current disposition |
| --- | --- | --- |
| 28 | Renewed write timeout | **Fixed.** `Session._exchange` uses the absolute deadline through write and response processing. |
| 28 | Buffered or trailing records | **Fixed.** Framing and final-marker checks identify unexpected records. This does not certify the physical link. |
| 28 | Foreign completion or confusion between take and outcome | **Fixed.** `_ingest` correlates the admitted job and `take_result` verifies the delivered payload even when the job failed. |
| 28 | Incomplete profile sources | **Fixed.** A profile response must identify each required source. Issue 2 concerns agreement across records after that check. |
| 28 | Close or capture failure lost from the verdict | **Fixed** subject to the storage limit in stage 28 row 8. |
| 29 | Session setup renewed the run budget | **Fixed.** `_plan_deadline` clips to the original absolute end. Delayed construction is exercised in `test_tusb32x_observation.py`. |
| 29 | Earlier fixture work invalidated a legal soak duration | **Fixed.** The mixed-suite test in `test_tusb32x_fixture_invocation.py` separates requested duration from remaining time. |
| 29 | Nonadvancing waits or late final save | **Fixed.** The soak loop checks progress and checks the end after checkpointing. |
| 29 | Weak freshness and counter evidence | **Limited.** Observation checks include sequence, time, masks, monotonic totals and no new primary writes. A changed bookend can still be reported with reduced validity. Fixture attachment proof requires matching bookends. |
| 29 | A local edit could be ignored or consume callbacks | **Fixed.** Readonly verifies the intended edit, parser rejection, restored settings and zero callback deltas. |
| 29 | Unrecognized extension telemetry treated as required | **Fixed.** Known semantic fields drive comparison. New extension values remain in captured records. |
| 30 | Late operator response could advance a plan | **Fixed.** The transition deadline is rechecked for true and false answers. |
| 30 | Missing CONFIG masks or unknown raw bytes | **Fixed for absence.** `test_actual_profile_requires_matching_config_validity_and_raw_evidence` removes evidence. It does not inject a contradictory known byte. See issue 2. |
| 30 | Ignored or contradictory staging before apply | **Fixed within PROFILE.** `stage` verifies intended fields and corresponding disable flags. |
| 30 | Unrequested fields changed after apply | **Fixed.** `test_apply_verifies_unchanged_candidate_fields_after_successful_delivery` checks the rest of the candidate too. |
| 30 | IRQ experiment might use identical staged and actual duty | **Fixed.** The test requires staged 30% and actual 50% before ACK. |
| 30 | Simulated input followed the plan's expected answer | **Coverage.** Literal fixture bytes are independent of expected orientation and current. Two deliberately wrong expectations fail. |
| 30 | Base charge-through omitted | **Fixed.** The base code-5 test covers the supported accessory. |
| 30 | Debug attachment did not establish the requested local mode | **Fixed.** The debug-local-UFP test requires matching applied mode. Base debug stays generic. |
| 30 | Incorrect 3 A CLI spelling | **Fixed.** The fixture uses `3a0` in the current mapping. |
| 30 | Source-capable apply inherited a low-supply sink setting | **Fixed in the host guard.** `test_low_vdd_3a_actual_sink_profile_cannot_be_reused_for_source_capable_mode` checks zero writes. |
| 30 | Missing INT preflight | **Fixed.** Interrupt fixtures check available input evidence before the experiment. |
| 30 | Queued operator input could act as new confirmation | **Fixed in the console transition path.** [Fixture setup](../tools/tusb32x_hil_fixture_setup.py) handles stale input separately. |
| 30 | Dry-run actions and mixed-group evidence | **Corrected.** [Invocation tests](../tools/test_tusb32x_fixture_invocation.py) cover selected plans and earlier group evidence. A plan alone earns no hardware PASS. |
| 31 | Help text mistaken for reboot | **Fixed.** The session classifies boot records separately from ordinary help text. |
| 31 | Missing original recovery baseline | **Fixed.** The fixture requires a known actual profile and fresh detached proof before recovery writes. |
| 31 | Malformed reconnect displaced the original failure | **Fixed.** Replacement session validation precedes adoption. [Recovery tests](../tools/test_tusb32x_recovery.py) cover malformed returns. |
| 31 | Historical reset uncertainty predicted reconcile failure | **Fixed.** Current reset proof and historical failed-command acceptance are checked separately. |
| 31–32 | Previous startup declaration survived a modeled power cycle | **Fixed within one run.** `base_recovery_required` survives session groups until a fresh explicit qualified recovery. `exercise_base_power_epoch` covers both base parts. No persistent cross-process power history is promised. |

### Package, verification and documentation

The [historical verification log](validation.md) distinguishes local
checks, linked images and individual CI attempts. These findings concern
the evidence used to judge a build.

| Stage | Reported issue | Current disposition |
| --- | --- | --- |
| 1 | TMP1x2 drain size treated as a ceiling | **Corrected comparison.** 256 bytes was the peer default. TUSB32x sets its own bound. |
| 1 | Peer end and unbind conflated | **Corrected comparison.** The peer retained the binding. TUSB32x has its own bus-silent teardown and evidence rules. |
| 1 | Wrong ADS1115 declaration path | **Citation corrected** to Config.h. |
| 1 | Strict Doxygen settings credited as negative tests | **Overstated.** The settings alone prove no rejection. TUSB32x runs real parser negatives. |
| 1 | Ad hoc checks treated as an installed tool | **Documentation.** Historical commands prove only the recorded run. |
| 2 | Five source pages reviewed only as extracted text | **Coverage.** The independent record identifies the five subsequently inspected pages. |
| 2 | ARA decoder described as discovery | **Corrected comparison.** It checks a selected model. No TUSB32x discovery feature follows. |
| 3 | N18 labeled as pre-traffic rejection | **Incorrect.** [N18](register-vectors.md) requires one completed read and zero writes. The peer classifier citation was also corrected. |
| 4 | Ambiguous reset, ACK mask and pointer notation | **Documentation.** Explicit per-variant formulas and an intact table resolve it. |
| 5 | Value and API review | No defect reported. The compile-only signatures provided no runtime evidence. |
| 6 | Missing timing command | **Documentation.** The fractional-time check now has a reproducible 11,988-case command in the validation record. |
| 7 | Wrong 322I register citation | **Documentation.** The absence of 45 follows from SLLSEO5D Table 6-6. Table 6-7 describes identity. |
| 7 | Stale coverage text and ambiguous consumer build | **Documentation.** The implemented feature table and explicit single-config Release selection resolve the wording. |
| 8 | Alternate duplicate version declaration escaped checking | **Fixed** in `d7fbd59`. `test_alternate_duplicate_declarations_are_rejected` exercises the preflight. |
| 8 | An inherited ERRORLEVEL could hide launcher failure | **Fixed.** [pio.cmd](../scripts/pio.cmd) clears the shadow locally. The Windows launcher registration checks child status. |
| 8 | Exported guides linked to excluded files | **Fixed** for local package links. Archive consumption checks link targets within the allowlist. External URL availability is separate. |
| 32 | Compiler could include an outside header despite clean source paths | **Fixed** in `c71e7ca`. [The package checker](../tools/check_package.py) checks used dependencies. `tusb32x_package_origins` exercises clean consumers and two injected headers. |
| 33 | Hidden public declarations could evade a quiet documentation build | **Fixed for tested forms.** [Parser tests](../tools/test_check_doxygen.py) remove or hide declarations through access, configuration and macro changes. |
| 33 | Requested tools or interpreter could be replaced implicitly | **Fixed.** Explicit Doxygen selection and preserved launcher paths have negative and positive checks. |
| 33 | Empty, duplicate or unowned registrations could pass | **Fixed.** [Validator tests](../tools/test_validate.py) require a finite, nonempty inventory and matching JUnit execution. |
| 33 | Unusable output path | **Fixed.** Validator and firmware checker return incomplete. |
| 33–34 | Numeric apostrophes masked subsequent C++ code | **Fixed** in `ac211e0`. Digit-separator negatives test the scanner. Runtime allocation sentinels remain independent. |
| 33–34 | Doxygen aliases or helper declarators escaped checks | **Fixed.** Negative cases include aliases, attached pointers and references, and trailing return types. |
| 33–34 | Final or interrupted report write escaped the intended exit | **Fixed.** Failure preserves prior evidence and yields incomplete, or 130 on interruption. |
| 33–34 | A short successful child could leave an oversized log | **Fixed for retained logs.** Live and fast-exit overflow fail. Trimming to 16 MiB after termination still allows transient excess. |
| 33–34 | Inert workflow steps or a fixed target could pass | **Fixed for the maintained workflow.** [Workflow checks](../tools/check_ci.py) verify actual ordered steps, matrix bindings and the shared archive. |
| 33–34 | Multi-Config queried unbuilt objects | **Fixed.** `selected_compiles` and the matching Ninja manifest select the requested configuration. A real Multi-Config consumer is registered. |
| 34 | Linux linker entries counted as compiler dependencies | **Fixed** in `aa377ce`. Object selection uses actual compile commands. |
| 34 | Duplicate report encoding and runner suite timeout | **Fixed encoding** in `aa377ce`. The later 180-second ceiling in `9aa8898` was a measured allowance. Local timing still varies. |
| 34 | Arduino tools checked before materialization | **Fixed** in `0ec200d`. The helper checks tools after the selected platform builds. |
| 34 | Bare IDF 6.1 compiler probe omitted ABI-dependent roots | **Fixed** in `0ec200d`. [Firmware tests](../tools/test_check_firmware.py) require the actual response file and build directory. |
| 34 | Transcript hit its former 30-second ceiling | **Limited.** `c50f8dd` raised the suite bound to 60 seconds. A suite timeout alone diagnoses neither an operation timeout nor a protocol error. |
| 35–36 | IRQ service omitted from port publishers | **Documentation.** The complete snapshot can precede a later failed ACK or recheck. |
| 35–36 | NACK or BUSY implied no possible acceptance | **Incorrect.** An invoked failed write remains indeterminate with these callbacks. See [the owner contract](prompts/ENGINEERING_BASELINE.md). |
| 35–36 | Five internal types exposed in generated documentation | **Fixed** in `bdfcc14`. The negative fixtures check leakage, public visibility and helper comments separately. |
| 35–36 | Late exit zero accepted by validator and firmware helpers | **Fixed.** Both suites check completion before, at and after the original deadline. Process creation and synchronous backend calls retain their documented limits. |
| Later fuzz review | A changed byte after the tar checksum terminator could be ignored | **Test correction** in `f8a91b6`. The campaign changes a mode digit while keeping the original checksum. No archive parser failure follows from the original case. |

## Preparation findings

The [preparation index](audit/README.md) predates the library. The
[scope review](audit/promptset-scope-review.md) split 15 large instructions
into 38 archived stages. Its word counts and dependency changes concern
planning. The two substantive preparation reviews below describe possible
consequences of incomplete instructions. The table gives each item's present
status without counting it again as an observed implementation failure.

### Correctness review

[Original twelve rows](audit/promptset-correctness-review.md), in order.

| Row | Concern | Disposition |
| --- | --- | --- |
| 1 | Missing original-part recovery | Implemented explicitly in `startRecoverDeadBattery`. The sequence exists. The claim about the default bits needs the correction below. Issue 1 is subsequent observation. |
| 2 | Detached fields | Resolved. A valid NOT_APPLICABLE interpretation conveys no usable orientation or current. |
| 3 | Losing complete observation on later service failure | Resolved. `everyTransportFailure` checks publication before ACK and recheck. |
| 4 | Firmware bulk jobs conflicted with the retained slot | Resolved. Python sequences operations and takes each owned result. |
| 5 | Discovery lacked a core API | Removed from scope. Probe initializes the selected target. |
| 6 | Older completion mistaken for a reboot | Resolved. Session ordering applies to new input. Delayed completion uses its own request and token. |
| 7 | Consuming the result before securing output | Resolved. The two reservation cases above exercise backpressure. |
| 8 | Manual and automatic polls in one turn | Resolved. `budgetsAndAutomaticProgress` checks manual replacement including zero. |
| 9 | Automatic work charged to a cached handler | Resolved. `automaticTrafficIsSeparate` distinguishes the handler from a complete owner turn. |
| 10 | Insufficient record storage at maximum widths | Resolved for the current schemas. Formatter tests use 512-byte storage with the terminator included. |
| 11 | Profile reset described as a hardware reset | Corrected. It stages a local candidate. The explicit reset is a separate operation. |
| 12 | One programming citation for all parts | Corrected. The [matrix](protocol-conformance.md) distinguishes base §7.5, LI/HI and LAI/HAI §7.4, and 322I §6.5. |

The adjacent clarifications also hold. `PortSnapshot.invalidated` retains
history, acquisition time uses the first read, and a known actual image may
differ from the desired profile. The CLI has explicit invalid-command and
exhaustion handling. `errorName` has its definition in [Status.h](../include/TUSB32x/Status.h).

### Completeness review

[Original eleven corrections and fourteen gaps](audit/promptset-completeness-review.md).
The two lists restart at 1.

| Correction | Concern | Disposition |
| --- | --- | --- |
| 1 | 322I DFP/UFP procedure called conditional | Superseded. `literalModePlans` and `ufpAndSettingsOnlyPlans` check disable, mode and enable without inheriting the extended 320 wait. |
| 2 | All attached base changes forbidden | Overbroad. `baseAttachmentAndWriteOrder` distinguishes actual mode changes from permitted current-only writes. |
| 3 | Any 322I apply required writing advertisement | Overbroad. `gated322Changes` distinguishes unchanged proved fields from unsupported changes. |
| 4 | One-byte decoder inferred applicability | Resolved by separating `decodeRegister` from paired `decodePort`. |
| 5 | Coherence retries | Removed. One 09/08/09 sample compares mask E0. Matching samples do not establish atomicity. |
| 6 | Pre-write cancellation erased proved actual state | Resolved. `prewriteAndEveryBoundary` and `noOpAndVerification` check admission and no-write paths. |
| 7 | Illegal callback status escaped normalization | Resolved. [Protocol](../src/TUSB32xProtocol.cpp) normalizes outside-domain codes to I2C_ERROR with detail preserved. |
| 8 | A timeout argument proved SDK boundedness | Rejected. Adapter configuration, serialization and timing assumptions matter. Physical overhead remains unqualified. |
| 9 | Native handle address or callback lifetime mismatch | Address checked against supplied metadata. Synchronous handles and accurate metadata remain owner prerequisites. |
| 10 | Cross-target SDKCONFIG reuse | Resolved in the native build instructions and configuration checks. Each target has a separate absolute path. |
| 11 | CMake target confused with IDF directory name | Resolved. [The application](../examples/esp_idf/basic/main/CMakeLists.txt) resolves the component for the renamed library. |

| Gap | Concern | Disposition |
| --- | --- | --- |
| 1 | Raw profile loss | `completeProfilePublication` and `reservedAndTerminationProof` exercise raw bytes and field validity. |
| 2 | Contrary observations left old proof current | `immediateAdverseEvidence` checks profile contradictions. Issue 1 adds the separate post-recovery case. |
| 3 | Changed callbacks with shared null context | `callbackAssociationAndNullContext` checks both callbacks in the target identity. |
| 4 | Reinitialization retained stale readiness | `failedReinitializationAtEveryPhase` checks current identity usability. Historical observations remain available. |
| 5 | Duplicate, backward and half-range owner time | `timeBoundaries` checks these cases. Equal ticks convey no elapsed time. |
| 6 | Snapshot sequence wrap | `saturatingSequenceBoundary` checks saturation. Operation tokens provide correlation. |
| 7 | No explicit evidence-forgetting command | `forget-evidence` requires an unbound idle instance with no pending result. |
| 8 | Cross-family variant and address deadlock | `stagingAndAtomicTargets` covers the validated pair and rejected edits. |
| 9 | Foreign result or permanent local CLI edit | Session ownership and verified local restoration are enforced. Lost sessions can leave recorded unrestored state. |
| 10 | Windows archive aliases | [Package tests](../tools/test_check_package.py) exercise names, case collisions and implicit parents before extraction. |
| 11 | Remote CI in the local validator | Excluded. [The validator](../tools/validate.py) uses local checks. |
| 12 | Pin interchangeability and connector orientation | [The variant guide](variant-matrix.md) distinguishes 320 PORT from 322I DIR and separates CC inputs from board routing. |
| 13 | Fault-clear operation inferred for 322I | Unresolved source wording. All 09 writes remain gated. |
| 14 | Boilerplate or private public API | Public visibility and useful private helper comments are checked separately. |

## Silicon claims and outside implementations

### Corrections to the source interpretation

All eight archived PDF sizes and SHA-256 values match the
[provenance file](reference/source/provenance.json). Current TI copies of
the three tables cited below agree with the archived revisions. These
conclusions concern the printed fields. No board measurements were made.

| Claim | Decision |
| --- | --- |
| Base 45 bits 1:0 have a documented zero default | **Incorrect.** [SLLSEN9F Table 7-7, p. 19](https://www.ti.com/lit/ds/symlink/tusb320.pdf#page=19) gives the default for bit 2 only. The literal 04, wait and 00 sequence comes from §7.4.3 p. 14. Rejecting a nonzero internal pre-read is library policy. [SLLSEQ8D Table 11, p. 20](https://www.ti.com/lit/ds/symlink/tusb320lai.pdf#page=20) does print 00 for LAI/HAI. |
| 322I VCONN FET 1.25 Ω typical | **Incorrect, already superseded.** It is in MAX in [SLLSEO5D §5.5, p. 6](https://www.ti.com/lit/ds/symlink/tusb322i.pdf#page=6). The [earlier report](audit/additional-ti-evidence.md) carries a later correction. |
| External 4.7 kΩ and 200 kΩ are maxima | **Reject.** They occupy the typical column. The same 322I page shows both columns. |
| VCONN across the entire device supply range | **Overbroad.** The [variant guide](variant-matrix.md) retains the separate VDD condition from SLLSEO5D §§5.3 and 6.3.8. |
| Only the 322I fault-clear command needs gating | **Too narrow.** 09 also contains IRQ and persistent fields. Safe composition is unresolved for the whole byte. |
| Family summaries establish interchangeable supply and polarity | **Reject.** Follow the exact part tables. Preserve the separate startup conflict, LI/HI CC pad rating and supply-off ID limits. |
| Base data-valid delay can be silently converted from ns to µs | **Reject.** The printed unit conflict remains open. |
| Another fresh read proves resampling while attached | **Reject.** Register acquisition and physical current detection are different observations. |
| Revision 06 can be accepted as LAI | **Unsupported.** The public constant supplies no revision authority. Keep the existing revision gate. |
| 322I advertisement, fault clearing and direct return to DRP are proved by other devices | **Unsupported.** The [remaining gates](variant-matrix.md#unresolved-gates-and-source-conflicts) require separate evidence for each. |
| GPIO-only parts or every Type-C 1.0 peer are covered | **Reject.** The 321 family is outside this library. The documented DFP/Type-C 1.0 DRP exception still applies. |

### Third-party findings filtered out of the TUSB32x defect count

The [TI-hosted Linux review](audit/ti-public-implementations.md) lists ten
counterexamples. Their relevance here depends on the TUSB32x implementation.
The decisions below concern this repository only. They do not assess current
upstream versions of other projects.

| Row | Outside observation | Why it does not transfer |
| --- | --- | --- |
| 1 | Reset value 1 under mask 08 | The bitwise objection is valid. `composeIrqResetAndOrdinary` checks the actual 08 bit. |
| 2 | Cleanup replaces the original error | `faultsAtEveryWriteAndProofRead` checks retained failure and effects without an implicit cleanup write. |
| 3 | ACK failure ignored | `everyTransportFailure` verifies operation failure independently of the already acquired sample. |
| 4 | ACK after an incomplete read | The fixed service sequence stops on a required read failure. |
| 5 | Status byte echoed into a write | Only the permitted persistent controls and explicit W1C bit are composed. B5 becomes 15 on extended 320. |
| 6 | Detached roles supplied as defaults | `decodePort` separates raw codes, applicability and role validity. |
| 7 | VCONN inferred from power role | The API makes no claim that an external board switch is on. |
| 8 | Accessory code 7 applied across generations | `independentStatusEncodings` distinguishes the base reserved code and extended debug interpretation. |
| 9 | Probe writes configuration | `initializationAndBudgets` checks the read-only initialization path. |
| 10 | Sleep treated as reset proof | `independentPhysicalWaits` checks the software interval and `boundedPostconditionFailures` checks subsequent proof. |

The [community review](audit/community-public-implementations.md) gives
additional examples. Repeated Linux cases above count once.

| Source | Observation | TUSB32x disposition |
| --- | --- | --- |
| C1 | Detected and advertised current conflated | Separate fields and literal 90 and 20 vectors. Default current is a category. |
| C2 | Try.SRC encoded as 04 | Rejected as reserved. Try.SRC is 06. The separate revision-06 question is addressed above. |
| C2 | Direct role write | Explicit per-variant mode plans. |
| C2 | Unbounded retry | A failed callback terminates the operation. |
| C2 | Fixed 11 ACK | Actual controls 06 require 16. Staged settings cannot supply this byte. |
| C3 | Whole-byte mode selection loses unrelated controls | `literalModePlans` exercises preservation. The 322I recipe has its own timing. |
| C3 | Transfer success treated as reset completion | Reset completion requires the wait and a readback proof. |
| C3 | Framing generalized from one backend | [Transport](transport.md) specifies register pointer framing and one aggregate budget. |
| C3 | Detached raw fields treated as applicable | The port validity tests apply here as well. |
| C4 | Minimal identity emulator used as a protocol oracle | The test fixture checks pointers, lengths and literal callbacks separately. It makes no claim to emulate silicon. |
| C5 | Pending IRQ required to probe or ACK error ignored | Initialization is independent of the latch. Explicit service propagates errors where supported. |
| Android | Fixed ACK, timed double-reset and power policy | Board procedures do not define TUSB32x reset proof or retries. |

## Scope and reproducibility

The entry tree contained 54 Markdown paths matching `docs/*audit*.md`.
That includes an archived instruction, 37 stage evidence files, preparation
and comparison material, and the two top-level reports. The two JSON
inventories are snapshots. Peer conventions, example schedules, canceled
package builds and dated CI jobs are evidence about their stated targets.
The [review log](implementation-progress.md) records the current peer check.
No release, physical qualification or revalidation of all historical builds
is implied. See the [local results](validation.md#review-of-audit-findings-2026-12-29)
for the exact checks and timeouts.
