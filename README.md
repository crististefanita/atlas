# Atlas — ecosistem de Quality Engineering

## Pe scurt

Atlas leagă regulile de domeniu de verificări reutilizabile și de dovezi auditabile.

[Model](#model-executabil) · [Harta proiectelor ATF](#architecture) · [Matrice de testare](#test-levels) · [Paritate ATF-J8](docs/testing/j8-parity.md#latest-qualification) · [Guvernanță](#platforma-atf) · [RAG și LangGraph](#rag-langgraph) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Schimbări ATF](#lectii) · [Filozofie](#philosophy)

<a id="model-executabil"></a>

## Modelul reutilizabil

Modelul leagă regulile proiectului, mecanismele comune și probele. [Aplicarea în fluxul ATF](#lectii).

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

- Regulile de domeniu devin verificabile prin cod și [teste](#test-levels).
- Modulele versionate furnizează [mecanismele comune](#publication-references).
- Proiectele verifică pachetele pe care le încarcă.
- [RAG](#rag-langgraph) aduce în revizuire context cu surse citate.

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta proiectelor ATF

<a id="harta-modulelor"></a>

Săgețile continue arată dependențele față de atf_j0. Săgeata întreruptă arată referința pentru Shop.

![Cadrele ATF, porturile Shop și bibliotecile comune](docs/diagrams/module-map.svg)

<details>
<summary>Legendă — biblioteci, cadre Java și porturi Shop</summary>

- [atf_j0](#platforma-atf) publică bibliotecile comune.
- [Cadrele Java](#java-examples) folosesc direct pachete atf_j0.
- atf_j8 definește [contractul scenariilor Shop](#automatizare).
- [Porturile Shop](#runtime-references) rulează nativ și raportează prin JVM.

</details>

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

Java J8 definește șase scenarii Practice Shop. C#, TypeScript și Python le rulează cu runnerul nativ pe Playwright și Selenium. [Auditul de paritate](docs/testing/j8-parity.md#latest-qualification) compară identitățile, regulile de acceptare și dovezile publicate.

| Ediție | Tehnologii | Teste și raportare |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md)<br>ATF Reporting direct |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii) | [Strategie](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

## Matrice, strategii și dovezi de testare

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Alegerea și urmărirea dovezilor de testare cu LangGraph
    accDescr: Strategia pleacă de la comportamentul aflat în risc și stabilește proba. Matricea indică testele native de rulat. Dovezile din catalog trimit la rularea care susține decizia. LangGraph sugerează selecția.
    Risk["Comportament în risc"] --> Strategy["Strategie"]
    Strategy -->|alege proba| Matrix["Matrice de teste"]
    Matrix -->|rulare nativă| Evidence["Catalog de dovezi"]
    Evidence -->|trimite la rulare| Decision["Decizie"]
    Graph["Revizuire LangGraph"] -.->|propune selecția| Strategy
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Graph advisory
```

<details>
<summary>Legendă — matrice, strategie și dovezi pe proiect</summary>

| Proiect | Matrice de teste | Strategie de testare | Dovezi |
| --- | --- | --- | --- |
| ATF J8 | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Dovezile scenariilor Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) |
| ATF C# | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Dovezi NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) |
| ATF TypeScript | [Matrice pe limite și selecții](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Dovezi Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) |
| ATF Python | [Matrice pe limite și selecții](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Dovezi pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |
| ATF J0 | [Niveluri și suite executabile](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#test-matrix) | [Politica bibliotecilor](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md) | [Verificări executabile](https://github.com/crististefanita/atf_j0/tree/main_RO/docs/execution/runnable-tests) |
| ATF AI | [Module și selecții native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingGuide.md#test-matrix) | [Niveluri și dovezi native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Catalogul rapoartelor](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) |
| ATF J1 | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Testarea la consumator](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte de testare](https://github.com/crististefanita/atf_j1/tree/main_RO/release/test-evidence) |
| ATF J2 | [Matricea executabilă J2](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#pe-scurt) | [Probe simulate și live](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalogul Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) |
| ATF J3 · Speech | [Matrice pe module și niveluri](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Probe audio, inferență și dispozitive](https://github.com/crististefanita/atf_j3/blob/main/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict nativ și Extent](https://github.com/crististefanita/atf_j3/blob/main/docs/handbook/Testing.md#evidence) |
| Whist | [Matrice Maven, Gradle și browser](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe comune și de platformă](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Auditul Android](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| Rentz | [Matricea executabilă Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Regulile jocului și probele Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Indexul dovezilor](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) |
| Chess | [Matrice pe module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc și niveluri](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) |

[Strategia de testare Atlas](docs/testing/README.md) · [Dovezi și responsabili](docs/testing/README.md#dovezi-și-responsabili)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>
<a id="rag-și-calificarea-livrării"></a>

## RAG, LangGraph și guvernanța comună

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cum contribuie RAG, bibliotecile comune și politica locală la calificare
    accDescr: RAG găsește și citează ghidurile proiectului. LangGraph organizează revizuirea și sugerează verificări. Bibliotecile comune oferă controale executabile. Proiectul aplică propria politică dovezilor native și consemnează verdictul.
    Sources["Ghidurile proiectului"] --> RAG["RAG · context citat"]
    RAG --> Review["Revizuire LangGraph"]
    Review -.->|orientează| Tests["Probe native"]
    Tests -->|dovezi| Gate["Politica proiectului"]
    Libraries["Bibliotecile J0"] -->|controale| Gate
    Gate -->|verdict| Decision["Calificare"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>
<a id="biblioteci-comune-și-guvernanță-executabilă"></a>

<details>
<summary>Legendă — biblioteci comune și politică locală</summary>

Liniile întrerupte arată îndrumarea din revizuire. Liniile continue arată ce intră în verificare și ce rezultat produce.

| Bibliotecă | Mecanism comun | Politică locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi | Adaptoare și setări |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări | Reguli și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi în Extent | Aserțiuni și verdict |

- [J0](https://github.com/crististefanita/atf_j0/blob/main_RO/README.md) califică și publică bibliotecile versionate.
- [J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) verifică pachetul și aplică politica locală.

</details>

<a id="revizuire-reluabilă-cu-langgraph"></a>
<a id="evidence-contract"></a>
<a id="de-la-sursă-la-dovadă-verificabilă"></a>

<details>
<summary>Exemple — de la context la dovadă</summary>

| Context | Dovezi de păstrat |
| --- | --- |
| [Analiza sursei · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes) | Sursa citată pentru comportamentul descris și identitatea testului executat, dacă există. |
| [Adoptarea bibliotecii · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md#guvernanță-comună) | Proveniența bibliotecii încărcate și rezultatele verificărilor native ale consumatorului. |
| [Reluare · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) | Contextul păstrat de LangGraph și dovezile reverificate la reluare. |
| Release-uri de jocuri | Pachetul verificat și rezultatele pe baza cărora a fost calificat. [Dovezi din release-uri](#release-evidence) · [Calificare Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#calificare-și-publicare). |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>
<a id="schema-comună-de-release"></a>

<details>
<summary>Dovezile de livrare ale laboratoarelor</summary>

| Laborator | Dovezi disponibile |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) | APK Android, manifest, probe de componentă și fluxuri native. |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) | APK semnat, manifest și indexul dovezilor păstrate. |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) | Versiunea publicată, APK, Extent și recepțiile originale. |

</details>

<a id="games"></a>

## Laboratoare de arhitectură

Laboratoarele arată unde reutilizăm un modul, unde păstrăm reguli locale și cum verificăm fiecare graniță.

| Laborator | Graniță | Joacă | Teste | RAG | Dovezi |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract masă comună | [Web](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/whist/blob/main_RO/release-tools/scripts/README.md#ordinea-calificării) | [Audit](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități), punctaj separat | [Web](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) | [Ghid](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare) | [Audit](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Web](https://github.com/crististefanita/chess/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) | [Audit](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

<a id="lecții-de-proiectare"></a>

<a id="infrastructura-pentru-verificare-cu-ai"></a>

## De la idee la o schimbare ATF verificată

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: De la o problemă semnalată la o decizie ATF
    accDescr: Responsabilul formulează un criteriu observabil. Verificarea la nivelul suficient produce un verdict nativ și dovezi. Responsabilul confruntă dovezile și decide. LangGraph poate propune o verificare.
    Gap["Problemă semnalată"] --> Criterion["Criteriu observabil"]
    Criterion -->|delimitează| Check["Verificarea suficientă"]
    Graph["Revizuire LangGraph"] -.->|propune o probă| Check
    Check -->|consemnează| Evidence["Verdict și dovadă"]
    Evidence -->|se confruntă| Decision["Decizia responsabilului"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Graph advisory
```

<details>
<summary>Legendă — ce păstrăm la fiecare etapă</summary>

| Etapă | Ce rămâne după ea |
| --- | --- |
| Criteriu | Observația așteptată și rezultatul care ar infirma-o. |
| Verificare | Cel mai jos nivel care poate reproduce riscul. Alegem parcursul complet când afirmația privește fluxul utilizatorului. [Matrice și strategii](#test-levels) |
| Dovadă | Verdictul runnerului, raportul original când există și condițiile în care rezultatul poate fi interpretat. |
| Decizie | Responsabilul acceptă dovada sau consemnează ce probă lipsește și lasă feedbackul deschis. [Filozofia de inginerie](#philosophy) |

LangGraph poate regăsi regulile proiectului și propune o selecție. Proiectul confruntă rezultatul prin runnerul nativ. [RAG și guvernanță comună](#rag-langgraph)

</details>

<details>
<summary>Repere în proiecte</summary>

[Regulile comune J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#mecanisme-și-politică-locală) · [Schimbarea și proba în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#potrivește-schimbarea-cu-dovada-sa) · [Mentenanță și feedback în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#maintenance-and-feedback)

</details>

<a id="philosophy"></a>

## Filozofie de inginerie

<a id="engineering-context"></a>
<a id="contextul"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":18,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cum se confruntă afirmația cu dovada
    accDescr: Afirmația și condițiile ei se confruntă cu dovada originală. LangGraph poate semnala lipsuri. Responsabilul decide dacă dovada se potrivește sau redeschide verificarea.
    Claim["Afirmație și condiții"] --> Fit{"Dovada se potrivește?"}
    Evidence["Rularea originală"] --> Fit
    Review["Revizuire LangGraph"] -.->|semnalează lipsuri| Fit
    Fit -->|dovedit| Owner["Responsabilul decide"]
    Fit -->|dovadă insuficientă| Recheck["Se reia verificarea"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legendă — ce poate susține o dovadă</summary>

<a id="stabilește-criteriul-înainte-de-probă"></a>

- O așteptare independentă dă sens observației. Stabilim produsul, prețul și plata așteptate înainte de a compara rezultatul cumpărării. [Contractul Shop](docs/testing/j8-parity.md#reguli-observabile) · [Scenariu și verdict în J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict)
- Rezultatul original arată traseul executat. Verdictul nativ, explicația din raport și măsurătorile de eliberare răspund unor întrebări diferite. [Acceptarea dovezilor Shop](docs/testing/j8-runner-parity.md)

<a id="reluarea-unei-revizuiri"></a>

- O revizuire reluabilă păstrează contextul citat. Când se schimbă sursa, datele de test sau selecția, verificăm dacă dovada păstrată încă se aplică. [Exemple de dovezi](#evidence-contract)

</details>

<a id="contract-și-verificare"></a>

<details>
<summary>Principii în practică</summary>

### Păstrăm contractul între limbaje

J8 stabilește scenariul, rezultatul așteptat și observațiile API relevante. NUnit, Node și pytest exprimă aceleași garanții prin mecanismele proprii de rulare și raportare. [Paritatea Shop](docs/testing/j8-parity.md)

### Verificăm fiecare regulă unde poate eșua

O probă de componentă poate izola o problemă de raportare sau o închidere lentă. Parcursul în browser confirmă pașii care leagă sistemul. Păstrăm rezultatul nativ de la nivelul la care am formulat afirmația. [Strategia de testare](docs/testing/README.md)

<a id="guvernanță-și-reutilizare"></a>
<a id="testează-regulile-de-acceptare"></a>

### Testăm regulile de acceptare

Verificăm cum admite regula comună un rezultat valid, cum respinge unul greșit și cum acceptă corecția. Fiecare proiect aplică regula în propria politică și în propriul mediu. [Controalele J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#test-change-controls)

<a id="învățare-și-autoritate"></a>
<a id="decide-pe-dovezi-și-păstrează-ce-ai-învățat"></a>

### Decidem pe dovezi și păstrăm ce am învățat

Păstrăm motivul unei acceptări sau al unei întrebări rămase deschise. Consemnăm în ghidurile proiectului defectele confirmate și probele care îi ajută pe următorii revizori să le reproducă. [Trasabilitatea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#traceability-contract)

### Ce susțin dovezile

Repetabilitatea ajută la investigarea unui rezultat. Validitatea depinde de așteptarea independentă și de traseul observat. J2 publică separat dovezile pentru transportul simulat și cele pentru Kafka real. [Modelul de verificare J2](https://github.com/crististefanita/atf_j2/blob/main_RO/README.md#fluxul-dovezilor)

</details>
