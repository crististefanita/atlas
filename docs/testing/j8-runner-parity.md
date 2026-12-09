# How ATF accepts Shop evidence

Java J8 provides the functional reference. Each port uses its own test runner. [Shop results and original evidence](j8-parity.md#latest-qualification)

```mermaid
flowchart LR
    accTitle: From test result to published evidence
    accDescr: The runner gives each case a verdict. The project compares the verdict with the report and decides what it can publish. Optional LangGraph review helps locate missing evidence.
    Runner["Test runner"] --> Verdict["Case results"]
    Report["Extent report"] --> Review["Project verification"]
    Verdict --> Review
    Review --> Catalog["Published evidence"]
    Graph["Optional LangGraph review"] -.->|raises questions| Review
```

<details>
<summary>Legend — who makes each decision</summary>

- **Runner** records what ran, how it ended and whether the browser closed.
- **Extent** shows the comparisons and captures that explain the result.
- **Project verification** checks that the original result and its report agree before accepting publication.
- **LangGraph review** helps locate supporting evidence and flag gaps. The project decides what qualifies. [Atlas review model](README.md#rag-and-langgraph)

</details>

## Assessment

A score of 100 means the reviewed guarantee matches J8 for the stated scope. Arrows show the changes in reporting and cleanup visibility.

| Axis | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Six Shop scenarios | 100 | 100 | 100 |
| Runner verdict and cleanup | 98 | 97 | 97 |
| Agreement between result and report | 99 → 100 | 99 → 100 | 99 |
| Visibility into setup and release | 98 | 98 | 97 → 100 |
| Acceptance of the published Shop evidence | 100 | 100 | 100 |
| Traceability to the original run | 100 | 100 | 100 |

<a id="changes-and-remaining-differences"></a>

## What improved

| Edition | What a new run retains | How it is checked |
| --- | --- | --- |
| C# | One Extent report and one lifecycle record across UI fixtures in a single NUnit selection for one engine. | Two fixtures with different native outcomes appear in the same audit. [C# reporting](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| TypeScript | Original Node TAP alongside the structured results and Extent. | Governance reconciles the test points, totals and report identity with the selection. [TypeScript reporting](https://github.com/crististefanita/atf_ts/blob/main/docs/Reporting.md) |
| Python | Separate timings for WebDriver shutdown and Selenium profile cleanup, and for Playwright context, browser and runtime closure. | Component checks verify the order, duration and outcome of each phase, including after errors. [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |

<a id="differences-still-worth-tracking"></a>

Shop qualification on both engines checked the shared NUnit report, original Node output and pytest timings. The catalogs point to the evidence from each run.

## Browser shutdown and navigation

| Runtime | What the check distinguishes |
| --- | --- |
| Python · Playwright | Python and Java close the context, browser and runtime in that order. The browser trace identifies how much of the close waits for Chromium itself to exit. [Python measurements](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |
| Python · Selenium | W3C quit closes the session. The adapter stops the local driver directly and checks that it exited before cleaning the profile. [Python reporting](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md) |
| C# · Selenium | ChromeDriver retains the configured navigation deadline. The separate transport deadline lets the native timeout reach NUnit when a local page stalls. [C# provider](https://github.com/crististefanita/atf_CS/blob/main/atf-selenium/README.md) |

## From idea to a verified ATF change

<details>
<summary>Legend — the Selenium change in practice</summary>

| Review | What the check showed |
| --- | --- |
| Observation | In C# Selenium, an HTTP deadline could hide ChromeDriver’s navigation timeout. |
| Criterion | When a local page stalls, NUnit should receive the navigation error from ChromeDriver. |
| Check | A component check stalled a local page and confirmed that the native error reached NUnit once the deadlines were separated. |
| Scope | The check established which error was returned. The cause of the original page delay remained unconfirmed. |

ATF AI records the observation, the expected behavior and its owner in feedback. For shared controls, J0 retains the refusal and the result after the repair from the project runner. [ATF AI maintenance and feedback](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback) · [J0 test-change controls](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#test-change-controls)

</details>

The engineering philosophy follows what survives a verified change and can inform the next one. [Engineering Philosophy](../../README.md#philosophy)

<a id="evidence-of-the-producing-source"></a>

## Where to go deeper

Use the project reports to examine the original comparison and its conditions. Use the runner and governance guides to see how each project accepts evidence. [Shop results](j8-parity.md#latest-qualification) · [Java reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [ATF-AI evidence guide](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Review_Evidence.md#read-native-test-results)
