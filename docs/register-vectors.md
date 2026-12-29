# Independent register vectors

These literal expected values come from the TI tables in the
[register map](register-map.md). `test/test_codecs.cpp` checks field decoding,
encoding, comparison and qualified composition. `test/test_protocol.cpp`
checks manually composed transport frames. Owner tests cover operation
sequences and timing boundaries with simulated callbacks.

Hexadecimal bytes omit `0x`. B/L/A/V have the exact variant meanings and sources
defined in that guide. All non-target fields and prerequisites are assumed valid
unless the case explicitly says otherwise; no vector overrides a capability gate.

## Identity, ranges and field decoding

| ID | Variant/input | Required result |
| --- | --- | --- |
| D01 | Each of six 320 parts; 00..07 = 30 32 33 42 53 55 54 00 | Complete signature match; exact configured variant still not inferred |
| D02 | V; 00..07 = 32 32 33 42 53 55 54 00 | Complete V signature match; no ASCII I byte |
| D03 | Six 320 configured, V vector; or V configured, 320 vector | CHIP_ID_MISMATCH after complete successful identity read |
| D04 | Reversed 320 vector = 00 54 55 53 42 33 32 30 | Mismatch, not a host-endian string match |
| D05 | Correct first seven 320 bytes, last byte 01 | Mismatch; terminator participates |
| D06 | L revision 01; A/V revision 02 | Accepted documented revision after correct signature |
| D07 | L revision 02; A/V revision 01; any extended/V revision 06 | Raw revision retained; CHIP_ID_MISMATCH, no write permission |
| D08 | Failed/partial identity transfer | Preserve transport failure; never compare an invented zero-filled identity |
| D09 | All; read 00 length 8, 08 length 3, 07 length 4, 0A length 1 | Inside the contiguous map. See [transport framing](transport.md) |
| D10 | All; 08=90 | Advertisement MA_3000; detected MA_1500; distinct fields |
| D11 | All; 08=20 versus 00 | CHARGE_THROUGH_500_MA versus DEFAULT detection category |
| D12 | All; 08=C0 | Reserved advertisement code; raw C0 retained, advertised-field validity clear |
| D13 | All; 08=02/04/06 | Reserved accessory codes 1/2/3; raw retained, accessory validity clear |
| D14 | All; 08=08/0A | AUDIO / CHARGE_THROUGH (audio charged-through accessory) |
| D15 | B; 08=0C/0E | DEBUG / reserved; never infer extended local-UFP debug |
| D16 | L/A/V; 08=0C/0E | DEBUG_LOCAL_DFP / DEBUG_LOCAL_UFP |
| D17 | All; 08=01 | Raw active-cable flag 1; no powered-VCONN claim or context inferred |
| D18 | All; 09=00/40/80/C0 | DETACHED / LOCAL_SOURCE / LOCAL_SINK / ACCESSORY |
| D19 | All; 09=40/60 | Local-source raw direction CC1/CC2; connector mapping stays external |
| D20 | All; 09=20 | Raw direction 1 but detached; full observation uses NOT_APPLICABLE orientation/current |
| D21 | All; 09=00/02/04/06 | DRP source-duty 30/40/50/60%; independent of actual attachment |
| D22 | V; 09=BD | LOCAL_SINK, raw CC2, IRQ 1, fault 1, duty 50%, UFP-accessory disabled; retain full raw byte, no safe ACK byte |
| D23 | B; 09=BD | Same attachment/direction/IRQ/duty; bits 3/0 reserved, not V fault or accessory controls |
| D24 | B; 0A=00/40/80/C0 | Nominal debounce 133/116/151/168 ms |
| D25 | L/A/V; 0A=00/40/80/C0 | Nominal debounce 168/118/134/152 ms |
| D26 | All six TUSB320 variants; 0A=00/10/20/30 | FOLLOW_PORT_PIN / UFP / DFP / DRP requested modes, not observed attachment |
| D27 | V; 0A=00/10/20/30 | DRP / UFP / DFP / DRP; preserve raw 00 versus 30 |
| D28 | L/A/V; 0A=00/02/04/06 | NORMAL / TRY_SNK / reserved / TRY_SRC preference |
| D29 | L/A/V; 0A=01 | disableTerm true; termination and state machine disabled |
| D30 | B/L/A; 45=04 | disableRdRp true; distinct from 0A disableTerm |
| D31 | L/A; 0A=00 and 45=04 | Clear disableTerm does not establish enabled Rd/Rp |
| D32 | V; compare 0A = 02 with 32 | All persistent settings equal, including equivalent DRP mode |
| D33 | V; compare 0A = 02 with 30 | Mode equal but preference differs; whole settings unequal |
| D34 | All six TUSB320 variants; compare 0A = 00 with 30 | Modes unequal: FOLLOW_PORT_PIN versus DRP |
| D35 | L/A/V; 0A = 04, reserved preference | Retain raw 04; invalid preference must not manufacture a complete valid profile |
| D36 | B, registers 08/09/0A/45 under masks FE/E6/F0/04 | Compare documented defaults 00/20/00/00 only. Other bits need not read zero |

## Byte composition

The table uses hexadecimal bytes. `Actual` is an observed byte, `Update`
is a mask of complete fields and `Field` contains their shifted values.
`Command` is zero for ordinary changes. An explicit IRQ acknowledgement
or reset sets only its own command bit. For rows marked **reject**, the
composer returns `CONFIGURATION_UNKNOWN` and leaves the output untouched.
The [operation prerequisites](device-behavior.md) still apply to every
permitted byte.

| ID | Group | Reg | Actual | Update | Field | Command | Expected | Purpose |
| --- | --- | --- | --- | --- | --- | --- | --- | --- |
| C01 | B | 08 | BF | C0 | 40 | 00 | 40 | 1.5 A advertisement; do not echo live 3F |
| C02 | L/A | 08 | BF | C0 | 00 | 00 | 00 | Default advertisement; no status echo |
| C03 | L/A | 09 | B5 | 00 | 00 | 10 | 15 | ACK actual 05 controls, regardless of staged desired 02 |
| C04 | B | 09 | B5 | 00 | 00 | 10 | 14 | Base bit 0 is reserved, not preserved user control |
| C05 | L/A | 09 | 06 | 00 | 00 | 10 | 16 | Fixed 11 would change actual duty/accessory controls |
| C06 | L/A | 09 | B5 | 06 | 02 | 00 | 03 | Duty 40%, preserve accessory disable, no IRQ acknowledgement |
| C07 | B | 09 | BD | 06 | 02 | 00 | 02 | Drop reserved 09 and sampled IRQ 10 |
| C08 | L/A | 09 | B5 | 01 | 00 | 00 | 04 | Enable UFP accessories, preserve duty 50%, no ACK |
| C09 | L/A | 0A | DE | C0 | 40 | 00 | reject | Reset bit 3 is set. With settled input D6 the debounce change produces 56. |
| C10 | B | 0A | E7 | C0 | 40 | 00 | 60 | Base debounce code 1; drop reserved 07 |
| C11 | L/A | 0A | E2 | 00 | 00 | 08 | EA | Reset bit set, actual persistent fields retained |
| C12 | B | 0A | E7 | 00 | 00 | 08 | E8 | Reset with base persistent F0 only |
| C13 | V | 0A | C2 | 00 | 00 | 08 | CA | Explicit V reset encoding, not completion proof |
| C14 | V | 0A | 02 | 06 | 06 | 00 | 06 | Try.SRC only; retain equivalent DRP00, not gratuitous 36 |
| C15 | L/A | 0A | 32 | 06 | 06 | 00 | 36 | Try.SRC with existing DRP11 retained |
| C16 | L/A | 0A | 36 | 01 | 01 | 00 | 37 | Set disableTerm without losing preference/mode |
| C17 | L/A | 45 | 03 | 04 | 04 | 00 | reject | Protected bits [1:0] are nonzero. No byte 07 is emitted. |
| C18 | B | 45 | 07 | 04 | 00 | 00 | reject | Clearing bit 2 cannot qualify a nonzero internal value. No byte 03 is emitted. |
| C19 | B | 45 | 00 | 04 | 04 | 00 | 04 | Literal recovery first byte only with independently qualified prerequisites |
| C20 | B | 45 | 04 | 04 | 00 | 00 | 00 | Literal recovery final byte; preceding wait/procedure still required |
| C21 | B | 0A | C0 | 30 | 20 | 00 | E0 | DFP encoding retains 168 ms debounce; actual mode change needs unattached state |

C19 and C20 show the two individual writes within the base recovery
sequence. They require a pre-read, the hardware wait with its clock margin
and final verification. The tests exercise all 256 observed `0x45` bytes
for each supported 320 variant with both requested Rd/Rp states.

## Required rejection and failure vectors

Admission-time argument/access/capability rejections produce no callback or write,
preserve output arguments and do not increment transport totals. Validation during
polling may reject after a required read; that callback still counts even when
no write follows, as in N18. N24/N25 instead exercise actual callback failures.
See the [API guide](api-contracts.md) for method-specific status precedence.

| ID | Request or condition | Required rejection/evidence |
| --- | --- | --- |
| N01 | Any variant; register 0B, 44, 46, 9F, A1 or FF | Unmapped register; no guessed contiguous map |
| N02 | B; read/write A0 | Absent revision access, never a probe |
| N03 | V; read/write 45 | No Rd/Rp register; false profile placeholder cannot authorize access |
| N04 | Any; write 00..07 or present A0 | Read-only target, even for a no-change byte |
| N05 | Range length 0; 08 length 4; 0A length 2; 45 length 2; A0 length 2; FF length 2 | Empty range, hole, absent successor or wrap; no partial transfer |
| N06 | B; Try.SNK/Try.SRC, disableTerm=true, disableUfpAccessory=true | Unsupported fields; not writes to reserved bits |
| N07 | B; debounce 118/134/152; L/A/V debounce 116/133/151 | Unsupported variant/time pair |
| N08 | Typed advertisement outside DEFAULT/MA_1500/MA_3000; raw advertisement C0 | Invalid/reserved setting; retain a raw read as evidence instead |
| N09 | L/A/V requested preference field 04 | Reserved code 2; Try.SRC is 06 |
| N10 | V FOLLOW_PORT_PIN | No PORT pin and mode 00 is DRP |
| N11 | V any 08 write, including unchanged byte or default 00 | V_ADVERTISEMENT unresolved access; no raw-write loophole |
| N12 | V any 09 write: ACK, duty, UFP-accessory or raw | V_FAULT_CLEAR; no guessed fault-preserving byte |
| N13 | V any 09 write after successful read 20 with fault 0 | Same rejection; a fault may arise between observation and transfer |
| N14 | V actual 08/09 proved unchanged, apply changes only supported 0A field | Do not reject solely because 08/09 are gated; no 08/09 writes, independent procedure rules still apply |
| N15 | V non-reset request changing actual mode to DRP | V_RETURN_DRP gate; no hidden reset fallback |
| N16 | A required persistent field is unknown/invalid | Apply/raw write rejects until required evidence exists; managed ACK/reset may read their safe image during polling, but cannot write an unproved image or use staged/default bits |
| N17 | Raw write sets RO/reserved bits or changes protected bits 45[1:0] | Reject the requested image; do not silently mask or normalize it |
| N18 | Base recovery observes 45 protected bits nonzero | After the required pre-read, CONFIGURATION_UNKNOWN with zero writes; count the completed read callback |
| N19 | Raw mode/reset/termination/recovery write needing a multi-step procedure | Reject shortcut; one callback cannot carry the required operation proof |
| N20 | Ordinary settings operation while observed reset remains unresolved | Reject an unresolved reset. Masking out command bit 3 cannot prove completion |
| N21 | Linux reset update: actual C2 or CA, mask 08, value 01 | Helper emits C2 in both cases; negative oracle: bit 3 is never asserted |
| N22 | Extended actual 09=06; proposed ACK 11 | Wrong image changes controls; correct explicit ACK is 16 |
| N23 | Correct signature but unexpected revision; later write request | Failed initialization cannot authorize writes or KNOWN configuration |
| N24 | Successful read followed by failed write/ACK | Preserve original failure and possible effects; no success claim from prior read or automatic retry |
| N25 | Read callback fails after modifying its scratch buffer | Caller output/previous complete observation unchanged; partial data is not published |

N14 is a positive admission boundary placed beside the gated cases to prevent
over-broad rejection. N21 is a helper defect demonstration, not a library call.
The protocol suite checks N01–N05 and N11–N13 access limits and N25 scratch-output
preservation through the private transport. Its write fixtures inject before/after
effects with the same backend error; the managed multi-step N24 sequence is
covered by owner and interrupt failure tests below.

## Registered behavioral coverage

Vector IDs are specification references, not runtime test names. These existing
test functions exercise their observable boundaries; see
[repository-only protocol conformance](https://github.com/janhavelka/TUSB32x/blob/main/docs/protocol-conformance.md) for detailed failure/time mapping
and [validation](https://github.com/janhavelka/TUSB32x/blob/main/docs/validation.md) for recorded executions and revisions.

| Vectors / contract | Actual source and named cases | Registered suite |
| --- | --- | --- |
| D01–D09, N01–N05, N23/N25: identity, ranges and failed scratch output | `test/test_protocol.cpp`: `identityAndRevision`, `transportedIdentityAndRevision`, `accessAndRanges`, `framingTimeoutsAndScratch` | `tusb32x_protocol` |
| D10–D36: codes, reserved fields, comparison and partial defaults | `test/test_codecs.cpp`: `decodeBytesAndErrors`, `encodeDomains`, `compareSettings`; `test/test_port.cpp`: `independentStatusEncodings`, `changedBookends` | `tusb32x_protocol`, `tusb32x_port` |
| C01–C21, N06–N22: literal composition and gates | `test/test_codecs.cpp`: `composeIrqResetAndOrdinary`, `composeModesAndRecovery`, `composeRejections`; `test/test_protocol.cpp`: `composedWriteFrames` | `tusb32x_protocol` |
| N24/N25: managed writes, resets, recovery and ACK failures | `test/test_profile_application.cpp`: `faultsAtEveryWriteAndProofRead`; `test/test_reset_recovery.cpp`: `everyCallbackFault`, `everyInterruptionBoundary`; `test/test_interrupt.cpp`: `everyTransportFailure` | `tusb32x_operations`, `tusb32x_port` |
| N11–N20: public raw rejection without procedure shortcuts | `test/test_diagnostics.cpp`: `rawWriteGuards`, `protected45EvidenceIsIndependent`, `rawReadSafetyEvidence`; `test/cli/test_cli_diagnostics.cpp`: `rawWriteEffectsAndProcedureDenial` | `tusb32x_diagnostics`, `tusb32x_cli` |

The [procedure vectors](device-behavior.md#independent-procedure-and-failure-vectors)
add fixed sequences and fresh-time/interruption boundaries. Literal expected
bytes remain independent of production codecs. Passing host tests cannot settle
an unresolved TI access/clear procedure or prove physical current/CC/VBUS behavior.
