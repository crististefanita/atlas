# J8 runner, reporting and governance parity

Java J8 defines the functional reference. Compare the guarantees that NUnit, Node's test runner and pytest provide through their native entry points. [Qualified selections and original evidence](j8-parity.md#latest-qualification)

## Assessment

A score of 100 means the reviewed guarantee is equivalent to J8 for the stated scope at the port's normal entry point.

The left number describes the controls that accompanied the verified Shop matrix. The right number includes the catalog and runner checks below.

| Axis | C# | TypeScript | Python |
|---|---:|---:|---:|
| Existing Shop selection and case identity | 100 | 100 | 100 |
| Native verdict, setup and cleanup | 96 → 98 | 94 → 97 | 93 → 97 |
| Original Extent and native evidence | 98 → 99 | 98 → 99 | 98 → 99 |
| Measured browser and report lifecycle | 95 → 98 | 95 → 98 | 94 → 97 |
| Admission of the published Shop cohort | 95 → 100 | 96 → 100 | 96 → 100 |
| Current-source qualification for declared inputs | 100 | 100 | 100 |

## Changes and remaining differences

| Owner | Change and acceptance | Remaining difference |
|---|---|---|
| Java J8 | The catalog admits the declared cohort by checking the exact files, their SHA-256 digests and their producing revision. | JUnit keeps the original suite XML as its native result. |
| C# | The NUnit governance suite admits the cohort through the original TRX, source seal and lifecycle. Deferred browser release fails an invocation whose body passed or skipped. | NUnit issues a report per fixture. A selection spanning multiple fixtures still needs a session-wide receipt. |
| TypeScript | The default governance command admits the cohort through the original Node receipt and lifecycle. The runner reports deferred browser release as a failure. | The Node event stream stays in the work directory. The published receipt records the native outcomes used for admission. |
| Python | The catalog reconciles pytest XML, native phases, source inventories, lifecycle and Extent. A successful audited session requires a runner invocation for every selected pytest item. | The runner records acquisition, preparation and release. A separate breakdown of provider shutdown and profile cleanup would make release delays easier to diagnose. |

Each catalog check runs against the committed archives without starting a browser. C# and TypeScript use local governance commands. Python also runs its governance checks in the Windows and Linux workflow for both editions.

[C# catalog](https://github.com/crististefanita/atf_CS/blob/main/atf-governance/src/main/QualifiedShopCohort.cs) · [TypeScript catalog](https://github.com/crististefanita/atf_ts/blob/main/scripts/shop-cohort.mjs) · [Python catalog](https://github.com/crististefanita/atf_py/blob/main/src/atf_py/governance.py)

[Java catalog rule](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [NUnit runner](https://github.com/crististefanita/atf_CS/blob/main/atf-nunit/src/main/BaseUiTest.cs) · [Node runner](https://github.com/crististefanita/atf_ts/blob/main/atf-node/src/index.ts) · [pytest runner](https://github.com/crististefanita/atf_py/blob/main/src/atf_py/pytest_adapter.py)

## Evidence of the producing source

The score of 100 covers the selected owner inventory and the Git and SHA-256 checks used by J8. All three ports call the same pinned GovernanceKit verifier. The receipt includes the producing commit and the exact declared runtime inputs.

The native flows verify the complete profile before accepting the report. `--current-source` checks the declared files and binaries in the producing checkout against their recorded digests.

The archived results retain their producing revisions. Component and governance checks provide evidence for changes to the verifier or runner.

[Java source rules](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/main/java/com/atf/governance/evidence/EvidenceInputRules.java) · [C# owner profile](https://github.com/crististefanita/atf_CS/blob/main/config/execution-owners.json) · [TypeScript owner profile](https://github.com/crististefanita/atf_ts/blob/main/config/execution-owners.json) · [Python owner profile](https://github.com/crististefanita/atf_py/blob/main/config/execution-owners.json)

Use unit and component checks to verify runner behavior. Use the original evidence to verify the verdict, producing revision and scope of each Shop qualification. [Evidence index](j8-parity.md#latest-qualification)
