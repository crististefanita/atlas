# Atlas — a Quality Engineering ecosystem

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## At a glance

Atlas brings together ATF frameworks, shared libraries, and executable rules for Quality Engineering. The architecture separates scenarios, execution adapters, verdicts, and evidence publication. Teams can reuse the mechanisms and retain their own acceptance rules. The games show how those contracts work in products with state, a user interface, and delivery across platforms.

[ATF frameworks](#frameworks) · [Libraries and governance](#platforma-atf) · [AI and orchestration](#ai-si-verificare) · [Cross-language consistency](#automatizare) · [Labs](#games)

- **Recruiters:** the [architecture at a glance](#architecture) and [measured examples](#indicators).
- **Engineers:** the [shared Shop contract](#automatizare) and [execution evidence](#indicators).
- **Architects:** [library and rule ownership](#platforma-atf) and the [status of initiatives](#status).

<a id="architecture"></a>
<a id="frameworks"></a>

## 1. Test automation frameworks

The contract defines the expectation before execution. The adapter observes the system, the project's check calculates the verdict, and reporting retains the comparisons and run context. Test selection starts with the behavior that could fail.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Contract["Contract"]
    Exec["Execution"]
    Evidence["Observations"]
    Verdict["Verdict"]
    Contract -->|configures| Exec
    Evidence -->|support| Verdict
```

<details>
<summary><strong>Legend — contract and evidence</strong></summary>

- The execution path produces observations within the contract and configuration.
- The test compares observations with the expectation. Extent retains the comparison and the supplied result.

</details>

| Project | What it demonstrates |
| --- | --- |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | A modular Java framework for REST APIs and browsers, with TestNG, REST Assured, Playwright, and Selenium. |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | API and browser testing for Practice Shop and Automation Exercise with Java, JUnit, and Playwright. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate messaging with Java, Kafka, and JDBC. The scope distinguishes simulated transport, the tested Kafka observer, and the complete application. |
| [ATF Shop](#automatizare) | A family of browser suites that retains the same verification model across four languages. |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## 2. Shared libraries and executable governance

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) publishes the reusable mechanisms. Governance Kit inspects source, dependencies, and documentation against explicit policies. ATF Reporting publishes the comparisons and verdict supplied by the project in Extent. The consumer owns local policy, test inventory, and acceptance.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    J0["ATF J0"]
    Kit["Governance Kit"]
    Project["Project"]
    Policy["Local policy"]
    J0 -->|publishes| Kit
    Project -->|defines| Policy
```

<details>
<summary><strong>Legend — ownership and control</strong></summary>

- The library owns the reusable rules. The project pins a version and defines the scope.
- Governance tests check both the invalid case and its repair. The report retains the rule and the observation.

</details>

- **Dependencies:** in J0, the test rejects a copy of the governance mechanism hidden in Core and accepts the corrected source. [Reuse and authority map](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)
- **Diagnostics:** in ATF AI, an `IMPORT-WILDCARD` finding retains the Java path and rule. It points to the contract owner and the relevant recheck. [Example and repair procedure](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/guides/Failure_Diagnostics.md)
- **Reporting:** the library publishes the result evaluated by the consumer. Its contract describes report contents and verification boundaries. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## 3. AI integration and orchestration

AI assists source analysis and proposes changes, tests, or documentation. Decisions follow project criteria and evidence from independent checks. RAG retrieves citable source context. LangGraph orders the steps and exposes each workflow's result.

- **ATF TS · implemented.** The workflow cites excerpts from a Git commit and reads the verdict from the project's native check.
- **Chess Lab · pilot.** The workflow checks resumption, suite selection, and evidence. Its status is advisory. `ReleaseGate` decides whether the release qualifies.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    TS["ATF TS"]
    Native["Native verdict"]
    Chess["Chess Lab"]
    State["Pilot status"]
    TS -->|reads| Native
    Chess -->|reports| State
```

<details>
<summary><strong>Legend — verdict authority</strong></summary>

- ATF TS retains the native check's decision and the citations that make it traceable.
- The Chess pilot reports whether selection and evidence match. The release gate retains its own verdict.

</details>

<details>
<summary><strong>LangGraph references</strong></summary>

- [ATF TS RAG contract](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [ATF TS implementation](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)
- [Chess Lab pilot](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Release qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

</details>

<a id="automatizare"></a>

## 4. Cross-language architectural consistency

Practice Shop provides a common point of comparison. The scenario owns the expectation, Playwright or Selenium supplies observations, the native runner records the verdict, and Extent retains the evidence. Each project selects its own adapter implementation and versions.

| Variant | Language · runner · build or packaging |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java · JUnit · Maven |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | C# · NUnit · .NET |
| ATF Python (`atf_py`) | Python · pytest · uv |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript · Node.js (`node:test`) · npm |

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Observed["Observations"]
    Verdict["Verdict"]
    Extent["Extent"]
    Observed -->|support| Verdict
    Observed -->|feed| Extent
```

<details>
<summary><strong>Legend — verdict and report</strong></summary>

- J8 calls the Java reporting library directly. C#, Python, and TypeScript use it through a local bridge.
- Parity requires comparable scenarios and results. Each runner retains its own native evidence.

</details>

The Python variant exists locally. A public GitHub README remains unconfirmed. [C# test strategy](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [TypeScript test strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md)

<a id="games"></a>

## 5. Games and experimental environments

The games are usable architecture labs. They exercise Java rule reuse across Android and the web, the boundary between component tests and platform checks, and the link between a release and its evidence.

| Lab | What it validates | Play online |
| --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) | Rules, scoring, and table continuity across platforms. [Strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Play Whist](https://crististefanita.github.io/whist/) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) | Scoring across eight subgames and release traceability. [Manifest and evidence](https://github.com/crististefanita/rentz/blob/main/release/README.md) | [Play Rentz](https://crististefanita.github.io/rentz/) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) | Rules, state, Game Review, and Android/Web acceptance. [Strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Play chess](https://crististefanita.github.io/chess/) |

Java implements the rules, Gradle builds the Android apps, and TeaVM brings the engine to the browser. Chess Web also runs Stockfish Lite through WebAssembly. [TeaVM](https://teavm.org/)

<a id="status"></a>

## Status and next directions

| Status | Scope |
| --- | --- |
| Implemented | Published frameworks and libraries, documented Shop suites, ATF TS RAG review, and games published on the web. |
| Experimental | The Chess LangGraph pilot. In J2, Kafka observer checks have their own scope, and the full Eventuate application remains untested. [J2 scope](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |
| Next | Comparable Shop qualification across languages with the same selection and native evidence. Metric series tied to commits and scope. Platform checks for risks that require a real environment. |

<a id="indicators"></a>

## Metrics and evidence

The figures below come from identifiable selections. Comparisons across versions retain the commit, inventory, environment, and raw result. The scope of each example bounds the conclusion.

| Axis | What to track | Verifiable reference |
| --- | --- | --- |
| Maintainability | Boundary violations per change and adoption of pinned libraries. | J0 documents 13 modules in its governance scope. [Inventory and controls](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) |
| Reliability | Passing tests out of the selected total, with failures, errors, and skips visible. | J8: 12/12 Shop executions passed in cohort 20261203-082131. [Original reports](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| Coverage | Functional scenarios covered per engine. Line and branch coverage are separate measurements. | J8: six selected scenarios on each of the two engines. [J8 cohort](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) · [JaCoCo method](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Test_Coverage.md) |
| Governance efficiency | Elapsed time on the same inventory, equivalent findings, and memory cost. | J0, 1,949 files: 75.3 s → 17.4 s, with identical fact and finding digests. The sum of heap pool peaks increased. [Raw receipt](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json) |

<a id="lectii"></a>

## Design lessons

- **Test at the level that can observe the defect.** Use components for rules and state, then platform checks for rendering, interaction, or resumption. [Chess strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md)
- **Bind evidence to the version.** Retain the commit, test selection, and original reports. Verify both the rejected input and its repair. [Chess qualification](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md)
- **Measure AI improvement separately.** Use unseen positions for transfer and paired games for Elo. Report uncertainty and unfinished games. [Hard A/B protocol](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md)
- **Keep the mechanism simple.** Extract a library when two projects need the same contract. Keep a local rule with the project that verifies it.

**Public inventory checked on December 6, 2026.** Ten projects with public READMEs, plus Atlas. [Public repositories](https://github.com/crististefanita?tab=repositories).
