# Atlas — ecosistem de Quality Engineering

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Harta proiectelor ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi între limbaje](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Schimbări ATF](#lectii) · [Filozofie](#philosophy)

<a id="model-executabil"></a>

## Modelul reutilizabil

Urmărește traseul unei reguli de la implementare la dovezile folosite pentru verificare.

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

- Regulile de domeniu devin verificabile prin [cod și teste](#test-levels).
- [J0 califică modulele comune](#publication-references).
- Consumatorii verifică modulele pe care le încarcă.
- [RAG orientează revizuirea](#rag-langgraph). Proiectul decide pe dovezi native.

</details>

<a id="publication-references"></a>

<details>
<summary>Referințe — publicare și verificare</summary>

- [Publicarea bibliotecilor J0](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- [Verificarea binarului în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta proiectelor ATF

<a id="harta-modulelor"></a>

Săgețile continue arată dependențele față de atf_j0. Săgeata întreruptă arată referința pentru Shop.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":12,"rankSpacing":8,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cadrele ATF, porturile Shop și bibliotecile comune
    accDescr: atf_j0 publică bibliotecile comune. Cadrele Java consumă direct pachete atf_j0. Porturile Shop urmează contractul de scenarii atf_j8 și folosesc o punte JVM pentru raportare.
    subgraph Java["Cadre Java"]
        J8["atf_j8"]
        AI["ATF_AI"]
        Peers["atf_j1 · atf_j2"]
    end
    subgraph Ports["Porturi Shop"]
        DotnetTs["atf_CS · atf_ts"]
        Python["atf_py"]
    end
    J0["atf_j0"]
    Java -->|folosesc| J0
    Ports -->|prin JVM| J0
    Ports -.->|reper Shop| J8
```

<details>
<summary>Legendă — biblioteci, cadre Java și porturi Shop</summary>

- [atf_j0](#platforma-atf) publică bibliotecile comune.
- [Cadrele Java](#java-examples) sunt atf_j8, ATF_AI, atf_j1 și atf_j2; folosesc direct pachete atf_j0.
- atf_j8 definește [contractul scenariilor Shop](#automatizare).
- [Porturile Shop](#runtime-references) sunt atf_CS, atf_ts și atf_py; rulează nativ și raportează prin puntea JVM.

</details>

<a id="java-examples"></a>

<details>
<summary>Cadre Java</summary>

| Proiect | Rol în ecosistem |
| --- | --- |
| [atf_j8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | Referința Java pentru Practice Shop cu JUnit, Playwright și Selenium. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md) | Verificări UI și API cu contracte, adaptoare și dovezi separate. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Fluxuri API și UI definite de suitele Shop și AutoEx. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate pe transport simulat, cu observator separat pentru Kafka real. |

</details>

<a id="runtime-references"></a>

<details>
<summary>Porturi Shop și biblioteci comune</summary>

| Proiect | Rol în ecosistem |
| --- | --- |
| [atf_CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | Port .NET pentru Shop. NUnit emite verdictul, iar puntea JVM publică Extent. |
| [atf_ts](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | Port TypeScript pentru Shop, cu verdict Node și revizuire reluabilă prin LangGraph. |
| [atf_py](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | Port Python pentru Shop, cu verdict pytest pentru Playwright și Selenium. |
| [atf_j0](https://github.com/crististefanita/atf_j0/blob/main_RO/README.md) | Deține și publică bibliotecile Java pentru contracte, guvernanță și raportare. |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

| Bibliotecă | Mecanism comun | Politică locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi | Adaptoare și setări |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări | Reguli și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi în Extent | Aserțiuni și verdict |

<details>
<summary>Legendă — publicare și verificare locală</summary>

- [J0](https://github.com/crististefanita/atf_j0/blob/main_RO/README.md) califică și publică bibliotecile versionate.
- [J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) verifică pachetul și aplică politica locală.
- Diagnosticul indică regula, locul și cauza.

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

- RAG propune verificări pentru fiecare schimbare.
- [Suitele native](#test-levels) emit recepții.
- [Manifestul](#release-evidence) identifică revizia sursei și APK-ul.
- Poarta de release verifică recepțiile candidatului.

</details>

<a id="revizuire-reluabilă-cu-langgraph"></a>

### De la sursă la dovadă verificabilă

Leagă fiecare constatare de revizia sursei, de rezultatul așteptat și de dovada disponibilă. Precizează dacă observația vine din analiza sursei sau dintr-o rulare nativă.

| Context | Dovezi de păstrat |
| --- | --- |
| [Analiza sursei · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes) | Sursa citată pentru comportamentul descris și identitatea testului executat, dacă există. |
| [Adoptarea bibliotecii · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md#guvernanță-comună) | Proveniența bibliotecii încărcate și rezultatele verificărilor native ale consumatorului. |
| [Reluare · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) | Sursa și inventarul dovezilor, reverificate înainte și după proba nativă. Un checkpoint LangGraph păstrează contextul revizuirii. |
| Release-uri de jocuri | Artefactul candidat și recepțiile originale, legate de execuția de calificare. [Audit Whist](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) · [Calificare Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#calificare-și-publicare). |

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

J8 definește scenariile Practice Shop. Fiecare ediție verifică același contract UI cu Playwright și Selenium și înregistrează verdictul runnerului. [Contractul scenariilor](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/README.md).

| Ediție | Tehnologii | Teste și raportare |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md)<br>ATF Reporting direct |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#rulare-și-înțelegere) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [Python · ATF-PY](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii) | [Strategie](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |

<a id="games"></a>

## Laboratoare de arhitectură

Laboratoarele arată unde reutilizăm un modul, unde păstrăm reguli locale și cum verificăm fiecare graniță.

| Laborator | Graniță | Joacă | Teste | RAG | Dovezi |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract masă comună | [Web](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/whist/blob/main_RO/release-tools/scripts/README.md#ordinea-calificării) | [Audit](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități), punctaj separat | [Web](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) | [Ghid](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare) | [Audit](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Web](https://github.com/crististefanita/chess/blob/main_RO/README.md#play) | [Strategie](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) | [Audit](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

<a id="lecții-de-proiectare"></a>

<a id="infrastructura-pentru-verificare-cu-ai"></a>

## De la idee la o schimbare ATF verificată

Stabilește cum dovedești schimbarea înainte să modifici codul.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: De la criteriul de acceptanță la o decizie pe dovezi
    accDescr: Echipa stabilește un criteriu observabil. Planul consemnează revizia și sursele. Testele native produc dovezi. Echipa le verifică față de criteriu și decide dacă acceptă schimbarea.
    Criterion["Criteriu"] -->|ghidează| Plan["Plan cu surse"]
    Plan -->|cere| Proof["Dovezi native"]
    Proof -->|susține| Decision["Decizie"]
```

<details>
<summary>Legendă — responsabilitatea verificării</summary>

- RAG găsește sursele relevante.
- LangGraph poate păstra revizia, planul și dovezile.
- Echipa stabilește criteriul și decide acceptarea.

</details>

1. **Criteriu.** Consemnează în feedback diferența observată, responsabilul și un criteriu de acceptanță observabil.
2. **Plan cu surse.** Fixează revizia și citează codul, aserțiunile și README-ul. Clarifică diferențele cu proprietarul înainte de implementare.
3. **Dovezi native.** Reproduce problema, actualizează local codul, testele și README-ul unde este cazul, apoi rulează regresia afectată și cazul negativ relevant. Păstrează verdictul nativ și raportul Extent.
4. **Decizie.** Rulează guvernanța locală și confruntă dovezile cu criteriul. Consemnează revizia acceptată și închide feedback-ul.

Consultăm proiectele adiacente în regim de citire și consemnăm versiunea sau revizia folosită. Propunerile pentru un mecanism comun merg la proprietar, iar consumatorul preia versiunea calificată. [Regulile comune J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#mecanisme-și-politică-locală) · [Corespondența schimbare–dovadă în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#potrivește-schimbarea-cu-dovada-sa) · [Mentenanță și feedback în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#maintenance-and-feedback).

<a id="philosophy"></a>

## Filozofie de inginerie

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: AI propune, ATF verifică, HITL decide
    accDescr: AI formulează recomandări pe baza surselor citate. ATF consemnează verificările native față de criteriul convenit. În revizuirea umană, echipa confruntă propunerile cu dovezile și decide acceptarea.
    AI["AI propune"] -.->|recomandare| HITL["HITL decide"]
    ATF["ATF verifică"] -->|dovezi native| HITL
```

<details>
<summary>Legendă — propunere, dovezi și decizie</summary>

- AI formulează propuneri pe baza surselor citate.
- ATF verifică comportamentul și regulile de admitere.
- HITL (human-in-the-loop) examinează probele și decide acceptarea.

</details>

<details>
<summary>Principii și exemple</summary>

<a id="contract-și-verificare"></a>

### Stabilește criteriul înainte de probă

Definește rezultatul așteptat și observația care l-ar infirma înainte de rulare. Scenariul stabilește așteptarea, adaptorul consemnează observația, iar runnerul înregistrează verdictul. Păstrează defectele confirmate ca regresii reproductibile. [Ciclul unei verificări în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#how-a-check-runs) · [Scenariu și verdict în J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict).

<a id="guvernanță-și-reutilizare"></a>

### Testează regulile de acceptare

Califică mecanismele comune cu cazuri admise, respinse și corectate. Consumatorul verifică pachetul încărcat și aplică politica proprie. Criteriul Shop rămâne același când se schimbă limbajul sau browserul. Fiecare runner își păstrează verdictul și dovezile rulării. [Verificările J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#verificare-și-publicare) · [Politica locală J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) · [Cele patru ediții Shop](#automatizare).

<a id="învățare-și-autoritate"></a>

### Decide pe dovezi și păstrează ce ai învățat

Consemnează revizia, criteriul și proba nativă care susțin acceptarea. În ATF TS, reluarea revalidează intrările înainte și după probă. Păstrează corecțiile validate ca surse pentru următoarea revizuire sau ca regresii reproductibile. [Rolurile în ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) · [Trasabilitatea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#traceability-contract).

### Ce susțin dovezile

- **Determinismul** ajută la reproducerea unui rezultat, inclusiv a unei erori.
- **Consistența** arată acordul dintre implementări.
- **Validitatea** depinde de criteriul independent și de probe reprezentative.

Alege proba la nivelul care poate observa comportamentul. J2 separă transportul simulat de observațiile pe Kafka real. Rentz reutilizează masa din Whist și își verifică propriile reguli și comportamentul pe platformă. Chess leagă probele de pe platformă de candidatul exact al release-ului. [Modelul de verificare J2](https://github.com/crististefanita/atf_j2/blob/master/README.md#model-de-evoluție-și-verificare) · [Contractul mesei Rentz](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități) · [Calificarea livrării Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#calificare-și-publicare).

</details>
