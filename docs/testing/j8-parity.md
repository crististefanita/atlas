# Shop parity across ATF

Java J8 defines the six Practice Shop scenarios. C#, TypeScript and Python run the same selection on Playwright and Selenium.

```mermaid
flowchart LR
    accTitle: How one Shop selection is checked on two browsers
    accDescr: Java J8 supplies the scenarios. Playwright and Selenium run the same selection and provide their own results.
    J8["Java J8 reference"] --> Cases["Six Shop scenarios"]
    Cases --> Playwright["Playwright"]
    Cases --> Selenium["Selenium"]
    Playwright --> Results["Project evidence"]
    Selenium --> Results
```

<details>
<summary>Legend — how to read the comparison</summary>

- **Reference** gives each scenario its expected behaviour.
- **Playwright and Selenium** exercise the same selection through separate runs.
- **Project evidence** pairs each result with the report the project publishes.

</details>

<a id="latest-qualification"></a>
<a id="current-qualification"></a>
<a id="current-source-qualification"></a>
<a id="pliers-reference-cohort"></a>

## Results

The three ports passed all 36 checks.

Each run used a fresh synthetic account. The purchase scenarios used two Pliers from stock and checked the same expected price, quantity and payment as J8.

| Edition | Playwright | Selenium | Evidence |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Reference results](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md#shop-pliers-20261209) |
| C# | 6/6 | 6/6 | [C# reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |
| TypeScript | 6/6 | 6/6 | [TypeScript reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |
| Python | 6/6 | 6/6 | [Python reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md#shop-pliers-native-evidence) |

Source verification passed for each pair. The catalogs retain the evidence from each runtime, including the shared NUnit report, the original Node output and the pytest release timings.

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

Java J8 establishes the scenario, expected result and relevant API observations. The C# port expresses the same guarantees in NUnit, TypeScript uses the Node runner and Python uses pytest. Each project keeps native execution and reporting for both browser engines. [Runner and reporting parity](j8-runner-parity.md#assessment)

<a id="initial-review"></a>
<a id="scores-by-axis"></a>
<a id="architecture-and-governance"></a>
<a id="retained-evidence-and-acceptance"></a>

[Runner, reporting and governance scores](j8-runner-parity.md#assessment) · [Atlas testing strategy](README.md)
