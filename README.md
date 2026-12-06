# Atlas — a Quality Engineering ecosystem

## At a glance

Atlas turns business rules into checks that teams can reuse and audit.

[Model](#model-executabil) · [ATF project map](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [ATF change workflow](#lectii) · [Philosophy](#philosophy)

<a id="model-executabil"></a>

## Reusable model

The model connects project rules, shared mechanisms and test evidence. [Apply it in the ATF change workflow](#lectii).

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Reusable model from business rules to verifiable evidence
    Domain["Business rules"]
    Memory["Code + tests"]
    Packages["Versioned modules"]
    Review["RAG · LangGraph"]
    Checks["Governance gate"]
    Domain -->|shapes| Memory
    Memory -->|feeds| Review
    Memory -->|produces proof| Checks
    Packages -->|supply rules| Checks
    Review -.->|advises| Checks
```

<details>
<summary>Legend — ownership and evidence</summary>

- Business rules define what code and [tests](#test-levels) make executable.
- Versioned modules supply [shared controls](#publication-references).
- Projects verify the packages they load.
- [RAG](#rag-langgraph) supplies cited context for review.

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## ATF project map

<a id="module-map"></a>

Follow the dependency arrows to atf_j0 and the dashed line to the Shop reference.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":12,"rankSpacing":4,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: ATF frameworks, Shop ports, and shared libraries
    accDescr: atf_j0 publishes shared libraries. Java frameworks consume selected atf_j0 packages directly. The Shop ports follow atf_j8's scenario contract and use a JVM reporting bridge.
    subgraph Java["Java frameworks"]
        J8["atf_j8"]
        AI["ATF_AI"]
        Peers["atf_j1 · atf_j2"]
    end
    subgraph Ports["Shop ports"]
        CS["atf_CS"]
        TS["atf_ts"]
        Python["atf_py"]
    end
    J0["atf_j0"]
    Java -->|uses| J0
    Ports -->|via JVM| J0
    Ports -.->|Shop model| J8
```

<details>
<summary>Legend — libraries, Java frameworks and Shop ports</summary>

- [atf_j0](#platforma-atf) publishes shared libraries.
- [Java frameworks](#java-examples) consume selected atf_j0 packages directly.
- atf_j8 defines the [Shop scenario contract](#automatizare).
- [Shop ports](#runtime-references) run natively and report via JVM.

</details>

<a id="java-examples"></a>

<details>
<summary>Java frameworks</summary>

| Project | Role in the ecosystem |
| --- | --- |
| [atf_j8](#automatizare) | Scenario reference for the four Shop editions. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API checks with separate contracts, adapters and evidence. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | UI and API journeys owned by the Shop and AutoEx suites. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate on simulated transport with a separate live Kafka observer. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="one-shop-contract-four-languages"></a>

<details>
<summary>One Shop contract, four languages</summary>

J8 defines the Practice Shop scenarios. Each edition tests the same UI contract with Playwright and Selenium and records its native verdict. [Scenario contract](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/README.md).

| Edition | Technologies | Tests and reporting |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md)<br>Direct ATF Reporting |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_CS/blob/main/README.md#run-and-understand) · [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |

</details>

<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Shared libraries and executable governance

| Library | Shared mechanism | Local policy |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracts and ports | Adapters and settings |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Checks | Rules and thresholds |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Evidence in Extent | Assertions and verdict |

<details>
<summary>Legend — publication and local verification</summary>

- [J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) qualifies and publishes versioned libraries.
- [J8](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) verifies the package and runs its local policy.
- Diagnostics identify the rule, location and reason.

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG and release qualification

### Shared game release flow

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Shared game release qualification
    Plan["RAG plan"]
    Tests["Native tests"]
    Artifact["APK + manifest"]
    Gate["Release gate"]
    Plan -.->|guides| Tests
    Tests -->|emit proof| Gate
    Artifact -->|is checked| Gate
```

<details>
<summary>Legend — selection and release evidence</summary>

- RAG suggests the checks for each change.
- Native runs produce [receipts](#release-evidence).
- The manifest identifies the source revision and APK.
- The release gate admits evidence for the candidate.

</details>

<a id="resumable-langgraph-review"></a>

<a id="evidence-contract"></a>

### From source to verifiable evidence

Tie each finding to a source revision, an expected outcome and the evidence available. State whether the finding comes from source review or a native run.

| Context | Evidence to keep |
| --- | --- |
| [Source review · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes) | Cited source for the claimed behavior and the identity of any test that ran. |
| [Library adoption · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md#shared-governance) | Provenance of the loaded library and the consumer's own native checks. |
| [Replay · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) | Pinned source and evidence inventory, revalidated around the native check. A LangGraph checkpoint retains the review context. |
| Game releases | The candidate artifact and the original receipts admitted for it. [Lab release evidence](#release-evidence) · [Chess qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#qualification-and-publication). |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Test levels · examples by project</summary>

Each cell introduces one documented example, test selection or status. A level can include several kinds of checks and suites. See the [common test model](docs/testing/README.md#shared-test-model) and the project guides for scope and selection.

**ATF frameworks and libraries**

| Project | Unit | Component | Integration | E2E |
| --- | --- | --- | --- | --- |
| ATF J8 | [Configuration](https://github.com/crististefanita/atf_j8/blob/main/atf-core/README.md#verification) | [Account and checkout](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/README.md#account-and-checkout-component-evidence) | [JUnit launcher](https://github.com/crististefanita/atf_j8/blob/main/atf-junit/README.md#ownership) | [Catalog and purchases](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#existing-application-selection) |
| ATF C# | [Configuration](https://github.com/crististefanita/atf_CS/blob/main/atf-core/README.md#at-a-glance) | [Account and checkout](https://github.com/crististefanita/atf_CS/blob/main/atf-shop/README.md#account-and-checkout-component-evidence) | [Java reporting bridge](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/README.md#at-a-glance) | [Catalog identity](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md#report-catalog) |
| ATF TypeScript | [Configuration rules](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md#test-coverage) | [Local browser fixture](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md#select-an-engine) | [JVM report publication](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/README.md#operational-boundary) | [Shop purchases](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md#qualify-the-five-shop-purchase-cases) |
| ATF Python | [Invalid budgets](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md#contract-test-and-evidence) | [Local browser fixture](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md#browser-selections) | [Java bridge and audit](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md#automated-verification) | [Catalog and purchases](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md#report-catalog) |
| ATF J0 | [Runner rules](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md#tests) | [Report rendering contracts](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting-tests/README.md#choose-level-of-proof) | [Published JAR consumer](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting-tests/README.md#distributed-library-gate) | [Browser purchase flow](https://github.com/crististefanita/atf_j0/blob/main/atf-test-practice-shop/README.md#e2e-variants) |
| ATF AI | [Provider registry](https://github.com/crististefanita/ATF_AI/blob/main/atf-core/src/main/java/com/ui/engine/README.md#verification) | [Product validation](https://github.com/crististefanita/ATF_AI/blob/main/atf-tests/README.md#package-map) | [Browser HTTP exchange](https://github.com/crististefanita/ATF_AI/blob/main/atf-playwright/README.md#verification) | [Opt-in UI journeys](https://github.com/crististefanita/ATF_AI/blob/main/atf-tests/README.md#execution) |
| ATF J1 | [API rules](https://github.com/crististefanita/atf_j1/blob/main/atf-test-practice-shop/README.md#quick-verification) | [Local Shop suite](https://github.com/crististefanita/atf_j1/blob/main/atf-test-practice-shop/docs/api/README.md#quick-verification) | [Live Shop HTTP contract](https://github.com/crististefanita/atf_j1/blob/main/atf-test-practice-shop/docs/api/README.md#api-test-boundary) | [Guest and signed-in purchases](https://github.com/crististefanita/atf_j1/blob/main/atf-test-practice-shop/docs/journeys/README.md#e2e-variants) |
| ATF J2 | [Convergence history](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#istoricul-convergenței--snapshot-terminal) | [Mock and embedded SQL](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#verificare-și-navigare) | [Kafka observer and SQL](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#live-și-sql-generic--intrări-curente) | [Saga not demonstrated](https://github.com/crististefanita/atf_j2/blob/master/README.md#harta-straturilor-de-test) |

**Architecture labs**

| Project | Unit | Component | Integration | E2E |
| --- | --- | --- | --- | --- |
| Whist | [Scoring rules](https://github.com/crististefanita/whist/blob/main/whist-lab-app/game-core/src/test/README.md#collections-and-oracles) | [Profile name input](https://github.com/crististefanita/whist/blob/main/whist-lab-app/atf-card-table-ui/src/test/README.md#overview) | [Shared binaries](https://github.com/crististefanita/whist/blob/main/atf-tests/src/test/README.md#how-to-pick-evidence) | [Resume on signed APK](https://github.com/crististefanita/whist/blob/main/atf-test-android/src/test/java/atf/android/e2e/release/README.md#overview) |
| Rentz | [Trick rules](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/game-core/README.md#contracts) | [Session recovery](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/app/README.md#verification) | [Shared UI binary adoption](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#at-a-glance) | [Hands and history on Android](https://github.com/crististefanita/rentz/blob/main/atf-tests/README.md#local-android-acceptance) |
| Chess | [Draw scoring](https://github.com/crististefanita/chess/blob/main/atf-tests/README.md#preservation-checks) | [Archive recovery](https://github.com/crististefanita/chess/blob/main/atf-tests/README.md#persistence-coverage) | [JVM and Web parity](https://github.com/crististefanita/chess/blob/main/web/README.md#build-and-verification) | [Game Review restart](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#resuming-game-review-on-android-and-the-web) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Release evidence</summary>

Rentz’s public index documents the original receipts and Extent reports kept in its local archive.

| Lab | Receipts | Extent | Manifest |
| --- | --- | --- | --- |
| Whist | [Android verdicts](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/e2e/README.md#flows) | [Component reports](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/README.md#component-reports) | [Release identity](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| Rentz | [Native evidence index](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) | [Extent archive index](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/reports/README.md#dovezi-de-calificare-pentru-rentz-lab-0340) | [Source and signed APK](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/README.md#rentz-lab-0340) |
| Chess | [Execution identities](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#execution-identities-and-replacement-proofs) | [Steps and captures](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#acceptance) | [Qualification and build](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#provenance-and-offline-audit) |

</details>

<a id="games"></a>

## Architecture labs

The labs show where to reuse a module, where to keep rules local, and how to verify each boundary.

| Lab | Boundary | Play | Tests | RAG | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Web](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/whist/blob/main/release-tools/scripts/README.md#qualification-sequence) | [Audit](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/README.md) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) with separate scoring | [Web](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Strategy](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides) | [Guide](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery) | [Audit](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Web](https://github.com/crististefanita/chess/blob/main/README.md#play) | [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) | [Audit](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

<a id="design-lessons"></a>

<a id="infrastructure-for-ai-assisted-verification"></a>

## From idea to a verified ATF change

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: From acceptance criterion to an evidenced decision
    accDescr: The team defines an observable criterion. A cited plan pins the sources. Native tests produce evidence. The team checks it against the criterion and decides whether to accept the change.
    Criterion["Criterion"] -->|guides| Plan["Cited plan"]
    Plan -->|calls for| Proof["Test evidence"]
    Proof -->|supports| Decision["Decision"]
```

<details>
<summary>Legend — verification ownership</summary>

- A new revision calls for [revalidated evidence](#evidence-contract).
- Keep feedback open when required evidence is missing.

</details>

<details>
<summary>Steps and references</summary>

1. **Criterion.** Record the gap, owner and observable acceptance criterion in feedback.
2. **Cited plan.** Pin the revision and cite the code, assertions and README. Resolve disagreements with the owner before editing.
3. **Test evidence.** Reproduce the issue with a check at the appropriate [test level](#test-levels). Update the local code, tests and README as needed, then run the affected regression and relevant negative case. Keep the native verdict and the Extent report when the suite produces one.
4. **Decision.** Apply local governance and record the revision accepted in [human review](#philosophy) before closing feedback.

Consult adjacent projects in read-only mode and record the revision. Ask the owner to change a shared mechanism, then adopt the qualified publication locally. [J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback).

</details>

<a id="philosophy"></a>

## Engineering Philosophy

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: AI proposes, ATF verifies, HITL decides
    accDescr: AI supplies recommendations based on cited sources. ATF records the native checks against the agreed criterion. The team reviews both inputs in human-in-the-loop review and decides acceptance.
    AI["AI proposes"] -.->|recommendation| HITL["HITL decides"]
    ATF["ATF verifies"] -->|native evidence| HITL
```

<details>
<summary>Legend — proposal, evidence and decision</summary>

- AI proposes explanations from cited sources.
- ATF verifies behavior and admission rules.
- HITL (human-in-the-loop) reviews evidence and decides acceptance.

</details>

<details>
<summary>Principles and examples</summary>

<a id="contract-and-verification"></a>

### Set the criterion before the check

- **Criterion.** Define the expected behavior and what would disprove it.
- **Observation.** Keep the expectation in the scenario. The adapter records what happened.
- **Verdict.** Compare observation with expectation. The runner records the result.

[ATF AI check lifecycle](https://github.com/crististefanita/ATF_AI/blob/main/README.md#how-a-check-runs) · [J1 case and verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict).

<a id="governance-and-reuse"></a>

### Test the rules that qualify results

- **Rule.** Test an accepted case, a rejected case and the correction. [J0 publication checks](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- **Reuse.** The owner qualifies the package. The consumer verifies the version in use and applies local policy. [Local verification](#platforma-atf).
- **Portability.** Shop shares a criterion across languages. Each runner records its own verdict. [The four Shop editions](#automatizare).

<a id="learning-and-authority"></a>

### Decide from evidence and keep what you learn

- **Decision.** The team judges whether the evidence supports acceptance.
- **Learning.** Keep confirmed defects as regressions or cited cases for future AI-assisted reviews. [ATF AI traceability](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#traceability-contract).

### What the evidence supports

- **Determinism** helps reproduce a result, including an error.
- **Consistency** shows agreement across implementations.
- **Validity** depends on an independent criterion and on what the check can observe.

J2 separates simulated transport from live Kafka observations. [J2 verification model](https://github.com/crististefanita/atf_j2/blob/master/README.md#model-de-evoluție-și-verificare) · [Lab checks](#games) · [Release evidence](#release-evidence).

</details>
