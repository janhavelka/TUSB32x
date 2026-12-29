# TI source map

The [archive manifest](source/provenance.json) records official URLs,
revisions, retrieval times, byte counts and hashes. Numbers below are
printed document pages. Verify the selected part and revision before use.

| Evidence | Revision | Locations to re-audit |
| --- | --- | --- |
| [TUSB320/TUSB320I datasheet](https://www.ti.com/lit/ds/symlink/tusb320.pdf) | SLLSEN9F, March 2022 | Pin table p4; timing p7; modes pp13-14, dead-battery exit §7.4.3 p14; programming §7.5 pp15-16; Table 7-7 pp16-19; initialization p27 |
| [TUSB320LI/TUSB320HI datasheet](https://www.ti.com/lit/ds/symlink/tusb320li.pdf) | SLLSEP2D, May 2017 | Pins pp3-4; timing p6; modes pp13-14; programming p15; Tables 7-12 pp16-20; initialization p28 |
| [TUSB320LAI/TUSB320HAI datasheet](https://www.ti.com/lit/ds/symlink/tusb320lai.pdf) | SLLSEQ8D, May 2017 | Pins p3; electrical pp4-6; modes pp13-14; programming p15; Tables 7-12 pp16-20; initialization p28 |
| [Application issues](https://www.ti.com/lit/an/slaae24/slaae24.pdf) | SLAAE24, May 2021 | Family Table 2-1 p3; CC versus PD p4; power sequence p5; non-failsafe pins p7; interrupt clear p9 |
| [CC controller selection guide](https://www.ti.com/lit/pdf/sdaa284) | SDAA284, March 2026 | Family diagram p8; generation comparison and selection flowchart p9 |
| [TUSB321 datasheet](https://www.ti.com/lit/ds/symlink/tusb321.pdf) | SLLSEO6C, August 2018 | Features p1; pin table p3; GPIO operation |
| [TUSB322I datasheet](https://www.ti.com/lit/ds/symlink/tusb322i.pdf) | SLLSEO5D, March 2021 | Pins p3; modes pp13-14; Tables 6-6 through 6-11 pp17-20 |
| [TUSB321AI datasheet](https://www.ti.com/lit/ds/symlink/tusb321ai.pdf) | SLLSER2A, May 2017 | GPIO-only part, separate from TUSB321 |

## Where to check a claim

- Use the [variant matrix](../variant-matrix.md) for address, enable polarity,
  pin functions and revision checks. Neither a shared identity nor an ACK
  proves which part is fitted.
- Consult the [register map](../register-map.md) and
  [independent byte vectors](../register-vectors.md) for per-variant field
  encodings and writable masks. The base TUSB320/I tables give no numeric
  default for `0x45[1:0]`. Rejecting nonzero internal bits before recovery
  is a library precaution.
- Follow the [device behavior guide](../device-behavior.md) for reset, role,
  IRQ and dead-battery procedures. Only the original TUSB320/I uses the
  SLLSEN9F §7.4.3 recovery writes. TUSB322I lacks `0x45`.
- See [additional source comparisons](additional-ti-evidence.md) and
  [open TI questions](../ti-clarification.md) for conflicts and limits.
  TUSB322I advertisement writes, all `0x09` writes and direct return to DRP
  remain restricted.
- [Feature coverage](../feature-coverage.md) links behavior to code and tests.
  [Physical qualification](../hardware-validation.md) requires separately
  identified hardware and traces.
