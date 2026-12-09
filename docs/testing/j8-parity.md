# ATF-J8 cluster parity

Review dated December 9, 2026. Java J8 defines six Practice Shop scenarios, each run natively on Playwright and Selenium. This review compares the observable decisions in C#, TypeScript and Python. [Java manifest](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-governance/contracts/shop/evidence-contract.json) · [Atlas testing strategy](README.md) · [Atlas](../../README.md)

## Scores by axis

| Edition | Identities | Semantics | Published selection | Verifiable evidence | Cases per engine |
| --- | ---: | ---: | ---: | ---: | --- |
| [Java J8](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md) | 100 | 100 | 100 | 50 | 6/6 × 2 |
| [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/README.md) | 100 | 100 | 17 | 75 | 1/6 × 2 |
| [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/README.md) | 100 | 70 | 83 | 100 | 5/6 × 2 |
| [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/artifacts/reports/README.md) | 100 | 60 | 100 | 100 | 6/6 × 2 |

- **Identities.** Share of the six scenario and policy pairs mapped in source. C# uses one NUnit fixture and PascalCase methods. TypeScript and Python preserve Java aliases in their report identities.
- **Semantics.** Ten points for each sampled rule that agrees with Java in source, as shown below. The score covers this sample. Differences remain visible even when all tests in a report pass.
- **Published selection.** Share of the 12 scenario and engine pairs represented in the public cohort, rounded to the nearest integer. For Java the review checked scenario names and verdicts in both Extent reports and mapped them through the catalog.
- **Verifiable evidence.** Twenty-five points each for artifacts available on both engines: a public Extent report, identifiable producer revision, public native verdict and a comparison audit with a hash that binds it to the run.

## Scenario identities

Catalog and the two UI-only purchases use UI evidence. The other three checks reconcile the UI with browser-observed API traffic. The single-flow variant groups the purchase UI evidence in one audit flow.

| Scenario | Reference method | Evidence |
| --- | --- | --- |
| Catalog | `CatalogUiIT#selectedProductKeepsItsIdentityOnTheDetailPage` | UI |
| Guest checkout | `ShopPurchaseUiIT#configuredGuestCanCompletePurchase` | UI + API |
| Guest checkout with UI evidence | `ShopUiOnlyPurchaseUiIT#configuredGuestCanCompletePurchaseWithUiEvidenceOnly` | UI |
| Guest checkout as one audit flow | `ShopSingleFlowUiIT#configuredGuestCompletesOneUiOnlyFlow` | UI |
| New account | `ShopNewAccountUiIT#newAccountCanCompletePurchase` | UI + API |
| Existing account | `ShopAuthenticatedUiIT#existingAccountCanCompletePurchase` | UI + API |

## Observable rules

| Source rule sampled | Java J8 | C# | TypeScript | Python |
| --- | :---: | :---: | :---: | :---: |
| Catalog name and purchase action | ✓ | ✓ | — | — |
| Selected product in API search and detail | ✓ | ✓ | ✓ | ✓ |
| Product and integer quantity in cart request | ✓ | ✓ | — | — |
| Product and integer quantity in saved cart | ✓ | ✓ | — | — |
| Registration and login evidence by scenario | ✓ | ✓ | ✓ | ✓ |
| Configured payment and successful response | ✓ | ✓ | ✓ | ✓ |
| One order mutation in API scenarios | ✓ | ✓ | ✓ | ✓ |
| Numerical total checked against the configured price and quantity | ✓ | ✓ | ✓ | ✓ |
| Active cart and nonblank order ID | ✓ | ✓ | ✓ | — |
| One complete invoice token and UI/API correlation | ✓ | ✓ | ✓ | ✓ |

- **Catalog.** Java and C# check the name, product path and `Add to cart` label. TypeScript and Python also match the path to the catalog card link. A product with the right name and path and a missing purchase action can pass those two implementations. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop/src/main/java/com/atf/shop/pages/ProductPage.java) · [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop/src/main/Pages/ProductPage.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop/src/catalog.ts) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop.py)
- **Quantity.** Java requires an integral JSON node for both the cart request and returned line. TypeScript distinguishes the string `"1"` from the number `1`. After `JSON.parse`, `1.0` and `1e0` have the same `number` value as `1`. Python also accepts `true` for expected quantity `1` through native equality. C# requires a JSON number that can be read as an `int`. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) · [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop-contracts/src/main/ShopApiRules.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop-contracts/src/index.ts) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py)
- **Order ID.** Java rejects an ID consisting of spaces, which Python admits through `bool(order_id)`. Test this with an otherwise valid order using the same cart, invoice and total. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py)

## Architecture and governance

| Edition and runner | Architecture | Governance | Verification |
| --- | ---: | ---: | --- |
| Java J8 · Maven + JUnit | 100 | 80 | [Guide](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/docs/testing/ATF_TestingGuide.md) · [Governance](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/docs/governance/ATF_Test_Changes_Baseline.md) |
| C# · .NET + NUnit | 100 | 80 | [Guide](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/testing/ATF_TestingGuide.md) · [Governance](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/governance/ATF_Test_Changes_Baseline.md) |
| TypeScript · Node.js + node:test | 100 | 80 | [Guide](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/docs/testing/ATF_TestingGuide.md) · [Governance](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/docs/governance/ATF_Test_Changes_Baseline.md) |
| Python · uv + pytest | 100 | 100 | [Guide](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/docs/testing/ATF_TestingGuide.md) · [Governance](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/.github/workflows/verify.yml) |

**Architecture.** Twenty points each for a provider-neutral UI contract, Playwright and Selenium adapters, a native runner, component checks for both providers and Extent publication.

Java declares Maven modules and publishes directly on the JVM. C# mirrors the boundaries in .NET projects. TypeScript uses workspaces, and Python uses packages and pytest selections. All three ports publish through a JVM bridge.

**Governance.** Twenty points each for pinned library provenance, a dedicated strategy and guide, executable documentation checks, a protected test-change register and a Windows/Linux GitHub workflow for both editions.

At the reviewed revisions, Python includes that workflow for main and main_RO. The other three document local selections. This axis measures the published controls, including whether the workflow is declared in Git.

## Retained evidence and acceptance

| Edition | Reviewed source | Archived run source | Reports |
| --- | --- | --- | --- |
| Java J8 | [`21ad72a`](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) | `2395ba2` | [Catalog](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md) |
| C# | [`d78d951`](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop-contracts/src/main/ShopApiRules.cs) | `2c17624` | [Catalog](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/README.md) |
| TypeScript | [`b73fd48`](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop-contracts/src/index.ts) | `f639c42` | [Catalog](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/README.md) |
| Python | [`9ab10ad`](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py) | `f40447e` | [Catalog](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/artifacts/reports/README.md) |

Execution evidence comes from the cohorts at the archived revisions above. For C#, TypeScript and Python, the review checked native outcomes and the hashes of public artifacts. Java native evidence resides in the external dossier. Qualifying a new revision requires its own runs.

- **J8.** Publish a cohort manifest with source, sanitized fixture configuration and case mapping, plus sanitized native verdicts and audits or a verifiable access route. The catalog points to an external dossier for XML, audit and captures. [Java catalog](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md)
- **C#.** Close F-034 with all six cases in one NUnit selection per engine. Retain the TRX, comparison audit and Extent report, with refusal cases for a partial selection and an unrelated TRX. [Accepted manifest](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/accepted/manifest.json) · [F-034](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/feedback/README.md)
- **TypeScript.** Keep the historical purchase cohort and qualify a separate full selection including catalog. Exercise the catalog and quantity rules in browser-free tests first. [Publication selector](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/scripts/qualify-shop.mjs) · [Accepted index](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/shop-qualification-20261205.json)
- **Python.** Add negative quantity and order ID cases in pytest and a component check for the purchase action. Capture all six cases after repair, comparing the same identities and expectations on both engines. [pytest checks](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/tests/test_contracts.py) · [Report reconciliation](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/tests/governance/test_shop_report_parity.py)
