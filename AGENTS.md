# TUSB32x engineering and agent guidelines

## Standards and technical references

The owner authorizes agents to find, read and download standards and
specifications from the owner's accessible Google Drive, local files and
online sources without further approval. For internal project work, agents
may unpack, convert, OCR, annotate and compare copies and extract text,
tables, figures and technical facts. Preserve originals and follow source
terms. Keep restricted material and private links out of Git and uploads.

Verify the edition and amendments. Cite relevant clauses or tables in
original notes. Do not purchase material, bypass access controls or
redistribute restricted content. Record unavailable inputs and continue
independent work.

## Scope and starting point

TUSB32x provides a framework-neutral C++17 library for the verified TUSB320
family, starting with TUSB320LAI, and explicitly partial TUSB322I support.
It implements one cooperative owner engine, pure values/validation/decoding,
retained results and effects, safe raw diagnostics and passive health.
Application-owned Arduino/native-IDF adapters and S2/S3 examples reuse the
shared CLI. The ordinary C++ example is explicitly simulated; Python runners
provide bounded sessions, observation/fixture plans and evidence artifacts.

Use the [README](README.md) and [documentation index](docs/README.md) for the
current subset, exact silicon gates and evidence limits, and
[test/README.md](test/README.md) for executable checks. Physical board/timing
qualification remains separate. Do not describe planned interfaces, commands
or builds as implemented or tested.

- Read the parent AGENTS.md if present, the [engineering contract index](docs/contracts/README.md)
  and the affected current guide before changes.
- Before **each task**, re-audit relevant current sibling public declarations,
  code, examples, CLI, tests, Python runners, workflows and AGENTS.md. Record
  revisions, dirty state, exact sources and conventions adopted or rejected.
  Historic reports are evidence to revisit, not permission to skip this step.
- Use [ENGINEERING_BASELINE](docs/contracts/ENGINEERING_BASELINE.md) for exact API,
  status, state and file names. Resolve source conflicts explicitly and update
  affected code, tests and documentation together. Do not add competing aliases.
- Sibling projects, including FieldCore-node, are read-only references unless the
  user requests changes there. This library must also serve ordinary C++ owners,
  Arduino and native ESP-IDF without a FieldCore dependency.

## Git workflow

Routine commits and synchronization are authorized. Before editing, inspect
the index, worktree, branch and upstream. Fetch and compare histories.
Fast-forward when safe. Continue maintenance on the intended branch. For
a new multi-stage implementation, create one branch from the synchronized
base unless the user already created it. Record the branch and base in
the progress file and keep the same branch across agents and sessions.

- Assume other agents or the user may be editing. Stage only files or hunks owned
  by this task, including reviewed subagent changes. Never stash, discard,
  overwrite or commit unrelated work. Inspect the staged diff before committing.
- Commit and sync each coherent, checked unit with its tests and documentation.
  Do this before reporting completion or starting a separate task.
- A commit must stand on its own: include required implementation, relevant
  tests, source Doxygen, affected guides and changelog changes. Run appropriate
  checks first. Do not commit broken intermediate edits simply to create a
  checkpoint; do not create empty commits when a completed review changes nothing.
- Write concise commit messages describing the resulting change.
- **Sync means fetch, safely integrate upstream changes if needed, push this
  branch to its configured upstream, and verify synchronization.** A local commit
  or successful fetch alone is not a sync. If histories diverge, preserve both
  histories and integrate with a normal merge on this branch when safe; resolve
  relevant conflicts and rerun affected checks. Do not rewrite shared history or
  force-push. Verify local/upstream commit equality and zero ahead/behind after
  the final fetch. Check the working tree for uncommitted task changes as well.
- If the established remote exists but upstream tracking is missing, set tracking
  for the intended same branch when unambiguous. Do not invent a remote or a new
  repository. Missing access/network, branch protection or conflicts that cannot
  be resolved without disturbing unrelated work are concrete sync limitations:
  retain completed local work and report the exact failure, local commit and
  remaining step. Never claim a failed push is synchronized or bypass protection.
  Continue independent authorized local work while synchronization is unavailable;
  keep the unsynced state visible and retry when possible. Do not turn a network
  outage into a reason to stop unrelated implementation or to claim sync success.
- No further permission is needed for these routine commits and pushes. Release
  tags, registry/release publication, hardware flashing and sibling changes remain
  separate actions requiring the corresponding task authorization.
- The lead owns staging, commits, fetch/integration and pushes for shared work.
  Subagents do not mutate Git or switch branches. Keep commit/sync evidence in
  progress reports and final handoffs. Record completed commit IDs in the next
  progress update; do not create a self-referencing commit-hash update loop.

## CI and local verification

- The implemented native checks are `cmake -S . -B build/native
  -DTUSB32X_BUILD_TESTS=ON`, `cmake --build build/native --config Debug` and
  `ctest --test-dir build/native -C Debug --output-on-failure`. Also build/run
  `examples/host/basic` separately with tests OFF; see its README. CMake requires
  only a C++17 toolchain for tests-OFF consumers. Tests ON require Python 3.10+
  and register the runnable simulated host example as well as generic owner cases
  in `tusb32x_operations`; neither imports FieldCore or a framework.
  Other registered checks cover core/protocol/port/diagnostics, CLI/console,
  adapter/application fixtures, live transcripts/parity, isolated allocation
  sentinels, Python/version/package suites and guard negatives. There are 76
  CTests on Windows and 75 elsewhere, all with finite timeouts and one validation
  owner. Compile-only signature/header
  contracts are never behavioral tests.
- Session changes run `python tools/test_tusb32x_hil_runner.py` (including artifact
  failures) and `ctest --test-dir build/native -C Debug -R
  "hil_runner|cli_transcript|cli_contract" --output-on-failure`. Keep the single
  transcript registration and pass its built fixture path explicitly. Parser
  tests require no pyserial. Hardware use requires an explicit port; opening may
  reset a board despite pre-open DTR/RTS configuration. See docs/hil-runner.md.
  Use `python tools/tusb32x_hil_runner.py --dry-run --variant tusb320lai
  --address 0x47 --suite readonly --out build/readonly-plan` for a no-I/O plan;
  it reports hardware NOT RUN and exits 2. Actual runs require an authorized port.
- Version truth is `library.json`. Run `python scripts/generate_version.py sync`
  and `python scripts/generate_version.py check`; use bump/set only for intentional
  version changes. Generated Version.h and CMake/component/Doxygen fields must
  stay aligned. No consumer build runs the generator. `doxygen Doxyfile` is the
  direct documentation command. `python tools/check_doxygen.py` additionally
  checks public visibility, generated-file boundaries, helper comments and links;
  its real-parser negative fixtures are registered with CTest.
- `python tools/validate.py --checks all` owns the declared local non-HIL release
  checks. Accepted focused names: native, contracts, doxygen, python, package,
  arduino, idf-s2 and idf-s3. Default host configurations are Debug and Release.
  Reuse disjoint CTest validation labels; do not run the same runner modules again
  through unittest discovery. Logs/JUnit and atomic partial reports stay under
  build/validation. Retained command logs are capped at 16 MiB; overflow fails.
  Missing tools return INCOMPLETE/nonzero; no implicit HIL,
  flashing, publication or remote CI. See [validation](docs/validation.md#local-validation-entry-point).
- On Windows use `scripts/pio.cmd` with the installed VS Code-managed Core.
  The native host consumer command is:
  `scripts\pio.cmd run -d examples/host/basic -e native -t exec`. See
  [development metadata](docs/development.md) for pins and package-content policy.
  Arduino examples use `scripts/pio.cmd run -e esp32s2dev -e esp32s3dev
  -e esp32s2_owner_service -e esp32s3_owner_service`; board qualification and
  default diagnostic-only operation are in `docs/arduino-examples.md`.
  Native application commands use audited IDF 5.5.5 or 6.1.0 with separate absolute build and
  SDKCONFIG paths; see `examples/esp_idf/basic/README.md`. Register/run the native
  application fault cases and `tusb32x_idf_example_config` when changing this path.

- Review the checked-in workflow and reuse its commands, pinned tools,
  generated-file rules and test registration. Peer review means inspecting
  source, without querying remote runs on sibling projects.
- Follow the parent CI policy if present. Verify remote results on the exact
  final commit and record the actual tested SHA. Preserve triggers, hooks
  and merge/release checks. Never extend a previous run's result to later edits.
- Fix confirmed failures without weakening assertions, skipping required suites,
  suppressing documentation warnings or changing triggers to obtain green output.
  Respect existing hooks and required checks.
- Test public behavior, including rejected inputs and failures at write/timing
  boundaries. Text searches supplement tests; they cannot prove protocol,
  portability, bounded work, allocation behavior or CLI execution.
- Register suites so they actually run; zero tests is not success. Keep assertions
  active in Release tests. Use supported strict warnings and host sanitizers.
- Separate host tests, package consumption, linked Arduino/native-IDF firmware,
  remote CI and physical hardware evidence. Report PASS/FAIL/NOT RUN/BLOCKED
  accurately. Mocks, SDK-header compilation and workflow files prove none of the
  later layers by themselves.
- Before tagging a release, check CI for every commit pushed for the release
  and for the exact commit to tag. Fix each failure at its cause without
  weakening checks, push the fix and tag only a commit whose complete CI run
  passed. After pushing the tag, confirm its own CI run passes. If a run fails
  before the release is published, fix it and move the unpublished tag to the
  fixed commit. Report each failed run with its cause and fixing commit.

## Repository layout and boundaries

The maintained source boundaries are listed below.
Do not create empty files or successful hardware stubs to fill the tree.

| Location | Responsibility |
| --- | --- |
| `include/TUSB32x/` | Public TUSB32x.h, Config.h, Status.h, CommandTable.h and generated Version.h |
| `src/` | Binding, protocol, operations, port decoding and passive diagnostics |
| `examples/common/` | One portable CLI, bounded console and shared example configuration |
| `examples/arduino/`, `examples/01_basic_bringup_cli/`, `examples/02_owner_service/` | Application-owned Arduino transport and examples |
| `examples/esp_idf/` | Native IDF transport and application; no Arduino facade |
| `examples/host/basic/` | Ordinary C++ consumer with application callbacks |
| `test/` | Protocol, owner, port, diagnostics, CLI, console and consumer tests |
| `tools/`, `scripts/` | Guards, Python runners/tests, version generator and PlatformIO wrapper |
| `docs/` | Maintained API/integration/CLI/testing guides, decisions and validation |
| `docs/reference/` | Vendor artifacts and provenance; excluded from core compilation |
| `.github/workflows/` | Registered host, documentation, package and framework checks |

- Namespace and primary class: `TUSB32x::TUSB32x`; include
  `<TUSB32x/TUSB32x.h>`; core CMake target `TUSB32x`.
- Public headers and core sources remain standard C++17. No Arduino, Wire,
  ESP-IDF, FreeRTOS, logging, platform clock/delay, global bus or heap allocation.
  Framework APIs belong in their application adapters.
- `examples/common/` is example code, not a transitive core dependency. It must
  compile on the host. Keep native IDF native; do not introduce Arduino shims.
- Plain CMake/package consumers must not need sibling include paths, Git, Python,
  Doxygen or framework headers merely to compile and link. Tests default OFF.

## Maintainable code and naming

- Prefer direct, readable code, small value types and explicit state transitions.
  Check whether existing code can be reused, simplified or removed before adding
  a new class, file or abstraction. Each addition needs a current responsibility.
- Keep one transport path, one safe register-write composer and one operation
  engine. Do not add generic managers, registries, compatibility APIs, plug-in
  systems or speculative extension points.
- Bound loops, state transitions, callbacks, waits, queues, buffers and output.
  No hidden retries, allocation, busy-wait polling loops, fake success or silent
  failures. Fake devices belong in tests and clearly identified host examples.
- Use PascalCase types, camelCase functions/locals/fields, `_camelCase` private
  members and CAPS_CASE constants/enum values. Use typed enums and `constexpr`
  constants instead of macros for values. Follow the checked-in format settings.
- Use simple engineering English in comments, Doxygen, diagnostics, guides,
  commit messages and handoffs. Explain causes, limits and decisions; avoid
  marketing claims and comments that merely narrate assignments.

## Transport, ownership and cooperative operations

- The application owns bus creation, pins, locks, device selection, monotonic
  time, scheduling, IRQ handling, retry/recovery and USB power/data policy. Core
  callbacks borrow the transport; they never reconfigure or recover a shared bus.
- Callbacks return a terminal Status, respect one aggregate timeout including
  lock acquisition and all phases, never retain buffers, and never re-enter the
  instance. Do not leak framework errors or infer a NACK phase from generic errors.
  Accept only OK or documented I2C_* callback statuses; normalize owner/validation
  codes and invalid enum values to I2C_ERROR while preserving backend detail.
- A timeout parameter alone does not prove a bounded adapter. Audit the selected
  SDK's locks, repeated waits, clock granularity and internal cleanup. Require
  synchronous handles and serialization covering every bus user; reject unsupported
  configurations or budgets before backend work. Measuring lateness after return
  cannot bound preceding blocking. No core/adapter-added retries or bus recovery;
  documented SDK-internal controller/bus cleanup is an explicit application choice.
- Owner access is serialized; public APIs are not ISR-safe. An ISR signals the
  owner, which performs library work later. No I2C, logging or blocking in an ISR.
- Assign one configuration owner per physical target. Sharing a serialized bus
  between different devices is supported; another writer to the same device must
  coordinate and invalidate cached evidence. Target association includes callbacks
  as well as variant/address/context; a shared null context is not bus identity.
- `bind`, validation, `start*`, cancellation, cached access, result delivery,
  invalidation and `end` are bus-silent. Only `poll` advances managed I2C work.
  Explicit `readRegisterSync`/`writeRegisterSync` diagnostics have their own
  one-callback limit and cannot bypass required multi-step silicon procedures.
- One active operation and one retained terminal result use instance-local tokens.
  Reject replacement work until the result is taken. Admission returns
  IN_PROGRESS; delivery returns OK even when the copied result contains failure.
- Count terminal callback attempts, not assumed physical transactions. Zero poll
  budget means no callback; default budget is at most one. A combined callback
  may include pointer selection and read, with one aggregate timeout.
- Use the baseline's owner-supplied uint64 millisecond domain, bounded intervals,
  rollover rules and fresh completion-time handling. Status-only callbacks do
  not prove elapsed time. Preserve the separate 1 ms hardware-wait margin; never
  extend the immutable operation deadline or shorten a TI minimum wait.
- Cancellation, timeout and `end` do not undo hardware effects. Preserve results,
  uncertain writes and termination/reset evidence. Reconciliation observes;
  it does not blindly replay a failed role change or reset.

## Status, health and device evidence

- Use `Status { Err code; int32_t detail; const char* msg; }` with static-lifetime
  messages and the exact baseline methods/error names. Preserve the original
  transport error and full backend detail. Owner TIMEOUT and I2C_TIMEOUT differ.
- Keep desired settings, observed values and verified applied state separate.
  Partial/raw/external changes invalidate trust as specified. An unrelated
  successful read does not repair an uncertain configuration.
- Count every callback in TransportStats, including diagnostics. Managed health
  evidence is an explicitly filtered view. No local rejection, wait, valid detach
  or deadline without a callback becomes a transport failure.
- Optional health uses UNINIT, READY, DEGRADED and OFFLINE as a passive projection.
  It cannot reject legal operations, schedule retries or control recovery. Clearing
  statistics cannot repair trust, erase hardware effects or consume a result.
- Port attachment, local/peer role, current indication, validity/freshness,
  configuration trust, IRQ evidence and operation outcome remain separate facts.
  Unknown or unavailable fields must not become plausible default observations.
  Single-register decoding reports field codes; paired observations establish
  applicability. Preserve raw profile bytes/validity, and invalidate dependent
  port fields when the fixed coherence read detects a change; never retry until stable.

## TUSB32x silicon rules

- Treat [CHIP_EVIDENCE](docs/contracts/CHIP_EVIDENCE.md), public implementations and
  local notes as claims to verify, not silicon authority. Before implementing
  a register, timing or sequence, confront it with the exact current TI datasheet,
  errata and cited source bytes. Inspect helper semantics and variant context.
  Never invent missing facts or change expected tests to match copied code.
- Record conflicts and correct all affected contracts, constants, tests,
  Doxygen and guides when evidence changes. Keep unsupported facts gated; do not
  silently choose the convenient source. Hardware observations require an exact
  part/board/firmware/fixture/trace and do not establish family-wide behavior.
- Verify exact variants against the archived official TI sources before changing
  register maps, masks, identity checks, access semantics or timing. Keep source
  revisions/pages and unresolved wording visible in the specification.
- TUSB320LAI is primary; LAI/HAI, LI/HI and original TUSB320/TUSB320I have explicit
  capability differences. Gate TUSB322I operations on their own evidence. TUSB321
  GPIO-only operation is outside the I2C library. ACK or a shared ID is not proof
  of an exact variant or every family capability.
- Deliberately compose mixed RO/RW/W1C/reset writes. IRQ ACK preserves actual
  observed/trusted control bits, never unapplied staged settings. Status reading
  is not an implied ACK; coalescing latches do not promise lossless event capture.
- Keep 0A disableTerm and 45 disableRdRp distinct. Apply the verified per-variant
  role-change sequence and required wait. Do not label termination enabled while
  another applicable disable control remains effective or evidence is unresolved.
- Change only requested fields that differ from proved actual settings. A no-op
  apply verifies without writes. Base attached-mode rejection applies to an actual
  mode change, not an independently permitted current-only update. Admission or
  pre-write cancellation alone does not erase otherwise valid actual evidence.
- Initialization is read-only; applying a profile and resetting are explicit
  operations. No automatic reset, role change, IRQ clear or desired-profile replay.
- Base TUSB320/I post-dead-battery recovery is the explicit
  `startRecoverDeadBattery` operation in the existing engine: qualified 0x45
  writes 0x04, at least 30 ms wait, then 0x00 and verification. The application
  establishes stable VDD and when source-capable startup needs it. Do not apply
  this sequence to later variants or infer its history from one register read.
- CC current indications are not measured load or a USB PD contract. The core
  owns no VBUS switch, charger, USB stack or external power policy. Document the
  TUSB322I's device-side VCONN effects without turning them into application policy.

## Examples, tooling and documentation

- Maintain one shared CLI and thin Arduino/native-IDF front ends using
  [CLI_CONTRACT](docs/contracts/CLI_CONTRACT.md). Keep help, aliases, strict parsing,
  typed output, bounded console work and cached/live/staged/write semantics aligned.
- Keep firmware commands tied to single core operations. Python runners sequence
  repeated reads, dumps, soak tests and fixture suites, taking each owned result.
  Do not create a second firmware scheduler or terminal-result store for them.
- Python runners must correlate fresh requests/results and check firmware-reported
  identity. Host checkout identity is not proof of flashed firmware. Preserve
  failed/incomplete evidence; missing fixtures are NOT RUN, not PASS.
- On Windows use `scripts/pio.cmd` once created, with the existing VS Code-managed
  PlatformIO executable. Do not install another PlatformIO Core. If a required
  tool is unavailable, report that check and continue independent work.
- Use the actual repository commands. Maintained checks are
  CMake/CTest with `TUSB32X_BUILD_TESTS=ON`, version `check`, Doxygen, contract,
  Python and package guards, then relevant S2/S3 Arduino/native-IDF links. Only report checks that actually ran.
- Documentation accompanies each behavior change: file/type/member/function
  Doxygen, Python docstrings, affected README/CHANGELOG/guides and validation.
  Document units, ownership, lifetimes, preconditions, side effects, error meaning
  and work bounds. Explain subtle masks, wait anchors and state invariants near
  the implementation.
- Follow [MAINTAINABILITY](docs/contracts/MAINTAINABILITY.md). Documentation checks
  must catch missing comments and hidden public APIs, not just produce no warnings.
- `library.json` is version truth. Use the generator's
  sync/check/bump/set workflow; do not hand-edit generated Version.h. Keep package,
  component, CMake and Doxygen versions aligned. Change versions only for intentional releases.
- Preserve evidenced maintainer/license metadata and vendor terms. Keep reference
  URLs, revisions, retrieval dates and SHA-256 hashes. Do not compile or package
  vendor reference sources as production code or invent tested support claims.

## Delegation and completion

- Subagents and model selection by task complexity are authorized. Follow
  [AGENT_WORKFLOW](docs/contracts/AGENT_WORKFLOW.md), use available runtime models,
  assign disjoint write scopes and freeze shared contracts before parallel edits.
  Delegate independent work; the lead integrates and reviews returned evidence.
- Keep `docs/implementation-progress.md` current during execution: task status,
  branch, sources re-audited, decisions, checks, completed commits, sync status and
  unresolved work. Use `docs/design-decisions.md` for material contract choices.
- Before finishing each task, review the full change, run appropriate checks,
  update documentation, commit coherent completed work, sync and verify upstream.
  Fix locally resolvable failures. Record real limitations rather than claiming
  completion from plans, tests that did not run or an unsuccessful push.
- Handoff states the result, validation and limits, branch/commit and sync result,
  with links to useful files. Keep hardware qualification separate from software
  readiness and avoid claiming support beyond the evidence.

## Adapter, runner and distribution checks

- The recording backends exercise adapter behavior at 1000 Hz and 100 Hz.
  For SDK links use `scripts/pio.cmd run -d test/arduino_sdk -e arduino_s2
  -e arduino_s3` and `scripts/pio.cmd run -d test/idf_sdk -e idf_s2 -e idf_s3`.
  Follow [Wire prerequisites](docs/arduino-transport.md) and
  [native IDF prerequisites](docs/idf-transport.md). Linking does not qualify
  timing, serialization, controller retirement or board behavior.
- For fixture changes run `python tools/test_tusb32x_fixtures.py` and
  `python tools/test_tusb32x_recovery.py` plus the registered runner and
  transcript checks. Keep expected outcomes independent of the observation.
  Missing equipment remains NOT RUN. Preserve failed operations, effects,
  cleanup obligations and uncertainty. Local cleanup cannot prove hardware
  recovery. A base power-cycle plan must carry `base_recovery_required` across
  sessions until a newly qualified recovery completes. A console reboot on
  a base part requires declared continuous target VDD.
- Use `python tools/test_check_package.py -v`, then
  `scripts\pio.cmd pkg pack . --output build/TUSB32x.tar.gz` and
  `python tools/check_package.py --archive build/TUSB32x.tar.gz --out build/package-check`.
  Build only trusted locally packed sources. Preserve both manifest allowlists,
  firmware identity scripts, clean extraction and actual compiler dependency
  checks. Keep local settings, caches, binaries and reference files out.
- `python tools/check_ci.py` checks the real workflow using PyYAML 6.0.3.
  Its negative fixtures run in `validate_runner`. Preserve compiler and
  Python launcher spellings. See [CI matrix](docs/development.md#declared-ci-matrix)
  and [validation](docs/validation.md) for coverage and evidence.

## Commit and pull request attribution

Credit human contributors for their work. Omit AI co-author trailers, AI-generated
signatures or sign-offs, generated-by footers, session links, and other AI
attribution from commit messages and pull request titles and descriptions.
