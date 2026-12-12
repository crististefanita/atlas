# Atlas — a Quality Engineering ecosystem

<a id="model-executabil"></a>
<a id="reusable-model"></a>

## At a glance

Atlas maps the ATF projects, the checks they run and the evidence they publish.

[Project map](#architecture) · [Testing and governance](#testing-and-governance) · [Shop parity](docs/testing/j8-parity.md#latest-qualification) · [Labs](#games) · [Philosophy](#philosophy)

<a id="architecture"></a>
<a id="frameworks"></a>

## ATF project map

<a id="module-map"></a>

The map connects the Shop ports and Java frameworks to the libraries they use.

<a id="java-examples"></a>

![ATF frameworks, Shop ports and shared libraries](docs/diagrams/module-map.svg)

<details>
<summary>Legend — dependencies and the Shop reference</summary>

- **Solid arrows** show use of [atf_j0](#platforma-atf). Java frameworks consume the libraries directly. The Shop ports use the JVM bridge.
- **Dashed arrow** links the ports to the [Shop scenario reference](#automatizare).

| Project | Role in the ecosystem |
| --- | --- |
| [atf_j8](#automatizare) | Scenario reference for the four Shop editions. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API checks with separate contracts, adapters and evidence. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | UI and API journeys owned by the Shop and AutoEx suites. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/main/README.md) | Eventuate contracts with MOCK, embedded H2 and opt-in LIVE checks. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="one-shop-contract-four-languages"></a>

### Practice Shop in four languages

Java J8 supplies the functional reference. [Compare the Shop scenarios and results](docs/testing/j8-parity.md#latest-qualification).

| Edition | Native runner | Reporting |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit · Maven | Direct ATF Reporting |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit · .NET | JVM bridge to Extent |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | node:test · Node.js | JVM bridge to Extent |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest · uv | JVM bridge to Extent |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>
<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>
<a id="rag-and-release-qualification"></a>
<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>
<a id="shared-libraries-and-executable-governance"></a>
<a id="test-matrices-strategies-and-evidence"></a>
<a id="rag-langgraph-and-shared-governance"></a>

## Testing and governance

<a id="test-change-registers"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: From test selection to the project decision
    accDescr: Strategy guides selection from the matrix. For a protected path, the register identifies the required proof. The native result supports the project decision. LangGraph can flag gaps.
    Strategy["Strategy"] -->|guides| Selection["Matrix selection"]
    Register["Registry control"] -->|names the proof| Selection
    Review["RAG · LangGraph"] -.->|flags gaps| Selection
    Selection -->|via a run| Evidence["Native result"]
    Evidence -->|supports| Decision["Project decision"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legend — matrix, strategy, evidence and register by project</summary>

- **Matrix** lists the available checks and how to select them. **Strategy** explains what can establish the behavior under review.
- **Evidence** leads to results or reproduction instructions. **Register** connects a protected test change to its control and required proof.

| Project | Matrix | Strategy | Evidence | Register |
| --- | --- | --- | --- | --- |
| ATF J8 | [Modules and levels](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Modules and levels](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [NUnit and Extent](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_CS/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Boundaries and selections](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [Node and Extent](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_ts/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Boundaries and selections](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [pytest and Extent](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_py/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suites and levels](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md#test-matrix) | [Libraries](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md) | [Run recipes](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/runnable-tests/README.md) | [Register](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Native selections](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingGuide.md#test-matrix) | [Proof levels](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md) | [Native reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Modules and levels](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop and AutoEx](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md) | [Published reports](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) | [Register](https://github.com/crististefanita/atf_j1/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 and LIVE](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) | [Eventuate catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) | [Register](https://github.com/crististefanita/atf_j2/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Modules and levels](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio and devices](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) | [Controls](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Workspace_Test_Controls.md#test-change-review) · [Archive](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Platform checks](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md) | [Android audit](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) | [Register](https://github.com/crististefanita/whist/blob/main/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) | [Rules and Android](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Qualified releases](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) | [Register](https://github.com/crististefanita/rentz/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Modules and levels](https://github.com/crististefanita/chess/blob/main/atf-tests/test-matrix.md#detailed-module--test-level-matrix) | [Game flows](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md) | [Release evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#published-release) | [Register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

[Choose the test level](docs/testing/README.md#shared-test-model)

<a id="resumable-langgraph-review"></a>
<a id="evidence-contract"></a>
<a id="from-source-to-verifiable-evidence"></a>

<details>
<summary>Shared libraries and advisory review</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) — Contracts and ports → Adapters and settings.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) — Executable controls → Rules and thresholds.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) — Reports in Extent → Assertions and verdict.

J0 qualifies and publishes the libraries. J8 checks the package it loads and runs the controls selected by its own policy. [Shared library and local policy in J8](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy)

ATF AI keeps the cited source with a claim about behavior. A claim about execution also needs the identity of the case that ran. [How ATF AI traces behavior](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes)

[Resuming a qualification run](docs/testing/README.md#resume-a-qualification-run)

</details>

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>
<a id="evidence-and-limits"></a>
<a id="design-lessons"></a>
<a id="infrastructure-for-ai-assisted-verification"></a>
<a id="from-idea-to-a-verified-atf-change"></a>

See how a reported symptom becomes a component check and a decision. [From idea to a verified ATF change](docs/testing/j8-runner-parity.md#from-idea-to-a-verified-atf-change)

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="shared-game-release-flow"></a>
<a id="games"></a>

## Architecture labs

[Test strategies and release evidence](#test-levels)

| Lab | Boundary | Play | Verification workflow |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Play options](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Execution](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) with separate scoring | [Play options](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Execution](https://github.com/crististefanita/rentz/blob/main/docs/testing/execution/README.md#overview) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Play options](https://github.com/crististefanita/chess/blob/main/README.md#game) | [Execution](https://github.com/crististefanita/chess/blob/main/docs/testing/execution/README.md#overview) |

<a id="philosophy"></a>

## Engineering Philosophy

<a id="engineering-context"></a>
<a id="context"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: What a verified change leaves for the next review
    accDescr: Cited context guides design. A focused check supports what is documented with the component. RAG and LangGraph can find that knowledge in a later review.
    Context["Cited context"] -->|guides| Design["Design"]
    Design -->|once tested| Guide["Owner’s guide"]
    Guide -.->|via RAG| Context
```

<details>
<summary>Legend — three practices from the projects</summary>

| Practice | How it works |
| --- | --- |
| <a id="resume-a-review"></a>Reuse context with its source | Carry the cited rule and the conditions of the original evidence into the next review. When the source, test data or selection changes, check which conclusions still apply. [Resuming a review in ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) |
| <a id="governance-and-reuse"></a>Design around ownership | In J1, two applications use the same browser actions. The actions return observations, and each application interprets them against its own rules. [J1 from observation to verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict) |
| <a id="learning-and-authority"></a>Put the lesson where it will be used | Keep the verified rule and the reason for the decision with the component’s guide. That gives the next reviewer a criterion to check against a new observation. |

</details>
