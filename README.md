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

The map connects the Shop ports and Java frameworks to the libraries they use. [Library guides and distribution](#shared-library-distribution)

<a id="java-examples"></a>

![ATF frameworks, Shop ports and shared libraries](docs/diagrams/module-map.svg)

<details>
<summary>Legend — dependencies and project guides</summary>

- **Solid arrows** show use of [atf_j0](#platforma-atf). Java frameworks consume the libraries directly. The Shop ports use the JVM bridge.
- **Dashed arrow** links the ports to the [Shop scenario reference](#automatizare).

- **ATF J0 · Shared libraries** — Publishes reusable testing, reporting and governance libraries. [J0 README](https://github.com/crististefanita/atf_j0/blob/main/README.md)
- **ATF AI · UI and API testing** — Composes browser and API checks with separate contracts, adapters and evidence. [ATF AI README](https://github.com/crististefanita/ATF_AI/blob/main/README.md)
- **ATF J1 · Shop and AutoEx** — Verifies the two applications through their own browser and API suites. [J1 README](https://github.com/crististefanita/atf_j1/blob/main/README.md)
- **ATF J2 · Eventuate** — Checks Eventuate contracts in MOCK, embedded H2 and opt-in LIVE. [J2 README](https://github.com/crististefanita/atf_j2/blob/main/README.md)
- **ATF J3 · Speech** — Transcribes English audio locally. [Speech README](https://github.com/crististefanita/atf_j3/blob/main/README.md)

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="one-shop-contract-four-languages"></a>

### Practice Shop in four languages

[Compare the Shop scenarios and results](docs/testing/j8-parity.md#latest-qualification).

| Edition | Shop role | Native runner | Reporting |
| --- | --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Functional reference | JUnit · Maven | Direct ATF Reporting |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | Shop port | NUnit · .NET | JVM bridge to Extent |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | Shop port | node:test · Node.js | JVM bridge to Extent |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | Shop port | pytest · uv | JVM bridge to Extent |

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
| ATF J8 | [Modules and levels](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_j8/blob/main/artifacts/README.md) | [Register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Modules and levels](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [NUnit and Extent](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_CS/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Boundaries and selections](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [Node and Extent](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_ts/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Boundaries and selections](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [pytest and Extent](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_py/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suites and levels](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md#test-matrix) | [Libraries](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md) | [Run recipes](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md#run-a-selection) | [Register](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Native selections](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingGuide.md#test-matrix) | [Proof levels](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md) | [Native reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Modules and levels](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop and AutoEx](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md) | [Published reports](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) | [Register](https://github.com/crististefanita/atf_j1/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 and LIVE](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) | [Eventuate catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) | [Register](https://github.com/crististefanita/atf_j2/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Modules and levels](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio and devices](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) | [Register](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Platform checks](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md) | [Android audit](https://github.com/crististefanita/whist/blob/main/artifacts/README.md#reading-the-audit) | [Register](https://github.com/crististefanita/whist/blob/main/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) | [Rules and Android](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Qualified releases](https://github.com/crististefanita/rentz/blob/main/artifacts/README.md#latest-qualified-edition) | [Register](https://github.com/crististefanita/rentz/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Modules and levels](https://github.com/crististefanita/chess/blob/main/atf-tests/test-matrix.md#detailed-module--test-level-matrix) | [Game flows](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md) | [Release evidence](https://github.com/crististefanita/chess/blob/main/artifacts/releases/README.md#published-release) | [Register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

<a id="shared-library-distribution"></a>

<details>
<summary>Shared libraries and local policy</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) defines ports and contracts that the project connects to its own adapters and configuration.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) evaluates protected changes from the project’s path profile and review controls.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publishes observations and verdicts supplied by the consumer in Extent.

Each consumer verifies the exact package used by its Java build or JVM bridge. Documentation tools select their own archive and loader.

- [Consumer guides](https://github.com/crististefanita/atf_j0/blob/main/lib/README.md#consumer-guides) lead to the local package selections. [J8 library integration](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) shows how a project verifies the publication it loads.
- [Shared library distribution](https://github.com/crististefanita/atf_j0/blob/main/release/library-distribution/README.md) records the verified Maven pairs. [Governance Tools identity](https://github.com/crististefanita/atf_j0/blob/main/release/library-distribution/README.md#tools-identity) records the archive, loader and entry points.
- [Reporting release catalog](https://github.com/crististefanita/atf_j0/blob/main/release/reporting/README.md) connects the published pair to producer and consumer evidence.

</details>

<a id="resumable-langgraph-review"></a>
<a id="evidence-contract"></a>
<a id="from-source-to-verifiable-evidence"></a>
<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>
<a id="evidence-and-limits"></a>
<a id="design-lessons"></a>
<a id="infrastructure-for-ai-assisted-verification"></a>
<a id="from-idea-to-a-verified-atf-change"></a>

[Choose a check](docs/testing/README.md#shared-test-model) · [Verify a change](docs/testing/README.md#contract-continuity) · [Resume qualification](docs/testing/README.md#resume-a-qualification-run)

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="shared-game-release-flow"></a>
<a id="games"></a>

## Architecture labs

Developed with AI assistance, these games put our [engineering philosophy](#philosophy) into practice through reusable components and rules verified across platforms.

[Test strategies and release evidence](#test-levels)

| Lab | Boundary | Play | Verification workflow |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Play options](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Execution](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) with separate scoring | [Play options](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Execution](https://github.com/crististefanita/rentz/blob/main/docs/testing/execution/README.md#overview) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Play options](https://github.com/crististefanita/chess/blob/main/README.md#game) | [Execution](https://github.com/crististefanita/chess/blob/main/docs/testing/execution/README.md#overview) |

<a id="philosophy"></a>

## Engineering Philosophy

**Distributed Executable Knowledge Architecture.** People and Codex start at the same component README and find contracts, checks and evidence with the components that own them.

<a id="deka-principles"></a>

### How the DEKA principles fit together

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8}}}%%
flowchart LR
    accTitle: How a review uses knowledge from several owners
    accDescr: The owner README leads to its contract and related READMEs. Their relevant context determines the executable check. The original evidence guides review of the owning contract.
    Owner["Owner README"] -->|indexes| Contract["Owned contract"]
    Owner -->|links to| Related["Related READMEs"]
    Contract -->|sets scope| Context["Review context"]
    Related -->|inform| Context
    Context -->|selects| Check["Executable check"]
    Check -->|produces| Evidence["Original evidence"]
    Evidence -->|guides review| Contract
```

<details>
<summary>Legend — the six DEKA principles</summary>

| Principle | In the diagram | In practice |
| --- | --- | --- |
| **README-first** | Owner README | People and Codex use the same entry point for the component. |
| **Locality and cohesion** | Owned contract | The component keeps its rule, implementation and checks together. |
| **Semantic links** | Related READMEs | Follow the relationship that leads to the relevant owner, code or test. [Contract continuity](docs/testing/README.md#contract-continuity) |
| **Contextual discovery** | Review context | Codex selects the sources and fragments needed to answer the question. [RAG and LangGraph](docs/testing/README.md#rag-and-langgraph) |
| **Executable verification** | Check → evidence | Run the selected check and keep its verdict with the original evidence. [Shop evidence](docs/testing/j8-parity.md#same-run-evidence) |
| **Simplicity and evolution** | Evidence → contract | Keep one home for the rule. Use findings to review the owning contract and update its checks together with it. |

</details>

<a id="engineering-context"></a>
<a id="context"></a>
<a id="what-we-learn-from-the-projects"></a>
<a id="engineering-test-changes"></a>
<a id="how-we-protect-the-acceptance-rule"></a>
<a id="governance-and-reuse"></a>
<a id="engineering-observation"></a>
<a id="how-we-support-a-conclusion"></a>
<a id="how-we-verify-a-change"></a>

### From contract to verdict

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8}}}%%
flowchart LR
    accTitle: Two checks support a shared review
    accDescr: An alignment check compares documented requirements with source or build configuration. The native check observes behavior. People and Codex review the resulting evidence.
    Contract["Contract"] -->|guides review| Align["Source alignment"]
    Contract -->|sets expectation| Run["Native check"]
    Align -->|reports| Evidence["Shared evidence"]
    Run -->|records| Evidence
    Evidence -->|supports| Review["People and Codex"]
    classDef audit fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Evidence audit
```

<details>
<summary>Legend — what we verify and retain</summary>

- **Alignment** — Compare the documented requirements and selection with the source or build configuration.
- **Native check** — Compare the expected behavior with what the test observes.
- **Evidence** — Keep the producing source, executed cases, conditions and original result together.

</details>

<details>
<summary>References — from contract to evidence</summary>

- [Working across code, tests and guides](docs/testing/README.md#contract-continuity)
- [Shop receipts by edition](docs/testing/j8-parity.md#latest-qualification)

</details>

<a id="engineering-reuse"></a>
<a id="learning-and-authority"></a>
<a id="resume-a-review"></a>
<a id="what-carries-into-the-next-review"></a>

### What we can reuse

- **Practice** — Check its assumptions in the component that will adopt it.
- **Evidence** — Reuse it for the same claim when the relevant inputs are equivalent and the original run can be identified.
