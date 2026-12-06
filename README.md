# Atlas — ecosistem de Quality Engineering

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Framework-uri ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi între limbaje](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Dovezi](#indicators)

<a id="model-executabil"></a>

## Modelul reutilizabil

Codul și testele formează memoria executabilă a aplicației. Modulele publicate sunt intrări fixe. Proprietarul califică versiunea nouă, iar consumatorul verifică proveniența.

- Regula fixează așteptarea.
- Testele păstrează așteptarea.
- RAG propune ce să verifici.
- Proiectul decide pe dovezi.

<details>
<summary>Schema memoriei executabile</summary>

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

- Testele fac regula executabilă.
- Producătorii califică modulele.
- Consumatorii fixează versiunile.
- LangGraph ordonează pașii pilot.
- [Publicarea bibliotecilor J0](https://github.com/crististefanita/atf_j0/blob/main/lib/README.Governance.md#publication-evidence).
- [Verificarea binarului în J8](https://github.com/crististefanita/atf_j8/blob/main/atf-governance/src/test/java/com/atf/governance/ProjectGovernanceTest.java#L90-L110).

</details>

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta modulelor

- J8 fixează contractul Shop.
- Playwright sau Selenium îl rulează.
- Porturile își rulează scenariile.
- Runnerul emite verdictul.
- J0 oferă reguli și raportare.

<details>
<summary>Schema dependențelor</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Referința J8, runnerele native și bibliotecile comune de verificare
    Ports["C# · TS · ATF-PY"]
    Bridge["Punți Java"]
    J8["J8 · Java · JUnit"]
    subgraph J0["ATF J0"]
        Governance["Governance Kit"]
        Reporting["ATF Reporting"]
    end
    Ports -.->|urmează| J8
    Ports -->|apelează| Bridge
    J8 -->|consumă| J0
    Bridge -->|încarcă| J0
```

<details>
<summary>Legendă — runnere, dependențe și guvernanță</summary>

- Linia punctată arată referința.
- Linia plină arată o dependență.
- J8 folosește direct J0.
- Porturile folosesc punți Java.
- [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TS · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · ATF-PY · [pytest](https://docs.pytest.org/en/stable/).
- [Punte C#](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [Punte TS](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml).
- [Proveniență J8](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [Guvernanță J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md).
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

</details>

</details>

| Framework | Rol în ecosistem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Referința Java pentru Practice Shop. JUnit rulează același contract UI cu Playwright și Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Verificare UI și API cu contracte, adaptoare și dovezi separate. [Arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Contracte proprii aplicațiilor Shop și AutoEx pentru fluxuri API și UI. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Teste Eventuate pe transport simulat și observator separat pentru Kafka real. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) deține mecanismele reutilizabile. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) verifică regulile declarate pentru cod, dependențe și documentație. [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publică în Extent rezultatele native și dovezile lor.

Fiecare consumator deține politica locală, selecția testelor și criteriile de acceptanță.

O verificare eșuată indică regula și observația. Proiectul responsabil corectează sursa și rulează din nou testul. [Reutilizare și proprietarii regulilor](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) · [Guvernanța documentației](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG și calificarea livrării

Whist, Rentz și Chess folosesc RAG pentru a orienta selecția probelor după schimbări în Git. Fiecare joc își verifică dovezile de release.

<details>
<summary>Schema comună de release</summary>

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
- Manifestul identifică APK-ul.
- Poarta califică livrarea.

</details>

</details>

<details>
<summary>Pilotul LangGraph din Chess</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Etapele pilotului consultativ Chess
    Resume["verifyResume"]
    Selection["compareSelection"]
    Receipts["reconcileReceipts"]
    Resume -->|apoi| Selection
    Selection -->|apoi| Receipts
```

<details>
<summary>Legendă — etape consultative</summary>

- Verifică reluarea revizuirii.
- Compară selecția de teste.
- Reconciliază recepțiile.
- Pilotul oferă un aviz.

</details>

</details>

[Release Whist](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Release Rentz](https://github.com/crististefanita/rentz/blob/main/docs/rentz/delivery/ATF_Release.md#android-qualification-sequence) · [Release Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Pilot Chess](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs#L66-L76) · [Revizuire TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md)

ATF TS leagă citările de dovezi într-un checkpoint. La reluare le validează din nou.

### Nivelurile de testare

- **Unitare** · reguli izolate.
- **Componente** · contracte.
- **Integrare** · legături între module.
- **E2E** · flux real pe platformă.

### Dovezile de release

- **Recepții** · rezultate native.
- **Extent** · pași și capturi.
- **Manifest** · commit și APK.
- **SHA-256** · integritatea APK-ului.

<a id="automatizare"></a>

## Același contract Shop, patru limbaje

Aceleași așteptări se verifică în Java, C#, TypeScript și Python. Fiecare runner emite verdictul nativ. [Shop în J8](https://github.com/crististefanita/atf_j8/blob/main/docs/PracticeShop.md) · [Portul TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/PracticeShop.md).

| Ediție | Verificare nativă |
| --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit, Playwright și Selenium. Referința raportează direct prin ATF Reporting. |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit păstrează verdictul, iar puntea publică dovezile. [Contract de raportare](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF-PY · Python (local) | pytest · Playwright/Selenium · punți Java. |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` rulează scenariile. Revizuirea RAG își leagă afirmațiile de dovezile native. [Strategie de testare](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |

<a id="games"></a>

## Laboratoare de arhitectură

Fiecare laborator aplică modelul la reguli, cod, teste și o livrare reală.

| Laborator | De la reguli la dovezi |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) · [Joacă](https://crististefanita.github.io/whist/) | Levate și o masă reutilizabilă. [Reguli](https://github.com/crististefanita/whist/blob/main_RO/docs/game/README.md) · [Cod](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/game-core/README.md) · [Teste](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) · [Rulare RAG](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_ReleaseQualification.md#ciclul-candidatului) · [Dovezi](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) · [Joacă](https://crististefanita.github.io/rentz/) | Opt subjocuri folosesc masa comună și au punctaj propriu. [Reguli](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/game/ATF_Rules.md) · [Cod](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/game-core/README.md) · [Teste](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) · [Rulare RAG](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/delivery/ATF_Release.md#ordinea-calificării-android-curente) · [Dovezi](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) · [Joacă](https://crististefanita.github.io/chess/) | Același motor de șah rulează pe Android și Web. [Reguli](https://github.com/crististefanita/chess/blob/main_RO/docs/board/README.md#reguli-și-probleme) · [Cod](https://github.com/crististefanita/chess/blob/main_RO/chess-core/README.md) · [Teste](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) · [Rulare RAG](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) · [Dovezi](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

[Proveniența mesei partajate în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/provenance.json).

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

## Dovezi și limite

- [Cohorta J8 pe două motoare](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md).
- [Benchmarkul guvernanței J0](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json).
- [Calificarea release-ului Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md).
