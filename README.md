# Atlas — ecosistem de Quality Engineering

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Framework-uri ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi între limbaje](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [AI și revizuire](#lectii)

<a id="model-executabil"></a>

## Modelul reutilizabil

Urmărește traseul unei reguli de la implementare la dovezile folosite pentru verificare.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Model reutilizabil de la reguli de domeniu la dovezi
    accDescr: Regulile modelează codul și testele. Testele produc dovezi, bibliotecile furnizează verificări de guvernanță, iar AI propune ce să fie revizuit.
    Domain["Reguli de domeniu"]
    Memory["Cod + teste"]
    Packages["Module versionate"]
    Review["RAG · LangGraph"]
    Checks["Verificări"]
    Domain -->|modelează| Memory
    Memory -->|alimentează| Review
    Memory -->|produce dovezi| Checks
    Packages -->|oferă reguli| Checks
    Review -.->|propune| Checks
```

<details>
<summary>Legendă — responsabilitate și dovezi</summary>

- [Codul și testele](#test-levels) fac regula executabilă.
- Regula stabilește rezultatul testului.
- Producătorul califică pachetul.
- Consumatorul verifică [pachetul încărcat](#publication-references).
- RAG și LangGraph oferă recomandări.
- Verificările proiectului stabilesc rezultatul.

</details>

<a id="publication-references"></a>

<details>
<summary>Referințe — publicare și verificare</summary>

- [Publicarea bibliotecilor J0](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- [Verificarea binarului în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta modulelor

Săgețile continue arată dependențele față de J0. Săgeata întreruptă arată referința pentru Shop.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cadrele Java, porturile Shop și dependențele J0
    accDescr: Suitele Java folosesc direct bibliotecile J0. Porturile Shop folosesc o punte Java pentru raportare și urmează contractul de scenarii J8.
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
- [Punte C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/README.md#technology-stack) · [Punte TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-reporting/README.md#limita-operațională).
- [Proveniență J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md) · [Guvernanță J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală).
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
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Teste Eventuate pe transport simulat și observator separat pentru Kafka real. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#limite-curente-ale-scaffold-ului) |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

| Bibliotecă | Mecanism comun | Decizie locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi neutre | Adaptoare și configurație |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări executabile și diagnostice | Reguli active și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi native în Extent | Aserțiuni și verdictul execuției |

<details>
<summary>Legendă — publicare și verificare locală</summary>

- [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) califică și publică bibliotecile versionate. Fiecare consumator verifică versiunea folosită și aplică politica proprie.
- J8 verifică biblioteca primită și rulează profilul propriu prin JUnit. Diagnosticul arată regula, locul și cauza. O rădăcină greșită, un inventar obligatoriu gol sau regulile nerulate blochează acceptarea. [Verificarea în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) · [Proprietarii regulilor](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG și calificarea livrării

### Schema comună de release

Poarta de release citește recepțiile native și verifică identitatea candidatului pe care îl susțin.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Calificarea livrării pe baza dovezilor
    accDescr: RAG orientează selecția testelor. Recepțiile native și manifestul APK-ului furnizează intrările pentru poarta proiectului.
    Plan["Plan RAG"]
    Tests["Probe native"]
    Artifact["APK + manifest"]
    Gate["Poarta de release"]
    Plan -.->|orientează| Tests
    Tests -->|dau rezultate| Gate
    Artifact -->|identifică| Gate
```

<details>
<summary>Legendă — selecție și dovezi</summary>

- RAG propune ce să verifici.
- Proiectul își aplică politica de selecție.
- Poarta confruntă recepțiile cu buildul.
- [Dovezile de release](#release-evidence) identifică buildul.
- [Release Whist](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Release Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare).
- [Release Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Revizuire TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională).
- [Probe pe patru niveluri](#test-levels).

</details>

### Revizuire reluabilă cu LangGraph

ATF TypeScript ilustrează o revizuire în mod citire care pornește dintr-un checkpoint existent și returnează rezultatul verificatorului nativ.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":28,"width":112,"messageMargin":14,"mirrorActors":false,"height":32,"boxMargin":4,"boxTextMargin":2,"diagramMarginY":3,"noteMargin":5}}}%%
sequenceDiagram
    accTitle: Reluarea unei revizuiri ATF TypeScript
    accDescr: Graful citește checkpointul și confruntă sursa și dovezile. Intrările care coincid permit verificarea nativă. O schimbare oprește reluarea.
    participant G as LangGraph
    participant C as Checkpoint
    participant N as Verificator
    G->>C: Citește contextul
    C-->>G: Sursă și dovezi
    alt Intrări identice
        G->>N: Verifică dovezile
        N-->>G: Verdict nativ
    else Intrări schimbate
        Note over G: Oprește reluarea
    end
```

<details>
<summary>Legendă — reluare și verdict nativ</summary>

- [ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) revalidează revizia, citările și dovezile.
- Verificatorul nativ emite verdictul.
- [Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) reia etapele pe baza recepțiilor admise.
- [Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) confruntă planul JVM cu dovezile.
- ReleaseGate califică și publică.

</details>

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Nivelurile de testare</summary>

| Nivel | Exemplu din laborator |
| --- | --- |
| Unitar | [Whist · calculează punctajul](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/game-core/src/test/README.md#colecții-și-oracole) |
| Componente | [Rentz · verifică reluarea sesiunii](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/app/README.md#verificare) |
| Integrare | [Chess · paritate JVM și worker Web](https://github.com/crististefanita/chess/blob/main_RO/web/README.md#build-și-verificare) |
| E2E | [Whist · reia partida pe Android](https://github.com/crististefanita/whist/blob/main_RO/scripts/README.md#alegerea-intrării) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Dovezile de release</summary>

| Artefact | Dovadă din laborator |
| --- | --- |
| Recepție | [Whist · verdict nativ Android](https://github.com/crististefanita/whist/blob/main_RO/release/0.26.0/reports/e2e/README.md#fluxuri) |
| Extent | [Chess · pași și capturi](https://github.com/crististefanita/chess/blob/main_RO/release/0.18.1/reports/README.md#acceptare) |
| Manifest | [Rentz · commit și APK](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) |

</details>

<a id="automatizare"></a>

## Același contract Shop, patru limbaje

J8 definește scenariile Practice Shop. Fiecare port implementează contractul și emite verdictul prin propriul runner. [Contractul scenariilor](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/README.md).

| Ediție | Runner | Verificare |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#rulare-și-înțelegere) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) |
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
| Whist | Contract de masă reutilizabilă | [README](https://github.com/crististefanita/whist/blob/main_RO/README.md) | [Acces Web](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) |
| Rentz | Masă comună, punctaj separat | [README](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Acces Web](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) |
| Chess | Paritatea motorului pe JVM, Android și Web | [README](https://github.com/crististefanita/chess/blob/main_RO/README.md) | [Acces Web](https://github.com/crististefanita/chess/blob/main_RO/README.md#play) |

<details>
<summary>Verificarea și livrarea laboratoarelor</summary>

| Laborator | Strategie | RAG | Dovezi |
| --- | --- | --- | --- |
| Whist | [Strategie](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [RAG](https://github.com/crististefanita/whist/blob/main_RO/release-tools/scripts/README.md#ordinea-calificării) | [Dovezi](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| Rentz | [Strategie](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) | [RAG](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare) | [Dovezi](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| Chess | [Strategie](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [RAG](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) | [Dovezi](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

[Proveniența mesei partajate în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități).

</details>

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

<a id="lecții-de-proiectare"></a>

## Infrastructura pentru verificare cu AI

Regulile, codul și testele versionate, împreună cu dovezile rulărilor, îi dau AI-ului context verificabil. Așa poate clarifica cerințe, propune implementări și regresii, apoi explica unde s-a rupt contractul.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Context cu surse, revizuire umană și regresie nativă
    Context["Contracte + teste"]
    Assist["AI · LangGraph"]
    Human["Revizuire HITL"]
    Suite["Suite native"]
    Evidence["Dovezi de audit"]
    Context -->|oferă context| Assist
    Assist -.->|propune| Human
    Human -->|aprobă| Suite
    Suite -->|consemnează| Evidence
```

<details>
<summary>Legendă — responsabilitate și dovezi</summary>

- AI-ul propune schimbări și cazuri.
- Revizorul aprobă așteptările.
- Aserțiunile native dau verdictul.
- Extent arată rezultatul observat.

</details>

RAG găsește sursele relevante. LangGraph păstrează starea revizuirii. Prin revizuire umană (HITL), echipa clarifică ambiguitățile, aprobă rezultatul așteptat și actualizează regulile și testele după ce verifică dovezile.

**Pornim de la intenția jucătorului.** După restart, jocul redeschide mâna salvată. Un test de componentă verifică starea restaurată, iar o probă Android verifică restartul real. Raportul arată mâna așteptată și ce a apărut. [Alegerea nivelului](docs/testing/README.md#model-comun-de-testare).
