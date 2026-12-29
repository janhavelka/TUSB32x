# Fix the two open findings from the 29 December 2026 audit

Implement both corrections in this checkout in one maintenance run. Deliver
working code, executable regressions, documentation, independent review and
verified Git synchronization. Start with the [audit and reproductions](../audit-review-2026-12-29.md#open-software-issues)
at review commit `1ed1bd8` (software examined at `b407b51`). Reproduce on the
current branch. If a fix has landed since the review, verify it with the same
cases and close only the remaining gaps.

Success means a subsequent read respects the latest base-part termination
evidence and a fixture can no longer PASS with contradictory observed settings.
Limit implementation to the two open issues. Keep the 27 earlier findings
as historical context. Board qualification and the recorded CTest timeouts
remain separate evidence.

## Start and delegate

1. Read [AGENTS.md](../../AGENTS.md), the parent rules if present, the
   [contract index](README.md), [workflow](AGENT_WORKFLOW.md) and the applicable
   baseline, engineering, CLI, silicon and maintainability contracts. Check the
   [progress log](../implementation-progress.md), [decisions](../design-decisions.md),
   [test guide](../../test/README.md) and `.github/workflows/ci.yml`. This is
   standalone maintenance. Leave the 38 archived prompts and their branch alone.
2. As lead, inspect status, staged changes, branch and upstream. Fetch, compare
   histories, fast-forward if safe and preserve concurrent work. Record the
   actual base and branch. Re-audit two current peers such as TMP1x2 and 24Cxx
   read-only, including AGENTS, declarations, implementations, examples, CLI,
   tests, runners and workflows. Record exact paths, revisions, dirty states and
   the practices adopted or rejected.
3. Check the [register map](../register-map.md), [device behavior](../device-behavior.md),
   [diagnostics](../diagnostics.md), [runner](../hil-runner.md) and
   [hardware limits](../hardware-validation.md). Follow [CHIP_EVIDENCE](CHIP_EVIDENCE.md)
   to verify the relevant revisions, tables, errata and helper semantics.
   Start with SLLSEN9F §7.4.3 p. 14 and Table 7-7 pp. 17–19, SLLSEP2D and
   SLLSEQ8D Tables 8–11, and SLLSEO5D Tables 6-8 through 6-10. Record conflicts.
   Keep the zero precheck on base `45[1:0]` as library policy. TI gives no
   numeric default there.
4. Freeze the public API, CLI schema, verdict rules and file ownership below.
   **Spawn two implementation subagents** using available models per the
   workflow. Give each the audit, contracts, concrete cases below and a separate
   test output directory. Use one checkout. Serialize jobs if capacity is
   limited. Subagents must not mutate Git, modify siblings, or edit shared docs.
   Have each return the failing pre-fix evidence, changed paths, explanation,
   exact post-fix checks and remaining risks. The lead owns integration and
   must spawn a fresh read-only reviewer for the completed diff.

| Owner | Write scope |
| --- | --- |
| Core subagent | `src/TUSB32xOperations.cpp`, `test/test_reset_recovery.cpp` and, if needed, `test/test_profile_observation.cpp` or `test/test_diagnostics.cpp` |
| Runner subagent | `tools/tusb32x_hil_fixtures.py`, `tools/test_tusb32x_fixtures.py`, `tools/test_tusb32x_recovery.py` and, if needed, peer setup in `tools/test_tusb32x_hil_runner.py` |
| Lead | `tools/test_cli_transcript.py`, documentation, integrated checks and Git. Resolve any additional file ownership before edits. |

Write regressions first. Prove each reported defect with a failing assertion
and a passing control. Coordinate the Python and transcript reproductions
before the runner agent changes production logic. A setup error, timeout or
unrelated rejection proves nothing. Use tracked sources and current fixtures.
Do not depend on prior local probes under `build/`.

## A. Preserve the latest independent termination proof

Trace `readRegisterSync` and managed reads to `TUSB32x::observeControl`.
Compare `publishConfiguration` with the `RECOVERY_VERIFY` path. The historical
complete profile can predate the final recovery read. On TUSB320 and TUSB320I
the **only** termination control is `0x45` bit 2. When proof is known, compare
that bit against the current `terminationState`. Use the existing variant
information and invalidation path. A match preserves proof. A contradiction
immediately revokes proof in `configurationSnapshot()` and `diagnostics()` and
invalidates dependent port usability, even before a fresh poll can publish a
new profile. A scalar read alone cannot establish or restore proof.

Keep `rawConfig45`, masks, historical profile, time, generations, desired
settings, result copies and unresolved effects intact. Preserve the separate
`_rdRpWriteImageValid` rules. On LI/HI/LAI/HAI either `0A[0]` or `45[2]` can
disable termination. Aggregate DISABLED cannot identify which one changed.
Keep both comparisons independent. TUSB322I lacks `45`. Keep the existing
C++17 owner, transport, write composer, accounting and deadlines. Add no
callback, public state, retry, allocation or replay.

### Required core regressions

Call the new cases from `runResetRecoveryChecks()` in `tusb32x_operations`.
Use the audit's `Fixture` and fresh instances for **16 cases**. Cross both
base parts with both historical `45` values, both recovery readbacks and both
next diagnostic bytes. Each input is independently `00` or `04` in hex.
Initialize with the historical value. Exercise the literal pre-read, write
`04`, minimum 30 ms plus the existing 1 ms margin, write `00` and verify.
Assert four callbacks, take the exact token, then script one `readRegisterSync`
callback. Derive expectations from this table independently of production code.

| Final recovery byte | Terminal status and effect | State before diagnostic | After 00 | After 04 | Recovery unresolved |
| --- | --- | --- | --- | --- | --- |
| 00 | OK, CONFIRMED | ENABLED | ENABLED | UNKNOWN | No |
| 04 | CONFIGURATION_MISMATCH, PARTIAL | DISABLED | UNKNOWN | DISABLED | Yes |

Check both public views, the returned byte and untouched history. Configuration
stays UNKNOWN. The audit saw eight wrong cases and eight passing controls.
Also cover a failed read preserving output and proof, upper bits changing with
bit 2 stable, nonzero internal bits at recovery verification leaving UNKNOWN,
and a matching read after revocation failing to repair it. Exercise a contrary
managed `45` sample followed by cancellation before publication. Keep
`partialTerminationContradictionWithoutTrust`, `protected45EvidenceIsIndependent`
and `recoveryHistoryAndExplicitRestart` effective.

## B. Reject contradictory fixture evidence

In `run_fixture_plan` inspect `profiles()`, `_controls_consistent`, `apply`,
the stored baseline and final cleanup. Check **one correlated response** to
`profile show`. Compare CONFIG with PROFILE `source=observed` from that same
request. Keep staged, desired and applied settings distinct. Preserve session
correlation, token delivery, masks, availability, variant, deadlines and
local restoration checks. Reuse an already checked response for the saved
baseline and final CONFIG_DETAIL where appropriate. A second unchecked query
must never replace verified evidence. Check each observation used as proof
before staging or applying, after verification, on reconnect and during
cleanup. Preserve intentionally incomplete pre-recovery history and read-only
reconciliation paths. They cannot authorize a normal apply. Reject a known
contradiction in a complete pre-recovery observation before the first write.

In `reset_termination`, check overall DISABLED with either control off and
ENABLED with all applicable controls on, using the checked post-apply response.
For final cleanup, including fault and console runs with no restoring apply,
require all applicable observed controls on and CONFIG_DETAIL reporting
ENABLED in the same verified response. Add a cleanup case with matching raw
and observed disabled settings but an incorrect ENABLED aggregate. Preserve
the existing one-disabled-control regression. Do not impose this cleanup
condition on incomplete historical observations.

Use a small pure comparison in the existing fixture module. Validate the
applicable fields against the selected variant so a reduced capability mask
cannot hide a contradiction. Consult `src/TUSB32xCodecs.cpp`, `applicableFields`
and `profileOutput` in `examples/common/Tusb32xCliOutput.cpp`, and
`tools/tusb32x_cli_contract.py`. The CLI reports decimal byte strings or
`unknown`. The masks below are hexadecimal.

| Variant | Profile fields | Required raw validity | Compare 08 | 09 | 0A | 45 |
| --- | --- | --- | --- | --- | --- | --- |
| TUSB320, TUSB320I | 9B | 0F | C0 | 06 | F0 | 04 |
| LI, HI, LAI, HAI | FF | 0F | C0 | 07 | F7 | 04 |
| TUSB322I | 7F | 07 | C0 | 07 | F7 | absent |

Use increasing unshifted code order in each field.

- `08[7:6]` gives `current` as default, 1a5, 3a0, reserved.
- `09[2:1]` gives `duty` as 30, 40, 50, 60. On non-base parts `09[0]`
  disables `ufpaccessory`.
- `0A[7:6]` gives `debounce` in ms as 133, 116, 151, 168 on base parts
  and 168, 118, 134, 152 elsewhere. `0A[5:4]` gives `mode` as port, ufp,
  dfp, drp. On 322I both codes 0 and 3 mean drp. On non-base parts
  `0A[2:1]` gives `preference` as normal, try-sink, reserved, try-source,
  and `0A[0]` disables `termination`.
- `45[2]` disables `rd_rp` on the six 320 parts. Check each applicable
  disable bit against the numeric PROFILE flag and the inverse on/off field.
  Exclude live status, IRQ, fault, reset-command, absent and TI-internal bits
  from settings equality. Keep reset and recovery evidence gates independent.
  Never accept a reserved field code as a known valid setting. Do not add a
  write encoder, firmware commands, extra bus traffic or 322I permissions.

Retain CONFIG and the observed PROFILE in `fixture_profile` before rejection.
Include CONFIG_DETAIL when used as proof. Checkpoint the reason, including
the register and conflicting field where applicable. Missing required proof
remains `PlanBlocked` (BLOCKED, exit 2). A known contradiction is `PlanFailure`
(FAIL, exit 1). Do not retry or continue to the next mutation. If already
dirty, retain the original failure, effects, cleanup obligation, BLOCKED
hardware cleanup and residual uncertainty. No blind device restoration.
Successful local session cleanup cannot change the primary failure to PASS.

### Required runner regressions

1. Correct the positive test peers independently of the production checker.
   `FixturePeer._profile` currently inherits zero `raw08` and `raw0a`, omits
   the accessory-disable bit, and supplies `45` even for 322I. Use literal
   variant-correct images from modeled actual settings across apply, reset,
   restoration and `RecoveryPeer` reconnects. Replace the LAI fixture's inherited
   116 ms and 151 ms preservation example with legal, distinct settings such
   as 118 ms staged and 152 ms observed. Keep base-specific values valid.
   In `test_apply_verifies_unchanged_candidate_fields_after_successful_delivery`,
   change observed current to `1a5` and set `raw08[7:6]` to code 1 together.
   Assert the verified candidate mismatch after the second apply. An earlier
   raw consistency rejection would hide loss of the original test coverage.
2. In `FixtureExecutionTests` exercise the real plan and saved report. Use
   focused table tests for all seven variants, each applicable field, both
   disable polarities, reserved codes, a shortened capability mask and a
   wrong variant. Include positive changes confined to ignored bits, both
   322I DRP codes, absent `45` on 322I, different desired/staged settings and
   the existing IRQ test with staged 30% versus actual 50%. Inject a conflict
   after a simulated mutation and again in a separate cleanup case. Verify
   no later device mutation, no false cleanup proof and preserved artifacts.
3. The lead repeats the LAI orientation case below in the existing
   `exercise_fixture_plans` using `SessionFixtureIo`, `ScriptedPhysicalFixture`
   and the built `tusb32x_cli_host`. Alter only `raw45=0` in the complete
   CONFIG line for an observed fixture baseline before fragmentation. Assert
   the intended injection occurred. Leave the C++ fixture, PROFILE, masks,
   transition inputs and expectations unchanged. Count device `W` entries in
   `--trace` separately from session commands. Reuse the unmodified positive
   run. Preserve the existing single
   transcript registration and explicit `--host` argument.

| CONFIG.raw45 | PROFILE throughout | Required result | Mutation requests | Python modeled writes | C++ trace W |
| --- | --- | --- | --- | --- | --- |
| 0 | `rd_rp=on disable_rd_rp=0` | PASS, 0 | 2 | 2 | 6 |
| unknown | same | BLOCKED, 2 | 0 | 0 | 0 |
| 4 | same | FAIL, 1 | 0 | 0 | 0 |

The old code incorrectly passed the last case. Prove the specific reason in
both harnesses. This test injects an inconsistent response into a simulated
session. It does not show the ordinary CLI produced that response.

## Integrate, validate and audit the result

Run from the root. Reuse an appropriate build directory or select a clean
one per configuration. For a single-config generator, explicitly select
`CMAKE_BUILD_TYPE`. During development use the relevant subset of these checks.

```text
cmake -S . -B build/native -DTUSB32X_BUILD_TESTS=ON -DCMAKE_BUILD_TYPE=Debug
cmake --build build/native --config Debug
ctest --test-dir build/native -C Debug -R "^tusb32x_(operations|protocol|diagnostics|port)$" --no-tests=error --output-on-failure
python tools/test_tusb32x_fixtures.py -v
python tools/test_tusb32x_recovery.py -v
python tools/test_tusb32x_hil_runner.py -v
ctest --test-dir build/native -C Debug -R "hil_runner|cli_transcript|cli_contract" --no-tests=error --output-on-failure
python scripts/generate_version.py check
python tools/validate.py --checks all
```

Use the [local validator](../validation.md#local-validation-entry-point)
for integrated Debug and Release, contracts, Python, Doxygen, package and
available firmware checks. Also build and run the [standalone tests-OFF consumer](../../examples/host/basic/README.md).
Use the repository's Windows PlatformIO wrapper and existing SDKs. Follow the
current CI policy. Never flash, open a real serial port, tag, publish, bump
versions or change sibling projects.

Inspect registration, executed case counts, failure messages, saved reports
and trace contents. The [earlier run](../validation.md#review-of-audit-findings-2026-12-29)
hit 60 s for `cli_transcript` and 180 s for `hil_runner`. Keep the tests
bounded. Test permutations in memory where possible. Diagnose timeouts separately
from assertions, retain failed logs and compare isolated reruns. Never raise
limits, skip tests, relax evidence or change CI to obtain a pass. A direct
pass does not clear a CTest timeout. Continue independent checks if a tool
is missing and state the actual limitation.

**Self-audit before completion.** The lead must inspect the full diff and
personally trace both counterexamples through the final public paths. Spawn
a fresh read-only reviewer who authored neither fix to challenge the integrated
code and tests. Ask for concrete file and case evidence on each point.

- Can the historical byte still override newer proof, or can one enabled
  control conceal a disabled one? Can cancellation or a failed read publish
  a profile or erase unresolved recovery?
- Can a smaller mask, reserved encoding, different response, reconnect or
  cleanup-only conflict still permit a write or a PASS? Can unrelated live
  bits or a valid 322I DRP encoding now cause a false rejection?
- Do the negative tests fail for the intended reason and the controls still
  exercise real work? Are changes confined to the agreed scope?

Resolve findings against sources and tests, correct confirmed regressions
and rerun affected checks. Record each review outcome and any unresolved
evidence. Update source comments, Doxygen and Python docstrings, README,
CHANGELOG, device and runner guides, relevant conformance and test references,
validation and progress. Replace active warnings only where verified. Add a
dated disposition to the audit without erasing its original reproductions,
dates, timeouts or hardware limits. Record material decisions in the decisions log.

The lead alone reviews the staged diff and runs `git diff --cached --check`.
Commit and sync each coherent checked unit with its tests and docs per
AGENTS.md. Keep unrelated work out. Fetch, integrate safely, push to the
intended upstream, fetch again and verify matching SHAs and 0 ahead/0 behind.
Never force-push. Finish with one verdict per finding, before/after evidence,
self-audit and independent review results, exact checks and limits, working
tree state, branch, commits and sync result. Report physical hardware NOT RUN.
