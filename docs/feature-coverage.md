# Feature, source and verification coverage

The tables map each capability to the public API, CLI and named test cases.
**Implemented** means the software path exists. **Gated** operations are
unavailable. **Outside API** covers board responsibilities and excluded
devices. Physical qualification is **NOT RUN**.

The [variant matrix](variant-matrix.md) owns exact electrical limits and named
conflicts. Source IDs mean B = SLLSEN9F March 2022 (TUSB320/I), L = SLLSEP2D
May 2017 (LI/HI), A = SLLSEQ8D May 2017 (LAI/HAI), V = SLLSEO5D March 2021
(TUSB322I), N = SLAAE24 May 2021 and G = SDAA284 March 2026. G0/G1 are
SLLSEO6C August 2018 / SLLSER2A May 2017 (GPIO-only TUSB321/TUSB321AI).
All citations below use printed pages of the [repository-only archived sources](https://github.com/janhavelka/TUSB32x/blob/main/docs/reference/README.md).

The [register map](register-map.md) and [device procedures](device-behavior.md)
are the authoritative field and sequence contracts. The [CLI guide](CLI.md)
defines exact grammar and aliases: profile setters only stage a candidate;
`apply` explicitly admits a core operation. `read` performs live observation;
`sample` and `freshness` report cached evidence. All 55 command rows are implemented.

Tests below are real source files under `test/`, with named functions also mapped
in [repository-only protocol conformance](https://github.com/janhavelka/TUSB32x/blob/main/docs/protocol-conformance.md). P = `test_protocol.cpp`,
C = `test_codecs.cpp`, O = `test_operations.cpp`, F = `test_profile_observation.cpp`,
A = `test_profile_application.cpp`, R = `test_reset_recovery.cpp`,
S = `test_port.cpp`, I = `test_interrupt.cpp`, D = `test_diagnostics.cpp`,
Vd = `test_validators.cpp`. P/C run in `tusb32x_protocol`, O/F/A/R in
`tusb32x_operations`, S/I in `tusb32x_port`, D in `tusb32x_diagnostics` and
Vd in `tusb32x_validators`. CLI tests run in `tusb32x_cli` from
`cli/test_cli.cpp`, `cli/test_cli_operations.cpp` and `cli/test_cli_diagnostics.cpp`;
`cli_contract` and `cli_transcript` execute the built host fixture. The rows map
coverage by source. [Repository-only validation](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md) records host, firmware and CI results by revision. Fixture-plan tests use
modeled hardware and do not close physical qualification or silicon gates.

| Feature and state | Variants | Evidence class; exact source | Implemented API / CLI | Tests and remaining qualification |
| --- | --- | --- | --- | --- |
| Register access/defaults and safe byte composition — Pure helpers and safe owner raw access implemented | B/L/A/V with exact write gates | TI fact: B Tables 7-6/7-7 pp16–19, L/A Tables 6–12 pp16–20, V Tables 6-6–6-11 pp17–20; masks, partial base defaults and policy in register guide | CommandTable, codecs, raw diagnostics / reg, wreg, decode | Literal D01–D36/C01–C21/N01–N25; eight access-mask partitions; base unknown defaults never asserted zero; separate profile comparison masks; P::accessAndRanges and composedWriteFrames, C::composeRejections; CLI rawReadAliasesAndFailures, pureDecodeAndVariantGates and rawWriteEffectsAndProcedureDenial |
| Explicit variant/address validation and binding — Implemented | Six 320 parts + V | TI fact: B pins p4/§7.5 p15; L/A pins p3/§7.4 p15; V pins p3/§6.5 p15. Policy: no auto-detection | validateDriverConfig, bind / variant, addr, bind, capabilities | P::addressesAndBindings; Vd::bindingAddressesCallbacksAndTimeouts; CLI stagingAndAtomicTargets; no callbacks on rejected pairs |
| Eight-byte identity — Implemented through initialization | B/L/A: 30 32 33 42 53 55 54 00; V: 32 32 33 42 53 55 54 00 | TI fact: B Table 7-7 p16; L/A Table 7 p16; V Table 6-7 p17 | startInitialize, diagnostics / init, probe, capabilities | P::identityAndRevision, transportedIdentityAndRevision; O::identityAndUnsafeControls; CLI admissionAndAliases and successfulReadOnlyRoutesAndReset |
| Revision acceptance — Implemented through initialization; unknown revisions gated | L 01, A/V 02; B no A0 | TI fact: L/A Table 12 p20, V Table 6-11 p20; policy in variant guide; code observation REVISION_06 | startInitialize; readRegisterSync / init, reg, diag | P::identityAndRevision; O::identityAndUnsafeControls; D::rawReadMapAndSlot; CLI failuresAndVariantGates; revision 06 remains rejected |
| Read-only initialization/profile observation/reconciliation/verify — Implemented | All seven I2C variants with per-feature gates | TI fact: documented identity/control maps B pp16–19, L/A pp16–20, V pp17–20. Policy: no automatic writes | startInitialize/startReadProfile/startReconcile/startVerifyProfile / init, profile read, verify, reconcile | O::initializationAndBudgets; F::everyReadFailureAndInterruption; A::noOpAndVerification; CLI successfulReadOnlyRoutesAndReset; no writes or desired adoption |
| Port attachment, role and orientation — Implemented; physical mapping unqualified | B/L/A/V | TI fact: B §7.3/Table 7-7 pp10–13,17–18; L/A §7.2/Tables 8–9 pp10–12,17–18; V §6.3/Tables 6-8–9 pp9–13,17–19 | startRefreshPort, portSnapshot / read, sample, freshness | S::independentStatusEncodings, changedBookends, ccAndVbusEvidence; CLI successfulReadOnlyRoutesAndReset and portFormatterAndStatusMessageBounds; physical mapping NOT RUN |
| Current detection category — Implemented decoding/publication; physical freshness gated | B/L/A/V | TI fact/conflict ATTACHED_CURRENT: B §7.3.1.2 p11; L/A §7.2.1.2 p10; V §§6.3.2.2–3 pp10–11; G Figure 2-1 p8 | startRefreshPort / read, sample | S::independentStatusEncodings; modeled role-current fixture tests exercise explicit base reset; exact-part attached-current tracking remains unqualified |
| Current advertisement — Implemented B/L/A; gated change on V | B/L/A/V | TI fact: B §7.3.2 p12/Table 7-7 p17, L/A §7.2.2 p11/Table 8 p17; conflict V_ADVERTISEMENT, V Figure 6-3/Table 6-8 p17 | DeviceProfile.sourceCurrent, startApplyProfile / current, apply | C::encodeDomains; A::baseAttachmentAndWriteOrder, noOpAndVerification, gated322Changes; CLI stagingAndAtomicTargets, irqAndApplyEffects; local-source supply qualification remains external |
| Base mode selection — Implemented | TUSB320, TUSB320I | TI fact: B §§7.4.1–2 p14/Table 7-7 p19 | DeviceProfile.portMode, startApplyProfile / mode, apply | A::baseAttachmentAndWriteOrder, interruptedBaseModeEvidence; CLI irqAndApplyEffects; base cable-race prevention remains an owner prerequisite |
| Extended mode selection — Implemented; LI/HI application caution | LI/HI/LAI/HAI | TI fact: L/A §7.3.2 p14, Tables 9–11 pp18–20; current LI/HI product-page recommendation in variant guide | startApplyProfile / mode, apply, capabilities | A::literalModePlans, physicalModeWait, exactWaitGatesAndLateFinalTime; CLI irqAndApplyEffects; no LI/HI physical DFP/DRP claim |
| 322 DFP/UFP selection — Implemented with write gates | TUSB322I | TI fact: V §§6.3.2.1–2 pp10–11, Table 6-10 p20 | startApplyProfile / mode, apply | A::literalModePlans, ufpAndSettingsOnlyPlans, tusb322ModeWriteFailures; CLI failuresAndVariantGates; no inherited 5 ms wait |
| 322 direct return to DRP — Gated | TUSB322I | Unresolved V_RETURN_DRP: V §6.3.2 p9, §6.3.2.3 p11, Table 6-10 p20 | startApplyProfile / mode drp, apply | A::gated322Changes; D::rawWriteGuards; gate rejects actual changes without a reset fallback; existing equivalent DRP remains readable |
| Try.SNK / Try.SRC, UFP accessories, termination disable — Implemented; V UFP-accessory writes gated | L/A/V; absent on B | TI fact: L/A §7.2/Tables 8–10 pp10–11,17–19; V §6.3/Tables 6-8–10 pp9–12,17–20; V_FAULT_CLEAR affects 09 bit 0 writes | DeviceProfile fields / preference, ufpaccessory, termination, apply | C::decodeBytesAndErrors, encodeDomains; Vd::profileCapabilityCombinations; A::ufpAndSettingsOnlyPlans, gated322Changes; CLI stagingAndAtomicTargets |
| Duty/debounce and accessory decoding — Codes/apply/port implemented; V duty writes gated | B/L/A/V, exact per-variant encodings | TI fact: B Table 7-7 pp17–19; L/A Tables 8–10 pp17–19; V Tables 6-8–10 pp17–20; V_FAULT_CLEAR affects 09 bits 2:1 writes | validateProfile, codecs, startApplyProfile, portSnapshot / duty, debounce, decode | C::decodeBytesAndErrors, encodeDomains; S::independentStatusEncodings; A::gated322Changes; CLI pureDecodeAndVariantGates and stagingAndAtomicTargets |
| Separate 45 Rd/Rp control — Implemented B/L/A; unavailable V | Six 320 parts only | TI fact: B Table 7-7 p19; L/A Table 11 p20; V complete map pp17–20 lacks 45 | DeviceProfile.disableRdRp / rd-rp, apply | A::internal45QualificationAndStagedControls; O::independentTerminationEvidence; D::rawWriteGuards; CLI failuresAndVariantGates; no 45 access on V |
| Explicit reset — Implemented, effect differences retained | B/L/A/V | TI fact: B Table 7-7 p19/§6.7 p7; L/A Table 10 p19/§6.7 p6; V Table 6-10 p20/§5.7 p7/§6.3.2 p9 | startReset / reset | R::literalSuccessAndDesiredRetention, everyCallbackFault, independentPhysicalWaits; CLI successfulReadOnlyRoutesAndReset; modeled reset-termination plans; physical reset timing NOT RUN |
| Post-dead-battery Rp recovery — Implemented B only | TUSB320, TUSB320I | TI fact: B §7.4.3 p14; conservative identity/readback prerequisites are library policy | startRecoverDeadBattery / recover-dead-battery | R::admissionAndPrechecks, literalSuccessAndDesiredRetention, recoveryHistoryAndExplicitRestart, diagnosticAfterBaseRecovery, publishedProfileAfterRecoveryMismatch; CLI failuresAndVariantGates; modeled base reset-termination plans; no inferred readiness from clear 45 |
| IRQ observation — Implemented in refresh; ACK / bounded service — Implemented B/L/A, gated V | B/L/A/V | TI fact: B Table 7-7 p18; L/A Table 9 p18; V Table 6-9 pp18–19; N §8 p9. Unresolved V_FAULT_CLEAR | startRefreshPort, startAcknowledgeInterrupt, startServiceInterrupt / irq read, irq ack, irq service | I::everyAckByteAndStaged02, serviceUsesFinalControlsAndBookends, finiteLatchRaces, everyTransportFailure; S::admissionAndPublication; CLI irqAndApplyEffects and cachedInterruptHistory |
| VCONN — Autonomous silicon effect, no software enable API; fault clear gated | TUSB322I only | TI fact: V §5.3 p4/§5.5 p6/§6.3.8 p13; unresolved Table 6-9 p19 | Raw port/fault evidence / read, decode; no VCONN setter | Ra/source/detach physical fixture with board-owned 5 V VDD prerequisite and 4.75–5.5 V VCONN qualification; limit 225/300/375 mA min/typ/max, R_ON1.25 Ω max documented; active cable not powered-VCONN proof; six 320 parts have no VCONN control |
| Safe raw register diagnostics — Implemented; V 08/09 writes gated | All seven, exact allowlists | TI fact: complete maps above; policy: explicit pointers, no bypass of identity/access/procedure gates including V_FAULT_CLEAR | readRegisterSync, writeRegisterSync / reg, wreg, decode | D::rawReadMapAndSlot, rawWriteGuards, rawOrdinaryWrites, rawAckUsesOnlyActualControls; CLI rawReadAliasesAndFailures and rawWriteEffectsAndProcedureDenial |
| GPIO-only parts — Outside API | TUSB321 (321I in G summary), TUSB321AI (321A summary) | TI fact: G0/G1 §5 p3 and G Figure 2-1 p8 | No Variant members or probe addresses | Vd::bindingAddressesCallbacksAndTimeouts; P::accessAndRanges; no GPIO-only Variant member or discovery probe |
| Power, straps, pin levels, bus timing — Outside API | Each exact variant | TI fact/conflicts: detailed tables and STARTUP_EN/SUPPLY_SUMMARY/L_CC_RATING/ID_OFF_RATING/BASE_VALID_TIME in variant guide | Application adapter/BoardConfig; bus/capabilities reports assumptions only | Actual recording-backend Arduino/native-IDF tests and linked SDK fixtures; board supply/startup/aggregate timing traces remain NOT RUN; no core GPIO/rail control |
| USB policy, PD and board interchangeability — Outside API | Entire family | TI fact: N §3 p4; B §7.3.1.1 p11, L/A §7.2.1.1 p10 and V §6.3.2.1 p10 DFP exception; exact pin tables | No USB stack, charger/VBUS switch or mux control in core | tusb32x_portable_consumer and tusb32x_host_basic; no PD, e-marker, ADC, power switch or connector-mux API; physical interoperability remains outside host evidence |

## Procedure-to-API, CLI and test coverage

Source IDs and exact revisions above apply to these citations. P/T vector IDs
refer to the [procedure vectors](device-behavior.md#independent-procedure-and-failure-vectors).

| Specified plan / variants | TI source and selected policy | Implemented API / CLI | Coverage and remaining qualification |
| --- | --- | --- | --- |
| Explicit pointer/STOP transport; B/L/A/V | B §7.5 pp15–16; L/A §7.4 p15; V §6.5 pp15–16; one aggregate terminal callback | Callback adapters / bus, reg | P27–P28; lock across both phases, no retries/pending DMA; see [Wire](arduino-transport.md) and [native IDF](idf-transport.md) for SDK limits |
| I/P/F read-only proof; B/L/A/V; initialize/read/verify/reconcile implemented | Exact identity/map tables above; scalar controls, fixed one-pass proof and incomplete-effect restrictions are policy | startInitialize, startReadProfile, startVerifyProfile, startReconcile / init, probe, profile read, verify, reconcile | P/F exact reads, fresh completion, termination, reserved/partial/cancel/deadline and reset-pending proof, no second F or writes, desired mismatch, mode-write and recovery history |
| Ordinary settings/45; B/L/A, only permitted 0A changes on V | B Table 7-7 pp17–19; L/A Tables 8–11 pp17–20; V Table 6-10 pp19–20 | startApplyProfile / current, duty, debounce, preference, termination, rd-rp, apply | P04/P08/P11–P12/P29; confirm 45[1:0] = 00 before W45 (conservative B policy), preserve independent gates and actual controls |
| Base mode; B | B §§7.4.1–2 p14/Table 7-7 p19; owner excludes cable race | startApplyProfile / mode, apply | P09–P11; precheck before any write, no blanket attached-current ban |
| Extended role; L/A | L/A §7.3.2 p14; held-disabled final state policy from Table 10 p19 | startApplyProfile / mode, termination, apply | P01–P04; T01–T02/T05–T12; failure at every separate write, six-tick wait |
| DFP/UFP role; V | V §§6.3.2.1–2 pp10–11, Table 6-10 p20; no added 5 ms | startApplyProfile / mode, apply | P05–P08; no direct return-to-DRP or hidden reset; unchanged gated 08/09 permit independent 0A work |
| One-shot reset; B/L/A/V | B Table 7-7 p19/§6.7 p7; L/A Table 10 p19/§6.7 p6; V Table 6-10 p20/§5.7 p7/§6.3.2 p9 | startReset / reset | P17–P20; T04/T07–T12; 96 ticks, actual controls not defaults, V semantic-DRP consistency policy, no desired replay |
| Base recovery; B only | B §7.4.3 p14/Table 7-7 p19; identity, internal-zero/pre-read, final proof and other-transition gate are library policy | startRecoverDeadBattery / recover-dead-battery | P13–P16/P30; T03/T06–T12; 4 callbacks/6 TX/2 RX,31 ticks, no transient publication/hidden cleanup |
| Fixed port observation; B/L/A/V; implemented | Status tables above;09/08/09 and E0 coherence comparison are policy | startRefreshPort / read, sample, irq read | P24/P26/P28; no retry-until-stable, no fresh physical-current inference |
| ACK/service; B/L/A only; implemented | B Table 7-6 p16/Table 7-7 p18; L/A Table 9 p18; N §8 p9; bounded recheck policy | startAcknowledgeInterrupt, startServiceInterrupt / irq ack, irq service | P21–P26; ACK 2 callbacks/3 TX/1 RX, service 5 callbacks/6 TX/4 RX; complete pre-ACK observation survives later error; coalescing/reassertion, V rejects before traffic |

## Owner behavior and diagnostics

The [API acceptance vectors](api-contracts.md#behavioral-acceptance-vectors)
cover ordering, preservation of outputs, token lifetimes, effects and health.
The [owner portability matrix](https://github.com/janhavelka/TUSB32x/blob/main/docs/owner-portability.md)
maps deadline, clock, fairness, lifetime and allocation tests to their suites.

| Contract | Public API | Executable checks |
| --- | --- | --- |
| Initialization and proof | `startInitialize`, `startReadProfile`, `startReconcile` | O::initializationAndBudgets, F::everyReadFailureAndInterruption and reconcileResetWait. A profile read alone cannot promote trust. |
| Application and verification | `startApplyProfile`, `startVerifyProfile` | A::noOpAndVerification, faultsAtEveryWriteAndProofRead and mismatchAndExplicitRecovery. A failed operation may still have changed hardware. |
| Termination after base recovery | `readRegisterSync`, `configurationSnapshot`, `diagnostics` | R::diagnosticAfterBaseRecovery, baseDiagnosticReadBoundaries, adverseBaseReadBeforePublication and publishedProfileAfterRecoveryMismatch. Matching observations preserve independent disable proof while recovery remains unresolved. |
| Literal 322I mode representation | Raw and typed 0A writes, `startReconcile` | D::equivalentModeObservationsRevokeStaleWriteImages. An equivalent DRP encoding preserves semantic trust but revokes permission to reuse a stale byte. |
| IRQ preservation | `startServiceInterrupt`, `portSnapshot` | I::serviceUsesFinalControlsAndBookends and recheckContradictionRetainsPublication. ACK uses the final controls. The completed pre-ACK observation survives later failures. |
| Transport accounting and passive health | `transportStats`, `diagnostics`, `projectHealth` | D::callbackNormalizationAndRawIsolation, saturationWithoutPublicSeeds and managedHealthAndClear. Raw attempts count separately from managed health. OFFLINE permits explicit requests. |

## Shared CLI and console

The [CLI guide](CLI.md) lists all 55 canonical commands and their aliases.
`tusb32x_cli` and `tusb32x_console` check parsing, staging, cached responses,
callback budgets, generations, queue pressure and output loss. The CLI
admits, queries or cancels an operation locally. Its tick polls at most once
per turn. `test/cli/test_cli_operations.cpp` exercises the following routes.

| CLI grammar / aliases | Core API or evidence | Executed checks |
| --- | --- | --- |
| init / initialize / probe | startInitialize | admissionAndAliases; successfulReadOnlyRoutesAndReset: no reset/ACK/replay, exact identity/profile reads |
| read / status; irq read | startRefreshPort | admissionAndAliases; budgetsAndAutomaticProgress; retained historical/invalidated port evidence |
| profile read; reconcile | startReadProfile; startReconcile | successfulReadOnlyRoutesAndReset: read-only, unchanged desired, pending IRQ retained |
| apply; verify / selfcheck / selftest | startApplyProfile; startVerifyProfile | admissionAndAliases; irqAndApplyEffects; failuresAndVariantGates: desired capture, verification/failure, 322I changed-field gates |
| irq ack / irq service | startAcknowledgeInterrupt; startServiceInterrupt | irqAndApplyEffects: actual 50% versus staged/desired 30%, exact W1C bytes and bounded recheck |
| reset; recover-dead-battery | startReset; startRecoverDeadBattery | successfulReadOnlyRoutesAndReset; immutableTimeAndLateSuccess; failuresAndVariantGates: literal reset command, base-only 04/wait31/00, admission denial |
| job / job status / progress; job auto / job step | progress; one tick poll | budgetsAndAutomaticProgress; rejectedOwnerClockSamples: zero/one/255, explicit overrides auto, one callback, no hidden clock errors |
| cancel / job cancel / stop | cancel; retained effects | admissionAndAliases; irqAndApplyEffects: no rollback after possible write, configuration UNKNOWN |
| result / job result; result take | resultSnapshot; takeResult | retainedResultsAndCorrelation; outputLossAndTakeReservation: origin/nonce, request 24 after 25, stale token, repeated query, take once and pre-consumption reservation |

### Diagnostics

`test/cli/test_cli_diagnostics.cpp` exercises the raw, cached and diagnostic
commands with the same core instance and injected pin reader.

| CLI routes / aliases | Core API / source | Executed evidence |
| --- | --- | --- |
| reg / rreg / rawread | readRegisterSync; public decodeRegister for returned codes | rawReadAliasesAndFailures; pureDecodeAndVariantGates; everyRawCallbackStatus: one callback, all variants/errors, original detail and no managed accounting |
| decode | decodeRegister | pureDecodeAndVariantGates: no binding/I2C, reserved fields remain invalid, supplied codes do not imply port applicability |
| wreg / rawwrite | writeRegisterSync | rawWriteEffectsAndProcedureDenial; everyRawCallbackStatus: actual W1C/duty preservation, forbidden sequence shortcuts, uncertain acceptance/trust; failedRawWriteUnderBackpressure never retries |
| irq / intpin | cached diagnostics.interrupt / opt-in Platform.readInput | cachedInterruptHistory; pinAndInvalidationEvidence: historical versus sampled level, missing/failing reader remains unknown, no GPIO setup |
| invalidate / forget-evidence | invalidateDeviceState / forgetDeviceEvidence | pinAndInvalidationEvidence; parserAndOwnerExclusion: explicit reason, retained effects/results/historical port; active/bound/result gates and target edits never forget implicitly |
| drv / health / state; diag | projectHealth(default policy); cached diagnostics | healthAndManagedProbe; automaticTrafficIsSeparate: managed-only projection, independent trust/effects, original failure/time validity and no policy/admission control |
| xfer_stats / counters; xfer_assert; xfer_reset | transportStats / pure exact comparison / clearTransportStats | rawReadAliasesAndFailures; healthAndManagedProbe; root CLI limit fixtures: all-callback source, saturated rejection, exact zero/one deltas and idle clear invariance |
| cfg / settings / profile show | configurationSnapshot including CONFIG_DETAIL | configurationMismatchDetails: independently observed mismatch reg8/expected64/observed128/mask192 and acquisition time, result retained |

`tools/check_cli_contract.py` executes all canonical/alias/help routes through the
built fixture and independently checks callback/write effects and all required
records. The transcript reuses its help comparison. Registered `cli_contract`
and `cli_contract_negative` reject deliberately broken alias/schema dependencies.
There is still one `cli_transcript` registration. Maximum-width actual formatter
fixtures and all 33 schema bounds include newline/NUL; console and raw congestion
cases keep whole-record loss honest. None of these host tests qualify serial,
adapter framing, connector/CC/INT behavior or firmware memory/timing.

## Arduino adapter and applications

The [Wire tests](arduino-transport.md) use recording SDK boundaries at 1000 Hz
and 100 Hz. They check STOP-separated transfers, shared serialization,
timeout clipping and restoration, retirement after failed receives, callback
detail and counter saturation. Separate SDK fixtures link the real adapter.
Ten lifecycle and USB receive-loss scenarios plus two pin-conflict builds
exercise the application with the shared CLI.

| Requirement / capability | Implementation | Executable evidence |
| --- | --- | --- |
| Read-only startup, exact result ownership, failure without retry | ExampleOwner; primary hands off to shared Cli | tusb32x_example_owner, tusb32x_example_integration |
| Fixed two-target fairness and deferred explicit IRQ service | Secondary ExampleOwner, shared Context, alternating application turns | tusb32x_example_owner and the two owner-service firmware builds |
| USB backpressure independent of owner progress | OutputMailbox; static worker; one CLI ConsoleBuffer | tusb32x_output_mailbox concurrent blocked worker; tusb32x_cli applicationRecordOrdering; tusb32x_example_integration |
| Local shutdown and retained external results | ExampleOwner::stop, ExampleApp shutdown before Wire.end | tusb32x_example_owner, tusb32x_example_integration; actual SDK linkage |
| Explicit variant/address/pins, no universal enable pulse | BoardConfig and board qualification gate | Compile-time/runtime validation; SDK images; physical fixture NOT RUN |
| Existing core/CLI and adapter semantics | Same engine, command table and terminal Wire callbacks | Registered core/CLI/console/adapter regressions |

See [Arduino integration](arduino-examples.md) for exact supply/strap/current,
VBUS_DET and VCONN requirements. Host/SDK checks do not qualify physical behavior.

## Native IDF adapter

| Requirement / capability | Implementation / source | Named executable evidence |
| --- | --- | --- |
| Borrowed exact target; reject async/invalid configuration before SDK | tusb32x_idf::validateContext; IDF 5.5.5 and 6.1.0 queue-depth selection | localRejections, borrowedLifecycleAndSharing in tusb32x_idf_transport_1000/100 |
| Explicit pointer STOP/read STOP, seven-bit addresses | write/writeRead; TI programming sections cited in native guide | exactTransfers; real idf_s2/idf_s3 links |
| Aggregate finite budget, coarse ticks, unchanged error output | phaseTimeout/transfer; audited SDK wait-site bound | aggregateTime, publicationAtDeadline at 1000/100Hz |
| Full native error detail, no guessed NACK or partial bytes | sdkStatus, BackendStats | failuresAndRetirement, clockAndSaturation |
| Shared controller retirement and non-owning shutdown | BusContext; same-core synchronous SDK lifetime | failuresAndRetirement, borrowedLifecycleAndSharing; application cleanup rules documented |
| Framework-free core and actual native component linkage | Existing root component; test/idf_sdk main and real adapter | S2/S3 component fixture links without Arduino or CLI sources |

The [native integration guide](idf-transport.md) states the source revision,
exact configuration gates and required application qualification. Fake timing
tests exercise the finite envelope, not physical ISR/waveform behavior. Native
CLI, flashing, HIL and board timing/electrical qualification remain separate.

## Native IDF CLI application

| Requirement | Actual application/API path | Executed evidence |
| --- | --- | --- |
| Native core + shared CLI without Arduino | basic/main source list, native ExampleApp + adapter | Real IDF 5.5.5 S2/S3 default and qualified-path links; symbols/source lists inspected |
| Isolated configuration and renamed roots | Project SDKCONFIG/dependency lock per absolute build directory; directory-derived REQUIRES | tusb32x_idf_example_config real host CMake fixture and renamed-root actual S2 image |
| Explicit safe default wiring and readiness | Native BoardConfig, local validateTarget and exact copied SDK metadata | Diagnostic/pin-conflict, configured/absent IRQ and existing-owner cases |
| Read-only startup ownership | Existing ExampleOwner initialize/refresh/exact take; CLI tick drains only during startup | Startup/failure/full-output cases; no write/ACK/reset/recovery; no unowned result fence |
| Bounded native console | Exclusive UART0 RX64/turn, FIFO offer256, retained suffix, zero-wait SDK calls | Multiline/partial/zero output, before/after-read error and full-event-queue fail-closed cases |
| Outcome/effect retention before deletion | startupOwner.stop/end, CLI snapshot, owned device then bus then console release | Active/startup/retained-result shutdown, creation/deletion failures, no cleanup retries, external bus preserved |
| FIFO completion and finite teardown | uart_wait_tx_done(...,0), 64-turn cap plus optional failed-delete report phase | FIFO pending/stalled, backpressure, console-delete failure and configured-runtime scenarios |
| Actual incremental firmware identity | Example-only custom build target; exact-root Git/dirty/UTC/target | Four Python configuration/identity cases; renamed archive reports unknown rather than parent Git |

Twenty-eight registered scenarios use the application, shared CLI and core
with recording SDK boundaries. Host checks and linked images leave serial
delivery, IRQ/CC/VBUS behavior and board timing unqualified. See the
[native guide](../examples/esp_idf/basic/README.md) for commands and prerequisites.

## Plain C++ owner integration

| Contract | Public consumer/owner behavior | Executed evidence |
| --- | --- | --- |
| Runnable framework-free ordinary owner | Existing host/basic main/profile C++17 TUs, fixed simulated LAI callbacks and synthetic time | tusb32x_host_basic plus standalone tests-OFF CMake/native PlatformIO runs; admission, one-callback ceiling, exact take, status/effect and explicit end |
| Delivery and operation outcome remain separate | Explicit apply followed by external reset and independently selected read-only reconcile | Host requires delivery OK with CONFIGURATION_MISMATCH payload, NONE effect/no replay and KNOWN differing actual configuration |
| Two independent targets sharing external serialization | Existing Scheduler/Bus test fixture; no FieldCore include or product queue in core | Existing waiting/IRQ/failure fairness and queue/result backpressure; staleRequestsPreserveBothOwners adds active/terminal stale-token rejection without peer damage |
| Cancellation/effects and separate owner policy | cancel retains exact result; later caller-selected startReconcile | cancelledApplyNeedsResultTakeAndSeparateReconcile covers pre-write NONE/KNOWN and post-write PARTIAL/UNKNOWN, result fence and read-only actual proof; existing late-write matrix covers INDETERMINATE errors |
| External power/reset notification is local | invalidateDeviceState, unrelated raw read, separately selected reconcile and refresh | externalPowerEventNeedsFreshProofAndPortPublication keeps old observation invalidated until a complete new publication; another owner continues |
| Borrowed bus/context outlives drivers | Bus declared before driver storage; explicit end/result delivery while context live | shutdownEndsBothOwnersBeforeBorrowedBusDies; scope-exit end checks consume zero callbacks and never hold locks between polls |
| Caller-selected original-part startup recovery | Existing typed startRecoverDeadBattery after identity/readiness | waitingOwnerDoesNotHoldBus retains qualified base recovery without copying its sequence into consumer code; read-only reconcile does not certify its history |

The [integration guide](integration.md) maps generic owner responsibilities
to the public methods. The example uses simulated callbacks and time.

## Python sessions and evidence

| Contract | Implemented boundary | Executed evidence |
| --- | --- | --- |
| Strict schema and framing | Existing contract parser/closure validator plus bounded Session assembly; extension fields cannot replace proof | hil_runner fake serial: fragments, CRLF/ANSI noise, echo-only PASS, missing/duplicate/contradictory records and exact profile sources |
| Request/token ownership | Increasing new ACK/MARK IDs, one original operation and exact result take; older origin traffic stays valid | Query/marker interleaving, wrong/reused/foreign tokens, exhaustion and repeated copies; live C++ original/take exchange |
| Deadlines and provenance | Pre-open finite budgets, immutable host operation deadline, checked late replies and separate firmware/host identities | Virtual clock late write/read/fragment and admission tests; expected unknown identity denial, changed identity/boot/loss invalidation |
| Local restoration and effects | Checkpointed local staging/output/auto values; applicable, available baseline and complete restored profile proof without apply | Absent setter field, wrong validity/variant/raw flag/value rejection; cleanup contradiction invalidates the session; real C++ restoration and failed payload under delivery OK |
| Capture and verdicts | Streamed timestamped TX/RX, bounded tail/counters, individual atomic JSON/Markdown replacement, sticky save_error | Artifact caps, atomic replace/fsync/corrective-save faults, required API end marker/original JOB, primary/cleanup separation and final-save Ctrl-C130 |

The [session guide](hil-runner.md) records limits, serial prerequisites,
artifacts and exit conventions. The `hil_runner` suite uses a fake serial peer.
`cli_transcript` runs the real shared C++ CLI and core with simulated devices.

### Runner plans and failure cases

| Family | Real plan and prerequisites | Finite end and tested failure evidence |
| --- | --- | --- |
| readonly | run_plan; explicit target/port for hardware, firmware framing, idle ownership; no apply/reset/ACK | One bounded command/operation sequence and end marker; native normal/failed callback/output-full take, foreign ownership and parser-state fences |
| soak | run_plan; current coherent observation, finite count/interval/duration/run ceilings | At most 100000 observations under a run limit of 86400 s; fake-clock deadline/invalidation/stale/unknown/counter failures, no hidden current-refresh reset |
| orientation | run_fixture_plan; declared reversible partner, expected firmware and supply/startup readiness | Both CC1/CC2 then attested detach/conditional cleanup; actual native plan and deliberately wrong orientation rejection |
| accessory | Same plan; exact declared capability/fixture type and variant | Finite supported accessory list with detach between types; native plan, reserved/absent/unsupported/invalidated rejection |
| role-current | Same plan; controlled dual-role peer and local source supply capability | Finite sink/source categories and DRP; explicit base reset when required; native plan and wrong-current rejection, unexpected partner/supply/failure tests |
| interrupt | Same plan; wired opt-in INT and physical assertion/reassertion | Single bounded ACK/service, 50% actual versus 30% staged duty and unrelated pending latch; native plan and fault/coalescing/pending/missing-input cases |
| reset-termination | Same plan; separately authorized reset, base-only stable-VDD/source-startup recovery action | Explicit normal reset, before-callback cancel/timeout, distinct controls and exact results; complete native LAI/320/320I plans plus literal bytes and separate 31 and 96 ms waits, failed/late/accepted writes and retained uncertainty |
| fault | Same plan; separately authorized NACK/disconnect/power-cycle and exact adapter error codes | No automatic retry or profile restoration; fake and full native LAI faults, local invalidation/raw-read fence and fresh identity; original source power epoch blocks stale startup cleanup |
| console | Same plan plus explicit reconnect owner; authorized finite backpressure/reconnect/reboot, base target-VDD continuity | Whole help response, two fresh Session domains and read-only initialization; two zero-output writes, LOSS after 64 stalled writes, reboot/stale/identity/target/cleanup exceptions |

The [fixture checks](hil-runner.md) keep a single deadline across selected
suites. Before each normal apply they require complete raw and decoded
settings from the same response. A missing field cannot conceal a known
contradiction during initial capture, staging, verification, reconnect or
cleanup. The LAI orientation regression checks two mutation requests and six
simulated C++ writes on success. A missing register 45 blocks the plan.
Conflicting register 45 evidence fails it. Both stop before the first write.

The base power-cycle tests carry the recovery requirement across sessions.
A completed UFP test cannot authorize a new source-capable apply.
The owner must explicitly qualify and run recovery. TUSB322I mutation
plans remain blocked. Its observation and console plans remain available
under the [hardware prerequisites](hardware-validation.md).

## Packaging and firmware

The [package checker](development.md#archive-and-clean-consumers) verifies
the same 77 members in both manifests. `tusb32x_package_safety` checks
malformed archives. `tusb32x_package_consumer` builds and executes a renamed,
extracted CMake consumer with tests OFF. `tusb32x_package_origins` rejects
header dependencies from the checkout or another project. Firmware jobs
consume a single identified archive. See the
[CI matrix](development.md#declared-ci-matrix) for SDK versions, firmware
targets, host toolchains and sanitizer coverage.

## Local validation guards

The source-checkout tools/validate.py selects disjoint native/contracts/doxygen/
python/package CTest groups and explicit arduino/idf-s2/idf-s3 package image links.
It checks actual inventory and JUnit execution, saves command logs and partial
reports, and fails missing tools or unfinished scope. Boundary negative fixtures
supplement independent headers and the allocation-sentinel consumer. Actual
Doxygen plus HTML/XML visibility, helper comments and broken-reference negatives
cover source documentation. Existing CLI parity, version, archive, session and
transcript registrations are reused; runner modules are not discovered twice.
Numeric separators cannot hide forbidden source tokens; real Doxygen fixtures
reject alias-hidden declarations and undocumented pointer/trailing-return helpers.
Storage-failure and overflow fixtures verify incomplete/interrupted exits and
16 MiB retained command-log bounds. The workflow guard checks actual extracted
image commands, archive identity and matrix-target selection, including no-op
and failure-suppression negatives.
See the repository-only [validation guide](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md#local-validation-entry-point).
No validator selection invokes physical HIL, flashing, publication or remote CI.
