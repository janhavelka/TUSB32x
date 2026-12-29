# Reference sources

The TI documents archived on 2026-10-23 retain their original notices
and terms. The project's MIT license covers project code. These PDFs,
source comparisons and SDK notes stay outside production builds and packages.

[source/provenance.json](source/provenance.json) records the official URL,
document/revision date, retrieval timestamp, byte count and SHA-256 of each exact
download. Keep an old revision's provenance if refreshing the archive. Exclude
PDFs/reference payloads from normal library packages and compilation.

| Local artifact | Official source | Use |
| --- | --- | --- |
| [TUSB320LAI/HAI SLLSEQ8D](source/TI-TUSB320LAI-HAI-SLLSEQ8D.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb320lai.pdf) | User's primary device, third-generation register and timing contract |
| [TUSB320LI/HI SLLSEP2D](source/TI-TUSB320LI-HI-SLLSEP2D.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb320li.pdf) | Second-generation capabilities and revision |
| [TUSB320/I SLLSEN9F](source/TI-TUSB320-I-SLLSEN9F.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb320.pdf) | Original addresses and restricted control map |
| [TUSB321 SLLSEO6C](source/TI-TUSB321-SLLSEO6C.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb321.pdf) | GPIO-only family boundary |
| [TUSB321AI SLLSER2A](source/TI-TUSB321AI-SLLSER2A.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb321ai.pdf) | Exact source for the separate GPIO-only part called TUSB321A in family summaries |
| [TUSB322I SLLSEO5D](source/TI-TUSB322I-SLLSEO5D.pdf) | [TI datasheet](https://www.ti.com/lit/ds/symlink/tusb322i.pdf) | Separately gated I2C/VCONN extension |
| [Application issues SLAAE24](source/TI-TUSB32x-Application-Issues-SLAAE24.pdf) | [TI application note](https://www.ti.com/lit/an/slaae24/slaae24.pdf) | Family distinctions, startup/power and interrupt guidance |
| [Selection guide SDAA284](source/TI-CC-Selection-Guide-SDAA284.pdf) | [TI selection guide](https://www.ti.com/lit/pdf/sdaa284) | Current portfolio context and comparison |

See [the source map](ti-family.md), [additional evidence](additional-ti-evidence.md)
and [device matrix](../variant-matrix.md). Exact part tables govern conflicts
with general selection guides. Check current sources before changing device
support. The following page observations are dated 2026-10-23.

| Official product/documentation page checked | Current linked source or material observation |
| --- | --- |
| [TUSB320](https://www.ti.com/product/TUSB320) | SLLSEN9F, March 2022; shared exact datasheet also covers TUSB320I. Separate TUSB320I product-page retrieval failed in this session; the shared PDF was successfully verified |
| [TUSB320LI](https://www.ti.com/product/TUSB320LI), [TUSB320HI](https://www.ti.com/product/TUSB320HI) | SLLSEP2D, May 2017; both pages discourage LI/HI DFP/DRP configurations in their alternate-product description |
| [TUSB320LAI](https://www.ti.com/product/TUSB320LAI), [TUSB320HAI](https://www.ti.com/product/TUSB320HAI) | SLLSEQ8D, May 2017; exact part polarity differs |
| [TUSB322I](https://www.ti.com/product/TUSB322I) | SLLSEO5D, March 2021 in the PDF. Catalog listing date June 2017 is not the PDF revision date |
| [TUSB321](https://www.ti.com/product/TUSB321), [TUSB321AI](https://www.ti.com/product/TUSB321AI) | SLLSEO6C, August 2018 and SLLSER2A, May 2017; separate GPIO-only documents |
| [Application issues](https://www.ti.com/lit/an/slaae24/slaae24.pdf), [selection guide](https://www.ti.com/lit/pdf/sdaa284) | SLAAE24 May 2021 and SDAA284 March 2026; summary-table conflicts remain visible in the variant guide |

The inspected technical-document lists and targeted TI errata searches exposed
no separate relevant silicon errata. This is not an exhaustive absence claim.
Product pages, summaries and support replies supplement exact datasheets; their
dates do not prove a newer register contract. Recheck them before dependent work.
The [variant matrix](../variant-matrix.md) records exact facts and unresolved
claims; [feature coverage](../feature-coverage.md) maps them to the implementation and checks.

## Public implementation provenance

[public-implementations.json](public-implementations.json) pins 13 source files
from six repositories: eight TI Linux driver/helper/binding/board files and five
community driver/emulator/patch files. Each entry records repository owner, file
attribution and license evidence, full commit/path/permalink, Git blob SHA,
completed retrieval UTC, byte size and independently calculated SHA-256.

Actual source files were inspected through the GitHub connector, then raw bytes
were downloaded outside the repository and checked against the recorded blob
IDs. The manifest archives metadata only; it does not vendor, execute, relicense
or physically qualify these implementations. Supplemental source and license
links remain in the source comparisons; they are not all entries in this manifest.

Read the [TI-hosted Linux review](ti-public-implementations.md),
[community review](community-public-implementations.md) and
[chip evidence contract](../contracts/CHIP_EVIDENCE.md) before relying on
an implementation observation.

## Tools and frameworks

The [CI pins](ci-pins.md) identify the selected actions, SDK images and
build tools. The [native SDK review](idf-sdk.md) covers the adapter's
blocking paths, buffer lifetimes and compiler evidence. See
[validation](../validation.md) for what actually ran.
