# Atlas — a Quality Engineering ecosystem

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## At a glance

Atlas connects test automation frameworks, shared libraries, and applications that exercise their contracts on real platforms. **ATF J8 is the Java reference.** The C#, TypeScript, and Python ports carry its Shop contracts into their own runners.

[Dependencies](#architecture) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Ports](#automatizare) · [Labs](#games) · [Testing strategy](docs/testing/README.md) · [Evidence](#indicators)

<a id="architecture"></a>
<a id="frameworks"></a>

## Module map

- **Test execution.** J8 supplies the Shop reference. All four editions run the same browser contract with Playwright or Selenium.
- **Integration.** JVM suites use J0 directly. C#, TypeScript, and Python call it through Java bridges.
- **Verification.** Governance Kit executes shared rules. ATF Reporting publishes the native verdict and its evidence in Extent.

<details>
<summary>Dependency diagram</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: J8 reference, native runtimes, and shared verification libraries
    Ports["C# · TS · Python"]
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

- **Reference and runtimes.** The dashed arrow marks how each language carries the J8 contracts in its native runner, which owns the scenario and verdict. [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack) · [TypeScript · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · Python with [pytest](https://docs.pytest.org/en/stable/) (local project).
- **Library dependencies.** Solid arrows show how the runner reaches the published libraries. Each consumer declares its selected artifacts and scopes. [J8 provenance](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [C# bridge](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [TypeScript bridge](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml)
- **Rules and proof.** J0 supplies the mechanisms. Each project owns the policy and acceptance decision. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) · [J8 governance integration](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md)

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

## AI and acceptance

RAG ties recommendations to Git sources. LangGraph can preserve the review state. Native checks produce the evidence, and each project decides whether it qualifies the change.

<details>
<summary><strong>Diagram — from a Git commit to acceptance</strong></summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Advisory review and native evidence for a Git change
    Commit["Git commit"]
    Review["RAG · LangGraph"]
    Checks["Native evidence"]
    Gate["Acceptance"]
    Commit -->|feeds| Review
    Commit -->|identifies| Checks
    Review -.->|informs| Gate
    Checks -->|supports| Gate
```

<details>
<summary>Legend — advisory review and native verdict</summary>

- The paths meet at the project decision. The dashed path supplies advice and the solid path ties execution evidence to the change.
- In ATF TS, LangGraph binds citations and evidence in a checkpoint, revalidates them on resume, and returns the native verdict. In Chess Lab, the pilot advises and `ReleaseGate` qualifies the release.

</details>

</details>

[ATF TS review contract](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Chess pilot and qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

<a id="automatizare"></a>

## One Shop contract, four languages

Compare the same scenario, expected result, and retained evidence. Each port keeps its own language, bindings, and runner.

| Edition | Native verification |
| --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit, Playwright and Selenium. The reference reports directly through ATF Reporting. |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit keeps the verdict and the bridge publishes the evidence. [Reporting contract](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| Python · ATF Py | pytest and uv, with the Shop contracts and local bridges. Public README pending. |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` runs the scenarios. The RAG review binds its claims to native evidence. [Testing strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |

<a id="games"></a>

## Architecture labs

The games exercise the same verification principles on real deliveries. Component suites verify rules and saved state. Platform checks verify visible behavior and qualify the Android or web artifact.

| Lab | What it validates |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) · [Play](https://crististefanita.github.io/whist/) | Shared Java engine and reusable card-table presentation. [Testing strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) · [Play](https://crististefanita.github.io/rentz/) | Reuses Whist's table components with its own rules and scoring for eight games. [UI provenance](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/provenance.json) · [Testing strategy](https://github.com/crististefanita/rentz/blob/main/docs/rentz/verification/ATF_TestingStrategy.md) · [Release evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) · [Play](https://crististefanita.github.io/chess/) | Shared chess engine on Android and the web, with separate platform checks for gameplay, review, and release. [Testing strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

## Evidence and limits

- **Compare execution fairly.** The J8 cohort records six scenarios per browser engine and 12 outcomes. Each new comparison retains the commit, selection, and original results. [J8 evidence](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md)
- **Measure governance on a fixed scope.** The J0 reuse map records what is governed. The benchmark preserves the input, findings, runtime, and heap measurements. [J0 measurements](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json)
- **Qualify each delivery from its evidence.** Chess ties its release decision to the built artifact and native receipts. [Release qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
