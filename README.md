# Atlas — ecosistem de Quality Engineering

<a id="model-executabil"></a>
<a id="modelul-reutilizabil"></a>

## Pe scurt

Atlas arată cum se leagă proiectele ATF, ce verificări rulează și unde publică dovezile.

[Harta proiectelor](#architecture) · [Matrice de testare](#test-levels) · [Paritate Shop](docs/testing/j8-parity.md#latest-qualification) · [RAG și guvernanță](#rag-langgraph) · [Laboratoare](#games) · [Filozofie](#philosophy)

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta proiectelor ATF

<a id="harta-modulelor"></a>

Săgețile continue arată dependențele față de [atf_j0](#platforma-atf). Săgeata întreruptă indică [reperul Shop](#automatizare).

![Cadrele ATF, porturile Shop și bibliotecile comune](docs/diagrams/module-map.svg)

<a id="java-examples"></a>

<details>
<summary>Cadre Java</summary>

| Proiect | Rol în ecosistem |
| --- | --- |
| [atf_j8](#automatizare) | Referința de scenarii pentru cele patru ediții Shop. |
| [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md) | Verificări UI și API cu contracte, adaptoare și dovezi separate. |
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md) | Fluxuri API și UI definite de suitele Shop și AutoEx. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/main_RO/README.md) | Eventuate pe transport simulat, cu observator separat pentru Kafka real. |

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

## Matrice, strategii și dovezi de testare

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart TB
    accTitle: De la comportamentul aflat în risc la rezultatul original
    accDescr: Strategia stabilește proba, matricea indică verificările aplicabile, iar catalogul duce la rezultatul rulării native. LangGraph poate propune o selecție.
    Risk["Comportament în risc"] --> Strategy["Strategie"]
    Strategy -->|stabilește proba| Matrix["Matrice de teste"]
    Matrix -->|indică| Run["Verificare nativă"]
    Run -->|dovada apare în| Evidence["Catalog de dovezi"]
    Review["LangGraph"] -.->|propune o selecție| Matrix
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Index pe proiecte — matrice, strategii și dovezi</summary>

| Proiect | Matrice de teste | Strategie de testare | Dovezi |
| --- | --- | --- | --- |
| ATF J8 | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Dovezile scenariilor Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) |
| ATF C# | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Dovezi NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) |
| ATF TypeScript | [Matrice pe limite și selecții](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Dovezi Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) |
| ATF Python | [Matrice pe limite și selecții](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Dovezi pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |
| ATF J0 | [Niveluri și suite executabile](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#test-matrix) | [Politica bibliotecilor](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md) | [Verificări executabile](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/runnable-tests/README.md) |
| ATF AI | [Module și selecții native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingGuide.md#test-matrix) | [Niveluri și dovezi native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) |
| ATF J1 | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Testarea la consumator](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte de testare](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) |
| ATF J2 | [Matricea executabilă J2](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [Probe simulate și live](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalogul Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) |
| ATF J3 · Speech | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Probe audio, inferență și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict nativ și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) |
| Whist | [Matrice Maven, Gradle și browser](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe comune și de platformă](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Auditul Android](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| Rentz | [Matricea executabilă Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Regulile jocului și probele Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Indexul dovezilor](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) |
| Chess | [Matrice pe module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc și niveluri](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) |

</details>

[Alegerea nivelului de testare](docs/testing/README.md#model-comun-de-testare) · [Ce susține dovada](#rag-langgraph)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>
<a id="rag-și-calificarea-livrării"></a>

## RAG, LangGraph și guvernanța comună

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart TB
    accTitle: Contextul citat, verificările executabile și decizia de acceptare
    accDescr: LangGraph folosește ghidurile regăsite prin RAG pentru a semnala întrebări deschise. Rezultatul nativ și controalele comune intră în verificările proiectului. Proiectul ia decizia de acceptare.
    RAG["RAG · surse citate"] --> Review["LangGraph"]
    Review -.->|semnalează lipsuri| Decision["Decizia proiectului"]
    Native["Dovezi native"] --> Checks["Verificări locale"]
    Libraries["Controale J0"] --> Checks
    Checks -->|politică locală| Decision
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>
<a id="biblioteci-comune-și-guvernanță-executabilă"></a>

<details>
<summary>Legendă — verificări executabile și politică locală</summary>

| Bibliotecă | Mecanism comun | Responsabilitate locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) | Contracte și porturi | Adaptoare și setări |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) | Controale executabile | Reguli și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) | Rapoarte în Extent | Aserțiuni și verdict |

J0 califică și publică bibliotecile. J8 verifică pachetul pe care îl încarcă și rulează controalele alese prin politica proprie. [Biblioteca comună și politica locală în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală)

</details>

<a id="revizuire-reluabilă-cu-langgraph"></a>
<a id="evidence-contract"></a>
<a id="de-la-sursă-la-dovadă-verificabilă"></a>

<details>
<summary>Legendă — ce poate stabili revizuirea</summary>

- În ATF AI, o afirmație despre comportament păstrează trimiterea la sursă. O afirmație despre rulare cere și identitatea testului executat. [Trasabilitatea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes)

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
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract comun pentru masă | [Opțiuni de joc](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Calificare și reluare](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități) cu punctaj separat | [Opțiuni de joc](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Dovezi Android și Web pentru RAG](https://github.com/crististefanita/rentz/blob/main_RO/README.md#dovezi-android-și-web-pentru-rag) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Opțiuni de joc](https://github.com/crististefanita/chess/blob/main_RO/README.md#jocul) | [Pilotul consultativ LangGraph](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) |

<a id="philosophy"></a>

## Filozofie de inginerie

<a id="engineering-context"></a>
<a id="contextul"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart TB
    accTitle: Cum pregătește o schimbare verificată următoarea revizuire
    accDescr: Contextul citat ajută la plasarea schimbării în componenta care o deține. O probă țintită susține decizia, iar ghidul componentei o păstrează pentru următoarea revizuire. LangGraph poate regăsi contextul.
    Context["Context citat"] -->|orientează| Design["Proiectare după responsabilități"]
    Design -->|se verifică prin| Proof["Probă țintită"]
    Proof -->|informează| Guide["Ghidul componentei"]
    Guide -->|sprijină următoarea revizuire| Context
    Review["RAG · LangGraph"] -.->|regăsește| Context
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legendă — trei practici observate în proiecte</summary>

| Practică | Cum se aplică |
| --- | --- |
| <a id="reluarea-unei-revizuiri"></a>Reutilizăm contextul împreună cu sursa lui | La reluarea unei revizuiri, păstrăm regula citată și condițiile în care am obținut dovada. Dacă sursa, datele sau selecția s-au schimbat, verificăm ce concluzii se mai aplică. [Reluarea în ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| <a id="guvernanță-și-reutilizare"></a>Proiectăm după responsabilități | În J1, două aplicații folosesc aceleași acțiuni de browser. Acțiunile întorc observații, iar fiecare aplicație le interpretează după propriile reguli. [De la observație la verdict în J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict) |
| <a id="învățare-și-autoritate"></a>Păstrăm lecția unde va fi folosită | Regula verificată și motivul deciziei rămân în ghidul componentei. La următoarea revizuire, criteriul poate fi confruntat cu o observație nouă. |

</details>
