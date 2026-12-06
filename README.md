# Atlas — a Quality Engineering ecosystem

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## At a glance

ATF frameworks run the tests. Shared libraries publish the evidence, and executable governance checks the rules. Projects own their verdicts. The games put those contracts to work on Android and the web.

[Frameworks](#frameworks) · [Governance](#platforma-atf) · [AI and RAG](#rag-langgraph) · [Four languages](#automatizare) · [Labs](#games)

For a quick read, start with the [architecture](#architecture). For technical review, follow the [rule and check](#verificare), then the [evidence](#indicators).

<a id="architecture"></a>
<a id="frameworks"></a>

## 1. ATF frameworks

The scenario sets the expectation. The adapter observes the system. The test compares the two and issues a verdict.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: How the test reaches a verdict
    Contract["Expectation"]
    Evidence["Observations"]
    Verdict["Verdict"]
    Contract -->|sets target| Verdict
    Evidence -->|support| Verdict
```

<details>
<summary><strong>Legend — who decides</strong></summary>

- The scenario defines the criterion before the run. Playwright, Selenium, or the API adapter supplies the observation.
- The test owns the verdict. Extent retains the comparison and run context.

</details>

| Project | Demonstrated strength |
| --- | --- |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | UI/API contracts with Playwright and Selenium adapters, REST Assured, and TestNG. [Architecture](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | API and web tests for Shop and AutoEx, with contracts owned by each application. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Separates Eventuate checks on simulated transport from live Kafka observation. [Scope](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |
| [ATF Shop](#automatizare) | A shared verification model across four languages. |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## 2. Shared libraries and governance

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) publishes the shared mechanisms. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) checks source, dependencies, and documentation. [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publishes the result supplied by the project. The consumer owns local policy and acceptance.

<details>
<summary><strong>Governance examples</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Policy and recheck
    Policy["Policy"]
    Check["Check"]
    Finding["Finding"]
    Repair["Recheck"]
    Policy -->|guides| Check
    Finding -->|guides| Repair
```

<details>
<summary><strong>Legend — finding and recheck</strong></summary>

- The governance test rejects the invalid case and accepts the repair.
- The finding retains the rule, the observation, and the recheck selection.

</details>

- **J0.** The test rejects a copy of the governance mechanism hidden in Core. [Rule and owner](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)
- **ATF AI.** `IMPORT-WILDCARD` retains the Java path and identifies the recheck. [Finding and repair](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/guides/Failure_Diagnostics.md)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## 3. AI, RAG, and evidence

AI proposes changes. RAG ties the answer to cited sources, and LangGraph orders the steps. The project's native check owns acceptance.

- **ATF TS · implemented.** The checkpoint binds the commit and run evidence. On resume, the workflow rechecks those inputs and reads the native verdict. [RAG contract](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Testing strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md)
- **Chess Lab · pilot.** LangGraph reconciles suites and evidence. `ReleaseGate` qualifies the release. [Pilot](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Qualification and evidence](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

<details>
<summary><strong>LangGraph diagram · ATF TS</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; } @media (max-width: 400px) { g.root { transform: translate(-22px, 0) scale(.85); transform-origin: 0 0; } } @media (max-width: 260px) { g.root { transform: translate(-25px, -2px) scale(.73); } }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: ATF TS checkpoint inputs
    subgraph Flow[" "]
        direction TB
        Input["Git commit<br/>Native evidence"]
        Resume["Checkpoint"]
        Input -->|binds| Resume
    end
    style Flow fill:none,stroke:none
```

<details>
<summary><strong>Legend — source, evidence, verdict</strong></summary>

- The checkpoint binds source and evidence identities. Resumption rechecks both.
- The native check decides the verdict. LangGraph returns it with the citations.

</details>

[Checkpoint and resume implementation](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)

</details>

<a id="automatizare"></a>

## 4. One contract, four languages

In Practice Shop, the scenario owns the comparison, Playwright or Selenium observes the browser, and the runner retains the native result. Extent is the shared audit surface.

| Variant | Strength |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java, JUnit, and direct reporting. [Cohort on both engines](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit retains the verdict, and a bridge calls the original Java library. [Reporting contract](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF Python (`atf_py`) | pytest and uv with the same Shop contract. Public README unconfirmed. |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | Scenarios with `node:test` and evidence-bound RAG review. [Workflow](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) |

<details>
<summary><strong>Shared reporting diagram</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Reporting adapters
    Direct["J8"]
    Bridge["Local bridge"]
    Report["ATF Reporting"]
    Direct -->|calls| Report
    Bridge -->|calls| Report
```

<details>
<summary><strong>Legend — integration and report</strong></summary>

- J8 calls the library directly. C#, Python, and TypeScript use a bridge.
- Reports are comparable through the selected scenarios and each runner's native evidence.

</details>

[Extent evidence in J8](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md)

</details>

<a id="games"></a>

## 5. Architecture labs

The games verify Java rule reuse, Android and web boundaries, and delivery traceability.

| Lab | Verified strength |
| --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) · [Play](https://crististefanita.github.io/whist/) | Trick rules and table continuity across platforms. [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) · [Play](https://crististefanita.github.io/rentz/) | Scoring across eight subgames and evidence bound to each release. [Manifest and reports](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) · [Play](https://crististefanita.github.io/chess/) | Game resumption and Game Review on Android and the web. [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |

<a id="status"></a>

## Status and next directions

- **Implemented:** frameworks, libraries, documented Shop suites, ATF TS RAG review, and published games.
- **Experimental:** the Chess LangGraph pilot. In J2, Kafka checks have a separate scope from full Eventuate application acceptance.
- **Next:** comparable Shop qualification across languages and metrics tied to the commit and test selection.

<a id="indicators"></a>

## Metrics and evidence

Each reference has a defined scope. New comparisons retain the commit, selection, environment, and raw result.

| Metric | Public reference |
| --- | --- |
| Maintainability | 13 modules in J0's scope. [Inventory and controls](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) |
| Reliability | J8: 12/12 runs passed in cohort 20261203-082131. [Reports](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| Coverage | J8: 6 scenarios on each engine. [Cohort](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) · [JaCoCo method](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Test_Coverage.md) |
| Governance cost | J0: 1,949 files, 75.3 s → 17.4 s, identical findings. The sum of heap pool peaks increased. [Raw measurements](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json) |

<a id="lectii"></a>

## Design lessons

<details>
<summary><strong>From evidence to decisions</strong></summary>

- **Choose the check that can see the defect.** Components for rules and state, platform checks for rendering or resumption. [Chess strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md)
- **Bind evidence to source.** Keep the commit, selection, and original report. [Qualification process](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
- **Measure AI separately.** Use unseen positions for transfer, paired games and uncertainty for Elo. [Hard A/B protocol](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md)
- **Extract a mechanism when the contract recurs.** A local rule stays with the project that verifies it.

</details>

Public inventory checked on December 6, 2026. [Repositories](https://github.com/crististefanita?tab=repositories).
