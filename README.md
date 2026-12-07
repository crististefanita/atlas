# Atlas — a Quality Engineering ecosystem

## At a glance

Atlas connects business rules to reusable checks and auditable evidence.

[Model](#model-executabil) · [ATF project map](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [ATF change workflow](#lectii) · [Philosophy](#philosophy)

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
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate on simulated transport with a separate live Kafka observer. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="one-shop-contract-four-languages"></a>

<details>
<summary>One Shop contract, four languages</summary>

J8 defines the Practice Shop scenarios. Each edition tests the same UI contract with Playwright and Selenium and records its native verdict. [Scenario contract](https://github.com/crististefanita/atf_j8/blob/main/atf-shop/README.md).

| Edition | Technologies | Tests and reporting |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md)<br>Direct ATF Reporting |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_CS/blob/main/README.md#run-and-understand) · [Extent](https://github.com/crististefanita/atf_CS/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main/README.md#technology-stack) | [Strategy](https://github.com/crististefanita/atf_py/blob/main/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main/artifacts/reports/README.md)<br>JVM reporting bridge |

</details>

<a id="publication-references"></a>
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
- Native runs produce [receipts](#release-evidence).
- The manifest identifies the source revision and APK.
- The release gate admits evidence for the candidate.

</details>

<a id="resumable-langgraph-review"></a>

<a id="evidence-contract"></a>

### From source to verifiable evidence

Tie each finding to a source revision, an expected outcome and the evidence available. State whether the finding comes from source review or a native run.

| Context | Evidence to keep |
| --- | --- |
| [Source review · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#review-breadth-and-quality-axes) | Cited source for the claimed behavior and the identity of any test that ran. |
| [Library adoption · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md#shared-governance) | Provenance of the loaded library and the consumer's own native checks. |
| [Replay · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md#operational-boundary) | Pinned source and evidence inventory, revalidated around the native check. A LangGraph checkpoint retains the review context. |
| Game releases | The candidate artifact and the original receipts admitted for it. [Lab release evidence](#release-evidence) · [Chess qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#qualification-and-publication). |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Project testing strategies</summary>

The strategy defines what to prove. The guide maps test levels to runnable selections. Artifacts link to reports, evidence indexes or runnable suites.

| Project | Strategy | Guide | Artifacts |
| --- | --- | --- | --- |
| ATF J8 | [Open](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/ATF_TestingGuide.md) | [Reports](https://github.com/crististefanita/atf_j8/tree/main/artifacts/reports) |
| ATF C# | [Open](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_CS/blob/main/docs/testing/ATF_TestingGuide.md) | [Reports](https://github.com/crististefanita/atf_CS/tree/main/artifacts/reports) |
| ATF TypeScript | [Open](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/ATF_TestingGuide.md) | [Reports](https://github.com/crististefanita/atf_ts/tree/main/artifacts/reports) |
| ATF Python | [Open](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_py/blob/main/docs/testing/ATF_TestingGuide.md) | [Reports](https://github.com/crististefanita/atf_py/tree/main/artifacts/reports) |
| ATF J0 | [Open](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_j0/blob/main/docs/execution/ATF_TestingGuide.md) | [Runnable tests](https://github.com/crististefanita/atf_j0/tree/main/docs/execution/runnable-tests) |
| ATF AI | [Open](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/ATF_AI/blob/main/docs/testing/ATF_TestingGuide.md) | [Reports](https://github.com/crististefanita/ATF_AI/tree/main/artifacts/reports) |
| ATF J1 | [Open](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/atf_j1/blob/main/docs/testing/ATF_TestingGuide.md) | [Test reports](https://github.com/crististefanita/atf_j1/tree/main/release/test-evidence) |
| ATF J2 | [Open · RO](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_TestingStrategy.md) | [Run · RO](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_TestingGuide.md) | [Test reports](https://github.com/crististefanita/atf_j2/tree/master/docs/testing/reports) |
| Whist | [Open](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md) | [Release reports](https://github.com/crististefanita/whist/tree/main/release/0.26.0/reports) |
| Rentz | [Open](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingGuide.md) | [Evidence index](https://github.com/crististefanita/rentz/tree/main/release/0.34.0/reports) |
| Chess | [Open](https://github.com/crististefanita/chess/blob/main/docs/testing/ATF_TestingStrategy.md) | [Run](https://github.com/crististefanita/chess/blob/main/atf-tests/ATF_TestingGuide.md) | [Release reports](https://github.com/crististefanita/chess/tree/main/release/0.18.1/reports) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Release evidence</summary>

Rentz’s public index documents the original receipts and Extent reports kept in its local archive.

| Lab | Receipts | Extent | Manifest |
| --- | --- | --- | --- |
| Whist | [Android verdicts](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/e2e/README.md#flows) | [Component reports](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/README.md#component-reports) | [Release identity](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| Rentz | [Native evidence index](https://github.com/crististefanita/rentz/blob/main/release/README.md#latest-qualified-edition) | [Extent archive index](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/reports/README.md#dovezi-de-calificare-pentru-rentz-lab-0340) | [Source and signed APK](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/README.md#rentz-lab-0340) |
| Chess | [Execution identities](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#execution-identities-and-replacement-proofs) | [Steps and captures](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#acceptance) | [Qualification and build](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/README.md#provenance-and-offline-audit) |

</details>

<a id="games"></a>

## Architecture labs

The labs show where to reuse a module, where to keep rules local, and how to verify each boundary.

| Lab | Boundary | Play | Tests | RAG | Evidence |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) | Shared table contract | [Web](https://github.com/crististefanita/whist/blob/main/README.md#game) | [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/whist/blob/main/release-tools/scripts/README.md#qualification-sequence) | [Audit](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/README.md) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) | [Shared table](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/README.md#responsibilities) with separate scoring | [Web](https://github.com/crististefanita/rentz/blob/main/README.md#the-game) | [Strategy](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/README.md#guides) | [Guide](https://github.com/crististefanita/rentz/blob/main/README.md#verification-and-delivery) | [Audit](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) | JVM, Android and Web parity | [Web](https://github.com/crististefanita/chess/blob/main/README.md#play) | [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Guide](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) | [Audit](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="evidence-and-limits"></a>

<a id="design-lessons"></a>

<a id="infrastructure-for-ai-assisted-verification"></a>

## From idea to a verified ATF change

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

- A new revision calls for [revalidated evidence](#evidence-contract).
- Keep feedback open when required evidence is missing.

</details>

<details>
<summary>Steps and references</summary>

1. **Criterion.** Record the gap, owner and observable acceptance criterion in feedback.
2. **Cited plan.** Record the [engineering context](#engineering-context) and cite the code, assertions and README. Resolve disagreements with the owner before editing.
3. **Test evidence.** Reproduce the issue with a check at the level chosen using the [testing strategy](#test-levels). Update the local code, tests and README as needed, then run the affected regression and relevant negative case. Keep the native verdict and the Extent report when the suite produces one.
4. **Decision.** Apply local governance and record the revision accepted in [human review](#philosophy) before closing feedback.

Consult adjacent projects in read-only mode and record the revision. Ask the owner to change a shared mechanism, then adopt the qualified publication locally. [J0 shared rules](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy) · [J8 change-to-proof mapping](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#match-the-change-to-its-proof) · [ATF AI maintenance loop](https://github.com/crististefanita/ATF_AI/blob/main/README.md#maintenance-and-feedback).

</details>

<a id="philosophy"></a>

## Engineering Philosophy

<a id="engineering-context"></a>
<a id="context"></a>

A decision can be reviewed when its criterion, source revision and evidence are recoverable. This model combines lessons from the ATF projects.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Context, evidence and decision
    accDescr: Pinned context provides the source for an AI review tracked by LangGraph and the criterion for native ATF checks. Their proposal and verdict reach human review through separate paths.
    Context["Pinned context"] -->|checkpoint| Review["AI · LangGraph"]
    Context -->|criterion| Test["ATF verifies"]
    Review -.->|proposal| Human["HITL decides"]
    Test -->|native verdict| Human
```

<details>
<summary>Legend — context, evidence and decision</summary>

- **Context** pins requirements, revisions, contract versions and evidence.
- **AI** cites sources and proposes a direction.
- **ATF** checks the criterion and records the verdict.
- **HITL** reviews the evidence and decides acceptance.

</details>

<details>
<summary>Principles and examples</summary>

### Resume a review

The checkpoint carries the review state and citations. ATF TS rechecks the source revision and evidence inventory before and after the native check. A change blocks reuse of that checkpoint. [Source and evidence examples](#evidence-contract)

<a id="contract-and-verification"></a>

### Set the criterion before the check

Decide what would disprove the expected behavior before observing the result. J1 keeps the expectation in the scenario and records the observation and verdict. [J1 case and verdict](https://github.com/crististefanita/atf_j1/blob/main/README.md#from-observation-to-verdict)

<a id="governance-and-reuse"></a>

### Test the rules that qualify results

Qualify a shared rule with an accepted case, a refusal and a repair. The consumer verifies the version in use and applies its own policy. [J0 test-change controls](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#test-change-controls)

<a id="learning-and-authority"></a>

### Decide from evidence and keep what you learn

Record the reason for the decision. Turn confirmed defects into regressions so the next review can retrieve the rule and reproduce the correction. [ATF AI traceability](https://github.com/crististefanita/ATF_AI/blob/main/atf-atlas/README.md#traceability-contract)

### What the evidence supports

Repeatability helps reproduce failures. Validity depends on an independent criterion and the path actually observed. J2 records simulated transport and live Kafka as distinct evidence. [J2 verification model](https://github.com/crististefanita/atf_j2/blob/master/README.md#model-de-evoluție-și-verificare)

</details>
