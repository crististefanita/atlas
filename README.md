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

Harta leagă porturile Shop și proiectele Java de bibliotecile pe care le folosesc. [Ghiduri și distribuția bibliotecilor](#shared-library-distribution)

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
| ATF J8 | [Module și niveluri](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/README.md) | [Registru](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Module și niveluri](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Limite și selecții](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Limite și selecții](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_py/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suite și niveluri](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#test-matrix) | [Biblioteci](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md) | [Rețete de rulare](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#run-a-selection) | [Registru](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Selecții native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingGuide.md#test-matrix) | [Niveluri de probă](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte native](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Module și niveluri](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Shop și AutoEx](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte publicate](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) | [Registru](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 și LIVE](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalog Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) | [Registru](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Registru](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/artifacts/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Niveluri](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/artifacts/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/artifacts/releases/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

<a id="shared-library-distribution"></a>

<details>
<summary>Biblioteci comune, responsabilități locale</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) definește porturile și contractele pe care proiectul le conectează la adaptoarele și configurația locală.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) evaluează schimbările protejate pe baza profilului de căi și a controalelor proiectului.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) publică în Extent observațiile și verdictele furnizate de proiectul consumator.

Fiecare consumator verifică pachetul folosit de buildul Java sau de puntea JVM. Instrumentele de documentație își selectează propria arhivă și propriul loader.

- [Ghidurile consumatorilor](https://github.com/crististefanita/atf_j0/blob/main_RO/lib/README.md#consumer-guides) trimit la selecțiile locale. [Integrarea bibliotecii în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) arată cum verifică proiectul publicația pe care o încarcă.
- [Distribuția bibliotecilor](https://github.com/crististefanita/atf_j0/blob/main_RO/release/library-distribution/README.md) consemnează perechile Maven verificate. [Identitatea Governance Tools](https://github.com/crististefanita/atf_j0/blob/main_RO/release/library-distribution/README.md#tools-identity) consemnează arhiva, loaderul și punctele de intrare.
- [Catalogul de release Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/release/reporting/README.md) leagă perechea publicată de dovezile producătorului și ale consumatorilor.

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

**Viziune — Distributed Executable Knowledge Architecture.** README-ul componentei deschide traseul către contract, implementare, verificări și dovezi.

| Principiu | În practică |
| --- | --- |
| **README-first** | Oamenii și agenții AI pornesc de la același README al componentei. |
| **Localitate și coeziune** | Componenta responsabilă își păstrează împreună contractul, implementarea și verificările. |
| **Conectivitate semantică** | Urmează contractul către codul, testul sau dovada relevantă. [Continuitatea contractului](docs/testing/README.md#contract-continuity) |
| **Descoperire contextuală** | Codex urmează legăturile relevante pentru schimbare și compune contextul din sursele responsabile. [RAG și LangGraph](docs/testing/README.md#rag-și-langgraph) |
| **Verificare executabilă** | Rulează verificarea aleasă și urmărește verdictul până la dovada originală. [Dovezi Shop](docs/testing/j8-parity.md#same-run-evidence) |
| **Simplitate și evoluție** | Păstrează fiecare regulă într-un singur loc. Refolosește verificările și actualizează-le când se schimbă contractul. |

<a id="engineering-context"></a>
<a id="contextul"></a>
<a id="ce-învățăm-din-proiecte"></a>
<a id="engineering-test-changes"></a>
<a id="cum-protejăm-criteriul-de-acceptare"></a>
<a id="guvernanță-și-reutilizare"></a>
<a id="engineering-observation"></a>
<a id="cum-susținem-o-concluzie"></a>
<a id="cum-verificăm-o-schimbare"></a>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8}}}%%
flowchart LR
    accTitle: Același README duce la dovezi verificabile
    accDescr: Omul și Codex pornesc de la README-ul componentei. Contractul duce la controlul de aliniere, la proba nativă și la dovezile produse de acestea.
    Person["Om"] -->|deschide| Owner["README componentă"]
    Agent["Codex"] -->|citește| Owner
    Owner -->|deschide| Contract["Contract"]
    Contract -->|sursă și ghid| Align["Aliniere"]
    Contract -->|verifică efectul| Run["Probă nativă"]
    Align -->|constatări| Evidence["Dovadă"]
    Run -->|verdict| Evidence
    classDef audit fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Evidence audit
```

<details>
<summary>Legendă — ce verificăm și ce păstrăm</summary>

- **Aliniere** — Cerințele și selecțiile din ghid, confruntate cu sursa sau configurația de build.
- **Probă nativă** — Așteptarea din contract, confruntată cu observația.
- **Dovadă** — Sursa rulării · Cazurile executate · Condițiile · Rezultatul nativ.

</details>

<details>
<summary>Referințe — de la contract la dovadă</summary>

- [Continuitatea dintre cod, teste și ghiduri](docs/testing/README.md#contract-continuity)
- [Recipise Shop pe ediții](docs/testing/j8-parity.md#latest-qualification)

</details>

<a id="engineering-reuse"></a>
<a id="învățare-și-autoritate"></a>
<a id="reluarea-unei-revizuiri"></a>
<a id="ce-rămâne-util-la-următoarea-revizuire"></a>

### Ce putem reutiliza

- **Practică** — Ipoteze verificate în noul context.
- **Dovadă** — Rularea originală identificată · Aceeași afirmație · Intrări relevante echivalente.
