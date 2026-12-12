# Shop parity across ATF

The comparison uses Java J8 as the reference for the behavior each Shop scenario should observe.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: One Shop selection across two browser engines
    accDescr: Java J8 supplies six scenarios. Each browser engine runs the selection independently and yields its own evidence.
    Cases["J8 · six cases"] -->|runs on| Playwright["Playwright"]
    Cases -->|runs on| Selenium["Selenium"]
    Playwright -->|produces| Results["Evidence"]
    Selenium -->|produces| Results
```

<details>
<summary>Legend — how to read the comparison</summary>

- **Reference** anchors the expected behavior before the run.
- **Engine results** are read separately. The evidence link in each row leads to that project’s original reports.

</details>

<a id="latest-qualification"></a>
<a id="current-qualification"></a>
<a id="current-source-qualification"></a>
<a id="pliers-reference-cohort"></a>

<a id="results"></a>

## Qualified cohort

In this published cohort, the three ports passed 36/36 checks. The Java row shows the reference runs.

Each run used a fresh synthetic account. The purchase scenarios used two Pliers from stock and checked the same expected price, quantity and payment as J8.

| Edition | Playwright | Selenium | Evidence |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Reference results](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md#shop-pliers-20261209) |
| C# | 6/6 | 6/6 | [C# reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |
| TypeScript | 6/6 | 6/6 | [TypeScript reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |
| Python | 6/6 | 6/6 | [Python reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |

Each result applies to the source recorded with that run. Use the evidence from the corresponding run when reviewing a later revision.

<a id="scenario-identities"></a>
<a id="observable-rules"></a>

## What the six scenarios cover

| Scenario | What the check follows |
| --- | --- |
| Catalog | The first product keeps the same identity from the list to its detail page. |
| Guest purchase | The checkout and its observed API exchanges agree. |
| Guest purchase with UI evidence | The visible checkout completes and confirms the order. |
| Guest purchase as one flow | One report entry brings the visible purchase checks together. |
| New account | Registration and checkout lead to the same order in the browser and API. |
| Existing account | Sign-in, billing and checkout lead to the same order in the browser and API. |

## Keep the contract stable across runtimes

When a scenario changes, compare its preconditions, independent expectation and required UI or API observations with the [Java Shop contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md). Then reconcile the selected cases with the native result for each engine.

Preserve the observations with the native idioms of each runtime. Keep the verified rule with the project that owns it. [Verify a change across code, tests and guides](README.md#contract-continuity)

<a id="initial-review"></a>
<a id="scores-by-axis"></a>
<a id="architecture-and-governance"></a>
<a id="retained-evidence-and-acceptance"></a>

[Cohort scores and runner evidence](j8-runner-parity.md#assessment) · [Shop in the project map](../../README.md#automatizare)
