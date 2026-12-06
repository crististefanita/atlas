# Public Project Atlas

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## At a glance

Play Whist, Rentz, or chess in your browser. Then see how the games and their interfaces are tested, how four languages share a testing model, and how to inspect the evidence behind a result. The atlas brings together the public projects of [crististefanita](https://github.com/crististefanita).

[Games](#games) · [ATF Shop](#automatizare) · [ATF platform](#platforma-atf) · [AI and verification](#ai-si-verificare) · [Lessons learned](#lectii)

### Portfolio map

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Atlas["Atlas"]
    Jocuri["Games"]
    ATF["ATF projects"]
    Atlas -->|showcases| Jocuri
    Atlas -->|groups| ATF
```

<details>
<summary><strong>Legend — project groups</strong></summary>

- The arrows distinguish the games from the automation projects so readers can choose where to start.
- The ATF branch includes the Shop suite variants and the reusable libraries and integrations. The map shows how the portfolio is organized.

</details>

<a id="games"></a>

## Games to play

Three games for the browser and Android, with shared Java rules across both editions of each game. Start a game or follow the project README from rules through testing and release.

| Game and main README | What you can do | Play online |
| --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) | Play Romanian Whist or Oh Hell against local opponents. | [Play Whist](https://crististefanita.github.io/whist/) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) | Play eight Rentz subgames, each with its own rules and scoring. | [Play Rentz](https://crististefanita.github.io/rentz/) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) | Play against AI, solve puzzles, study openings, and analyze with Stockfish Lite. | [Play Chess Lab](https://crististefanita.github.io/chess/) |

**Shared technologies.** Java implements the rules, Gradle builds the Android apps, and TeaVM brings the engine to the browser. Chess Web also runs Stockfish Lite through WebAssembly. [TeaVM documentation](https://teavm.org/).

<a id="automatizare"></a>

## ATF Shop in four languages

Each language has its own runner and browser integration. The testing model is shared. The scenario defines the expected result, configuration selects Playwright or Selenium, and Extent presents the evidence from the run.

| Variant and main README | Language · runner · build or packaging |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java · JUnit · Maven |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | C# · NUnit · .NET |
| ATF Python (`atf_py`) | Python · pytest · uv |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript · Node.js (`node:test`) · npm |

ATF Python belongs to the same family. Its public GitHub README is still pending.

<a id="verificare"></a>

### From Shop scenario to evidence

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Probe["Observations"]
    Verdict["Verdict"]
    HTML["Extent"]
    Probe -->|support| Verdict
    Probe -->|feed| HTML
```

<details>
<summary><strong>Legend — verdict and report</strong></summary>

- In J8, C#, Python, and TypeScript, Playwright or Selenium supplies the observations. The scenario checks expectations and the runner records the verdict.
- The report retains the comparisons and evidence. J8 calls the Java library directly. The other variants use a local bridge.

</details>

[Playwright](https://playwright.dev/) · [Selenium](https://www.selenium.dev/documentation/)

<a id="platforma-atf"></a>
<a id="reutilizare"></a>

## ATF platform and reference integrations

Follow reuse from library to application. J0 publishes shared libraries including ATF Reporting. J1 and J2 apply them in different domains, and ATF AI provides a modular framework for API and browser tests.

| Project and main README | Role | Key technologies |
| --- | --- | --- |
| [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) | Libraries for execution, validation, reporting, and governance. | Java · Maven · JUnit · ExtentReports |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | API and browser tests for Practice Shop and Automation Exercise. | Java · Maven · JUnit · Playwright |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate checks with simulated transport and live services. | Java · JUnit · Kafka · JDBC |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Modular framework for REST API and browser tests. | Java · TestNG · REST Assured · Playwright · Selenium |

<a id="ai-si-verificare"></a>

## AI in development and verification

We use AI to analyze changes and propose code, tests, and documentation. Verification uses assertions and evidence from the project that owns the behavior. In the games, AI opponents and Stockfish analysis serve different roles from the tools used in development.

| What to verify | Where to start |
| --- | --- |
| Game rules, components, and Android or Web checks | [Whist strategy](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) · [Chess strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| Browser adapters, Shop comparisons, and reports | [ATF C# strategy](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [ATF TypeScript strategy](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |
| Shared rules and project controls | [J0 governance map](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) · [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md) · [Rentz governance](https://github.com/crististefanita/rentz/blob/main/docs/governance/README.md) |

<a id="rag-langgraph"></a>

### What LangGraph orchestrates

- **ATF TS → native verdict.** The workflow cites excerpts from a Git commit and reads the verdict from the project's checks.
- **Chess Lab → advisory status.** The pilot checks resumption, suite selection, and evidence. `ReleaseGate` decides release qualification.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    TS["ATF TS"]
    Nativ["Native verdict"]
    Chess["Chess Lab"]
    Stare["Pilot status"]
    TS -->|reads| Nativ
    Chess -->|reports| Stare
```

<details>
<summary><strong>Legend — who decides</strong></summary>

- Each arrow names the result a workflow exposes. In ATF TS, project checks calculate the verdict and citations let readers trace it.
- In Chess, the pilot status shows whether the selection matches the evidence. The native `ReleaseGate` owns qualification.

</details>

<details>
<summary><strong>LangGraph references</strong></summary>

- [ATF TS RAG contract](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [ATF TS LangGraph workflow](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)
- [Chess Lab pilot](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Chess Lab release process](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
- [LangGraph documentation](https://docs.langchain.com/oss/javascript/langgraph/overview)

</details>

<a id="lectii"></a>

## Lessons learned

### Choosing the verification level

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Schimbare["Change"]
    Componente["Components"]
    Platforma["Platform"]
    Schimbare -->|tests| Componente
    Schimbare -->|checks| Platforma
```

<details>
<summary><strong>Legend — choosing a check</strong></summary>

- Components check rules and state with controlled inputs. Platform checks observe rendering, interaction, and resumption in the target environment.
- When a change affects both responsibilities, we verify both paths. The evidence records the result and the source revision used for the run.

</details>

| Lesson | How to apply it |
| --- | --- |
| **Test at the level that can observe the defect.** | Test rules with controlled states. Use Android or Web checks for platform behavior such as rendering, touch interaction, and resumption. [Chess strategy](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| **Keep expectations independent of observations.** | The scenario defines the criterion before the run. The adapter supplies the observation, the test decides the outcome, and Extent publishes the evidence for audit. [J8 reporting contract](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md) |
| **Test what should be rejected.** | Keep a negative case and a valid control. Review changes against the Git baseline when modifying a test that protects an existing rule. [J8 governance](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md) · [Chess register](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| **Bind evidence to the published version.** | Keep the verified source, test selection, and original reports together in the release record. [Chess release and RAG](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) |
| **Measure AI improvements separately.** | Use unseen positions to test transfer and paired games to estimate Elo. Record the match settings, uncertainty, and unfinished games. [Hard A/B protocol](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md) |

**Public inventory checked on December 6, 2026.** Ten projects with public READMEs, plus this atlas. [All public repositories](https://github.com/crististefanita?tab=repositories).
