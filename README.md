# Atlas — a Quality Engineering ecosystem

## At a glance

Atlas turns business rules into checks that teams can reuse and audit.

[Model](#model-executabil) · [ATF frameworks](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Language ports](#automatizare) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [Lessons](#lectii)

<a id="model-executabil"></a>

## Reusable model

Follow a rule from the code that implements it to the evidence used to verify it.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Reusable model from business rules to verifiable evidence
    accDescr: Rules shape code and tests. Tests provide evidence, shared libraries provide governance checks, and AI suggests what to review.
    Domain["Business rules"]
    Memory["Code + tests"]
    Packages["Versioned modules"]
    Review["RAG · LangGraph"]
    Checks["Verification"]
    Domain -->|shapes| Memory
    Memory -->|feeds| Review
    Memory -->|produces proof| Checks
    Packages -->|supply rules| Checks
    Review -.->|advises| Checks
```

<details>
<summary>Legend — ownership and evidence</summary>

- [Code and tests](#test-levels) make the rule executable. The rule supplies the expectation used in the test.
- The producer qualifies the package. The consumer verifies the copy it loads [against the publication](#publication-references).
- The dashed arrow marks advice from RAG and LangGraph. Project checks establish the result.

</details>

<a id="publication-references"></a>

<details>
<summary>References — publishing and verification</summary>

- [J0 publication contract](https://github.com/crististefanita/atf_j0/blob/main/lib/README.Governance.md#publication-evidence).
- [J8 loaded binary check](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/test/java/com/atf/governance/ProjectGovernanceTest.java#L90-L110).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Module map

Follow the dependency arrows to J0 and the dashed line to the Shop reference.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Java peers, Shop ports, and J0 dependencies
    accDescr: Java suites use J0 libraries directly. Shop ports use a Java reporting bridge and follow J8's scenario contract.
    subgraph Java["Java frameworks"]
        J8["ATF J8"]
        Peers["ATF AI · J1 · J2"]
    end
    Ports["C# · TS · ATF-PY"]
    J0["ATF J0"]
    Java -->|uses| J0
    Ports -->|via bridges| J0
    Ports -.->|Shop model| J8
```

<details>
<summary>Legend — Java peers and Shop ports</summary>

- [J8, J1 and ATF AI are Java peers](#java-examples).
- J2 covers messaging integration.
- [J8 is the Shop port reference](#automatizare).
- JVM suites use selected J0 JARs.
- Ports call J0 via Java bridges.
- Playwright or Selenium for UI.
- [Runtimes and library sources](#runtime-references).

</details>

<a id="runtime-references"></a>

<details>
<summary>References — runtimes and libraries</summary>

- [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TS · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · [ATF-PY · pytest](https://github.com/crististefanita/atf_py/blob/main/README.md#technology-stack).
- [C# bridge](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [TS bridge](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml).
- [J8 provenance](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md).
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

</details>

<a id="java-examples"></a>

<details>
<summary>Java examples</summary>

| Java framework | Role in the ecosystem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java reference for Practice Shop. JUnit runs the same UI contract with Playwright and Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API verification with separate contracts, adapters, and evidence. [Architecture](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Application-owned Shop and AutoEx contracts for API and UI journeys. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate tests on simulated transport and a separate observer for live Kafka. [Scope](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Shared libraries and executable governance

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) qualifies and publishes versioned libraries. Each consumer verifies the version it uses and applies its own policy.

| Library | Shared mechanism | Local decision |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Neutral contracts and ports | Adapters and configuration |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Executable checks and diagnostics | Active rules and thresholds |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Native evidence in Extent | Assertions and execution verdict |

J8 verifies the published JAR and POM and checks the JAR loaded by the runner. Its JUnit wrapper runs the local profile and reports the rule, path, and reason for a finding. A wrong root, an empty required inventory, or an unexecuted mandatory rule blocks acceptance. [J8 verification](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md#verifiable-contract) · [Rule ownership](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG and release qualification

### Shared game release flow

The release gate reads the native receipts and checks the identity of the candidate they support.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Shared game release qualification
    accDescr: RAG guides test selection. Native receipts and the APK manifest provide the inputs for the project's release gate.
    Plan["RAG plan"]
    Tests["Native tests"]
    Artifact["APK + manifest"]
    Gate["Release gate"]
    Plan -.->|guides| Tests
    Tests -->|give results| Gate
    Artifact -->|identifies| Gate
```

<details>
<summary>Legend — selection and release evidence</summary>

- The dashed arrow marks advice for test selection. Each project applies its own selection policy.
- The gate matches receipts from the native runs to the build identified in the [release evidence](#release-evidence).
- The gate checks both inputs before qualification.
- [Whist release](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Rentz release](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence).
- [Chess release](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [TS review](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md).
- [Tests at four levels](#test-levels).

</details>

### Resumable LangGraph review

ATF TypeScript illustrates a read-only review that resumes from an existing checkpoint and returns a native verifier's result.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":28,"width":112,"messageMargin":22,"mirrorActors":false}}}%%
sequenceDiagram
    accTitle: Resume an ATF TypeScript review
    accDescr: The graph reads a checkpoint and checks source and evidence. Matching inputs permit native verification, and changed inputs stop the resumed review.
    participant G as LangGraph
    participant C as Checkpoint
    participant N as Verifier
    G->>C: Read saved context
    C-->>G: Source and evidence
    alt Inputs match
        G->>N: Verify evidence
        N-->>G: Native verdict
    else Inputs changed
        G->>G: Stop resume
    end
```

<details>
<summary>Legend — replay and native verdict</summary>

- **ATF TS** stops resume if the Git commit, citations, or evidence changed. Its verifier returns the native result [to the review](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md#langgraph-review).
- **Whist** reuses admitted receipts in [opt-in verdict recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#orchestration-and-the-langgraph-adoption-gate). The runner and evaluator keep their responsibilities.
- **Chess** reconciles receipts with the ordered JVM plan [in its advisory pilot](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot). `ReleaseGate` owns qualification and publication.

</details>

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Test levels</summary>

| Level | Test from a lab |
| --- | --- |
| Unit | [Whist · computes trick scores](https://github.com/crististefanita/whist/blob/main/whist-lab-app/game-core/src/test/java/ro/whistlab/core/scoring/RomanianScoringUnitTest.java#L10-L28) |
| Component | [Rentz · rejects stale saves](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/app/src/test/java/ro/rentzlab/app/lifecycle/SessionRepositoryTest.java#L14-L25) |
| Integration | [Chess · JVM and Web worker parity](https://github.com/crististefanita/chess/blob/main/atf-tests/src/test/java/ro/atf/chess/ChessWebParityPublication.java#L34-L70) |
| E2E | [Whist · resumes game on Android](https://github.com/crististefanita/whist/blob/main/atf-test-android/src/test/java/atf/android/e2e/gameplay/WhistLabGameplayE2eTest.java#L36-L40) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Release evidence</summary>

| Artifact | Evidence from a lab |
| --- | --- |
| Receipt | [Whist · native Android verdict](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/e2e/signed-release-smoke/execution.json) |
| Extent | [Chess · review steps and captures](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/android-game-review.html) |
| Manifest | [Rentz · source commit and APK](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/release-validation.json) |
| SHA-256 | [Chess · full download digest](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/browser-download.json) |

</details>

<a id="automatizare"></a>

## One Shop contract, four languages

J8 defines the Practice Shop scenarios. Each port implements the contract and issues its verdict through its native runner. [Scenario contract](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md).

| Edition | Runner | Verification |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit | [Strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit | [Strategy](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` | [Strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md) |
| [Python · ATF-PY](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest | [Strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md) |

<details>
<summary>Technologies and reporting</summary>

All four editions exercise the UI with Playwright and Selenium. Java uses ATF Reporting directly. The ports publish through a JVM bridge.

- [Java · Maven](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack).
- [C# · .NET](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TypeScript · Node.js](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack).
- [Python · uv](https://github.com/crististefanita/atf_py/blob/main/README.md#technology-stack).

</details>

<a id="games"></a>

## Architecture labs

The labs show where to reuse a module, where to keep rules local, and how to verify each boundary.

| Lab | What it verifies | README | Play |
| --- | --- | --- | --- |
| Whist | Reusable card-table contract | [README](https://github.com/crististefanita/whist/blob/main/README.md) | [Web](https://crististefanita.github.io/whist/) |
| Rentz | Shared table with separate scoring | [README](https://github.com/crististefanita/rentz/blob/main/README.md) | [Web](https://crististefanita.github.io/rentz/) |
| Chess | Engine parity on JVM, Android and Web | [README](https://github.com/crististefanita/chess/blob/main/README.md) | [Web](https://crististefanita.github.io/chess/) |

<details>
<summary>Lab verification and delivery</summary>

| Lab | Strategy | RAG | Evidence |
| --- | --- | --- | --- |
| Whist | [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [RAG](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_ReleaseQualification.md#candidate-lifecycle) | [Evidence](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| Rentz | [Strategy](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [RAG](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence) | [Evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| Chess | [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [RAG](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) | [Evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

[Shared table provenance in Rentz](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/provenance.json).

</details>

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

## Design lessons

- **Preserve the contract across adapters.** J8 runs the same scenarios through Playwright and Selenium and records each execution separately. [J8 cohort](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md).
- **Test each rule at the smallest useful boundary.** Whist checks scoring in the engine and uses Android to verify that a game resumes. [Lab test levels](#test-levels).
- **Bind evidence to what ran.** Whist revalidates the run and its inputs before resuming. For an admitted run, recovery resumes stages that lack accepted receipts. [Whist recovery](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery).
