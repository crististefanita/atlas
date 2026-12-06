# Atlas — a Quality Engineering ecosystem

> **A mature engineering system produces verifiable results and lets us verify the mechanisms it uses to judge whether those results are correct.**

## At a glance

Atlas turns business rules into checks that teams can reuse and audit.

[Model](#model-executabil) · [ATF frameworks](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Language ports](#automatizare) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [ATF change workflow](#lectii) · [Philosophy](#philosophy)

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

- [Code and tests](#test-levels) make the rule executable.
- The rule defines the expected result.
- The producer qualifies the package.
- The consumer verifies [the loaded package](#publication-references).
- RAG and LangGraph provide advice.
- Project checks establish the result.

</details>

<a id="publication-references"></a>

<details>
<summary>References — publishing and verification</summary>

- [J0 publication contract](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- [J8 loaded binary check](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md).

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
- [C# bridge](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/README.md#technology-stack) · [TS bridge](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/README.md#operational-boundary).
- [J8 provenance](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md) · [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy).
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
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate tests on simulated transport and a separate observer for live Kafka. [Scope](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#limite-curente-ale-scaffold-ului) |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Shared libraries and executable governance

| Library | Shared mechanism | Local decision |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Neutral contracts and ports | Adapters and configuration |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Executable checks and diagnostics | Active rules and thresholds |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Native evidence in Extent | Assertions and execution verdict |

<details>
<summary>Legend — publication and local verification</summary>

- [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) qualifies and publishes versioned libraries. Each consumer verifies the version it uses and applies its own policy.
- J8 verifies the shared library and runs its local profile through JUnit. Diagnostics identify the rule, location and reason.
- A wrong root, missing inventory or unexecuted rule blocks acceptance. [J8 verification](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) · [Rule ownership](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy)

</details>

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

- RAG suggests what to verify.
- Each project applies its selection policy.
- The gate matches receipts to the build.
- [Release evidence](#release-evidence) identifies the build.
- [Whist release](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Rentz release](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery).
- [Chess release](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [TS review](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary).
- [Tests at four levels](#test-levels).

</details>

### Resumable LangGraph review

ATF TypeScript illustrates a read-only review that resumes from an existing checkpoint and returns a native verifier's result.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":28,"width":112,"messageMargin":14,"mirrorActors":false,"height":32,"boxMargin":4,"boxTextMargin":2,"diagramMarginY":3,"noteMargin":5}}}%%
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
        Note over G: Stop resume
    end
```

<details>
<summary>Legend — replay and native verdict</summary>

- [ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) rechecks the revision, citations and evidence.
- The native verifier issues the verdict.
- [Whist](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/README.md#overview) resumes stages using admitted receipts.
- [Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) reconciles the JVM plan and receipts.
- ReleaseGate owns qualification and publication.

</details>

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Test levels</summary>

| Level | Test from a lab |
| --- | --- |
| Unit | [Whist · computes trick scores](https://github.com/crististefanita/whist/blob/main/whist-lab-app/game-core/src/test/README.md#collections-and-oracles) |
| Component | [Rentz · verifies session recovery](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/app/README.md#verification) |
| Integration | [Chess · JVM and Web worker parity](https://github.com/crististefanita/chess/blob/main/web/README.md#build-and-verification) |
| E2E | [Whist · resumes game on Android](https://github.com/crististefanita/whist/blob/main/scripts/README.md#choice-of-entry) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Release evidence</summary>

| Artifact | Evidence from a lab |
| --- | --- |
| Receipt | [Whist · native Android verdict](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/e2e/README.md#flows) |
| Extent | [Chess · review steps and captures](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#acceptance) |
| Manifest | [Rentz · source commit and APK](https://github.com/crististefanita/rentz/blob/main/release/README.md#ultima-ediție-calificată) |

</details>

<a id="automatizare"></a>

## One Shop contract, four languages

J8 defines the Practice Shop scenarios. Each port implements the contract and issues its verdict through its native runner. [Scenario contract](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/README.md).

| Edition | Runner | Verification |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit | [Strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit | [Strategy](https://github.com/crististefanita/atf_CS/blob/main/README.md#run-and-understand) · [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md) |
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

| Lab | What it verifies | Play | Verification |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Reusable card-table contract | [Web](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Tests](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) · [RAG](https://github.com/crististefanita/whist/blob/main/release-tools/scripts/README.md#qualification-sequence) · [Evidence](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsabilități) with separate scoring | [Web](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Tests](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides) · [RAG](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery) · [Evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | Engine parity on JVM, Android and Web | [Web](https://github.com/crististefanita/chess/blob/main/README.md#play) | [Tests](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) · [RAG](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) · [Evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

<a id="design-lessons"></a>

<a id="infrastructure-for-ai-assisted-verification"></a>

## From idea to a verified ATF change

AI starts from the project’s current revision. RAG retrieves relevant sources, and LangGraph can retain the selected revision, plan and evidence. Human review (HITL) settles any disagreement about the expected behavior before the implementation changes.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: ATF requirements, local calibration and verification
    accDescr: The requirement is checked against live code, tests and documentation. Read-only references inform calibration. Human review approves a local change, then native tests and governance verify it.
    Requirement["Requirement"]
    Live["Code · tests · README"]
    Reference["External references"]
    Change["Local change"]
    Proof["Tests + governance"]
    Requirement -->|check against| Live
    Reference -.->|calibrate| Live
    Live -->|HITL approves| Change
    Change -->|runs| Proof
```

<details>
<summary>Legend — what each step establishes</summary>

- The requirement defines observable behavior.
- Live sources show current behavior.
- External references inform local decisions.
- Native checks produce evidence.

</details>

1. **Define the requirement.** Record the gap, the owner and an observable acceptance criterion in feedback.
2. **Calibrate against live sources.** Compare the code, assertions and README on the same revision. Check the owner’s references when they disagree.
3. **Prove the local change.** Reproduce the gap, agree on the expected outcome and update the code, tests and README as needed. Run the affected regression and its relevant negative case.
4. **Review the evidence.** Run the project's governance policy. Check the native verdict and its Extent evidence, record the accepted revision and close the feedback item.

Consult adjacent projects in read-only mode and record the revision. Ask the owner to change a shared mechanism, then adopt the qualified publication locally. [J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback).

<a id="philosophy"></a>

## Engineering Philosophy

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":18,"padding":6,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Two checks support an engineering decision
    accDescr: An independent criterion guides a native probe. Control cases test governance. The observed result and the qualified evidence support the decision.
    Criterion["Criterion"] -->|sets expectation| Native["Native probe"]
    Native -->|reports result| Decision["Decision"]
    Controls["Control cases"] -->|test| Governance["Governance"]
    Governance -->|qualifies evidence| Decision
```

<details>
<summary>Legend — behavior and its verification</summary>

- The criterion sets the expected behavior.
- The native probe records the result.
- Control cases test the admission rule.
- The team decides within the observed scope.

</details>

### Contract and verification

- **Quality spans the lifecycle.** Trace the acceptance criterion from the requirement through implementation, regression and release evidence. [J8 verification by change](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof).
- **Code and tests preserve executable knowledge.** A confirmed reporting defect becomes a native regression that can reproduce it. [J0 regression practice](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting-tests/README.md#permanent-regression-of-each-reporting-defect).
- **Define the criterion before the run.** ATF AI keeps the test-authored expectation separate from the provider observation and runner verdict. [ATF AI check lifecycle](https://github.com/crististefanita/ATF_AI/blob/main/README.md#how-a-check-runs).

### Governance and reuse

- **Verify governance itself.** J0 qualifies its controls with admissible, rejected and corrected cases. [J0 publication checks](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- **Reuse mechanisms and keep ownership local.** J8 verifies the shared library and runs its own policy through JUnit. [J8 consumer policy](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy).
- **Preserve meaning across technologies.** Shop ports carry the scenario and expected outcome across languages, with a native verdict from each runner. [Shop contract across languages](#automatizare).

### Learning and authority

- **AI advises and the project owns acceptance.** In ATF TS, LangGraph carries the native verifier’s result into the review. [ATF TS review boundary](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary).
- **Quality checks and AI-assisted reviews evolve together.** Compare each explanation with live sources and evidence. Validated corrections inform the next review. [Calibrating explanations](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#artifact-calibration).
- **Make knowledge accessible to the team.** Explicit links connect the requirement, source, check and evidence so collaborators can find and verify them. [Traceability contract](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#traceability-contract).

### What the evidence supports

Determinism supports reproduction, including reproduction of an error. Consistency shows agreement across implementations. Validity depends on an independent criterion and representative checks. Interpret a passing verdict within the scenarios, data and environments that ran. [Scope and evidence](docs/testing/README.md#evidence-and-owners).

> **As we integrate artificial intelligence into our engineering practices, do we collectively become part of the mechanism that assures the quality of AI?**
