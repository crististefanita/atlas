# Shop parity across ATF

Java J8 defines the expected behavior and evidence for the six Shop scenarios. Each edition runs the selection with Playwright and Selenium.

[Qualified results](#latest-qualification) · [Scenario contract](#observable-rules) · [Evidence admission](j8-runner-parity.md) · [J8 quality](#architecture-and-governance)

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
- **Purchase input.** Select an in-stock product before qualification. Record its identity, unit price and quantity. Use the same input for both engines.
- **Engine evidence** belongs to its own run. Within each project catalog, select the engine to find the native result and original report.

</details>

<a id="latest-qualification"></a>
<a id="current-qualification"></a>
<a id="current-source-qualification"></a>

## Shop qualification on Windows

The 20 December revalidation matched the six Shop scenarios across all editions and engines. **47/48 cases passed**, with **42/48 admitted** across seven complete engine selections. C# on Selenium remains open.

| Edition | Playwright | Selenium |
| --- | ---: | ---: |
| Java J8 | 6/6 | 6/6 |
| C# | 6/6 | 5/6 |
| TypeScript | 6/6 | 6/6 |
| Python | 6/6 | 6/6 |

### Published qualification on 19 December

The 19 December cohort passed **48/48**. Each edition ran the six Shop scenarios on Playwright and Selenium. Purchases used two Pliers from the same ToolShop instance, with a fresh account for each engine selection.

| Edition | Playwright | Selenium | Report pair |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Java reports](https://github.com/crististefanita/atlas/releases/download/shop-parity-2026-12-19/java-j8-shop.zip) |
| C# | 6/6 | 6/6 | [C# reports](https://github.com/crististefanita/atlas/releases/download/shop-parity-2026-12-19/csharp-shop.zip) |
| TypeScript | 6/6 | 6/6 | [TypeScript reports](https://github.com/crististefanita/atlas/releases/download/shop-parity-2026-12-19/typescript-shop.zip) |
| Python | 6/6 | 6/6 | [Python reports](https://github.com/crististefanita/atlas/releases/download/shop-parity-2026-12-19/python-shop.zip) |

Each download contains the two original Extent reports. Within each edition, the comparison matched the checkout observations, API checks and invoice confirmation between engines. [All cohort reports](https://github.com/crististefanita/atlas/releases/tag/shop-parity-2026-12-19)

<details>
<summary>Previous qualification on the same product</summary>

**48/48** on Playwright and Selenium with Pliers from one ToolShop instance, two units per order and a fresh account per run.

| Edition | Playwright | Selenium | Evidence |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/manifest.json) |
| C# | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-pliers-driver-trace/manifest.json) |
| TypeScript | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-pliers-driver-trace/manifest.json) |
| Python | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-pliers-driver-trace/manifest.json) |

</details>

<a id="pliers-reference-cohort"></a>

<a id="results"></a>

<a id="qualified-cohort"></a>

## Reference cohorts

The Pliers reference cohort recorded **48/48** across Playwright and Selenium. The purchase scenarios used two in-stock Pliers and the account scenarios used fresh synthetic accounts. The source of each run was verified.

| Edition | Playwright | Selenium | Evidence |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Reference reports](https://github.com/crististefanita/atf_j8/blob/6cfc4e1981b2caf0bdeaa4b49ec3bad6a9306052/artifacts/reports/README.md#shop-pliers-flow-parity) |
| C# | 6/6 | 6/6 | [C# reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#shop-pliers-flow-parity) |
| TypeScript | 6/6 | 6/6 | [TypeScript reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md#shop-pliers-flow-parity) |
| Python | 6/6 | 6/6 | [Python reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md#shop-pliers-flow-parity) |

<a id="configured-product-qualification"></a>

### Configured-product qualification

**48/48** on Playwright and Selenium with each run verified against its producing source.

| Edition | Product | Playwright | Selenium | Evidence |
| --- | --- | ---: | ---: | --- |
| Java J8 | Pliers | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_j8/blob/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/manifest.json) |
| C# | Hammer | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/shop-configured-product/manifest.json) |
| TypeScript | Slip Joint Pliers | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/shop-configured-product/manifest.json) |
| Python | Mini Screwdriver | 6/6 | 6/6 | [Run manifest](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/shop-configured-product/manifest.json) |

Java used Pliers before and after a catalog reset. Each audit confirms the name, price, quantity and route for the ID observed in its own run.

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

Product identity is checked independently of the adjacent ECO badge. [Component probe](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/src/test/java/com/atf/shop/flow/ProductNameTest.java)

When a scenario changes, compare its preconditions, independent expectation and required UI or API observations. Check the same case in each engine’s original result. [Java Shop contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md)

Keep the verified rule in the owning project’s guide. [Verify a change across code, tests and guides](README.md#contract-continuity)

<a id="initial-review"></a>
<a id="scores-by-axis"></a>
<a id="architecture-and-governance"></a>

## J8 knowledge architecture

The J8 working-tree assessment scored **9.4/10**. The update published on `main` completed **6/6 discovery paths** in Romanian and English, finding **14/14 required sources**. [Published J8 update](https://github.com/crististefanita/atf_j8/commit/936a392dcc114c87562b5219b40d93d95204e8f5)

The release check matched all **104 execution inputs** and accepted F‑095. The live review also accepted F‑077. The results guide follows the admitted lifecycle schemas and links to the limits for report publication and browser release.

<a id="retained-evidence-and-acceptance"></a>

[Cohort scores and runner evidence](j8-runner-parity.md#assessment) · [Shop in the project map](../../README.md#automatizare)
