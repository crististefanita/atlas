# Shop parity across ATF

Java J8 owns the shared Shop contract. Each edition runs it on Playwright and Selenium and keeps the original evidence in its project.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":4,"padding":3,"diagramPadding":128}}}%%
flowchart LR
    accTitle: From Shop contract to run receipt
    accDescr: The same contract guides both native checks. Each execution has its own receipt, kept by the edition that ran it.
    Contract["Contract"] -->|guides| Playwright["Playwright"]
    Contract -->|guides| Selenium["Selenium"]
    Playwright -->|emits| PlaywrightReceipt["Receipt"]:::evidence
    Selenium -->|emits| SeleniumReceipt["Receipt"]:::evidence
    PlaywrightReceipt --> Project["Project of origin"]
    SeleniumReceipt --> Project
    classDef evidence fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legend — contract, check and receipt</summary>

- **Contract.** Compare the same scenarios, product identity, unit price, quantity and expected observations across engines.
- **Check.** Each engine runs the selected cases and compares the observed behavior with the contract.
- **Receipt.** Links the native result, audit and original report to the execution that produced them.

</details>

[Scenario contract](#observable-rules) · [Same-run evidence](#same-run-evidence) · [Results by edition](#latest-qualification) · [J8 documentation parity](#architecture-and-governance)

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

### Keep code, tests and guides in sync

**Code** preserves implementation. **Documentation** preserves intent. **Tests** preserve expectations.

When a scenario changes, update the implementation, expectations and guide together. Check the documented selection against the project’s test configuration and run it on both engines with the same inputs. [Sync rules](README.md#contract-continuity)

**Catalog example.** [Documented contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md) → [Product route check](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/src/main/java/com/atf/shop/pages/CatalogPage.java) → [Reject a product with the same name and a different ID](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/src/test/java/com/atf/shop/pages/CatalogNavigationTest.java)

<a id="same-run-evidence"></a>

## Same-run evidence

Verify the evidence for each execution before comparing engines.

| Evidence | What it establishes |
| --- | --- |
| Native result | The cases that ran and their verdicts |
| Audit and report | The observations and comparisons displayed for those cases |
| Run receipt | Which source, engine and selection produced the original evidence |

Open the [edition manifest](#latest-qualification) and follow the engine entry to its receipt and original evidence.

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

<a id="architecture-and-governance"></a>
<a id="j8-knowledge-architecture"></a>

## J8 documentation parity

The English and Romanian editions share the same documentation structure and routes to code, tests and evidence. [English edition](https://github.com/crististefanita/atf_j8/blob/main/README.md) · [Romanian edition](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md)
