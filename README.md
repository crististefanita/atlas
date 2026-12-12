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

```mermaid
%%{init: {"theme":"neutral","look":"classic","layout":"dagre","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":10,"rankSpacing":8,"padding":5,"diagramPadding":8,"minNodeWidth":12}}}%%
flowchart LR
    accTitle: How the ATF projects share libraries
    accDescr: The Shop ports follow Java J8 and use J0 libraries through the JVM bridge. Java J8 and the other Java projects use the libraries directly.
    Ports["Shop ports"] -.->|follow| J8["Java J8"]
    Ports -->|via JVM| J0["J0 libraries"]
    J8 -->|uses| J0
    Java["Java consumers"] -->|use| J0
    classDef reference fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class J8 reference
```

<details>
<summary>Legend — dependencies and project guides</summary>

- **Solid arrows** show use of [atf_j0](#platforma-atf). Java J8 and the other Java consumers load the libraries directly. The Shop ports use the JVM bridge.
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
| ATF J8 | [Modules and levels](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Modules and levels](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [NUnit and Extent](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_CS/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Boundaries and selections](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [Node and Extent](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_ts/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Boundaries and selections](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [pytest and Extent](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md) | [Shop reports](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/atf_py/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suites and levels](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md#test-matrix) | [Libraries](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md) | [Run recipes](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/runnable-tests/README.md) | [Register](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Native selections](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingGuide.md#test-matrix) | [Proof levels](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md) | [Native reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) | [Register](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Modules and levels](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shop and AutoEx](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md) | [Published reports](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) | [Register](https://github.com/crististefanita/atf_j1/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 and LIVE](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) | [Eventuate catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) | [Register](https://github.com/crististefanita/atf_j2/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Modules and levels](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio and devices](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) | [Register](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Platform checks](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md) | [Android audit](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) | [Register](https://github.com/crististefanita/whist/blob/main/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Levels](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) | [Rules and Android](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Qualified releases](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) | [Register](https://github.com/crististefanita/rentz/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Modules and levels](https://github.com/crististefanita/chess/blob/main/atf-tests/test-matrix.md#detailed-module--test-level-matrix) | [Game flows](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md) | [Release evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#published-release) | [Register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

<details>
<summary>Shared libraries and local policy</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) defines ports and contracts that the project connects to its own adapters and configuration.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) evaluates protected changes from the project’s path profile and review controls.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publishes observations and verdicts supplied by the consumer in Extent.

J8 verifies the publication it loads and applies its own policy. [J8 library integration](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy)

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

In AI-assisted development, verification deserves the same care as implementation. A decision should be traceable to an approved rule, the native verdict and the evidence from that run.

<a id="engineering-test-changes"></a>

### How we protect the acceptance rule

The project owns the acceptance rule. A proposal that changes a protected test follows the project’s approval and verification process.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Reviewing a protected test change
    accDescr: A protected test change requires an eligible project control. The approved scope determines the native check. A rejected change returns for review.
    Change["Test change"] -->|requires| Control{"Eligible control?"}
    Control -->|accepted| Proof["Native check"]
    Control -->|rejected| Review["Review"]
```

<details>
<summary>Legend — approval and evidence for the change</summary>

- **The control follows the change.** `TestChangeGate` requires a single unexpired control for the reviewed base and exact path. Deleting a protected test requires explicit permission. [J0 control](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/src/main/java/atf/governance/changes/TestChangeGate.java)
- **The register ties approval to evidence.** J8 retains the expected rejection with approval withdrawn and the native result after approval is restored. Governance checks both results before closing the review. [J8 register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review)

</details>

<a id="engineering-context"></a>
<a id="context"></a>
<a id="governance-and-reuse"></a>
<a id="engineering-observation"></a>

### How we support a conclusion

The contract defines the expected behavior. The native runner records the verdict, and project policy determines whether the evidence supports qualification.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: From observation to a project decision
    accDescr: The contract defines the expected result and the check yields an observation. The native verdict comes from comparing them. The decision relies on evidence admitted under project policy.
    Contract["Contract"] -->|defines| Expected["Expected"]
    Test["Check"] -->|yields| Observed["Observed"]
    Expected -->|criterion| Verdict["Native verdict"]
    Observed -->|finding| Verdict
    Verdict -->|admitted evidence| Decision["Decision"]
```

<details>
<summary>Legend — from a shared rule to admissible evidence</summary>

| Area | Pattern | What we retain |
| --- | --- | --- |
| Code | Ports and adapters | In J1, shared actions return observations. Shop and AutoEx own the rules that give them meaning. [J1 observation and verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict) |
| Tests | Independent oracle | Shop keeps the same functional expectation across languages and native runners. In Whist, a displaced seat verifies that the oracle catches the regression. [Shop contract](docs/testing/j8-parity.md#observable-rules) · [Whist table checks](https://github.com/crististefanita/whist/blob/main/whist-lab-app/card-table-core/README.md#verification) |
| Documentation | Docs as code | J3 checks the matrix against Maven and JDK declarations. The check flags drift between the guide and the build configuration. [J3 checks](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/README.md#shared-documentation-governance) |

Qualification requires evidence from the original run and the correct scenario. C# governance tests reject a modified HTML report, a native result from another run and an API observation borrowed from another scenario. [C# evidence admission tests](https://github.com/crististefanita/atf_CS/blob/main/atf-governance/src/test/NativeRunEvidenceTests.cs)

</details>

<a id="engineering-reuse"></a>
<a id="learning-and-authority"></a>
<a id="resume-a-review"></a>

### What carries into the next review

Evidence stays useful as long as we can trace it to its source and run and confirm that it still applies to the change under review.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: When evidence remains applicable
    accDescr: RAG and LangGraph bring the cited context. The review compares the source, selection and evidence. A match permits reuse, while a difference identifies the scope to recheck.
    Evidence["Evidence"] -->|to review| Review{"Still applies?"}
    Context["RAG · LangGraph"] -.->|informs| Review
    Review -->|yes| Retain["Reuse"]
    Review -->|otherwise| Recheck["Recheck"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legend — citations, results and reuse conditions</summary>

**The dashed arrow** marks the advisory role of RAG and LangGraph. The owning project verifies whether the evidence applies.

- **A citation grounds the claim.** In ATF AI, a source supports the behavior read in the code. A claim about execution also retains the executed case and its verdict. [Source and evidence in ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes)
- **Orchestration preserves the verdict.** TypeScript retrieves sources by matching terms. Its LangGraph workflow retrieves citations, then invokes the native check. Replay compares the source and evidence inventory before and after execution. [TypeScript workflow](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)
- **Reuse depends on the inputs.** For a Markdown-only change under `docs/`, Rentz verifies the original receipt and Gradle inputs. Matching inputs preserve the JVM XML. Gradle reruns the tests when inputs differ. [Rentz reuse](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

</details>

**What to measure.** Follow one AI-assisted change from proposal to qualification. Check the relevance of the retrieved sources, measure review effort and see whether someone else can reproduce the result.
