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

Atlas connects project decisions to the code, tests and evidence that support them. This example follows the C# Selenium navigation timeout.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: From feedback to reusable context in C# Selenium
    accDescr: The HTTP deadline could hide ChromeDriver's navigation timeout. A blocked local page makes the native timeout observable. The adapter uses separate limits, and the guide records the rule, the evidence and its scope for future reviews.
    Feedback["Feedback"] -->|prompts| Check["Check"]
    Check -->|supports| Decision["Decision"]
    Decision -->|recorded in| Context["Reusable<br/>context"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legend — C# Selenium from feedback to context</summary>

- **Feedback.** The HTTP deadline could hide the navigation timeout.
- **Check.** A stalled local page lets NUnit verify the native timeout.
- **Decision.** Give navigation and transport separate limits so ChromeDriver has time to report its timeout.
- **Reusable context.** The guide records the rule, the evidence and what the local check establishes. [Selenium case and evidence](docs/testing/j8-runner-parity.md#from-idea-to-a-verified-atf-change)

</details>

<details>
<summary>More examples of reuse, verification and governance</summary>

<a id="engineering-context"></a>
<a id="context"></a>

### What we learn from the projects

- **Reuse starts with clear ownership.** Rentz adopts the table geometry and presentation from Whist and owns its legal moves and scoring. It verifies adoption of the library, game-specific integration and rendering on each platform. [Rentz table adoption](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#consumer-regression-and-adoption)
- **A contract can outlast its implementation.** Shop carries the same preconditions, expected result and required observations across languages. Each port expresses the check in its native runner. [Shop contract](docs/testing/j8-parity.md#observable-rules)

<a id="engineering-test-changes"></a>
<a id="how-we-protect-the-acceptance-rule"></a>
<a id="governance-and-reuse"></a>
<a id="engineering-observation"></a>
<a id="how-we-support-a-conclusion"></a>

### How we verify a change

- **Feedback defines what would resolve the issue.** J8 gives each open item an owner and an observable criterion. When it affects a protected test, the control requires approval for the reviewed scope and the register ties that approval to the native evidence. [J8 feedback](https://github.com/crististefanita/atf_j8/blob/main/docs/feedback/README.md) · [Test-change register](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review)
- **The check matches the question.** A stalled local page makes the C# Selenium navigation timeout observable in a component test. For Shop qualification, the native runner records the verdict and the admission check verifies that the evidence belongs to that run and scenario. [Selenium component check](docs/testing/j8-runner-parity.md#from-idea-to-a-verified-atf-change) · [C# evidence admission](https://github.com/crististefanita/atf_CS/blob/main/atf-governance/src/test/NativeRunEvidenceTests.cs)

<a id="engineering-reuse"></a>
<a id="learning-and-authority"></a>
<a id="resume-a-review"></a>

### What carries into the next review

- **The confirmed rule stays with its owner.** In J0’s model, a stable rule goes into the owning guide when the feedback is resolved. J3 checks that its test matrix still matches the Maven and JDK declarations. [J0 feedback practices](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md#feedback-without-noise) · [J3 documentation checks](https://github.com/crististefanita/atf_j3/blob/main/docs/governance/README.md#shared-documentation-governance)
- **Context carries the source and the limits.** ATF AI traces each execution claim to the executed case and its verdict. In TypeScript, RAG retrieves excerpts with citations and LangGraph invokes the native check. Replay revalidates the source and evidence. [ATF AI review](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes) · [TypeScript replay](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary)
- **Evidence travels with its inputs.** Rentz can carry forward the JVM result after an eligible Markdown edit by confirming the original evidence and matching the Gradle inputs. [Rentz evidence reuse](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

The value of AI assistance can be measured on the same path from proposal to decision. Look at the relevance of the retrieved sources, the effort required for review and whether someone else can reproduce the result.

</details>
