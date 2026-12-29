# Shop parity across ATF

Java J8 owns the shared Shop scenarios and their evidence requirements. Each edition applies that contract on Playwright and Selenium and keeps its feedback and results with the project.

[Scenario contract](#observable-rules) · [Same-run evidence](#same-run-evidence) · [Results by edition](#latest-qualification) · [J8 documentation parity](#architecture-and-governance)

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8}}}%%
flowchart LR
    accTitle: The Shop contract and its evidence
    accDescr: The same scenario contract guides both browser engines. Each engine produces evidence for its own run, kept by the edition that ran it.
    Contract["Shop contract"] -->|is tested on| Playwright["Playwright run"]
    Contract -->|is tested on| Selenium["Selenium run"]
    Playwright -->|records| Project["Project evidence"]
    Selenium -->|records| Project
```

<details>
<summary>Legend — contract and evidence</summary>

- **Contract.** Compare the same scenario, product identity, unit price, quantity and expected observations across engines.
- **Evidence.** Pair each native result with the original report from its own run.
- **Ownership.** Follow the project catalog for results and the project guides for the rules that produced them.

</details>

<details>
<summary>References — contract and checks</summary>

- [Java Shop contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md)
- [Product identity check](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/src/test/java/com/atf/shop/pages/CatalogNavigationTest.java)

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

When a scenario changes, compare its preconditions, expected behavior and required observations. Record the decision with the component that owns it. [Atlas testing guide](README.md#contract-continuity)

<a id="same-run-evidence"></a>

## Same-run evidence

Match the native result, audit and original report to the same selection and execution. Compare the outcomes across engines after qualifying each run.

| Evidence | What it establishes |
| --- | --- |
| Native result | The cases that ran and their verdicts |
| Audit and report | The observations and comparisons displayed for those cases |
| Run receipt | The source, engine and original evidence for that execution |

The project owns the implementation and the controls for its runtime. [Example — Selenium navigation timeout](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#selenium-stalled-page)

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

| Edition | Project catalog | Run receipts |
| --- | --- | --- |
| Java J8 | [Shop evidence](https://github.com/crististefanita/atf_j8/blob/main/artifacts/README.md#shop-checkpoint-parity) | [Both engines](https://github.com/crististefanita/atf_j8/blob/main/artifacts/shop-checkpoint-parity/manifest.json) |
| C# | [Shop evidence](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#shop-checkpoint-parity) | [Both engines](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-checkpoint-parity/manifest.json) |
| TypeScript | [Shop evidence](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md#shop-checkpoint-parity) | [Both engines](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-checkpoint-parity/manifest.json) |
| Python | [Shop evidence](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md#shop-checkpoint-parity) | [Both engines](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-checkpoint-parity/manifest.json) |

The project catalogs also keep the earlier runs.

Use the [same-run evidence contract](#same-run-evidence) to read the original results.

<a id="architecture-and-governance"></a>
<a id="j8-knowledge-architecture"></a>

## J8 documentation parity

The English and Romanian editions share the same documentation structure and routes to code, tests and evidence. [English edition](https://github.com/crististefanita/atf_j8/blob/main/README.md) · [Romanian edition](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md)
