# Atlas — a Quality Engineering ecosystem

## At a glance

Atlas connects business rules to reusable checks and auditable evidence.

[Model](#model-executabil) · [ATF project map](#architecture) · [Test matrices and strategies](#test-levels) · [ATF-J8 parity](docs/testing/j8-parity.md#latest-qualification) · [Governance](#platforma-atf) · [RAG and LangGraph](#rag-langgraph) · [Labs](#games) · [ATF change workflow](#lectii) · [Philosophy](#philosophy)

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

![ATF frameworks, Shop ports and shared libraries](docs/diagrams/module-map.svg)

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
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/main/README.md) | Eventuate on simulated transport with a separate live Kafka observer. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="one-shop-contract-four-languages"></a>

### Practice Shop in four languages

Java J8 defines six Practice Shop scenarios. C#, TypeScript and Python run them with their native runner on Playwright and Selenium. The [parity review](docs/testing/j8-parity.md#latest-qualification) compares scenario identities, acceptance rules and published evidence.

| Edition | Native runner | Reporting |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit · Maven | Direct ATF Reporting |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit · .NET | JVM reporting bridge |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` · Node.js | JVM reporting bridge |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest · uv | JVM reporting bridge |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

## Test matrices, strategies and evidence

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Choosing and tracing test evidence with LangGraph
    accDescr: The strategy starts with behavior at risk and defines the proof. The matrix lists native checks to run. Catalog evidence traces the run behind the decision. LangGraph suggests a selection.
    Risk["Behavior at risk"] --> Strategy["Strategy"]
    Strategy -->|defines proof| Matrix["Test matrix"]
    Matrix -->|native run| Evidence["Evidence catalog"]
    Evidence -->|traces the run| Decision["Decision"]
    Graph["LangGraph review"] -.->|suggests checks| Strategy
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Graph advisory
```

<details>
<summary>Legend — matrices, strategies and evidence by project</summary>

| Project | Test matrix | Testing strategy | Evidence |
| --- | --- | --- | --- |
| ATF J8 · Java Shop | [Module and level matrix](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Proof levels and outcomes](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md) | [Extent report catalog](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) |
| ATF C# | [Module and level matrix](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [NUnit proof and evidence](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md) | [Extent report catalog](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) |
| ATF TypeScript | [Boundary and opt-in matrix](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [Node proof and evidence](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md) | [Extent report catalog](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) |
| ATF Python | [Boundary and opt-in matrix](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingGuide.md#pick-the-proof) | [pytest proof and evidence](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md) | [Extent report catalog](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) |
| ATF J0 · Shared libraries | [Levels and runnable suites](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md#test-matrix) | [Library verification policy](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md) | [Runnable evidence recipes](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/runnable-tests/README.md) |
| ATF AI | [Modules and native selections](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingGuide.md#test-matrix) | [Proof boundaries and receipts](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md) | [Native receipts and reports](https://github.com/crististefanita/ATF_AI/blob/main/artifacts/reports/README.md) |
| ATF J1 · Shop and AutoEx | [Module and level matrix](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Consumer test policy](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md) | [Published reports and receipts](https://github.com/crististefanita/atf_j1/blob/main/release/test-evidence/README.md) |
| ATF J2 · Eventuate | [Executable J2 matrix](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, embedded and live proof](https://github.com/crististefanita/atf_j2/blob/main/docs/ATF_TestingStrategy.md) | [Eventuate evidence catalog](https://github.com/crististefanita/atf_j2/blob/main/docs/testing/ATF_Evidence_Catalog.md) |
| ATF J3 · Speech | [Module and level matrix](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio, inference and device proof](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Native verdict and Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) |
| ATF J4 · Whist | [Maven, Gradle and browser matrix](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md#detailed-module--test-level-matrix) | [Shared checks and platform proof](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md) | [Android release audit](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| ATF J5 · Rentz | [Executable Rentz matrix](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestMatrix.md) | [Game rules and Android proof](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Qualified release and evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) |
| ATF J7 · Chess | [Executable Chess matrix](https://github.com/crististefanita/chess/blob/main/atf-tests/test-matrix.md) | [Player journeys and test levels](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md) | [Published release and receipts](https://github.com/crististefanita/chess/blob/main/release/README.md#published-release) |

[Atlas testing strategy](docs/testing/README.md) · [ATF documentation feedback](docs/testing/README.md#atf-documentation-feedback)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>
<a id="rag-and-release-qualification"></a>

## RAG, LangGraph and shared governance

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: How RAG, shared libraries and local policy support qualification
    accDescr: RAG retrieves and cites the project's guidance. LangGraph organizes the review and suggests checks. Shared libraries supply executable controls. The project applies its own policy to native evidence and records the qualification decision.
    Sources["Project guidance"] --> RAG["RAG · cited context"]
    RAG --> Review["LangGraph review"]
    Review -.->|guides checks| Tests["Native tests"]
    Tests -->|evidence| Gate["Project policy"]
    Libraries["J0 libraries"] -->|controls| Gate
    Gate -->|verdict| Decision["Qualification"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>
<a id="shared-libraries-and-executable-governance"></a>

<details>
<summary>Legend — shared libraries and local policy</summary>

Dashed arrows show review guidance. Solid arrows show what verification uses or produces.

| Library | Shared mechanism | Local policy |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracts and ports | Adapters and settings |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Checks | Rules and thresholds |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Evidence in Extent | Assertions and verdict |

- [J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) qualifies and publishes versioned libraries.
- [J8](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) verifies the package and runs its local policy.

</details>

<a id="resumable-langgraph-review"></a>
<a id="evidence-contract"></a>
<a id="from-source-to-verifiable-evidence"></a>

<details>
<summary>Examples — from context to evidence</summary>

| Context | Evidence to keep |
| --- | --- |
| [Source review · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes) | Cited source for the claimed behavior and the identity of any test that ran. |
| [Library adoption · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md#shared-governance) | Provenance of the loaded library and the consumer's own native checks. |
| [Replay · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) | Review context retained by LangGraph and evidence checked on resumption. |
| Game releases | The candidate package and the original results used to qualify it. [Lab release evidence](#release-evidence) · [Chess qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#qualification-and-publication). |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="shared-game-release-flow"></a>

<details>
<summary>Release evidence from the labs</summary>

| Lab | Available evidence |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) | Android APK, manifest, component evidence and native flows. |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) | Signed APK, manifest and index of retained evidence. |
| [Chess](https://github.com/crististefanita/chess/blob/main/release/README.md#published-release) | Published version, APK, Extent and original receipts. |

</details>

<a id="games"></a>

## Architecture labs

The labs show where to reuse a module, where to keep rules local, and how to verify each boundary. [Test matrices and release evidence by project](#test-levels)

| Lab | Boundary | Play | Verification workflow |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Play options](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Qualification and recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) with separate scoring | [Play options](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Android and Web evidence for RAG](https://github.com/crististefanita/rentz/blob/main/README.md#android-web-evidence) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Play options](https://github.com/crististefanita/chess/blob/main/README.md#game) | [LangGraph advisory pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

<a id="design-lessons"></a>

<a id="infrastructure-for-ai-assisted-verification"></a>

## From idea to a verified ATF change

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: The ATF workflow from a reported gap to a decision
    accDescr: The owner turns a reported gap into an observable criterion. The smallest sufficient check produces a native result and evidence. The owner reconciles the evidence and decides. LangGraph can suggest a check.
    Gap["Reported gap"] --> Criterion["Observable criterion"]
    Criterion -->|bounds| Check["Smallest sufficient check"]
    Graph["LangGraph review"] -.->|suggests a check| Check
    Check -->|records| Evidence["Result and evidence"]
    Evidence -->|reconciles| Decision["Owner decides"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Graph advisory
```

<details>
<summary>Legend — what each stage retains</summary>

| Stage | What it leaves behind |
| --- | --- |
| Criterion | The expected observation and an outcome that would disprove it. |
| Check | The lowest test level that can reproduce the risk. Select the journey when the claim requires a full user path. [Project matrices and strategies](#test-levels) |
| Evidence | The runner's verdict, the original report when available, and the conditions needed to interpret it. |
| Decision | An owner accepts the evidence or records the missing proof and keeps feedback open. [Engineering philosophy](#philosophy) |

LangGraph can retrieve the project rules and suggest a selection. The project keeps the check and its verdict in the native runner. [RAG and shared governance](#rag-langgraph)

</details>

<details>
<summary>Project references</summary>

[J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback)

</details>

<a id="philosophy"></a>

## Engineering Philosophy

<a id="engineering-context"></a>
<a id="context"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: How a claim is checked against the evidence
    accDescr: A claim and its original evidence are reconciled. LangGraph can flag gaps. The owner decides when the evidence fits and calls for another check when the evidence is missing or out of scope.
    Claim["Claim and conditions"] --> Fit{"Evidence fits?"}
    Evidence["Original run"] --> Fit
    Review["LangGraph review"] -.->|flags gaps| Fit
    Fit -->|supported| Owner["Owner decides"]
    Fit -->|gap| Recheck["Reopen verification"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legend — what evidence can support</summary>

<a id="set-the-criterion-before-the-check"></a>

- An independent expectation gives an observation meaning. Fix the expected product, price and payment before comparing the checkout. [Shop contract](docs/testing/j8-parity.md#observable-rules) · [J1 case and verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict)
- An original result establishes the path that ran. A native verdict, its explanation and release measurements each answer a different question. [How Shop evidence is accepted](docs/testing/j8-runner-parity.md)

<a id="resume-a-review"></a>

- A resumable review keeps its cited context. Check that the retained evidence still applies when the source, fixture or selection changes. [Evidence examples](#evidence-contract)

</details>

<a id="contract-and-verification"></a>

<details>
<summary>Principles in practice</summary>

### Keep the contract stable across runtimes

J8 fixes the scenario, expected result and relevant API observations. NUnit, Node and pytest express those guarantees through their own execution and reporting mechanisms. [Shop parity](docs/testing/j8-parity.md)

### Prove each rule where it can fail

A component probe can isolate a reporting failure or slow browser cleanup. The browser journey confirms the steps that join the system together. Retain the native result at the level where the claim was checked. [Testing strategy](docs/testing/README.md)

<a id="governance-and-reuse"></a>

### Test the rules that qualify results

Verify how a shared rule admits a valid result, refuses a faulty one and accepts the repair. Consumers apply the rule to their own policy and runtime. [J0 test-change controls](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#test-change-controls)

<a id="learning-and-authority"></a>

### Decide from evidence and keep what you learn

Preserve the reason behind an accepted claim or an open gap. Feed confirmed defects and their smallest effective checks back to the project’s guides so the next review can retrieve them. [ATF AI traceability](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#traceability-contract)

### What the evidence supports

Repeatability helps investigate a result. Validity depends on the independent expectation and the path actually observed. J2 publishes separate evidence for simulated transport and live Kafka. [J2 verification model](https://github.com/crististefanita/atf_j2/blob/main/README.md#evidence-flow)

</details>
