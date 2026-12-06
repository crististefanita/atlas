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

## ATF project map

<a id="module-map"></a>

Follow the dependency arrows to atf_j0 and the dashed line to the Shop reference.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":12,"rankSpacing":8,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: ATF frameworks, Shop ports, and shared libraries
    accDescr: atf_j0 publishes shared libraries. Java frameworks consume selected atf_j0 packages directly. The Shop ports follow atf_j8's scenario contract and use a JVM reporting bridge.
    subgraph Java["Java frameworks"]
        J8["atf_j8"]
        AI["ATF_AI"]
        Peers["atf_j1 · atf_j2"]
    end
    subgraph Ports["Shop ports"]
        DotnetTs["atf_CS · atf_ts"]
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
- [Java frameworks](#java-examples): atf_j8, ATF_AI, atf_j1 and atf_j2; they consume selected atf_j0 packages directly.
- atf_j8 defines the [Shop scenario contract](#automatizare).
- [Shop ports](#runtime-references): atf_CS, atf_ts and atf_py; they run natively and report via JVM.

</details>

<a id="java-examples"></a>

<details>
<summary>Java frameworks</summary>

| Project | Role in the ecosystem |
| --- | --- |
| [atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java reference for Practice Shop with JUnit, Playwright and Selenium. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API checks with separate contracts, adapters and evidence. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | UI and API journeys owned by the Shop and AutoEx suites. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate on simulated transport with a separate live Kafka observer. |

</details>

<a id="runtime-references"></a>

<details>
<summary>Shop ports and shared libraries</summary>

| Project | Role in the ecosystem |
| --- | --- |
| [atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | .NET port of Shop. NUnit records the verdict and the JVM bridge publishes Extent. |
| [atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript port of Shop. Node records the verdict and LangGraph can replay the review. |
| [atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | Python port of Shop. pytest records verdicts for Playwright and Selenium runs. |
| [atf_j0](https://github.com/crististefanita/atf_j0/blob/main/README.md) | Owns and publishes shared Java contracts, governance and reporting. |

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

<a id="resumable-langgraph-review"></a>

### From source to verifiable evidence

Tie each finding to a source revision, an expected outcome and the evidence available. State whether the finding comes from source review or a native run.

| Context | Evidence to keep |
| --- | --- |
| [Source review · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes) | Cited source for the claimed behavior and the identity of any test that ran. |
| [Library adoption · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md#shared-governance) | Provenance of the loaded library and the consumer's own native checks. |
| [Replay · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) | Pinned source and evidence inventory, revalidated around the native check. A LangGraph checkpoint retains the review context. |
| Game releases | The candidate artifact and original receipts tied to its qualification run. [Whist audit](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Chess qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#qualification-and-publication). |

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

| Lab | Boundary | Play | Tests | RAG | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Web](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/whist/blob/main/release-tools/scripts/README.md#qualification-sequence) | [Audit](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsabilități) with separate scoring | [Web](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Strategy](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides) | [Guide](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery) | [Audit](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Web](https://github.com/crististefanita/chess/blob/main/README.md#play) | [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) | [Audit](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

<a id="design-lessons"></a>

<a id="infrastructure-for-ai-assisted-verification"></a>

## From idea to a verified ATF change

Agree on what would prove the change before editing the code.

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

- RAG retrieves relevant sources.
- LangGraph can retain the revision, plan and evidence.
- The team owns the criterion and acceptance.

</details>

1. **Criterion.** Record the gap, owner and observable acceptance criterion in feedback.
2. **Cited plan.** Pin the revision and cite the code, assertions and README. Resolve disagreements with the owner before editing.
3. **Test evidence.** Reproduce the gap, update the local code, tests and README as needed, and run the affected regression and relevant negative case. Keep the native verdict and Extent report.
4. **Decision.** Run local governance and review the evidence against the criterion. Record the accepted revision and close the feedback item.

Consult adjacent projects in read-only mode and record the revision. Ask the owner to change a shared mechanism, then adopt the qualified publication locally. [J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback).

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

State the expected outcome and what observation would disprove it before the test runs. The scenario owns the expectation, the adapter records the observation, and the runner records the verdict. Keep confirmed defects as reproducible regressions. [ATF AI check lifecycle](https://github.com/crististefanita/ATF_AI/blob/main/README.md#how-a-check-runs) · [J1 case and verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict).

<a id="governance-and-reuse"></a>

### Test the rules that qualify results

Qualify shared controls with accepted, rejected and corrected cases. The consumer verifies the loaded publication and applies its own policy. A shared Shop criterion survives changes in language or browser provider, with original evidence from each runner. [J0 publication checks](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication) · [J8 consumer policy](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/README.md#shared-library-and-local-policy) · [The four Shop editions](#automatizare).

<a id="learning-and-authority"></a>

### Decide from evidence and keep what you learn

Record the revision, criterion and native evidence that support acceptance. In ATF TS, replay revalidates the inputs before and after the check. Carry validated corrections into the next review as cited context or a repeatable regression. [ATF TS review boundary](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) · [ATF AI traceability](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#traceability-contract).

### What the evidence supports

- **Determinism** helps reproduce a result, including an error.
- **Consistency** shows agreement across implementations.
- **Validity** depends on an independent criterion and representative checks.

Match each claim to a check that can observe it. J2 separates simulated transport from live Kafka observations. Rentz reuses Whist's table and verifies its own rules and platform behavior. Chess binds platform evidence to the exact release candidate. [J2 verification model](https://github.com/crististefanita/atf_j2/blob/master/README.md#model-de-evoluție-și-verificare) · [Rentz table contract](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) · [Chess release qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#qualification-and-publication).

</details>
