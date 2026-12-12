# Shop parity across ATF

Java J8 defines the expected behavior and evidence for the six Shop scenarios. Each edition runs the selection with Playwright and Selenium.

[Qualified results](#latest-qualification) · [Scenario contract](#observable-rules) · [Evidence admission](j8-runner-parity.md)

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: One Shop contract with independent engine results
    accDescr: The six Java J8 scenarios define the reference for each edition. Playwright and Selenium run the selection independently and produce evidence for their own runs.
    Cases["J8 contract"] -->|checked with| Playwright["Playwright"]
    Cases -->|checked with| Selenium["Selenium"]
    Playwright -->|produces| Results["Run evidence"]
    Selenium -->|produces| Results
```

<details>
<summary>Legend — how to read the comparison</summary>

- **Reference** fixes the expected behavior and the required UI and API evidence for each case.
- **Engine evidence** belongs to its own run. Within each project catalog, select the engine to find the native result and original report.

</details>

<a id="latest-qualification"></a>
<a id="current-qualification"></a>
<a id="current-source-qualification"></a>
<a id="pliers-reference-cohort"></a>

<a id="results"></a>

## Qualified cohort

The three ports passed **36/36** checks in the published cohort. Java is the reference row.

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

| Scenario | What distinguishes it | Required evidence |
| --- | --- | --- |
| Catalog | The first product keeps its identity from the list to its detail page. | Product in the UI |
| Guest purchase | The visitor completes checkout. | UI and passively observed API exchanges |
| Guest purchase with UI evidence | The visitor completes checkout with observations at each checkpoint. | UI at each checkpoint |
| Guest purchase as one flow | One checkpoint brings the visible purchase checks together. | Consolidated UI checkpoint |
| New account | Setup registers and signs in a new account. | Purchase in the UI and API |
| Existing account | Setup signs in with an existing account. | Purchase in the UI and API |

## Keep the contract stable across runtimes

When a scenario changes, compare its preconditions, independent expectation and required UI or API observations. Check the same case in each engine’s original result. [Java Shop contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md)

Keep the verified rule in the owning project’s guide. [Verify a change across code, tests and guides](README.md#contract-continuity)

<a id="initial-review"></a>
<a id="scores-by-axis"></a>
<a id="architecture-and-governance"></a>
<a id="retained-evidence-and-acceptance"></a>

[Cohort scores and runner evidence](j8-runner-parity.md#assessment) · [Shop in the project map](../../README.md#automatizare)
