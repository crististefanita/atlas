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

A score of 100 means the reviewed guarantee matches J8 for the stated scope. Each arrow shows the assessment before and after the fixes.

| Axis | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Six Shop scenarios | 100 | 100 | 100 |
| Runner verdict and cleanup | 96 → 98 | 94 → 97 | 93 → 97 |
| Agreement between result and report | 98 → 99 | 98 → 99 | 98 → 99 |
| Visibility into setup and release | 95 → 98 | 95 → 98 | 94 → 97 |
| Acceptance of the published Shop evidence | 95 → 100 | 96 → 100 | 96 → 100 |
| Traceability to the original run | 100 | 100 | 100 |

<a id="changes-and-remaining-differences"></a>

## What improved

- **C#** checks the published Shop evidence in its governance suite. An active browser operation causes a failing verdict when it delays release. [C# reporting guide](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md)
- **TypeScript** checks the published evidence through its normal governance command. The Node runner reports pending browser release as a failure. [TypeScript reporting guide](https://github.com/crististefanita/atf_ts/blob/main/docs/Reporting.md)
- **Python** reconciles what pytest selected with what entered the runner. Its governance checks also compare the evidence from both browser engines. [Python reporting guide](https://github.com/crististefanita/atf_py/blob/main/docs/Reporting.md)

## Differences still worth tracking

| Edition | Remaining difference |
| --- | --- |
| C# | Each fixture publishes a report. A selection that spans several fixtures still needs a single session record. |
| TypeScript | The project keeps the detailed Node event stream with the run. The catalog publishes the verdicts and reports. |
| Python | The release measurement combines browser shutdown and profile cleanup. Separate timings would help diagnose slow cleanup. |

<a id="evidence-of-the-producing-source"></a>

## Where to go deeper

Use the project reports to examine the original comparison and its conditions. Use the runner and governance guides to see how each project accepts evidence. [Shop results](j8-parity.md#latest-qualification) · [Java reporting guide](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [ATF-AI evidence guide](https://github.com/crististefanita/ATF_AI/blob/edff91b9d9f643280ebdcf37a819def1eb5607fe/docs/quality/Review_Evidence.md#native-test-evidence)
