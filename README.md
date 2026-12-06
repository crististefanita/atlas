# Atlas — a Quality Engineering ecosystem

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## At a glance

Atlas turns business rules into checks that teams can reuse and audit.

[Model](#model-executabil) · [ATF frameworks](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Language ports](#automatizare) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [Evidence](#indicators)

<a id="model-executabil"></a>

## Reusable model

Code and tests form the executable memory of an application. Published modules are fixed inputs. The producer qualifies a new version, and the consumer verifies provenance.

- A rule states what to expect.
- Tests capture that expectation.
- RAG suggests what to check.
- The project decides on evidence.

<details>
<summary>Diagram — executable knowledge</summary>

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

- Tests make the rule executable.
- Producers qualify their modules.
- Consumers pin verified versions.
- LangGraph orders pilot steps.
- [J0 publication contract](https://github.com/crististefanita/atf_j0/blob/main/lib/README.Governance.md#publication-evidence).
- [J8 loaded binary check](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/test/java/com/atf/governance/ProjectGovernanceTest.java#L90-L110).

</details>

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Module map

- J8 defines the Shop contract.
- Playwright or Selenium runs it.
- Ports own their scenarios.
- Runners return the verdict.
- J0 shares rules and reporting.

<details>
<summary>Dependency diagram</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: J8 reference, native runtimes, and shared verification libraries
    Ports["C# · TS · ATF-PY"]
    Bridge["Java bridges"]
    J8["J8 · Java · JUnit"]
    subgraph J0["ATF J0"]
        Governance["Governance Kit"]
        Reporting["ATF Reporting"]
    end
    Ports -.->|follow| J8
    Ports -->|call| Bridge
    J8 -->|uses| J0
    Bridge -->|loads| J0
```

<details>
<summary>Legend — runtimes, dependencies, and governance</summary>

- Dashed lines mark the reference.
- Solid lines mark dependencies.
- J8 uses J0 directly.
- Ports call J0 via Java bridges.
- [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TS · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · ATF-PY · [pytest](https://docs.pytest.org/en/stable/).
- [C# bridge](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [TS bridge](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml).
- [J8 provenance](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md).
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

</details>

</details>

| Framework | Role in the ecosystem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java reference for Practice Shop. JUnit runs the same UI contract with Playwright and Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Composable UI and API verification with separate contracts, adapters, and evidence. [Architecture](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Application-owned Shop and AutoEx contracts for API and UI journeys. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate tests on simulated transport and a separate observer for live Kafka. [Scope](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Shared libraries and executable governance

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) owns the reusable mechanisms. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) checks declared rules over code, dependencies, and documentation. [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publishes native outcomes and their evidence in Extent.

Each consumer owns its policy, test selection, and acceptance criteria.

The governance rules are executable. A failed check identifies the rule and what was observed. The owner fixes the source and reruns the check. [Reuse and rule ownership](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) · [Documentation governance](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG and release qualification

Whist, Rentz, and Chess use RAG to guide test selection from Git changes. Each project checks its own release evidence.

<details>
<summary>Shared game release flow</summary>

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

- RAG guides the test selection.
- Native runs produce receipts.
- The manifest identifies the APK.
- The gate qualifies the release.

</details>

</details>

<details>
<summary>Chess LangGraph pilot</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Chess advisory LangGraph stages
    Resume["verifyResume"]
    Selection["compareSelection"]
    Receipts["reconcileReceipts"]
    Resume -->|then| Selection
    Selection -->|then| Receipts
```

<details>
<summary>Legend — advisory stages</summary>

- It checks the resumed review.
- It compares the test selection.
- It reconciles native receipts.
- The pilot returns advice.

</details>

</details>

[Whist release](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Rentz release](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence) · [Chess release](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Chess pilot](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs#L66-L76) · [TS review](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md)

ATF TS binds citations to evidence in a checkpoint. It rechecks both on resume.

### Test levels

- **Unit** · isolated rules.
- **Component** · one contract.
- **Integration** · module links.
- **E2E** · a real platform flow.

### Release evidence

- **Receipts** · native outcomes.
- **Extent** · steps and captures.
- **Manifest** · commit and APK.
- **SHA-256** · download integrity.

<a id="automatizare"></a>

## One Shop contract, four languages

The same expectations carry across Java, C#, TypeScript, and Python. Each native runner produces its own verdict. [Shop in J8](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md) · [The TypeScript port](https://github.com/crististefanita/atf_ts/blob/main/docs/PracticeShop.md).

| Edition | Native verification |
| --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit, Playwright and Selenium. The reference reports directly through ATF Reporting. |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit keeps the verdict and the bridge publishes the evidence. [Reporting contract](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF-PY · Python (local) | pytest · Playwright/Selenium · Java bridges. |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` runs the scenarios. The RAG review binds its claims to native evidence. [Testing strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |

<a id="games"></a>

## Architecture labs

Each lab applies the model to real rules, code, tests, and a release.

| Lab | From rules to evidence |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) · [Play](https://crististefanita.github.io/whist/) | Tricks and a reusable card table. [Rules](https://github.com/crististefanita/whist/blob/main/docs/game/README.md) · [Code](https://github.com/crististefanita/whist/blob/main/whist-lab-app/game-core/README.md) · [Tests](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) · [Run RAG](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_ReleaseQualification.md#candidate-lifecycle) · [Evidence](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) · [Play](https://crististefanita.github.io/rentz/) | Eight games share the table and keep their own scoring. [Rules](https://github.com/crististefanita/rentz/blob/main/docs/rentz/game/ATF_Rules.md) · [Code](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/game-core/README.md) · [Tests](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) · [Run RAG](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence) · [Evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) · [Play](https://crististefanita.github.io/chess/) | One chess engine runs on Android and the web. [Rules](https://github.com/crististefanita/chess/blob/main/docs/board/README.md#rules-and-puzzles) · [Code](https://github.com/crististefanita/chess/blob/main/chess-core/README.md) · [Tests](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) · [Run RAG](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#advisory-context) · [Evidence](https://github.com/crististefanita/chess/blob/main/release/README.md#evidence-and-archiving) |

[Shared table provenance in Rentz](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/provenance.json).

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

## Evidence and limits

- [J8 browser test cohort](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md).
- [J0 governance benchmark](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json).
- [Chess release qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md).
