# Atlas — a Quality Engineering ecosystem

## At a glance

Atlas turns business rules into checks that teams can reuse and audit.

[Model](#model-executabil) · [ATF project map](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Language ports](#automatizare) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [ATF change workflow](#lectii) · [Philosophy](#philosophy)

<a id="model-executabil"></a>

## Reusable model

Follow a rule from the code that implements it to the evidence used to verify it.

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

- Business rules define what [code and tests](#test-levels) make executable.
- [J0 qualifies shared modules](#publication-references).
- Consumers verify the modules they load.
- [RAG guides review](#rag-langgraph). Native evidence supports the project's decision.

</details>

<a id="publication-references"></a>

<details>
<summary>References — publishing and verification</summary>

- [J0 publication contract](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- [J8 loaded binary check](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

<a id="module-map"></a>

## ATF project map

Follow the dependency arrows to J0 and the dashed line to the Shop reference.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Java peers, Shop ports, and J0 dependencies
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

- [Java frameworks](#java-examples) consume selected J0 libraries.
- [Shop ports](#runtime-references) use a JVM reporting bridge.
- The dashed arrow points to the [J8 scenario contract](#automatizare).

</details>

<a id="java-examples"></a>

<details>
<summary>Java frameworks</summary>

| Project | Role in the ecosystem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java reference for Practice Shop with JUnit, Playwright and Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API checks with separate contracts, adapters and evidence. |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | UI and API journeys owned by the Shop and AutoEx suites. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate on simulated transport with a separate live Kafka observer. |

</details>

<a id="runtime-references"></a>

<details>
<summary>Shop ports and shared libraries</summary>

| Project | Role in the ecosystem |
| --- | --- |
| [ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | .NET port of Shop. NUnit records the verdict and the JVM bridge publishes Extent. |
| [ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript port of Shop. Node records the verdict and LangGraph can replay the review. |
| [ATF-PY](https://github.com/crististefanita/atf_py/blob/main/README.md) | Python port of Shop. pytest records verdicts for Playwright and Selenium runs. |
| [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) | Owns and publishes shared Java contracts, governance and reporting. |

</details>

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

The release gate reads the native receipts and checks the identity of the candidate they support.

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
- [Native suites](#test-levels) issue receipts.
- The [manifest](#release-evidence) identifies the commit and APK.
- The release gate matches the receipts to that candidate.

</details>

### Resumable LangGraph review

ATF TypeScript illustrates a read-only review that resumes from an existing checkpoint and returns a native verifier's result.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":28,"width":112,"messageMargin":22,"mirrorActors":false}}}%%
sequenceDiagram
    accTitle: Resumable review with native verification
    participant G as LangGraph
    participant C as Checkpoint
    participant N as Native check
    G->>C: Pin source, plan and evidence
    G->>C: Resume the review
    C-->>G: Pinned state
    alt Inputs match
        G->>N: Request native verification
        N-->>G: Verdict and evidence
    else Inputs changed
        G->>G: Build a fresh plan
    end
```

<details>
<summary>Legend — replay and native verdict</summary>

- The checkpoint binds source, citations and evidence.
- Replay checks those inputs again.
- Changed inputs stop replay and require a fresh checkpoint.
- The [native verifier](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) issues the verdict.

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

J8 defines the Practice Shop scenarios. Each edition tests the same UI contract with Playwright and Selenium and records its native verdict. [Scenario contract](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/README.md).

| Edition | Technologies | Tests and reporting |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md)<br>Direct ATF Reporting |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_CS/blob/main/README.md#run-and-understand) · [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [Python · ATF-PY](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |

<a id="games"></a>

## Architecture labs

The labs show where to reuse a module, where to keep rules local, and how to verify each boundary.

| Lab | Verified boundary | Play | Verification |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Web](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Tests](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md)<br>[RAG](https://github.com/crististefanita/whist/blob/main/release-tools/scripts/README.md#qualification-sequence)<br>[Evidence](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsabilități) with separate scoring | [Web](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Tests](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides)<br>[RAG](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery)<br>[Evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Web](https://github.com/crististefanita/chess/blob/main/README.md#play) | [Tests](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md)<br>[RAG](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context)<br>[Evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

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
<summary>Legend — verification ownership</summary>

- The team owns the criterion and acceptance.
- Native suites record the verdict.

</details>

1. **Define the requirement.** Record the gap, the owner and an observable acceptance criterion in feedback.
2. **Calibrate against live sources.** Compare the code, assertions and README on the same revision. Check the owner’s references when they disagree.
3. **Prove the local change.** Reproduce the gap, agree on the expected outcome and update the code, tests and README as needed. Run the affected regression and its relevant negative case.
4. **Review the evidence.** Run the project's governance policy. Check the native verdict and its Extent evidence, record the accepted revision and close the feedback item.

Consult adjacent projects in read-only mode and record the revision. Ask the owner to change a shared mechanism, then adopt the qualified publication locally. [J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback).

<a id="philosophy"></a>

## Engineering Philosophy

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Native evidence, governance, and review
    accDescr: An independent criterion guides the native test. Control cases verify governance. The test result and qualified evidence support the team's decision. Validated findings inform the next AI review.
    Criterion["Criterion"] -->|guides| Native["Native test"]
    Controls["Control cases"] -->|test| Governance["Governance"]
    Native -->|records result| Decision["Team decision"]
    Governance -->|qualifies evidence| Decision
    Decision -.->|feeds back| Review["AI review"]
```

<details>
<summary>Legend — behavior and its verification</summary>

- The criterion sets the expected behavior.
- The native probe records the result.
- Control cases test the admission rule.
- The team decides within the observed scope.
- Validated findings inform the next AI review.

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
