# Shop parity across ATF

Java J8 owns the shared Shop scenarios and their evidence requirements. Each edition applies that contract on Playwright and Selenium and keeps its feedback and results with the project.

[Scenario contract](#observable-rules) · [Results by edition](#latest-qualification) · [J8 documentation parity](#architecture-and-governance)

```mermaid
flowchart LR
    accTitle: The Shop contract and its evidence
    accDescr: The same scenario contract guides both browser engines. Each engine produces evidence for its own run, kept by the edition that ran it.
    Contract["Shop contract"] --> Playwright["Playwright run"]
    Contract --> Selenium["Selenium run"]
    Playwright -->|retains its own result| Project["Project evidence"]
    Selenium -->|retains its own result| Project
```

<details>
<summary>Legend — contract and evidence</summary>

- **Contract.** Compare the same scenario, purchase inputs and expected observations across engines.
- **Evidence.** Pair each native result with the original report from its own run.
- **Ownership.** Follow the project catalog for results and the project guides for the rules that produced them.

</details>

<a id="scenario-identities"></a>
<a id="observable-rules"></a>

## What the six scenarios cover

| Scenario | Expected behavior | Required evidence |
| --- | --- | --- |
| Catalog | The first product keeps its identity from the list to its detail page. | Product in the UI |
| Guest purchase | The visitor completes checkout. | UI and passively observed API exchanges |
| Guest purchase with UI evidence | The visitor completes checkout with observations at each checkpoint. | UI at each checkpoint |
| Guest purchase as one flow | One checkpoint brings the visible purchase checks together. | Consolidated UI checkpoint |
| New account | Setup registers and signs in a new account. | Purchase in the UI and API |
| Existing account | Setup signs in with an existing account. | Purchase in the UI and API |

When a scenario changes, compare its preconditions, expected behavior and required observations. Record the decision with the component that owns it. [Java Shop contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md) · [Atlas testing guide](README.md#contract-continuity)

<a id="latest-qualification"></a>
<a id="current-qualification"></a>
<a id="current-source-qualification"></a>
<a id="shop-qualification-on-windows"></a>
<a id="pliers-reference-cohort"></a>
<a id="results"></a>
<a id="qualified-cohort"></a>
<a id="reference-cohorts"></a>
<a id="configured-product-qualification"></a>
<a id="retained-evidence-and-acceptance"></a>

## Results by edition

| Edition | Project catalog |
| --- | --- |
| Java J8 | [Shop evidence](https://github.com/crististefanita/atf_j8/blob/main/artifacts/README.md) |
| C# | [Shop evidence](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) |
| TypeScript | [Shop evidence](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) |
| Python | [Shop evidence](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) |

Use the [same-run evidence contract](j8-runner-parity.md#same-run-evidence) to read the original results.

<a id="architecture-and-governance"></a>
<a id="j8-knowledge-architecture"></a>

## J8 documentation parity

J8 confirmed **1:1 documentation parity** between the published `main` and `main_RO` editions. They share the same page inventory, navigation, diagram structure and executable examples. [English edition](https://github.com/crististefanita/atf_j8/blob/e5cc7a73706f3d67e128f654cce89d8ba7e1b463/README.md) · [Romanian edition](https://github.com/crististefanita/atf_j8/blob/05b42882d6c6d2ea62936f0abb02e6684c5037e1/README.md)
