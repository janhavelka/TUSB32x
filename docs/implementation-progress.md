# Maintenance status

The [design decisions](design-decisions.md) describe the active contracts.
[Validation](validation.md) records checks, tested revisions and hardware
limits. Git history retains earlier execution logs and audit reproductions.

## Repository cleanup, 2026-12-29

Started on `main` at `73673c2ecfb324cf113d3884b27144ed502f5e1d` after fetching
`origin/main` and verifying equal heads and an empty index. The untracked
`.vscode/` directory belongs to the existing workspace. No parent AGENTS.md
was present. The preceding fixes `570573b` and `b94002e` and their verification
record `73673c2` were synchronized. [CI](https://github.com/janhavelka/TUSB32x/actions/runs/52561408506)
passed all 14 jobs at that last revision.

Reviewed the engineering contracts, API and device guides, examples, CTest
inventory, runners, package allowlists and `.github/workflows/ci.yml`.
Rechecked two sibling checkouts read-only. Both were clean on `main`.
Each review included `AGENTS.md`, `README.md`, `CHANGELOG.md`,
`CMakeLists.txt` and `.github/workflows/ci.yml` in addition to the files below.

| Peer | Current paths and decision |
| --- | --- |
| TMP1x2 `04c73cdd60b8dc29c44a24bd3bfe2410a175dcc5` | `include/TMP1x2/TMP1x2.h`, `src/TMP1x2Operations.cpp`, `examples/common/Tmp1x2Cli.cpp`, `test/cli/test_cli.cpp`, `tools/hil_tmp1x2_runner.py`, `tools/test_hil_tmp1x2_runner.py`. Keep the runnable polling example and concise Unreleased section. Exclude sensor conversion policy. |
| 24Cxx `c5e3f616599706759f9fcba0ba5e74f395fd6c4b` | `include/EEPROM24Cxx/EEPROM24Cxx.h`, `src/EEPROM24Cxx.cpp`, `examples/common/Eeprom24CxxCli.cpp`, `test/test_cli/test_cli.cpp`, `tools/hil_runner.py`, `tools/test_hil_runner.py`. Keep primary status and restoration separate. Exclude EEPROM scratch policy and legacy aliases. |

The lead owns top-level documentation, evidence, contracts and integration.
Parallel reviewers using the inherited model checked the shared C++ CLI,
Python tools and package guard, host fixtures, and user guides in separate
write scopes. An independent reviewer checked the integrated changes.
Keep public APIs, silicon gates, hardware restrictions and test limits intact.

The active [contracts](contracts/README.md) and [technical evidence](reference/README.md)
now have dedicated directories. Removed 38 finished implementation requests,
the completed December fix request, duplicate instructions, snapshots and
obsolete peer reports. The package guard rejects repository-only contracts
even if both export manifests include them. The 77 public package paths
are unchanged. The header target now names `test/contract/public_api.cpp`
after the implemented interface it checks.

Verified 509 local and repository links, all eight archived TI hashes,
55 CLI command rows, 33 record schemas and seven sample records. All three
documented fixture dry runs reported hardware NOT RUN. The package guard's
new negative case reproduced the missing exclusion and passed after the fix.

Committed the documentation and package changes as
`cb325ab5c34eb70982b765a53e82cd12aa1e5efe` on `main`. After the push and
fetch, `origin/main` matched with zero commits ahead or behind. CI run
`52565583323` passed all 14 jobs on that commit.

The code review removed a redundant register `0x45` mask and duplicate
check, merged the two CLI step flags and removed unused parser, runner and
test state. The write composer still rejects unqualified internal bits.
All 1,433 assertion expressions in the edited C++ tests are unchanged.
The public headers, package file list, workflows and timeouts are unchanged.
