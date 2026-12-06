# Atlas — ecosistem de Quality Engineering

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Framework-uri ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi între limbaje](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Lecții](#lectii)

<a id="model-executabil"></a>

## Modelul reutilizabil

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Model reutilizabil de la reguli de domeniu la dovezi
    Domain["Reguli de domeniu"]
    Memory["Cod + teste"]
    Packages["Module versionate"]
    Review["RAG · LangGraph"]
    Checks["Guvernanță + probe"]
    Domain -->|modelează| Memory
    Memory -->|alimentează| Review
    Memory -->|produce dovezi| Checks
    Packages -->|oferă reguli| Checks
    Review -.->|propune| Checks
```

<details>
<summary>Legendă — responsabilitate și dovezi</summary>

- [Cod și teste = memorie executabilă](#test-levels).
- Regula fixează așteptarea.
- Pachetele publicate sunt fixe.
- Proprietarul califică versiunea.
- Consumatorul verifică proveniența.
- RAG propune ce să verifici.
- Proiectul decide pe dovezi.
- LangGraph ordonează pașii pilotului.
- [Publicare și verificare](#publication-references).

</details>

<a id="publication-references"></a>

<details>
<summary>Referințe — publicare și verificare</summary>

- [Publicarea bibliotecilor J0](https://github.com/crististefanita/atf_j0/blob/main/lib/README.Governance.md#publication-evidence).
- [Verificarea binarului în J8](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/test/java/com/atf/governance/ProjectGovernanceTest.java#L90-L110).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta modulelor

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cadrele Java, porturile Shop și dependențele J0
    subgraph Java["Framework-uri Java"]
        J8["ATF J8"]
        Peers["ATF AI · J1 · J2"]
    end
    Ports["C# · TS · ATF-PY"]
    J0["ATF J0"]
    Java -->|consumă| J0
    Ports -->|prin punți| J0
    Ports -.->|reper Shop| J8
```

<details>
<summary>Legendă — cadre Java și porturi Shop</summary>

- [J8, J1 și ATF AI sunt cadre Java](#java-examples).
- J2 acoperă mesageria și datele.
- [J8 este reperul porturilor Shop](#automatizare).
- Suitele JVM folosesc direct J0.
- Porturile folosesc punți Java.
- UI cu Playwright sau Selenium.
- [Runnere și surse de bibliotecă](#runtime-references).

</details>

<a id="runtime-references"></a>

<details>
<summary>Referințe — runnere și biblioteci</summary>

- [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TS · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · [ATF-PY · pytest](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii).
- [Punte C#](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [Punte TS](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml).
- [Proveniență J8](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [Guvernanță J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md).
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

</details>

<a id="java-examples"></a>

<details>
<summary>Exemple Java</summary>

| Framework Java | Rol în ecosistem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Referința Java pentru Practice Shop. JUnit rulează același contract UI cu Playwright și Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Verificare UI și API cu contracte, adaptoare și dovezi separate. [Arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Contracte proprii aplicațiilor Shop și AutoEx pentru fluxuri API și UI. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Teste Eventuate pe transport simulat și observator separat pentru Kafka real. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) califică și publică bibliotecile versionate. Fiecare consumator verifică versiunea folosită și aplică politica proprie.

| Bibliotecă | Mecanism comun | Decizie locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi neutre | Adaptoare și configurație |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări executabile și diagnostice | Reguli active și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi native în Extent | Aserțiuni și verdictul execuției |

J8 verifică JAR-ul și POM-ul, apoi rulează profilul propriu prin JUnit. Diagnosticul indică regula și locul abaterii. [Verificarea în J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md#verifiable-contract) · [Proprietarii regulilor](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG și calificarea livrării

### Schema comună de release

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Calificarea livrării pe baza dovezilor
    Plan["Plan RAG"]
    Tests["Probe native"]
    Artifact["APK + manifest"]
    Gate["Poarta de release"]
    Plan -.->|orientează| Tests
    Tests -->|emit dovezi| Gate
    Artifact -->|se verifică| Gate
```

<details>
<summary>Legendă — selecție și dovezi</summary>

- RAG orientează selecția.
- Probele native emit recepții.
- [Manifestul identifică APK-ul](#release-evidence).
- Poarta califică livrarea.
- [Release Whist](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Release Rentz](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence).
- [Release Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Revizuire TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md).
- [Probe pe patru niveluri](#test-levels).

</details>

### Revizuire reluabilă cu LangGraph

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":28,"width":112,"messageMargin":22,"mirrorActors":false}}}%%
sequenceDiagram
    accTitle: Revizuire reluabilă cu verificare nativă
    participant G as LangGraph
    participant C as Checkpoint
    participant N as Control nativ
    G->>C: Fixează sursa, planul și dovezile
    G->>C: Reia revizuirea
    C-->>G: Starea fixată
    alt Contextul concordă
        G->>N: Cere verificarea nativă
        N-->>G: Verdict și dovezi
    else Contextul s-a schimbat
        G->>G: Reface planul
    end
```

<details>
<summary>Legendă — reluare și verdict nativ</summary>

- Checkpointul leagă intrările.
- La reluare se verifică intrările.
- Intrările noi cer alt plan.
- Controlul nativ emite verdictul.
- [Reluarea cu dovezi în ATF TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md#langgraph-review).
- [Reluarea etapelor Whist](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#orchestration-and-the-langgraph-adoption-gate).
- [Exemple de dovezi de release](#release-evidence).

</details>

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Nivelurile de testare</summary>

| Nivel | Exemplu din laborator |
| --- | --- |
| Unitar | [Whist · calculează punctajul](https://github.com/crististefanita/whist/blob/main/whist-lab-app/game-core/src/test/java/ro/whistlab/core/scoring/RomanianScoringUnitTest.java#L10-L28) |
| Componente | [Rentz · respinge salvarea veche](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/app/src/test/java/ro/rentzlab/app/lifecycle/SessionRepositoryTest.java#L14-L25) |
| Integrare | [Chess · paritate JVM și worker Web](https://github.com/crististefanita/chess/blob/main/atf-tests/src/test/java/ro/atf/chess/ChessWebParityPublication.java#L34-L70) |
| E2E | [Whist · reia partida pe Android](https://github.com/crististefanita/whist/blob/main/atf-test-android/src/test/java/atf/android/e2e/gameplay/WhistLabGameplayE2eTest.java#L36-L40) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Dovezile de release</summary>

| Artefact | Dovadă din laborator |
| --- | --- |
| Recepție | [Whist · verdict nativ Android](https://github.com/crististefanita/whist/blob/main/release/0.26.0/reports/e2e/signed-release-smoke/execution.json) |
| Extent | [Chess · pași și capturi](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/android-game-review.html) |
| Manifest | [Rentz · commit și APK](https://github.com/crististefanita/rentz/blob/main/release/0.34.0/release-validation.json) |
| SHA-256 | [Chess · hash după descărcare](https://github.com/crististefanita/chess/blob/main/release/0.18.1/reports/browser-download.json) |

</details>

<a id="automatizare"></a>

## Același contract Shop, patru limbaje

J8 definește scenariile Practice Shop. Fiecare port implementează contractul și emite verdictul prin propriul runner. [Contractul scenariilor](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md).

| Ediție | Runner | Verificare |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Testing.md) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | `node:test` | [Strategie](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) |
| [Python · ATF-PY](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest | [Strategie](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |

<details>
<summary>Tehnologii și raportare</summary>

Toate cele patru ediții verifică UI-ul cu Playwright și Selenium. Java folosește direct ATF Reporting. Porturile publică printr-o punte JVM.

- [Java · Maven](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md#technology-stack).
- [C# · .NET](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#technology-stack).
- [TypeScript · Node.js](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md#technology-stack).
- [Python · uv](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii).

</details>

<a id="games"></a>

## Laboratoare de arhitectură

Laboratoarele arată unde reutilizăm un modul, unde păstrăm reguli locale și cum verificăm fiecare graniță.

| Laborator | Ce verifică | README | Joacă |
| --- | --- | --- | --- |
| Whist | Contract de masă reutilizabilă | [README](https://github.com/crististefanita/whist/blob/main_RO/README.md) | [Web](https://crististefanita.github.io/whist/) |
| Rentz | Masă comună, punctaj separat | [README](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Web](https://crististefanita.github.io/rentz/) |
| Chess | Paritatea motorului pe JVM, Android și Web | [README](https://github.com/crististefanita/chess/blob/main_RO/README.md) | [Web](https://crististefanita.github.io/chess/) |

<details>
<summary>Verificarea și livrarea laboratoarelor</summary>

| Laborator | Strategie | RAG | Dovezi |
| --- | --- | --- | --- |
| Whist | [Strategie](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [RAG](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_ReleaseQualification.md#ciclul-candidatului) | [Dovezi](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| Rentz | [Strategie](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [RAG](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/delivery/ATF_Release.md#ordinea-calificării-android-curente) | [Dovezi](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| Chess | [Strategie](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [RAG](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) | [Dovezi](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

[Proveniența mesei partajate în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/provenance.json).

</details>

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

## Lecții de proiectare

**Păstrează contractul între adaptoare.** J8 rulează aceleași scenarii cu Playwright și Selenium și înregistrează separat fiecare execuție. [Cohorta J8](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md).

**Verifică regula cât mai aproape de cod.** Whist verifică punctajul în motor și folosește Android pentru proba de reluare a partidei. [Nivelurile de testare](#test-levels).

**Leagă dovezile de execuție.** La reluare, Whist reverifică identitatea sursei și a dovezilor. Reexecută etapele ale căror dovezi au devenit invalide. [Reluarea în Whist](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery).
