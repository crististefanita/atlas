# How ATF accepts Shop evidence

Shop evidence qualifies when the native result belongs to the reviewed selection and the Extent report describes that same run.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: How Shop evidence is reconciled
    accDescr: The project matches the selected native cases to the Extent report. The run receipt identifies the producing source and binds the retained files.
    Native["Native result"] -->|checked in| Match["Comparison"]
    Extent["Extent"] -->|checked in| Match
    Receipt["Run receipt"] -->|binds the source| Match
    Match -->|qualifies| Catalog["Catalog"]
```

<details>
<summary>Legend — what has to agree</summary>

- **Native result** identifies the executed cases and their verdicts. Compare it with the requested selection.
- **Extent** adds the comparisons and captures. The project matches them to the native cases before admitting the report to the catalog.
- **Run receipt** ties the producing source to the evidence inventory. The lifecycle record describes browser startup and release.

</details>

## Assessment

Scores summarize the [qualified cohort](j8-parity.md#qualified-cohort). Add the scenario passes from Playwright and Selenium. Count one source verification per engine when the manifest records `currentSource: PASSED`.

| Port | Scenario passes | Runs with verified source | Manifest |
| --- | ---: | ---: | --- |
| C# | 100 (12/12) | 100 (2/2) | [C#](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-pliers-native-evidence/manifest.json) |
| TypeScript | 100 (12/12) | 100 (2/2) | [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-pliers-native-evidence/manifest.json) |
| Python | 100 (12/12) | 100 (2/2) | [Python](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-pliers-native-evidence/manifest.json) |

[Runtime evidence](#evidence-by-runtime) describes the checks for verdicts, reporting and cleanup.

<a id="changes-and-remaining-differences"></a>

<a id="what-improved"></a>

## Evidence by runtime

| Edition | What the run retains | How it is checked |
| --- | --- | --- |
| C# | One Extent report and one lifecycle record across UI fixtures in a single NUnit selection for one engine. | Two fixtures with different native outcomes appear in the same audit. [C# reporting](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| TypeScript | Original Node TAP alongside the structured results and Extent. | Governance reconciles the test points, totals and report identity with the selection. [TypeScript reporting](https://github.com/crististefanita/atf_ts/blob/main/docs/Reporting.md) |
| Python | Phase timings and release outcomes for both engines. The browser cases below explain how to interpret them. | Component checks verify the order, duration and outcome of each phase, including after errors. [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |

<a id="differences-still-worth-tracking"></a>

## Browser shutdown and navigation

| Runtime | What the check distinguishes |
| --- | --- |
| Python · Playwright | Python and Java close the context, browser and runtime in that order. The browser trace identifies how much of the close waits for Chromium itself to exit. [Python measurements](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |
| Python · Selenium | W3C quit closes the session. The adapter stops the local driver directly and checks that it exited before cleaning the profile. [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |
| C# · Selenium | The adapter applies separate deadlines to navigation and WebDriver transport. [Component check](#from-idea-to-a-verified-atf-change) · [Timeout implementation](https://github.com/crististefanita/atf_CS/blob/main/atf-selenium/src/main/SeleniumProvider.cs) |

## From idea to a verified ATF change

<details>
<summary>Legend — the Selenium change in practice</summary>

| Review | What the check showed |
| --- | --- |
| Observation | In C# Selenium, an HTTP deadline could hide ChromeDriver’s navigation timeout. |
| Component probe | A local page holds its connection open without responding. NUnit confirms that Selenium returns the native page-load timeout. [NUnit evidence](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#selenium-stalled-page) |
| Scope | The cause of the delay on the original page remained unconfirmed. |

</details>

[Keep the decision as context for the next review](../../README.md#learning-and-authority)

<a id="evidence-of-the-producing-source"></a>

## Where to go deeper

[Shop scenarios and original results](j8-parity.md#latest-qualification) · [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [Reading native results in ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Review_Evidence.md#read-native-test-results)
