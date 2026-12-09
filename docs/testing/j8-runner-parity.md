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
| Current-source qualification | 79 | 83 | 93 |

## Changes and remaining differences

| Owner | Change and acceptance | Remaining difference |
|---|---|---|
| Java J8 | The report catalog admits the declared Pliers cohort. It requires the exact file inventory and matches SHA-256 and source revision for both engines. | The original Shop qualification remains tied to its producing commit. |
| C# | NUnit records phases with `Stopwatch` and attaches the receipt with the HTML and audit. Component probes check the distinction between setup failure and body skip. The default governance suite verifies the cohort manifest, native TRX and evidence from both engines. | NUnit owns one report per fixture. A selection spanning multiple fixtures has no Java-style session receipt. TRX and the archive bind the published evidence, while J8 also checks the live source-file and binary inventory at qualification. |
| TypeScript | Node records phases with `performance.now()`. Report ownership reserves the opening case and concurrent callers await the same close operation. The default and governance commands compare both archived six-case runs and verify the original Extent publisher. | The qualification receipt records the Git revision and report-file digests. It lacks J8's before-and-after check of the governed runner and library inputs. |
| Python | Pytest enforces sequential browser selections and measures phases with `perf_counter_ns()`. Its native receipt binds the timing file by SHA-256. The offline checks compare both Shop cohorts and CI includes the current Extent originals. | The audited fixture owns one pytest session. Its source inventory covers runtime, tests, configuration and bridge sources. Its selection and review admission still differ from the full J8 policy. |

[Java catalog rule](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [NUnit runner](https://github.com/crististefanita/atf_CS/blob/main/atf-nunit/src/main/BaseUiTest.cs) · [Node runner](https://github.com/crististefanita/atf_ts/blob/main/atf-node/src/index.ts) · [pytest runner](https://github.com/crististefanita/atf_py/blob/main/src/atf_py/pytest_adapter.py)

The six existing scenarios and the original 48 passing results remain in the December 9 qualification. This review exercises the changes through unit and component checks and by replaying the published evidence offline. [Evidence index](j8-parity.md#latest-qualification)
