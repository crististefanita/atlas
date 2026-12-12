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
<summary>Legendă — dependențe și reperul Shop</summary>

- **Săgețile continue** arată folosirea bibliotecilor [atf_j0](#platforma-atf). Proiectele Java le consumă direct. Porturile Shop folosesc puntea JVM.
- **Săgeata întreruptă** leagă porturile de [reperul scenariilor Shop](#automatizare).

| Proiect | Rol în ecosistem |
| --- | --- |
| [atf_j8](#automatizare) | Referința de scenarii pentru cele patru ediții Shop. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md) | Verificări UI și API cu contracte, adaptoare și dovezi separate. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md) | Fluxuri API și UI definite de suitele Shop și AutoEx. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/main_RO/README.md) | Trasee de verificare Eventuate în MOCK, H2 încorporat și LIVE cu activare explicită. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="același-contract-shop-patru-limbaje"></a>

### Practice Shop în patru limbaje

Java J8 este reperul funcțional. [Compară scenariile și rezultatele Shop](docs/testing/j8-parity.md#latest-qualification).

| Ediție | Runner nativ | Raportare |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit · Maven | ATF Reporting direct |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit · .NET | Punte JVM către Extent |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | node:test · Node.js | Punte JVM către Extent |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest · uv | Punte JVM către Extent |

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
| ATF J3 · Speech | [Module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Controale](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Workspace_Test_Controls.md#test-change-review) · [Istoric](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Niveluri](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

[Alegerea nivelului de testare](docs/testing/README.md#model-comun-de-testare)

<a id="revizuire-reluabilă-cu-langgraph"></a>
<a id="evidence-contract"></a>
<a id="de-la-sursă-la-dovadă-verificabilă"></a>

<details>
<summary>Biblioteci comune și revizuire consultativă</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) — Contracte și porturi → Adaptoare și setări.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) — Controale executabile → Reguli și praguri.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) — Rapoarte în Extent → Aserțiuni și verdict.

J0 califică și publică bibliotecile. J8 verifică pachetul pe care îl încarcă și rulează controalele alese prin politica proprie. [Biblioteca comună și politica locală în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală)

În ATF AI, o afirmație despre comportament păstrează trimiterea la sursă. O afirmație despre rulare cere și identitatea testului executat. [Trasabilitatea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes)

[Reluarea unei calificări](docs/testing/README.md#reia-o-rulare-de-calificare)

</details>

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>
<a id="dovezi-și-limite"></a>
<a id="lecții-de-proiectare"></a>
<a id="infrastructura-pentru-verificare-cu-ai"></a>
<a id="de-la-idee-la-o-schimbare-atf-verificată"></a>

Urmărește cum o observație devine o probă de componentă și susține o decizie. [De la idee la o schimbare ATF verificată](docs/testing/j8-runner-parity.md#de-la-idee-la-o-schimbare-atf-verificată)

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="schema-comună-de-release"></a>
<a id="games"></a>

## Laboratoare de arhitectură

[Strategii și dovezi de livrare](#test-levels)

| Laborator | Limită de arhitectură | Joacă | Verificare |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract comun pentru masă | [Opțiuni de joc](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități) cu punctaj separat | [Opțiuni de joc](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/rentz/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Opțiuni de joc](https://github.com/crististefanita/chess/blob/main_RO/README.md#jocul) | [Execuție](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |

<a id="philosophy"></a>

## Filozofie de inginerie

<a id="engineering-context"></a>
<a id="contextul"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Ce lasă o schimbare verificată următoarei revizuiri
    accDescr: Contextul citat orientează proiectarea. O probă țintită susține ce consemnăm în ghidul componentei. RAG și LangGraph pot regăsi informația în altă revizuire.
    Context["Context citat"] -->|orientează| Design["Proiectare"]
    Design -->|după probă| Guide["Ghidul regulii"]
    Guide -.->|prin RAG| Context
```

<details>
<summary>Legendă — trei practici observate în proiecte</summary>

| Practică | Cum se aplică |
| --- | --- |
| <a id="reluarea-unei-revizuiri"></a>Reutilizăm contextul împreună cu sursa lui | La reluarea unei revizuiri, păstrăm regula citată și condițiile în care am obținut dovada. Dacă sursa, datele sau selecția s-au schimbat, verificăm ce concluzii se mai aplică. [Reluarea în ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| <a id="guvernanță-și-reutilizare"></a>Proiectăm după responsabilități | În J1, două aplicații folosesc aceleași acțiuni de browser. Acțiunile întorc observații, iar fiecare aplicație le interpretează după propriile reguli. [De la observație la verdict în J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict) |
| <a id="învățare-și-autoritate"></a>Păstrăm lecția unde va fi folosită | Regula verificată și motivul deciziei rămân în ghidul componentei. La următoarea revizuire, criteriul poate fi confruntat cu o observație nouă. |

</details>
