# Selected TUSB32x engineering baseline

The [public headers](../../include/TUSB32x/) and [API guide](../api-contracts.md)
define the current interfaces. Keep their spelling, state semantics and bounds
consistent across firmware, tests and guides. Update the [design decisions](../design-decisions.md)
when a change affects ownership, trust or evidence.

## Folder and responsibility map

Use the [source map](../architecture.md#current-files) for production files,
[examples index](../../examples/README.md) for entry points and
[test inventory](../../test/README.md) for executable and compile-only coverage.
Use `<TUSB32x/TUSB32x.h>` to access the public driver.

Keep private helpers private. Add a small `src/` internal header only when two
source files actually need it; do not expose internals through `include/` for
convenience. The facade coordinates the state; there is one transport wrapper,
one register-write composer and one operation engine, not platform-specific
copies. Tests follow responsibility, not one enormous catch-all file.
This layout does not require interfaces, factories, inheritance, allocation,
event buses, workers, scheduler classes, plug-in registries or a public Pimpl.

The [test guide](../../test/README.md) lists the registered behavioral suites.
The CLI transcript runs the built `tusb32x_cli_host` fixture. Compiling it alone
does not exercise the CLI. The core CMake target is `TUSB32x`.

## Status and exact error vocabulary

Use `enum class Err : uint8_t` with the following members, in this order. `OK`
has value zero. Keep names stable. Do not inherit numeric
values from an unrelated device library.

| Err | Meaning and boundary |
| --- | --- |
| `OK` | The requested API action succeeded; for takeResult this means delivery succeeded. Read `OperationResult.status` for operation outcome. |
| `NOT_BOUND` | A required valid transport/device binding is missing. |
| `NOT_INITIALIZED` | This operation needs successful read-only initialization evidence. A read-only probe/observation/reconciliation must still be possible. |
| `INVALID_CONFIG` | Binding or whole silicon profile is internally invalid. |
| `INVALID_PARAM` | Invalid method argument, enum value, register, time interval or budget. |
| `UNSUPPORTED_FEATURE` | A valid request is unavailable on the explicitly selected variant. Reject before traffic. |
| `BUSY` | An active operation owns the instance. |
| `IN_PROGRESS` | An operation was admitted or remains active. It is not terminal transport status. |
| `RESULT_PENDING` | A terminal result occupies the sole slot. Take it before admitting replacement work. |
| `RESULT_NOT_AVAILABLE` | The matching operation has no terminal result yet, or no operation/result exists. |
| `TOKEN_MISMATCH` | A supplied token does not match the represented active operation or result. Preserve both. |
| `TOKEN_EXHAUSTED` | All nonzero token values were used; never wrap into an old token. |
| `TIMEOUT` | The owner operation deadline expired. Distinct from callback `I2C_TIMEOUT`. |
| `CANCELLED` | An admitted operation was cancelled locally. Possible hardware effects remain. |
| `CONFIGURATION_UNKNOWN` | Required verified configuration/effect evidence is unavailable. |
| `CONFIGURATION_MISMATCH` | A successful readback differed in persistent managed bits. It is not a transport error. |
| `CHIP_ID_MISMATCH` | Complete successful identity reads contradicted the chosen identity expectation. ACK alone is insufficient. |
| `I2C_ERROR` | Generic terminal callback failure, including a callback returning illegal IN_PROGRESS. |
| `I2C_NACK_ADDR` | Backend positively reports address NACK. Do not infer it from a generic error. |
| `I2C_NACK_DATA` | Backend positively reports data NACK. Earlier bytes can already have effects. |
| `I2C_TIMEOUT` | A terminal callback timed out or cannot complete within its finite available timeout. It counts as a callback attempt, not proof that bus traffic occurred. |
| `I2C_BUS` | Backend positively reports a bus fault. Recovery remains external. |
| `I2C_BUSY` | Backend reports inability to acquire/use the bus within its bounded contract. It is an attempted callback, unlike local BUSY. |

Do not add `OFFLINE`, cable-detached, sensor-not-ready, conversion, calibration
or FIFO errors. OFFLINE is a projection; detach is a valid observation. A reserved
encoding remains raw evidence with invalid typed fields, rather than becoming a
fake plausible default or an I2C failure.

The public representation is:

```cpp
struct Status {
  Err code = Err::OK;
  int32_t detail = 0;
  const char* msg = ""; // Static lifetime; never a temporary string.
  constexpr Status() = default;
  constexpr Status(Err c, int32_t d, const char* m)
      : code(c), detail(d), msg(m) {}
  constexpr bool ok() const { return code == Err::OK; }
  constexpr bool is(Err value) const { return code == value; }
  constexpr bool inProgress() const { return is(Err::IN_PROGRESS); }
  explicit constexpr operator bool() const { return ok(); }
  static constexpr Status Ok() { return {Err::OK, 0, "OK"}; }
  static constexpr Status Error(Err code, const char* msg, int32_t detail = 0) {
    return {code, detail, msg};
  }
};
constexpr const char* errorName(Err code);
```

The errorName line is a signature sketch: provide its complete constexpr
definition in Status.h so every translation unit can use it, including constant
evaluation. Do not put its only definition in a .cpp file.

`detail` preserves full backend evidence when relevant; document each non-backend
use. Provide one canonical `errorName`, with UNKNOWN for invalid enum input.
Do not add redundant `toString`, `getError`, integer-return or bool-return APIs.
Transport callbacks may return only OK or the I2C_* errors above. Normalize every
other code, including IN_PROGRESS, owner TIMEOUT/BUSY/CANCELLED and invalid enum
values, to I2C_ERROR with the original int32 detail and a static explanatory
message. A callback cannot create an owner cancellation or deadline outcome.
Keep uncertain write acceptance conservative when a callback violates this rule.
The implementation adds complete Doxygen to every declaration, member and enum
value; these compact sketches do not replace source documentation.

## Transport, types and public method names

Keep the observed callback shapes:

```cpp
using I2cWriteFn = Status (*)(uint8_t address, const uint8_t* data,
                            size_t length, uint32_t timeoutMs, void* user);
using I2cWriteReadFn = Status (*)(uint8_t address, const uint8_t* txData,
                                size_t txLength, uint8_t* rxData,
                                size_t rxLength, uint32_t timeoutMs, void* user);
struct OperationToken {
  uint64_t value = 0;
  constexpr bool valid() const { return value != 0; }
};
struct OperationTiming { uint64_t nowMs = 0; uint64_t deadlineMs = 0; };
```

`DriverConfig` contains `i2cWrite`, `i2cWriteRead`, `i2cUser`, `variant`, `address`
and nonzero `i2cTimeoutMs`. `Variant` names explicitly verified parts;
`DeviceAddress` names verified strap/address choices. Validate their combination.
The application selects the exact variant; identification does not guess it.

The completed [variant matrix](../variant-matrix.md#identity-and-revision-policy)
defines exact revision acceptance: unknown revisions retain raw evidence but
fail initialization with CHIP_ID_MISMATCH and cannot enable writes or KNOWN
configuration. Keep its current product caveats and named gates visible; do not
infer capabilities from a shared signature. Register definitions are in the
completed [register guide](../register-map.md) and
[independent vectors](../register-vectors.md); completed procedure details and
transfer ceilings are in [device behavior](../device-behavior.md). Compare
readable profile fields separately from write-permission masks:
V08/V09 fields still participate in observation/equality while their writes are
gated. Base reset defaults are partial masks, not invented complete zero bytes.

`DeviceProfile` contains only TI-verified silicon settings, such as `portMode`,
`sourceCurrent`, `sourcePreference`, `drpDutyCycle` and variant-specific controls.
Do not put desired initialization writes or health thresholds in DriverConfig.
Do not let a default DeviceProfile silently advertise power on binding.

One application owner controls configuration of each physical target. Two driver
instances may share a serialized bus when they address distinct physical targets;
bus locking alone does not keep a cached control image valid if another instance,
master or external agent changes the same chip. Coordinate such changes with
invalidation and new observation before using cached write inputs. The core does
not detect an unannounced replacement, power cycle or external register write.

### Concrete settings and snapshot vocabulary

The [register map](../register-map.md) and [TI references](../reference/README.md)
supply the field encodings. Keep source revisions, pages and masks beside the
encoding tables. An enum ordinal need not match a register value.

The [API inventory](../api-contracts.md) describes the passive aggregates,
identity and IRQ fields, operation phases and decoded register values.
Result IRQ evidence belongs to that operation. Cached diagnostics may retain
older IRQ evidence. Separate recovery, mode and reset uncertainty survives
result delivery. `DriverDiagnostics.configurationWriteUnresolved` tracks
possible ordinary settings changes, including raw synchronous writes.
Set it before a possible settings write and retain it across later read-only
results; complete current-control/effect proof or explicit forgetting clears it.
It is independent of recovery/mode/reset flags and does not assert old acceptance.

| Type | Initial exact members and meaning |
| --- | --- |
| Variant | UNSPECIFIED, TUSB320, TUSB320I, TUSB320LI, TUSB320HI, TUSB320LAI, TUSB320HAI, TUSB322I. UNSPECIFIED is invalid binding. TUSB322I operations remain capability-gated by resolved source evidence. |
| DeviceAddress | ADDR_LOW_0X60, ADDR_HIGH_0X61, ADDR_LOW_0X47, ADDR_HIGH_0X67. Explicit values are their seven-bit addresses; validate against Variant. No floating-ADDR I2C choice. |
| PortMode | FOLLOW_PORT_PIN, UFP, DFP, DRP. Local requested mode. FOLLOW_PORT_PIN is unsupported on 322I; its register mode00 means DRP, never pin-following. |
| SourceCurrent | DEFAULT, MA_1500, MA_3000. CC advertisement categories, not measured/authorized board load. |
| SourcePreference | NORMAL, TRY_SNK, TRY_SRC. Gate Try modes by variant. |
| DrpDutyCycle | PERCENT_30, PERCENT_40, PERCENT_50, PERCENT_60. Semantic duty; encode by explicit table. |
| CcDebounce | MS_116, MS_118, MS_133, MS_134, MS_151, MS_152, MS_168. Support each time only on variants whose register map provides it; invalid pair fails locally. |
| Attachment | UNKNOWN, DETACHED, LOCAL_SOURCE, LOCAL_SINK, ACCESSORY. UNKNOWN means undecoded/unavailable, not cable detached. |
| PortRole | UNKNOWN, NOT_APPLICABLE, SOURCE, SINK. Snapshot has separate localRole and peerRole; do not derive a normal peer power role from an accessory encoding. |
| Orientation | UNKNOWN, NOT_APPLICABLE, CC1, CC2. Detached has NOT_APPLICABLE; failed/unread field UNKNOWN. |
| DetectedCurrent | UNKNOWN, NOT_APPLICABLE, DEFAULT, MA_1500, CHARGE_THROUGH_500_MA, MA_3000. Only valid in documented local-sink/accessory contexts. |
| Accessory | UNKNOWN, NOT_APPLICABLE, NONE, AUDIO, CHARGE_THROUGH, DEBUG, DEBUG_LOCAL_DFP, DEBUG_LOCAL_UFP. CHARGE_THROUGH means the audio charged-through accessory. Gate raw-code interpretation by selected variant. |
| SnapshotCoherence | SEQUENTIAL, BOOKENDS_MATCH, CHANGED_DURING_READ. None means hardware-atomic. Matching bookends only prove the observations they contain. |

`DriverConfig` has exactly the following initial field/default contract:

```cpp
I2cWriteFn i2cWrite = nullptr;
I2cWriteReadFn i2cWriteRead = nullptr;
void* i2cUser = nullptr; // Null is allowed when callbacks need no context.
Variant variant = Variant::UNSPECIFIED; // Must be selected explicitly.
DeviceAddress address = DeviceAddress::ADDR_LOW_0X47;
uint32_t i2cTimeoutMs = 20; // Selected adapter cap, not a TI timing value.
```

Default DeviceProfile is a concrete candidate: `portMode = PortMode::DRP`,
`sourceCurrent = SourceCurrent::DEFAULT`,
`sourcePreference = SourcePreference::NORMAL`,
`drpDutyCycle = DrpDutyCycle::PERCENT_50`, `ccDebounce = CcDebounce::MS_168`,
`disableUfpAccessory = false`, `disableTerm = false`, `disableRdRp = false`.
These are selected requested settings, not a claim of reset defaults. Only an
explicit accepted apply may write them. `disableTerm` names 0A state-machine/
termination disable; `disableRdRp` names the separate 45 control. Never substitute
one for the other. Unsupported true/feature values fail before traffic; false
does not authorize touching a register absent on that variant. Apply follows the
verified safe mode sequence, then establishes the requested final disable state
through separately reviewed steps; it must not accidentally enable a profile
whose requested final state is disabled. The device guide establishes these sequences.
322I advertisement/debounce/control requests require its independently closed
capability evidence; shared member names do not establish support.
CLI profile reset and an accepted variant change use this same candidate after
semantic validation; unsupported neutral fields follow the capability rules.
Pure validateProfile checks value/variant semantics. At apply admission, compare
the complete candidate with valid known actual settings: a capability-gated
write rejects only when that field would change. In particular, unchanged proved
TUSB322I sourceCurrent does not block other supported changes; a requested change
returns UNSUPPORTED_FEATURE. Missing/invalid actual evidence cannot be treated as
unchanged: require observation/reconciliation before admitting apply. Admission
remains bus-silent and never substitutes a default for unknown hardware state.

The initial PortSnapshot aggregate uses these exact public fields:

```cpp
uint8_t rawStatus08 = 0;
uint8_t rawStatus09 = 0;
uint8_t rawValidMask = 0; // STATUS_08_VALID and STATUS_09_VALID constants.
uint16_t validFields = 0; // Named PortField mask bits below.
bool invalidated = true; // Historical fields are not current usable evidence.
Attachment attachment = Attachment::UNKNOWN;
PortRole localRole = PortRole::UNKNOWN;
PortRole peerRole = PortRole::UNKNOWN;
Orientation orientation = Orientation::UNKNOWN;
DetectedCurrent detectedCurrent = DetectedCurrent::UNKNOWN;
SourceCurrent advertisedCurrent = SourceCurrent::DEFAULT; // Invalid until flagged.
Accessory accessory = Accessory::UNKNOWN;
bool activeCable = false; // Meaningful only with ACTIVE_CABLE validity.
bool interruptPending = false; // A sampled level, not ACK proof.
uint64_t sequence = 0;
uint64_t observedUptimeMs = 0;
bool observedTimeValid = false;
uint32_t configGeneration = 0;
ConfigurationState configurationState = ConfigurationState::UNCONFIGURED;
SnapshotCoherence coherence = SnapshotCoherence::SEQUENTIAL;
```

Define `enum class PortField : uint16_t` flags ATTACHMENT, LOCAL_ROLE, PEER_ROLE,
ORIENTATION, DETECTED_CURRENT, ADVERTISED_CURRENT, ACCESSORY, ACTIVE_CABLE and
INTERRUPT_PENDING as named one-bit values. `validFields` records successful and
documented interpretation; NOT_APPLICABLE is a valid interpretation of an observed
state. An unsupported/unknown raw code leaves its field flag clear. A failed
transfer cannot populate flags from zero-filled buffers. No public `valid=true`
shortcut may imply all fields share applicability or time.

`invalidated` is separate from historical field validity. Set it false only when
a complete fresh observation is published. Set it true on end, external device
invalidation, and before a write that may change port configuration, termination
or reset state, including an uncertain write. Preserve the old raw/typed fields,
sequence, acquisition time and configuration provenance. A failed refresh does
not change those facts or clear invalidated. ACK-only traffic preserves the
observation; sampled interruptPending is not a claim about the latch after ACK.
An uninvalidated snapshot can still be old: the application checks its age.
For PortSnapshot, observedUptimeMs records the supplied owner timestamp before
the first required read of the published observation. With observedTimeValid it
identifies that acquisition boundary in the owner clock domain, not the instant
of hardware sampling. An age derived from it conservatively includes acquisition
time; sequential registers still have different sampling times. Do not replace
it with a later post-callback poll/publication timestamp and imply younger data.

Use one fixed read plan: 0x09, 0x08, then 0x09, with no transport retry or restart
until stable. Publish the second 0x09 as rawStatus09. Compare the bookends under
0xE0 (attachment and direction): equality gives BOOKENDS_MATCH; a difference
gives CHANGED_DURING_READ. Neither proves atomicity or detects every intervening
change. With changed bookends, preserve complete raw evidence but clear
DETECTED_CURRENT, ACCESSORY and ACTIVE_CABLE validity; set typed current/accessory
to UNKNOWN and leave the activeCable value unusable. Independently decoded final
0x09 fields and 0x08 advertisement may remain valid. This complete raw publication
may clear invalidated; consumers must still check every requested field's validity
and coherence, not treat raw completeness as a coherent electrical state.
`sequence` saturates at UINT64_MAX, starts at zero for no publication, and advances
only on publication. It is not a unique identity at saturation; operation tokens
correlate results. Initially expose TUSB322I fault only as rawStatus09 bit 3 plus
its capability/access description; do not invent a typed fault-ACK API.

The flag values in that listed order are `1U << 0` through `1U << 8`.
STATUS_08_VALID is `1U << 0`; STATUS_09_VALID is `1U << 1` in rawValidMask.

`ConfigurationSnapshot` has `hasDesiredProfile`, `desiredProfile`,
`desiredGeneration`, `hasObservedProfile`, `observedProfile`,
`hasVerifiedProfile`, `verifiedProfile`, `verifiedGeneration`, `state`,
`terminationState`, `resetState`, `mismatchValid`, `mismatchRegister`,
`mismatchExpected`, `mismatchObserved`, `mismatchMask`, `observedUptimeMs` and
`observedTimeValid`. Profiles begin default-initialized with the has-flags false;
generations begin zero; state UNCONFIGURED; termination UNKNOWN; reset NONE;
mismatch validity false. Increment desiredGeneration on accepted desired profile
replacement; increment verifiedGeneration on each complete verified commit.
Use saturating uint32 values, with zero reserved for no record; at saturation the
value is a diagnostic counter, not a unique identity. Snapshots/results copy the
relevant generation; OperationToken remains the correlation identity.

Also retain `rawConfig08`, `rawConfig09`, `rawConfig0A`, `rawConfig45` (uint8_t,
initially zero), `rawConfigValidMask` (uint8_t, initially zero), and
`observedValidFields` (uint16_t, initially zero) in ConfigurationSnapshot.
CONFIG_08_VALID, CONFIG_09_VALID, CONFIG_0A_VALID and CONFIG_45_VALID use bits 0–3.
Define `enum class ProfileField : uint16_t` flags PORT_MODE, SOURCE_CURRENT,
SOURCE_PREFERENCE, DRP_DUTY_CYCLE, CC_DEBOUNCE, DISABLE_UFP_ACCESSORY, DISABLE_TERM
and DISABLE_RD_RP in bits 0–7. The capability table supplies the applicable field
mask. An absent
field has no validity bit, uses a documented neutral placeholder and causes no
read/write to an absent register. A complete raw read containing a reserved
encoding preserves its bytes but clears the affected decoded validity bit;
hasObservedProfile is true only when every applicable field decoded successfully.
Failed/partial acquisitions leave the previous complete observation unchanged.
Full trust additionally needs the complete identity/effect proof. This is one
fixed observation, not a writable register mirror or generic register container.
A complete profile observation that contradicts verified persistent fields or
contains an applicable reserved encoding invalidates that previous current trust
and affected port usability; keep verifiedProfile as historical evidence.
startReadProfile cannot promote the new image to KNOWN merely because all
transport calls succeeded.

KNOWN means the actual persistent configuration and required effect evidence are
established; it does not mean the actual profile equals the desired profile.
Read-only verification or reconciliation may publish the proved actual image as verifiedProfile
and advance verifiedGeneration without replacing desiredProfile. If it compares
against a retained desired profile and finds a difference, report
CONFIGURATION_MISMATCH while retaining that known actual image. Unresolved
transient completion remains UNKNOWN. A later explicit apply can use established
actual controls even when they differ from desired; do not require the interrupted
desired profile to match before allowing recovery. Reconciliation never proves
that an earlier operation succeeded or that an unobserved sequence occurred.

Decoded profile comparison is semantic where different register encodings mean
the same mode, especially 322I DRP00/11. Preserve raw observed bits and compare
using the equivalence rule in the register map. Never call a valid reset DRP mode
a mismatch solely because its bit pattern differs from the canonical encoder.

The public owner interface uses these signatures.

```cpp
Status validateDriverConfig(const DriverConfig& config);
Status validateProfile(Variant variant, const DeviceProfile& profile);

class TUSB32x {
 public:
  Status bind(const DriverConfig& config);
  Status end();
  Status invalidateDeviceState(const Status& reason);
  Status forgetDeviceEvidence();

  Status startInitialize(const OperationTiming& timing, OperationToken& token);
  Status startReadProfile(const OperationTiming& timing, OperationToken& token);
  Status startApplyProfile(const DeviceProfile& profile,
                          const OperationTiming& timing, OperationToken& token);
  Status startVerifyProfile(const OperationTiming& timing, OperationToken& token);
  Status startReconcile(const OperationTiming& timing, OperationToken& token);
  Status startRefreshPort(const OperationTiming& timing, OperationToken& token);
  Status startAcknowledgeInterrupt(const OperationTiming& timing, OperationToken& token);
  Status startServiceInterrupt(const OperationTiming& timing, OperationToken& token);
  Status startReset(const OperationTiming& timing, OperationToken& token);
  Status startRecoverDeadBattery(const OperationTiming& timing, OperationToken& token);
  Status poll(OperationToken token, uint64_t nowMs, uint8_t maxTransfers = 1);
  Status cancel(OperationToken token);
  Status resultSnapshot(OperationToken token, OperationResult& out) const;
  Status takeResult(OperationToken token, OperationResult& out);

  OperationProgress progress() const;
  PortSnapshot portSnapshot() const;
  ConfigurationSnapshot configurationSnapshot() const;
  TransportStats transportStats() const;
  DriverDiagnostics diagnostics() const;
  void clearTransportStats();

  Status readRegisterSync(uint8_t reg, uint8_t& out);
  Status writeRegisterSync(uint8_t reg, uint8_t value);
};
```

Token-checked poll is a selected extension to the generally implicit-active-token
peer poll APIs. It prevents a delayed owner command from advancing replacement
work. `valid()` only means nonzero; equality against this instance's represented
token establishes currency. Tokens are instance-local, never reused through
end/bind/forget. The owner must keep tokens paired with their instance.
Make the driver non-copyable and non-movable; no borrowed pointer into its state.

For local validation, validate method arguments before binding/slot requirements;
then NOT_BOUND, BUSY for an active slot, RESULT_PENDING for terminal backpressure.
Tokened access first rejects token zero as INVALID_PARAM; without represented
work/result return RESULT_NOT_AVAILABLE; a different represented token gives
TOKEN_MISMATCH. Matching active take/snapshot returns RESULT_NOT_AVAILABLE.
Matching terminal poll returns the retained terminal status without traffic;
matching terminal cancel returns OK without changing the result. After take,
the token no longer identifies represented work.

| Method group | Work and mutation contract |
| --- | --- |
| validate/bind/start | Zero callbacks. Validate and stage copies. An admitted start returns IN_PROGRESS and one new token. Failed calls leave output token and prior evidence unchanged. |
| startInitialize | Identity and initial register observation only. Never apply defaults, reset, ACK IRQ or change role. Successful evidence enables managed initialized state. |
| startReadProfile | Read current persistent settings; no desired-profile replacement and no trust promotion by itself. |
| startApplyProfile | Explicit complete candidate application and persistent-field verification. Retain the desired candidate at admission; keep it separate from observed/applied values even after cancellation. |
| startVerifyProfile | Read actual persistent settings and compare with retained desired. Complete identity/control/effect proof establishes KNOWN actual state even when the comparison returns CONFIGURATION_MISMATCH. Keep desired unchanged; incomplete proof remains UNKNOWN. |
| startReconcile | Read identity/configuration/termination/reset evidence needed to resolve a previously interrupted sequence. No role/reset replay and no hidden cleanup write. May finish with CONFIGURATION_UNKNOWN when observation cannot prove completion. Share verification helpers rather than duplicate them. |
| startRefreshPort | Live read-only port refresh; preserve old successful snapshot on failure. |
| startAcknowledgeInterrupt | Explicit ACK-only write using a fresh safe image of actual control bits, never staged desired settings. No promise of full service/recheck. |
| startServiceInterrupt | Observe/publish, explicit W1C ACK, bounded recheck. It is a write operation even if caller thinks of it as reading events. |
| startReset | Explicit one-shot reset command and bounded observation. No automatic desired-profile reapply. A failed/uncertain reset is never resent by the operation. |
| startRecoverDeadBattery | Explicit base TUSB320/TUSB320I post-VDD-return sequence in the device guide, using the same operation engine. Requires valid identity; the caller owns the VDD-return prerequisite and decision that recovery is needed. Other variants return UNSUPPORTED_FEATURE without traffic. No automatic initialization write or desired-profile replay. |
| poll | Only managed-operation path that invokes callbacks; explicitly named Sync diagnostics are separate. Zero budget invokes none; default at most one. Time-only transitions are bounded too. |
| cancel | Local cancellation succeeds with OK; retained operation result has CANCELLED. No callback/rollback. Terminal result with matching token remains unchanged. |
| resultSnapshot/takeResult | Copy terminal result without/with consumption. Successful delivery returns OK even if the result contains I2C_ERROR. Failure leaves `out` unchanged. |
| progress/snapshot/stats/diagnostics | Copy cached facts, no callback, no hidden age poll, no logging. |
| readRegisterSync/writeRegisterSync | Explicit bounded diagnostic escape: at most one terminal callback; return exact raw data on success. Validate mapped register/access/variant first, obey mixed-register rules, reject while operation/result owns slot. Raw write invalidates affected trust before invocation and keeps possible effects after failure. Raw reads with variant-specific consuming effects are documented. |
| end | No callback. Cancel active work into the retained terminal slot, unbind transport and invalidate current usability; keep possible effects and result readable. Idempotent with a retained result. It does not reset the chip. |
| invalidateDeviceState | Bus-silent notification of external reset/power loss/change. Cancel active work, retain result/effects, invalidate identity/config/port freshness. Normalize an OK reason to CONFIGURATION_UNKNOWN. |
| forgetDeviceEvidence | Explicit local evidence loss, only while unbound, inactive and with no retained result. Never presented as cleanup or hardware recovery. Does not reset tokens or transport totals. |

Read-only initialize, read-profile, refresh and reconciliation remain available
with a valid binding even when initialization/trust is missing. Verify also needs
retained desired input, otherwise CONFIGURATION_UNKNOWN. Every mutating operation
and raw write requires current validated identity, otherwise NOT_INITIALIZED.
Apply also needs known actual controls and resolved transition evidence; ACK and
reset may establish their required safe control image through their own reads.
Recovery needs identity but may explicitly restart its unresolved historical
sequence. A different unresolved reset/mode transition must first be reconciled;
recovery rejects CONFIGURATION_UNKNOWN before callbacks in that case. Ordinary
changes to `0x45` require evidence that `0x45[1:0] == 0`. This is a conservative
qualification rule on base parts, not a numeric reset-default claim. Nonzero or
unknown bits reject that change without blocking independent permitted fields.
Capability and local argument checks still precede admission.

Accepted initialize clears initialized and current identity usability before
observing again. Preserve historical values and unresolved effects; incomplete
or contradictory identity/initial-register acquisition cannot leave initialized
true because an earlier attempt succeeded. Current identity readiness is separate
from configuration trust. Complete matching I plus complete raw P can
set initialized=true even when reserved controls or retained effects make the
operation return CONFIGURATION_UNKNOWN. This permits explicit base recovery after
end/rebind and read-only initialization; requiring KNOWN first would deadlock it.
A complete identity contradiction also invalidates current identity/configuration/port usability.
Successful initialize or reconciliation can establish initialization through the
same complete identity/initial-register observation helper. Promotion to KNOWN
uses the full configuration/effect proof; neither operation erases pending reset
or recovery history simply because readable registers now look ordinary.
The [finished method/state contract](../api-contracts.md#method-admission-and-output-preservation)
specifies every method's rejection rows, publication and lifetime rules. It also
defines invalidation reasons without inventing transport failures or idle
operation records. A failed fresh observation alone preserves previous proof
unless initialize, a possible write, contradictory data or an unresolved effect
has invalidated it.

`end` is the sole public unbinding method; do not add a second unbind alias.
CLI setters may edit their own candidate DeviceProfile without calling the core.
Only an explicit apply sends the staged profile to the device. ACK composition uses actual observed
control fields, never the candidate or desired image. A one-callback raw write
cannot enforce a multi-step role/reset/termination procedure: reject changes that
require that procedure and direct the caller to the typed owner operation.
Do not expose a raw shortcut that bypasses the sequenced silicon preconditions.
If safe composition needs a read before a write, a one-callback Sync write cannot
perform both: use a current proved safe image or reject without traffic. Never
hide two callbacks in a function documented as one.
Semantic equivalence is insufficient for a literal write image: observing a
different TUSB322I DRP00/11 representation revokes the old 0A image without
turning otherwise equivalent verified settings into a mismatch. Raw 0A writes
and typed changes to 0A require complete proof again. No-op apply remains a
read-only proof path; explicit reset composes from its own fresh precheck.

For startRecoverDeadBattery, first read 0x45 and require its TI-internal bits
1:0 to be zero; otherwise fail CONFIGURATION_UNKNOWN before any write. Write
literal 0x04, wait the TI 30 ms interval plus OWNER_CLOCK_MARGIN_MS from a fresh
completion boundary, write literal 0x00, then verify `(reg45 & 0x07) == 0`. This is at
most four callbacks (two one-byte reads and two two-byte writes), six TX bytes
and two RX bytes, excluding bus address phases. Apply normal deadline/result/
effect rules and publish no transient port snapshot. Preserve interrupted
sequence and termination evidence through cancel/end/rebind; a later read of
0x00 alone cannot prove that the required sequence and wait occurred. An explicit
owner-selected new attempt is not an automatic replay. No startup state machine
or core VDD/power-policy field is required.
Retain that unresolved sequence in the existing effect record, and expose its
kind/uncertainty through diagnostics as well as the terminal result, including
after result consumption. No admission restriction may depend on hidden recovery
history. Current termination-control evidence and sequence completion are separate.

The CLI `decode <address> <byte>` route uses the public `decodeRegister`
function and its fixed result type. It only interprets supplied
bytes, preserves raw/unknown/reserved evidence, leaves output unchanged on error,
and performs no I2C or instance mutation. Keep it with the register-table API;
the CLI formats that result without private source includes or duplicate codecs.
A single supplied register byte permits field-code decoding only: 0x08 alone
cannot establish attachment, current applicability or a usable accessory/cable
state. The complete port decoder adds that context from the paired observation;
do not invent a detached default or claim standalone register decode is a snapshot.

## State, result and effect separation

Use compact typed enums with exactly these initial members:

```cpp
enum class OperationKind : uint8_t {
  NONE, INITIALIZE, READ_PROFILE, APPLY_PROFILE, VERIFY_PROFILE,
  RECONCILE, REFRESH_PORT, ACKNOWLEDGE_INTERRUPT, SERVICE_INTERRUPT, RESET,
  RECOVER_DEAD_BATTERY
};
enum class OperationState : uint8_t {
  IDLE, ACTIVE, SUCCEEDED, FAILED, CANCELLED, TIMED_OUT
};
enum class ConfigurationState : uint8_t {
  UNCONFIGURED, APPLYING, KNOWN, UNKNOWN
};
enum class HardwareEffect : uint8_t {
  NONE, CONFIRMED, PARTIAL, INDETERMINATE
};
enum class TerminationState : uint8_t { UNKNOWN, ENABLED, DISABLED };
enum class ResetState : uint8_t { NONE, MAY_BE_PENDING, COMPLETED };
```

There is no SETTLING configuration state. Required silicon waits are operation
phases. `OperationState` describes software completion; `HardwareEffect`
describes this operation's writes; configuration and termination/reset evidence
describe retained device facts. Never use one enum to encode their cartesian
product. INDETERMINATE is an effect, not an excuse to discard the original status.

`TerminationState` reports configured CC termination availability from every
supported disable control, including independent 0A disableTerm and 45 disableRdRp
where present. ENABLED requires complete verified evidence that all applicable
disable controls are clear and no reset/transition remains unresolved. DISABLED
requires evidence that a documented controlling disable remains effective;
otherwise use UNKNOWN. Clearing 0A alone while 45 remains disabled never means
ENABLED. This describes configured availability, not electrical measurement or
proof of attachment. Keep the individual control values in profile evidence.

For `HardwareEffect`: NONE means no data-changing write could have reached the
target; CONFIRMED means every intended write and required postcondition was
verified; PARTIAL means at least one confirmed write occurred but the requested
final state was not fully verified; INDETERMINATE means any attempted write has
unresolved acceptance. These Status-only callbacks carry no separate phase or
acceptance evidence: every invoked failed write remains possibly accepted,
including address NACK or BUSY. A later status cannot undo an earlier write.
Read-only success has NONE. A successful reset command write alone does not
establish reset completion. Read-only reconciliation does not rewrite the old
operation's result or claim the old operation succeeded.

ResetState::COMPLETED records the reset settling interval and observed
postconditions, not proof that an ambiguously accepted command actually ran.
Retain acceptance uncertainty separately. The device guide specifies one-pass
read-only proof, including its conservative wait when no anchor was retained.
Any successful observation of an asserted reset bit retains MAY_BE_PENDING and
invalidates affected trust, including profile/reset-precheck/raw reads. A later
clear bit cannot erase that pending interval. Raw delivery may return OK but
cannot supply a fresh owner-time anchor or promote configuration trust.

Apply admission replaces desired input but preserves proved actual configuration
and port evidence until a possible mutating write. Cancellation or deadline before
that boundary preserves the old actual image even though it differs from desired.
At the first possible write, enter APPLYING and invalidate affected current trust;
interrupted writes leave UNKNOWN. Apply only differences, after validating the
complete plan. An unchanged profile still receives complete verification but no
settings/termination/reset write and has HardwareEffect::NONE. Base attached-mode
rejection applies only to an actual MODE_SELECT change, not an independently
allowed current-only change. Extended mode sequencing likewise runs only when mode
changes. Preserve requested disabled final states without an unnecessary enable.

`OperationResult` contains `token`, `kind`, `state`, `status`, `hardwareEffect`,
`transfers`, `startedUptimeMs`, `completedUptimeMs`, `completedTimeValid`, and
copied relevant identity/configuration/port/IRQ evidence with explicit validity.
Use a small fixed aggregate. Do not introduce a public polymorphic result tree.
`OperationProgress` contains token/kind/state, a coarse named phase, cumulative
`transfers`, `lastPollTransfers`, `deadlineMs`, `waiting`, `readyAtMs`,
`readyAtValid` and `resultPending`. Public phase labels describe reading, writing,
waiting or finishing; they do not freeze private switch phases or offsets.

| Example | API Status | Terminal outcome/effect | Other independent evidence |
| --- | --- | --- | --- |
| Admission while active | BUSY | Existing operation unchanged | Zero callbacks and counters unchanged |
| Take cancelled result | OK | CANCELLED / retained prior effect | Caller reads result.status == CANCELLED |
| Failure after termination-disable verified | I2C_ERROR from poll | FAILED / PARTIAL or INDETERMINATE according to failed phase | Termination DISABLED if still proved, otherwise UNKNOWN; configuration UNKNOWN |
| Backend timeout on role write | I2C_TIMEOUT | FAILED / INDETERMINATE | No reset/retry; later explicit reconciliation needed |
| Owner deadline after successful write | TIMEOUT | TIMED_OUT / PARTIAL | Callback transport success still counted; no late commit as success |
| Complete readback mismatch | CONFIGURATION_MISMATCH | FAILED / NONE for read-only verification | Transport successes increase; KNOWN actual image with complete required proof, otherwise UNKNOWN |
| Valid cable detach | OK | SUCCEEDED / NONE for port refresh | Snapshot valid; attachment detached; health unaffected by detach |
| Projected OFFLINE then explicit diagnostic read | Actual callback outcome | No health-based rejection | All-callback counters include it; raw traffic does not change managed projection |

## Time, work bounds and lifetimes

Use one owner-supplied `uint64_t` monotonic millisecond domain for admission,
poll, deadlines and snapshot times. Accept intervals strictly in `(0, 2^63)`;
use tested unsigned half-range comparisons, including natural uint64 rollover.
The owner's clock resolution is at most 1 ms; integer times may be floored.
Use a named `OWNER_CLOCK_MARGIN_MS = 1` for hardware delay scheduling, separate
from TI's specified interval and from owner deadline semantics. A TI 5 ms minimum
wait needs 6 elapsed integer ticks; a 95 ms reset-completion scheduling delay
needs 96; the base dead-battery recovery 30 ms wait needs 31. These are software
margins, not new TI timing facts. Test sub-ms
callback completion to prove the selected clock cannot shorten those intervals.
Owners extending a 32-bit hardware counter do so correctly in their adapter;
simply casting a wrapping timestamp is insufficient. Never renew the deadline
inside poll. Validate invalid time input without traffic or evidence loss.

Admission checks unsigned `deadlineMs - nowMs` in (0, 2^63). During active work,
compare each supplied poll time with the last accepted owner timestamp: unsigned
delta below 2^63 is valid, including zero and natural rollover; delta at least
2^63 is backward/ambiguous and returns INVALID_PARAM without state change or
traffic. Equal ticks do not advance elapsed waits. Fresh means sampled after the
preceding callback, not necessarily a different integer value; the owner must
meet this requirement because the Status-only API cannot detect a reused sample.
The clock domain remains the same across binding and operations; no unannounced
clock reset. The owner must poll often enough that elapsed comparisons remain
within the half range. Terminal-result inspection does not reinterpret its time.

The Status-only callback cannot prove completion time. Therefore after any
callback, stop that owner turn unless authoritative fresh completion time is
available through a separately justified contract. On the next fresh poll,
check deadline before committing a time-sensitive terminal success; arm a required
hardware wait from that fresh boundary. Thus `maxTransfers > 1` is a ceiling,
not a promise to consume it. With the basic callbacks the conservative engine
still uses at most one per call; do not invent elapsed time by dividing a budget.
No early wait expiry based on pre-callback nowMs. No sleep or busy wait.
Zero callback budget still permits bounded time validation, deadline expiry,
pending completion and wait transitions. Failed callbacks freeze their result
immediately with unknown completion time; terminal polls never revise it.
Successful bytes are processed on the next valid fresh poll after the deadline
check, while adverse identity/reset/control evidence invalidates usability
immediately. The API guide bounds the direct pass to six local stages, each at
most once, and keeps every procedure's callback/byte ceilings unchanged.

A callback failure keeps its original typed error/detail as the primary terminal
outcome even if the next owner timestamp also shows an expired deadline. Deadline
expiry replaces a pending success with TIMEOUT; it must not erase an actual
transport failure. Preserve time/effect evidence independently of that outcome.
Cancel, end, external invalidation and raw Sync callbacks have no fresh owner-time
argument: mark completion/failure time invalid where it cannot be established.
Never label the last poll's timestamp as their completion time. Preserve the
actual status/effects immediately; time uncertainty is not permission to lose them.

The [device guide](../device-behavior.md) gives per-variant callback and byte
bounds for the verified sequences. Keep all state-transition loops bounded
by a small named limit. A complete logical write/read callback can contain a
pointer-write STOP and a read transaction; callback count is not physical bus
transaction count. The callback timeout is `min(i2cTimeoutMs, remainingMs)` with
safe narrowing and no zero-timeout attempt; it covers lock acquisition and every
phase once. Failed callbacks consume one. The core and application adapter add
no retries or recovery. Verify the pinned backend's real wall-clock bound,
including locks, tick conversion, internal waits and error cleanup. A timeout
argument alone proves none of these. Existing SDK retry/reset/cleanup behavior
must be disclosed as an application-selected backend property; if it cannot meet
the terminal aggregate bound, reject that backend contract or report the check
blocked. Do not claim a driver callback guarantees behavior absent from its SDK.

| Object/data | Owner and lifetime |
| --- | --- |
| DriverConfig/DeviceProfile arguments | Copied on accepted bind/start; no retained reference into caller storage. |
| i2cUser and physical bus | Borrowed application context remains valid until end returns; callback never owns it. A retained identity tag is never dereferenced after end. |
| Callback TX/RX arrays | Driver-owned fixed storage borrowed only until terminal callback return; no DMA/pending transfer may outlive that call. |
| OperationToken | Owner retains with its driver instance until result taken; it is not proof of identity across different instances. |
| Terminal result | Driver owns one retained copy until exact take; resultSnapshot copies it without release. end/invalidate preserve it. |
| Cached snapshots | Returned by value; old caller copies do not change as driver advances. Validity/provenance qualify every field. |
| Status.msg | Static lifetime, no formatter-owned buffer or heap string. |

Binding validates completely before commit. Active operation returns BUSY;
retained result returns RESULT_PENDING. Same-target rebinding preserves unresolved
effects. Define target association as the retained variant/address/context and
both callback-function pointers; changing callbacks with a null context can still
change buses. The owner must notify physical replacement or context reuse.
A different association cannot silently discard unresolved effects: end, consume
the result, and invoke explicit forgetDeviceEvidence before changing target.
This is a local evidence contract, not hardware identity proof. No operation can
act on the old bus after end.
The different-target guard reads configurationWriteUnresolved, recoverySequenceUnresolved,
modeTransitionUnresolved, resetAcceptanceUncertain and resetState MAY_BE_PENDING.
It never infers old effects from a later result or UNKNOWN configuration alone.
A new target cannot inherit current identity, configuration or port usability from
the old one. Successful binding to a different association starts empty target
records, including desired/observed/verified profiles and raw validity; it retains
instance tokens and transport totals. Explicit forgetting clears those target
records and effects as its documented local evidence-loss action. Preserve
instance diagnostic history separately from usable target evidence.

## Neutral transport diagnostics and optional health projection

`TransportStats` uses the observed LDC161x field names `totalAttempts`,
`totalSuccess`, `totalFailures`, `lastStatus`; counters are saturating uint32_t.
Count every invoked callback once, including raw diagnostics and initialization.
Increment attempt immediately before callback; increment exactly one success or
failure after normalizing terminal status. No local rejection, wait, detach,
configuration mismatch, cancellation or deadline-only expiry counts as I2C failure.
At saturation do not assume `attempts == successes + failures` still holds.

`DriverDiagnostics` provides bound/initialized flags, configuration/effect state,
last terminal operation status, last failed transport status with timestamp and
timestamp validity, and explicitly named `managedTransport` evidence. The latter
contains `initialized`, `totalSuccess`, `totalFailures`, `consecutiveFailures`,
`lastStatus` and last-success/failure time validity. Its callbacks are the filtered
production-operation subset. Explicit Sync diagnostics are in TransportStats but
excluded from managed projection; never hide them from the source totals.
Scalar raw identity/revision bytes are not the managed I proof: raw reads never
publish identity or change initialized. An owner interpreting a raw discrepancy
as an external change explicitly invalidates device state. Raw reset/control
safety evidence can invalidate configuration/port independently of identity.
The CLI probe alias calls startInitialize and follows managed initialization
accounting; a command alias never changes the underlying callback classification.
Do not add backend bytes/transactions when the callback cannot report them;
example adapters may expose their own separate, accurately named counters.
Diagnostic hardwareEffect is the latest managed terminal or later raw-write
effect; lastOperationKind/status remain managed terminal history. Raw reads do
not replace it. Ordinary settings uncertainty survives independently in
configurationWriteUnresolved, so a later read-only effect NONE cannot hide it.
Basic Status-only callbacks supply no completion timestamps. Their last-success/
failure time-valid flags remain false, even after a later owner poll; operation
completion and snapshot acquisition have separate fresh-sample rules. Last failed
status/detail remains retained. No later unrelated action backfills a time.

The optional helper is a pure projection:

```cpp
enum class DriverState : uint8_t { UNINIT, READY, DEGRADED, OFFLINE };
struct HealthPolicy { uint32_t offlineThreshold = 3; };
Status validateHealthPolicy(const HealthPolicy& policy); // Threshold >= 1.
Status projectHealth(const ManagedTransportEvidence& evidence,
                     const HealthPolicy& policy, HealthSnapshot& out);
```

Threshold three is the selected diagnostic default, not a TI requirement.
`HealthSnapshot` contains the projected `state`, copied managed evidence and the
effective threshold. The helper owns no clock, counters, retries or policy
actions. Invalid policy returns INVALID_CONFIG and leaves out unchanged.
Do not put health thresholds in silicon tables. A user may ignore this helper.

| Input/event | Evidence update | Projection |
| --- | --- | --- |
| Constructed, end, or bound without completed initialization | initialized false | UNINIT regardless of old failure totals |
| Incomplete or mismatching initialization/reinitialization identity/initial-register acquisition | Record actual callbacks only; initialized remains false, including after identity mismatch with successful transport | UNINIT; diagnostics show the actual failure |
| Successful complete initialization observation, including reconciliation's shared path | initialized true; last managed success sets streak zero | READY |
| Complete matching I and complete raw P but reserved controls or retained effects prevent KNOWN | initialized true; configuration remains UNKNOWN and operation may return CONFIGURATION_UNKNOWN | READY; identity permits explicit recovery, health does not assert trust |
| Managed callback succeeds after initialization | Increment success; streak becomes zero | READY, including after OFFLINE |
| Managed callback fails, initialized true, streak below threshold | Increment failure and saturating streak | DEGRADED |
| Managed callback fails and streak reaches threshold | Increment failure and saturating streak | OFFLINE |
| Raw diagnostic callback | All-callback totals only | Unchanged |
| No callback; validation/cancel/wait/deadline expiry/detach | No transport evidence update | Unchanged |
| Successful transport but mismatch/unknown port encoding | Count transport success; preserve separate protocol/evidence status | READY when initialized, even though trust/data can be unknown |
| External device-state invalidation | initialized false; retain transport history and uncertainty | UNINIT |
| clearTransportStats | Clear all-callback cumulative totals and lastStatus only | Unchanged; never reset managed streak/trust/effects/results |
| HealthPolicy threshold changes | No device or callback action | Recompute from same evidence |

The streak is since the last managed successful callback, not since the last
successful whole operation. Last failed transport evidence remains available
after later success. Any explicit clearing of additional diagnostic history must
be separately named and must not change live evidence. OFFLINE never blocks
legal operations, starts recovery, changes role or invalidates a valid port merely
because of its name. Application scheduling uses its own decisions.

## Documentation and review

For each changed public header, update file/type/member/enum Doxygen and each
function's parameters, units, return/status meanings, prerequisites, effects,
callback/CPU bounds, ownership and lifetime. Mention thread/ISR/reentry limits
once at class/transport scope and repeat exceptions where needed. For every
source file, keep a useful file brief and explain register masks, uncertain-write
handling, wait anchors and state invariants near the code that implements them.
Do not narrate obvious assignments or copy public comments onto every definition.

Update the relevant architecture/API/ownership/state/CLI/example guide with the
same change. Record tests and actual results in `docs/validation.md` and decisions
in `docs/design-decisions.md`. Run the applicable documentation and behavioral checks together.
