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
<a id="java-examples"></a>

The map connects the Shop ports and Java frameworks to the libraries they use.

![ATF frameworks, Shop ports and shared libraries](docs/diagrams/module-map.svg)

<details>
<summary>Legend — dependencies and scenario reference</summary>

- **Solid arrows** show use of the ATF J0 libraries. Java frameworks consume the libraries directly. The Shop ports use the JVM bridge.
- **Dashed arrow** links the Shop ports to their scenario reference.

</details>

<details>
<summary>Project guides and library distribution</summary>

[Shared libraries in Atlas](#platforma-atf) · [Library guides and distribution](#shared-library-distribution) · [Shop scenario reference](#automatizare)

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

The project selects tests for the change under review and checks the evidence from the requested run before deciding.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":12,"padding":3,"diagramPadding":96}}}%%
flowchart LR
    accTitle: From test selection to an evidence-based decision
    accDescr: The strategy and matrix guide the native run, which supplies the evidence for the project’s decision. For protected changes, the test register specifies the evidence the project requires.
    Selection["Selection"] -->|guides| Run["Run"]
    Run -->|gives proof| Decision["Decision"]:::decision
    Register["Register"] -->|needs proof| Decision
    classDef decision fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legend — selection, run and decision</summary>

- **Selection** — The strategy explains what the checks can establish. The matrix identifies the test selections that can run.
- **Run** — Evidence from the native run connects the executed tests to the observed result.
- **Register** — For a protected change, it identifies the required proof.
- **Decision** — The project checks that the evidence comes from the requested run and covers the selected tests before applying its acceptance rule.

</details>

<a id="project-test-index"></a>
<a id="test-change-registers"></a>
<a id="testing-strategies-and-matrices-by-project"></a>

<details>
<summary>Testing strategies and matrices by project</summary>

| Project | Strategy and matrix | Evidence | Register |
| --- | --- | --- | --- |
| ATF J8 | [Shop](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_j8/blob/main/artifacts/README.md) | [Register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [NUnit and Extent](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_CS/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Node and Extent](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_ts/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [pytest and Extent](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Shop reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_py/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Libraries](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md#test-matrix) | [Reporting verdict and proof](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting-tests/README.md#identical-preview-fail-proof) | [Register](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Proof levels](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Native reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Shop and AutoEx](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Published reports](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) | [Register](https://github.com/crististefanita/atf_j1/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [MOCK, H2 and LIVE](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) | [Eventuate catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) | [Register](https://github.com/crististefanita/atf_j2/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Audio and devices](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) | [Register](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Platform checks](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Android audit](https://github.com/crististefanita/whist/blob/main/artifacts/README.md#reading-the-audit) | [Register](https://github.com/crististefanita/whist/blob/main/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Rules and Android](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Qualified releases](https://github.com/crististefanita/rentz/blob/main/artifacts/README.md#latest-qualified-edition) | [Register](https://github.com/crististefanita/rentz/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Game flows](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Release evidence](https://github.com/crististefanita/chess/blob/main/artifacts/releases/README.md#published-release) | [Register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |

Separate executable matrices · [Eventuate](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) · [Speech](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) · [Rentz](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) · [Chess](https://github.com/crististefanita/chess/blob/main/atf-tests/test-matrix.md#detailed-module--test-level-matrix)

</details>

<a id="shared-library-distribution"></a>

<details>
<summary>Guides, evidence and libraries</summary>

### Review and original runs

- [RAG and LangGraph](docs/testing/README.md#rag-and-langgraph) describes what citations and native results contribute to a review.
- [Evidence and owners](docs/testing/README.md#evidence-and-owners) traces a qualified release back to its original run.

### Shared libraries and local policy

- [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) defines the ports and contracts that each project connects to its local adapters and configuration.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) checks protected changes using the project’s path profile and review controls.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publishes the consuming project’s observations and verdicts in Extent.

### Verify the package in use

Each consumer verifies the exact package used by its Java build or JVM bridge. Documentation tools select their own archive and loader.

- [Consumer guides](https://github.com/crististefanita/atf_j0/blob/main/lib/README.md#consumer-guides) show which packages each project selects.
- [J8 library integration](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) shows how J8 verifies the package it loads.
- [Shared library distribution](https://github.com/crististefanita/atf_j0/blob/main/release/library-distribution/README.md) records the verified Maven pairs.
- [Governance Tools identity](https://github.com/crististefanita/atf_j0/blob/main/release/library-distribution/README.md#tools-identity) identifies the archive, loader and entry points.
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

<a id="deka-principles"></a>
<a id="how-the-deka-principles-fit-together"></a>

In **Distributed Executable Knowledge Architecture (DEKA)**, people and Codex start at the component README and follow its contract to the relevant checks and evidence.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"17px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":96}}}%%
flowchart LR
    accTitle: From the component README to evidence
    accDescr: The component README points to its contract and related READMEs. That context guides the check. The evidence helps review the contract at its source.
    Owner["README"] -->|indexes| Contract["Contract"]
    Owner -->|links to| Related["Related READMEs"]
    Contract -->|sets scope| Context["Context"]
    Related -->|inform| Context
    Context -->|via check| Evidence["Evidence"]
    Evidence -->|guides review| Contract
```

<details>
<summary>Legend — the six DEKA principles</summary>

| Principle | In the diagram | In practice |
| --- | --- | --- |
| **README-first** | README | Use the component README to find its contract and checks. |
| **Locality and cohesion** | Contract | The component keeps its rule, implementation and checks together. |
| **Semantic links** | Related READMEs | Follow links that show who implements or checks the rule. |
| **Contextual discovery** | Context | Codex selects the sources and fragments needed to answer the question. |
| **Executable verification** | Context → evidence | Run the selected check and keep its verdict with the original evidence. |
| **Simplicity and evolution** | Evidence → contract | Keep one definition of the rule and revise it with its checks when the evidence calls for a change. |

</details>

[Contextual discovery with RAG and LangGraph](docs/testing/README.md#rag-and-langgraph)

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

**Code** preserves implementation. **Documentation** preserves intent. **Tests** preserve expectations.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"17px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":96}}}%%
flowchart LR
    accTitle: Two checks support a shared review
    accDescr: An alignment check compares documented requirements with source or build configuration. The native check observes behavior. People and Codex review the resulting evidence.
    Contract["Contract"] -->|guides| Align["Alignment"]
    Contract -->|sets expectation| Run["Native check"]
    Align -->|reports| Evidence["Evidence"]
    Run -->|records| Evidence
    classDef audit fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Evidence audit
```

<details>
<summary>Legend — what we verify and retain</summary>

- **Alignment** — Compare the documented requirements and selection with the source or build configuration.
- **Native check** — Compare the expected behavior with what the test observes.
- **Evidence** — Keep the producing source, executed cases, conditions and original result together.

</details>

[Keep code, tests and guides in sync](docs/testing/README.md#contract-continuity)

<a id="engineering-reuse"></a>
<a id="learning-and-authority"></a>
<a id="resume-a-review"></a>
<a id="what-carries-into-the-next-review"></a>

### What we can reuse

- **Practice** — Check its assumptions in the component that will adopt it.
- **Evidence** — Reuse it for the same claim when the relevant inputs are equivalent and the original run can be identified.
