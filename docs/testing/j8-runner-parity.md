# J8 runner, reporting and governance parity

Review dated December 9, 2026. Java J8 is the functional reference. Scores compare the guarantees provided by NUnit, Node's test runner and pytest through their native entry points. [Six-case qualification and original evidence](j8-parity.md#latest-qualification)

## Assessment

A score of 100 means the reviewed guarantee is equivalent to J8 at the port's normal entry point. Scores from 90 to 99 leave a bounded difference. Scores from 75 to 89 identify a material gap in verification or lifecycle. The arrows show the assessment before and after the fixes.

| Axis | C# | TypeScript | Python |
|---|---:|---:|---:|
| Existing Shop selection and case identity | 100 | 100 | 100 |
| Native verdict, setup and cleanup | 89 → 96 | 85 → 94 | 85 → 93 |
| Original Extent and native evidence | 95 → 98 | 94 → 98 | 94 → 98 |
| Measured browser and report lifecycle | 74 → 95 | 72 → 95 | 72 → 94 |
| Governance of the published Shop cohort | 81 → 95 | 82 → 96 | 85 → 96 |
| Current-source qualification | 79 → 100 | 83 → 100 | 93 → 100 |

## Changes and remaining differences

| Owner | Change and acceptance | Remaining difference |
|---|---|---|
| Java J8 | The report catalog admits the declared Pliers cohort. It requires the exact file inventory and matches SHA-256 and source revision for both engines. | The original Shop qualification remains tied to its producing commit. |
| C# | NUnit records phases with `Stopwatch`. Shop qualification checks the committed owners before rebuilding. Each original TRX result carries the pre-run snapshot digest, and the final seal binds it to the report. | NUnit owns one report per fixture. A selection spanning multiple fixtures still needs a session-wide receipt. |
| TypeScript | Node records phases with `performance.now()`. Qualification checks committed owners before the fresh build, captures the compiled JavaScript and verifies it after the selection. Native receipt version 3 carries the proof. | Purchase-only qualification and the full six-case selection keep their existing explicit selectors. |
| Python | Pytest records phases with `perf_counter_ns()` and checks committed owners before test collection and after reporting. Native receipt version 2 records the selected test, the editable Python sources and the materialized reporting bridge. | Pytest keeps its existing node IDs and separates the Shop and browser component selection. |

[Java catalog rule](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [NUnit runner](https://github.com/crististefanita/atf_CS/blob/main/atf-nunit/src/main/BaseUiTest.cs) · [Node runner](https://github.com/crististefanita/atf_ts/blob/main/atf-node/src/index.ts) · [pytest runner](https://github.com/crististefanita/atf_py/blob/main/src/atf_py/pytest_adapter.py)

## Evidence of the producing source

The score of 100 covers the selected owner inventory and the Git and SHA-256 checks used by J8. All three ports call the same pinned GovernanceKit verifier. The receipt includes the producing commit and the exact declared runtime inputs.

The native flows verify the complete profile again before accepting the report. `--current-source` requires the new receipt and checks the declared files and binaries in the current checkout against their recorded digests. Existing archived runs remain eligible for offline review.

[Java source rules](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/main/java/com/atf/governance/evidence/EvidenceInputRules.java) · [C# owner profile](https://github.com/crististefanita/atf_CS/blob/main/config/execution-owners.json) · [TypeScript owner profile](https://github.com/crististefanita/atf_ts/blob/main/config/execution-owners.json) · [Python owner profile](https://github.com/crististefanita/atf_py/blob/main/config/execution-owners.json)

The six existing scenarios and the original 48 passing results remain in the December 9 qualification. This review exercises the changes through unit and component checks and by replaying the published evidence offline. [Evidence index](j8-parity.md#latest-qualification)
