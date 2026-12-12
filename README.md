# Atlas — ecosistem de Quality Engineering

<a id="model-executabil"></a>
<a id="modelul-reutilizabil"></a>

## Pe scurt

Atlas arată cum se leagă proiectele ATF, ce verificări rulează și unde publică dovezile.

[Harta proiectelor](#architecture) · [Testare și guvernanță](#testing-and-governance) · [Paritate Shop](docs/testing/j8-parity.md#latest-qualification) · [Laboratoare](#games) · [Filozofie](#philosophy)

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta proiectelor ATF

<a id="harta-modulelor"></a>

Harta leagă porturile Shop și proiectele Java de bibliotecile pe care le folosesc.

<a id="java-examples"></a>

![Cadrele ATF, porturile Shop și bibliotecile comune](docs/diagrams/module-map.svg)

<details>
<summary>Legendă — dependențe și ghiduri de proiect</summary>

- **Săgețile continue** arată folosirea bibliotecilor [atf_j0](#platforma-atf). Proiectele Java le consumă direct. Porturile Shop folosesc puntea JVM.
- **Săgeata întreruptă** leagă porturile de [reperul scenariilor Shop](#automatizare).

- **ATF J0 · Biblioteci comune** — Publică bibliotecile reutilizabile de testare, raportare și guvernanță. [README J0](https://github.com/crististefanita/atf_j0/blob/main_RO/README.md)
- **ATF AI · Testare UI și API** — Compune verificări de browser și API cu contracte, adaptoare și dovezi separate. [README ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md)
- **ATF J1 · Shop și AutoEx** — Verifică cele două aplicații prin suitele proprii pentru browser și API. [README J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md)
- **ATF J2 · Eventuate** — Verifică contractele Eventuate în MOCK, cu H2 încorporat și în LIVE cu activare explicită. [README J2](https://github.com/crististefanita/atf_j2/blob/main_RO/README.md)
- **ATF J3 · Speech** — Transcrie local fișiere audio în limba engleză. [README Speech](https://github.com/crististefanita/atf_j3/blob/main_RO/README.md)

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="același-contract-shop-patru-limbaje"></a>

### Practice Shop în patru limbaje

[Compară scenariile și rezultatele Shop](docs/testing/j8-parity.md#latest-qualification).

| Ediție | Rol în Shop | Runner nativ | Raportare |
| --- | --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | Reper funcțional | JUnit · Maven | ATF Reporting direct |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | Port Shop | NUnit · .NET | Punte JVM către Extent |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | Port Shop | node:test · Node.js | Punte JVM către Extent |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | Port Shop | pytest · uv | Punte JVM către Extent |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>
<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>
<a id="rag-și-calificarea-livrării"></a>
<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>
<a id="biblioteci-comune-și-guvernanță-executabilă"></a>
<a id="matrice-strategii-și-dovezi-de-testare"></a>
<a id="rag-langgraph-și-guvernanța-comună"></a>
<a id="testing-and-governance"></a>

## Testare și guvernanță

<a id="test-change-registers"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: De la selecția testelor la decizia proiectului
    accDescr: Strategia orientează selecția din matrice. Pentru o cale protejată, registrul indică proba cerută. Rezultatul nativ susține decizia proiectului. LangGraph poate semnala lipsuri.
    Strategy["Strategie"] -->|orientează| Selection["Selecție din matrice"]
    Register["Control din registru"] -->|indică proba| Selection
    Review["RAG · LangGraph"] -.->|semnalează lipsuri| Selection
    Selection -->|prin rulare| Evidence["Rezultat nativ"]
    Evidence -->|susține| Decision["Decizia proiectului"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legendă — matrice, strategie, dovezi și registru pe proiect</summary>

- **Matrice** arată ce probe există și cum le selectezi. **Strategie** arată ce probă poate verifica comportamentul urmărit.
- **Dovezi** duc la catalogul de rezultate sau la ghidul de reproducere. **Registru** leagă schimbarea unui test protejat de control și de proba cerută.

| Proiect | Matrice | Strategie | Dovezi | Registru |
| --- | --- | --- | --- | --- |
| ATF J8 | [Module și niveluri](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Module și niveluri](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Limite și selecții](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Limite și selecții](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_py/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suite și niveluri](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#test-matrix) | [Biblioteci](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md) | [Rețete de rulare](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/runnable-tests/README.md) | [Registru](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Selecții native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingGuide.md#test-matrix) | [Niveluri de probă](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte native](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Module și niveluri](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Shop și AutoEx](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte publicate](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) | [Registru](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 și LIVE](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalog Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) | [Registru](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Registru](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Niveluri](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

<details>
<summary>Biblioteci comune, responsabilități locale</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) definește porturile și contractele pe care proiectul le conectează la adaptoarele și configurația locală.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) evaluează schimbările protejate pe baza profilului de căi și a controalelor proiectului.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) publică în Extent observațiile și verdictele furnizate de proiectul consumator.

J8 verifică biblioteca pe care o încarcă și aplică politica proprie. [Integrarea bibliotecii în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală)

</details>

<a id="revizuire-reluabilă-cu-langgraph"></a>
<a id="evidence-contract"></a>
<a id="de-la-sursă-la-dovadă-verificabilă"></a>
<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>
<a id="dovezi-și-limite"></a>
<a id="lecții-de-proiectare"></a>
<a id="infrastructura-pentru-verificare-cu-ai"></a>
<a id="de-la-idee-la-o-schimbare-atf-verificată"></a>

[Alege proba](docs/testing/README.md#model-comun-de-testare) · [Verifică schimbarea](docs/testing/README.md#contract-continuity) · [Reia calificarea](docs/testing/README.md#reia-o-rulare-de-calificare)

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="schema-comună-de-release"></a>
<a id="games"></a>

## Laboratoare de arhitectură

Dezvoltate cu sprijinul AI, aceste jocuri pun în practică [filozofia noastră de inginerie](#philosophy) prin componente reutilizabile și reguli verificate pe mai multe platforme.

[Strategii și dovezi de livrare](#test-levels)

| Laborator | Limită de arhitectură | Joacă | Verificare |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract comun pentru masă | [Opțiuni de joc](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități) cu punctaj separat | [Opțiuni de joc](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/rentz/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Opțiuni de joc](https://github.com/crististefanita/chess/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |

<a id="philosophy"></a>

## Filozofie de inginerie

Atlas leagă deciziile din proiecte de codul, testele și dovezile care le susțin. Exemplul urmărește timeout-ul de navigare din C# Selenium.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: De la feedback la context reutilizabil în C# Selenium
    accDescr: Limita HTTP putea ascunde timeout-ul de navigare al ChromeDriver. Proba cu o pagină locală blocată face vizibil timeout-ul nativ. Adaptorul separă limitele, iar ghidul păstrează regula, dovada și domeniul verificat pentru revizuiri viitoare.
    Feedback["Feedback"] -->|cere| Check["Probă"]
    Check -->|susține| Decision["Decizie"]
    Decision -->|intră în| Context["Context<br/>reutilizabil"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legendă — C# Selenium, de la feedback la context</summary>

- **Feedback.** Limita HTTP putea ascunde timeout-ul de navigare.
- **Probă.** Cu o pagină locală blocată, NUnit verifică timeout-ul nativ.
- **Decizie.** Separăm limitele de navigare și transport, ca ChromeDriver să aibă timp să raporteze timeout-ul.
- **Context reutilizabil.** Ghidul păstrează regula, dovada și ce stabilește proba locală. [Cazul Selenium și dovada](docs/testing/j8-runner-parity.md#de-la-idee-la-o-schimbare-atf-verificată)

</details>

<details>
<summary>Alte exemple de reutilizare, verificare și guvernanță</summary>

<a id="engineering-context"></a>
<a id="contextul"></a>

### Ce învățăm din proiecte

- **Reutilizarea începe cu responsabilități clare.** Rentz preia geometria și prezentarea mesei din Whist și păstrează în joc legalitatea mutărilor și punctajul. Verifică separat biblioteca preluată, integrarea în joc și randarea pe fiecare platformă. [Adopția bibliotecii în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#regresie-și-livrare-către-rentz)
- **Regula rămâne stabilă când schimbăm implementarea.** În Shop, precondițiile, rezultatul așteptat și observațiile cerute sunt comune între limbaje. Fiecare port exprimă proba în runnerul său nativ. [Contractul Shop](docs/testing/j8-parity.md#reguli-observabile)

<a id="engineering-test-changes"></a>
<a id="cum-protejăm-criteriul-de-acceptare"></a>
<a id="guvernanță-și-reutilizare"></a>
<a id="engineering-observation"></a>
<a id="cum-susținem-o-concluzie"></a>

### Cum verificăm o schimbare

- **Feedbackul stabilește ce ar închide problema.** În J8, fiecare punct deschis are un responsabil și un criteriu observabil. Când schimbarea atinge un test protejat, controlul cere aprobare pentru domeniul revizuit, iar registrul leagă aprobarea de proba nativă. [Feedback J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/feedback/README.md) · [Registrul schimbărilor de teste](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review)
- **Proba răspunde întrebării.** O pagină locală blocată face observabil timeout-ul de navigare în proba de componentă C# Selenium. La calificarea Shop, runnerul consemnează verdictul, iar controlul dovezilor verifică dacă acestea aparțin rulării și scenariului. [Proba de componentă Selenium](docs/testing/j8-runner-parity.md#de-la-idee-la-o-schimbare-atf-verificată) · [Admiterea dovezilor în C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-governance/src/test/NativeRunEvidenceTests.cs)

<a id="engineering-reuse"></a>
<a id="învățare-și-autoritate"></a>
<a id="reluarea-unei-revizuiri"></a>

### Ce rămâne util la următoarea revizuire

- **Regula confirmată rămâne în ghidul proiectului.** În modelul J0, regula stabilă intră în ghidul proiectului când se închide feedbackul. J3 verifică dacă matricea de teste corespunde în continuare declarațiilor Maven și JDK. [Practici de feedback în J0](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/practices/README_Atf_DocumentationBestPractices.md#feedback-fără-zgomot) · [Verificarea documentației în J3](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/README.md#shared-documentation-governance)
- **Contextul păstrează sursa și limitele.** În ATF AI, o afirmație despre o rulare trimite la cazul executat și verdictul lui. În TypeScript, RAG regăsește fragmente cu trimitere la sursă, iar LangGraph invocă proba nativă. La reluare, sursa și dovezile sunt verificate din nou. [Revizuirea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes) · [Reluarea în TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională)
- **Dovada rămâne legată de intrări.** După o editare Markdown eligibilă, Rentz poate păstra rezultatul JVM când proba originală este confirmată și intrările Gradle coincid. [Reutilizarea dovezii în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

Pe același traseu, de la propunere la decizie, putem măsura contribuția AI prin relevanța surselor regăsite, efortul revizuirii și posibilitatea ca altcineva să reproducă rezultatul.

</details>
