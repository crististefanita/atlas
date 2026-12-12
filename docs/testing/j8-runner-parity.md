# How ATF accepts Shop evidence

Shop evidence qualifies when the native result belongs to the reviewed selection and the Extent report describes that same run.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: How Shop evidence is reconciled
    accDescr: The project matches the selected native cases to the Extent report. Agreement on run, selection and outcomes supports publication.
    Native["Native result"] -->|checked in| Match["Comparison"]
    Extent["Extent"] -->|checked in| Match
    Match -->|qualifies| Catalog["Catalog"]
```

<details>
<summary>Legend — what has to agree</summary>

- **Native result** establishes the run, executed case identities, outcomes and lifecycle status. Compare it with the requested selection and the source that produced it.
- **Extent** adds the comparisons and captures. The project matches them to the native cases before admitting the report to the catalog.

</details>

## Assessment

A score of 100 means the reviewed guarantee matches J8 for the stated scope. Intermediate scores express the review judgment. The [runtime evidence](#evidence-by-runtime) records the verified changes.

| Axis | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Six Shop scenarios | 100 | 100 | 100 |
| Runner verdict and cleanup | 98 | 97 | 97 |
| Agreement between result and report | 99 → 100 | 99 → 100 | 99 |
| Visibility into setup and release | 98 | 98 | 97 → 100 |
| Acceptance of the published Shop evidence | 100 | 100 | 100 |
| Traceability to the original run | 100 | 100 | 100 |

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
| C# · Selenium | The adapter applies separate deadlines to navigation and WebDriver transport. [Component check](#from-idea-to-a-verified-atf-change) · [C# provider](https://github.com/crististefanita/atf_CS/blob/main/atf-selenium/README.md) |

## From idea to a verified ATF change

<details>
<summary>Legend — the Selenium change in practice</summary>

| Review | What the check showed |
| --- | --- |
| Observation | In C# Selenium, an HTTP deadline could hide ChromeDriver’s navigation timeout. |
| Check | A stalled local page let the component check confirm that NUnit received the native navigation error after the deadlines were separated. |
| Scope | The cause of the delay on the original page remained unconfirmed. |

</details>

[Keep the decision as context for the next review](../../README.md#learning-and-authority)

<a id="evidence-of-the-producing-source"></a>

## Where to go deeper

[Shop scenarios and original results](j8-parity.md#latest-qualification) · [J8 reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [Reading native results in ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Review_Evidence.md#read-native-test-results)
