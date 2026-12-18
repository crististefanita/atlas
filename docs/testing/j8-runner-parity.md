# How ATF accepts Shop evidence

Match the selection, producing source and Extent report to the original native result. Qualification refers to that run.

[Same-run evidence](#same-run-evidence) · [Cohort assessment](#assessment) · [From E2E to Extent](#e2e-to-extent) · [Runtime evidence](#evidence-by-runtime) · [Selenium component check](#from-idea-to-a-verified-atf-change)

<a id="same-run-evidence"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: How the three Shop artifacts bind to one run
    accDescr: The manifest identifies the engine, run and original files. The check compares the native cases and verdicts with the audit and matches the HTML digest in the audit to the Extent report.
    Run["Manifest<br/>engine · run"] -->|indexes| Native["Native result"]
    Run -->|indexes| Audit["audit.json"]
    Run -->|indexes| Html["Extent HTML"]
    Native -->|cases · verdict| Match["Reconciliation"]
    Audit -->|ID · digest| Match
    Html -->|original| Match
```

<details>
<summary>Legend — same run, same files</summary>

- **Identity.** The manifest records the engine, run ID and file digests. `audit.json` retains the run ID and the HTML digest.
- **Verdict.** The native result records the cases and verdicts. The audit retains the comparisons displayed by Extent.
- **Run record.** In Java, `source-receipt.json` ties the tested source to JUnit XML and Extent. In C#, it ties the source inputs and run ID to TRX, audit and Extent.
- **Structured results in TypeScript and Python.** `native.json` records the runner results and the digests of the audit and Extent report.

</details>

### Original Playwright files

| Edition | Native result | Audit | Report | Run binding |
| --- | --- | --- | --- | --- |
| Java J8 | [JUnit XML](https://github.com/crististefanita/atf_j8/blob/3e0185cddb6b8b64bbdcb5eb520197dc73a558d2/playwright/playwright-20261218-164438770-cbc08561/TEST-com.atf.shop.ui.ShopPurchaseUiIT.xml) | [audit.json](https://github.com/crististefanita/atf_j8/blob/3e0185cddb6b8b64bbdcb5eb520197dc73a558d2/playwright/playwright-20261218-164438770-cbc08561/audit.json) | [Extent](https://github.com/crististefanita/atf_j8/blob/3e0185cddb6b8b64bbdcb5eb520197dc73a558d2/playwright/playwright-20261218-164438770-cbc08561/extent-report.html) | [Run record](https://github.com/crististefanita/atf_j8/blob/3e0185cddb6b8b64bbdcb5eb520197dc73a558d2/playwright/playwright-20261218-164438770-cbc08561/source-receipt.json) |
| C# | [NUnit TRX](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-20261218-164339156-d349a7d6/Shop.trx) | [audit.json](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-20261218-164339156-d349a7d6/audit.json) | [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-20261218-164339156-d349a7d6/extent-report.html) | [Run record](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-20261218-164339156-d349a7d6/source-receipt.json) |
| TypeScript | [Node TAP](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-bcde3947-fdc1-4259-a7d2-1f47c824c729/node-test.tap) | [audit.json](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-bcde3947-fdc1-4259-a7d2-1f47c824c729/audit.json) | [Extent](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-bcde3947-fdc1-4259-a7d2-1f47c824c729/extent-report.html) | [Run record](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-bcde3947-fdc1-4259-a7d2-1f47c824c729/native.json) |
| Python | [pytest XML](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-9374d2e2-c297-4839-8d86-7c092e5a0984/pytest.xml) | [audit.json](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-9374d2e2-c297-4839-8d86-7c092e5a0984/audit.json) | [Extent](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-9374d2e2-c297-4839-8d86-7c092e5a0984/extent-report.html) | [Run record](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-shared-pliers/playwright/playwright-9374d2e2-c297-4839-8d86-7c092e5a0984/native.json) |

## Assessment

The [shared-product qualification](j8-parity.md#latest-qualification) is scored on the share of scenarios passed and runs with verified sources.

| Edition | Scenarios passed | Run sources verified | Evidence |
| --- | ---: | ---: | --- |
| Java J8 | 100 (12/12) | 100 (2/2) | [Run manifest](https://github.com/crististefanita/atf_j8/blob/3e0185cddb6b8b64bbdcb5eb520197dc73a558d2/manifest.json) |
| C# | 100 (12/12) | 100 (2/2) | [Run manifest](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-shared-pliers/manifest.json) |
| TypeScript | 100 (12/12) | 100 (2/2) | [Run manifest](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-shared-pliers/manifest.json) |
| Python | 100 (12/12) | 100 (2/2) | [Run manifest](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-shared-pliers/manifest.json) |

<a id="e2e-to-extent"></a>

## From E2E to Extent

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: How Shop E2E evidence reaches Extent
    accDescr: Java calls the reporting adapter in the same JVM. The C Sharp, TypeScript and Python ports exchange line-delimited JSON with a Java bridge. Java reporting produces Extent HTML and retains a separate audit file.
    Java["Java E2E"] -->|direct calls| Reporting["Reporting<br/>in the JVM"]
    Ports["C# · TS · Python"] -->|JSON bridge| Reporting
    Reporting -->|renders| Html["Extent HTML"]
    Reporting -->|retains| Audit["audit.json"]
```

<details>
<summary>Legend — JSON for transport and audit</summary>

- **Transport.** Java passes objects directly. The ports exchange one JSON message per line with the Java process through `stdin` and `stdout`. [Java](https://github.com/crististefanita/atf_j8/blob/main/atf-reporting/src/main/java/com/atf/reporting/ReportRun.java) · [C#](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/src/main/JavaReportTransport.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/src/transport.ts) · [Python](https://github.com/crististefanita/atf_py/blob/main/src/atf_py/reporting/__init__.py)
- **Audit.** Each edition retains `audit.json` beside the original Extent HTML. The verifier matches the cases and comparisons against the report and checks the verdicts against the native result from the same run.

</details>

<a id="changes-and-remaining-differences"></a>

<a id="what-improved"></a>

## Evidence by runtime

| Edition | What the run retains | How it is checked |
| --- | --- | --- |
| Java J8 | JUnit XML, Extent and one lifecycle record per engine. | The selected cases and original report are tied to the source used for the run. [J8 reporting](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |
| C# | NUnit TRX, one Extent report and one lifecycle record per engine selection. | The source check binds TRX verdicts and the audit to the original HTML. On each engine, verification matches three mixed UI/API cases and three UI-only cases to the audit. [NUnit probe](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/src/test/ReportAdapterTests.cs) · [C# reporting](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) · [Qualified evidence on both engines](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#shop-shared-pliers) |
| TypeScript | Original Node TAP and structured runner results in `native.json`. | Governance matches the report to the native selection. Finalization has its own deadline and preserves a failure. [TypeScript reporting](https://github.com/crististefanita/atf_ts/blob/main/docs/Reporting.md#failure-and-retained-reports) · [Qualified evidence on both engines](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md#shop-shared-pliers) |
| Python | pytest XML, structured runner results in `native.json` and lifecycle timings. | The pytest XML carries the run ID. The verifier rejects XML from the other engine. Verification compares ordered checkpoints after admitting both runs. [pytest probe](https://github.com/crististefanita/atf_py/blob/main/tests/governance/test_shop_report_parity.py) · [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |

<a id="differences-still-worth-tracking"></a>

## Browser shutdown and navigation

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Distinguish the two waits inside Playwright browser close
    accDescr: The driver records the close request, the process-exit event and the end of temporary-directory cleanup.
    Close["Close request"] -->|wait for exit| Exit["Process-exit event"]
    Exit -->|clean directories| Cleanup["Cleanup ends"]
```

<details>
<summary>Legend — identify the slow interval</summary>

- **Lifecycle.** Python times context close, browser close and runtime stop. Java records the total release duration and follows the same order.
- **Driver trace.** `pw:browser` separates the wait for the Chromium process and its streams from directory cleanup. [Component comparison](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/playwright-close-component/measurement.json)

</details>

| Runtime | What the check distinguishes |
| --- | --- |
| Python · Playwright | Pytest preserves the first failed release phase and records later failures in execution order. [Component probes](https://github.com/crististefanita/atf_py/blob/main/tests/test_pytest_adapter.py) |
| Python · Selenium | WebDriver shutdown and profile cleanup are timed separately. Pytest keeps a failed quit even when cleanup succeeds. [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |
| C# · Selenium | The adapter applies separate deadlines to navigation and WebDriver transport. [Component check](#from-idea-to-a-verified-atf-change) · [Timeout implementation](https://github.com/crististefanita/atf_CS/blob/main/atf-selenium/src/main/SeleniumProvider.cs) |

## From idea to a verified ATF change

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Checking the Selenium navigation timeout in isolation
    accDescr: An HTTP deadline could hide the native navigation timeout. A blocked local page lets NUnit verify the timeout with separate limits for navigation and WebDriver transport.
    Risk["Hidden timeout"] -->|isolated with| Probe["Stalled page"]
    Probe -->|checks| Fix["Separate limits"]
```

<details>
<summary>Legend — the check and its scope</summary>

- **Observation.** The HTTP deadline could hide ChromeDriver’s navigation timeout.
- **Evidence.** A local page holds the connection open. NUnit confirms that Selenium returns the navigation timeout with the separate limits. [NUnit evidence](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#selenium-stalled-page)
- **Scope.** The check establishes the adapter’s response under controlled conditions. The cause of the original delay remains open.

</details>

[Keep the decision as context for the next review](../../README.md#learning-and-authority)

<a id="evidence-of-the-producing-source"></a>

## Where to go deeper

[Shop scenarios and original results](j8-parity.md#latest-qualification) · [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [Reading native results in ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Review_Evidence.md#read-native-test-results)
