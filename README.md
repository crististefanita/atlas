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
<a id="java-examples"></a>

Harta leagă porturile Shop și proiectele Java de bibliotecile pe care le folosesc.

![Cadrele ATF, porturile Shop și bibliotecile comune](docs/diagrams/module-map.svg)

<details>
<summary>Legendă — dependențe și reperul scenariilor</summary>

- **Săgețile continue** arată folosirea bibliotecilor ATF J0. Proiectele Java le consumă direct. Porturile Shop folosesc puntea JVM.
- **Săgeata întreruptă** leagă porturile Shop de reperul scenariilor lor.

</details>

<details>
<summary>Ghidurile proiectelor și distribuția bibliotecilor</summary>

[Biblioteci comune în Atlas](#platforma-atf) · [Ghiduri și distribuția bibliotecilor](#shared-library-distribution) · [Reperul scenariilor Shop](#automatizare)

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

Proiectul alege testele pentru schimbarea evaluată și verifică dovada din rularea cerută înainte de a decide.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":12,"padding":3,"diagramPadding":14}}}%%
flowchart LR
    accTitle: De la selecția testelor la decizia bazată pe dovezi
    accDescr: Strategia și matricea ghidează rularea nativă, iar rezultatul acesteia susține decizia proiectului. Pentru schimbări protejate, registrul precizează dovada cerută.
    Selection["Selecție"] -->|ghidează| Run["Rulare"]
    Run -->|oferă proba| Decision["Decizie"]:::decision
    Register["Registru"] -->|cere proba| Decision
    classDef decision fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legendă — selecție, rulare și decizie</summary>

- **Selecție** — Strategia explică ce pot demonstra verificările. Matricea indică selecțiile care se pot rula.
- **Rulare** — Dovada rulării native leagă testele executate de rezultatul observat.
- **Registru** — Pentru o schimbare protejată, precizează dovada cerută.
- **Decizie** — Proiectul verifică dacă dovada provine din rularea cerută și acoperă testele selectate. Apoi aplică regula proprie de acceptare.

</details>

<a id="project-test-index"></a>
<a id="test-change-registers"></a>
<a id="strategii-și-matrice-de-testare-pe-proiecte"></a>

<details>
<summary>Strategii și matrice de testare pe proiecte</summary>

| Proiect | Strategie și matrice | Dovezi | Registru |
| --- | --- | --- | --- |
| ATF J8 | [Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/README.md) | [Registru](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_py/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Biblioteci](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md#test-matrix) | [Verdictul și proba Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting-tests/README.md#identical-preview-fail-proof) | [Registru](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Niveluri de probă](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Rapoarte native](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Shop și AutoEx](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Rapoarte publicate](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) | [Registru](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [MOCK, H2 și LIVE](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalog Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) | [Registru](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Registru](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md#matrice-detaliată-modul--nivel-de-testare) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/artifacts/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/artifacts/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md#matricea-de-testare) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/artifacts/releases/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

Matrice în documente separate · [Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) · [Speech](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) · [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) · [Chess](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare)

</details>

<a id="shared-library-distribution"></a>

<details>
<summary>Ghiduri, dovezi și biblioteci</summary>

### Revizuire și rulări originale

- [RAG și LangGraph](docs/testing/README.md#rag-și-langgraph) arată ce aduc citările și rezultatele native într-o revizuire.
- [Dovezi și responsabili](docs/testing/README.md#dovezi-și-responsabili) arată traseul de la ediția calificată la rularea originală.

### Biblioteci comune, responsabilități locale

- [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) definește porturile și contractele pe care proiectul le conectează la adaptoarele și configurația locală.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) verifică schimbările protejate pe baza profilului de căi și a controalelor proiectului.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) publică în Extent observațiile și verdictele proiectului consumator.

### Verifică pachetul folosit

Fiecare consumator verifică pachetul folosit de buildul Java sau de puntea JVM. Instrumentele de documentație își selectează propria arhivă și propriul loader.

- [Ghidurile consumatorilor](https://github.com/crististefanita/atf_j0/blob/main_RO/lib/README.md#consumer-guides) arată ce pachete selectează fiecare proiect.
- [Integrarea bibliotecii în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) arată cum verifică J8 pachetul pe care îl încarcă.
- [Distribuția bibliotecilor](https://github.com/crististefanita/atf_j0/blob/main_RO/release/library-distribution/README.md) consemnează perechile Maven verificate.
- [Identitatea Governance Tools](https://github.com/crististefanita/atf_j0/blob/main_RO/release/library-distribution/README.md#tools-identity) identifică arhiva, loaderul și punctele de intrare.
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

<a id="deka-principles"></a>
<a id="cum-se-leagă-principiile-deka"></a>

În **Distributed Executable Knowledge Architecture (DEKA)**, omul și Codex pornesc de la README-ul componentei și urmăresc contractul până la probele și dovezile relevante.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"17px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":96}}}%%
flowchart LR
    accTitle: De la README-ul componentei la dovadă
    accDescr: README-ul componentei arată unde se află contractul și README-urile relevante. Acest context ghidează proba. Dovada ajută la revizuirea contractului la sursă.
    Owner["README"] -->|indexează| Contract["Contract"]
    Owner -->|trimite la| Related["README-uri legate"]
    Contract -->|delimitează| Context["Context"]
    Related -->|completează| Context
    Context -->|prin probă| Evidence["Dovadă"]
    Evidence -->|ghidează| Contract
```

<details>
<summary>Legendă — cele șase principii DEKA</summary>

| Principiu | În diagramă | În practică |
| --- | --- | --- |
| **README-first** | README | Pornește de la README-ul componentei ca să găsești contractul și probele. |
| **Localitate și coeziune** | Contract | Componenta păstrează împreună regula, implementarea și verificările ei. |
| **Conectivitate semantică** | README-uri legate | Urmează legăturile care arată cine implementează sau verifică regula. |
| **Descoperire contextuală** | Context | Codex selectează sursele și fragmentele necesare pentru întrebarea curentă. |
| **Verificare executabilă** | Context → dovadă | Rulează verificarea aleasă și păstrează verdictul cu dovada originală. |
| **Simplitate și evoluție** | Dovadă → contract | Păstrează o singură definiție a regulii și revizuiește-o împreună cu probele ei când dovezile cer o schimbare. |

</details>

[Descoperirea contextuală cu RAG și LangGraph](docs/testing/README.md#rag-și-langgraph)

<a id="engineering-context"></a>
<a id="contextul"></a>
<a id="ce-învățăm-din-proiecte"></a>
<a id="engineering-test-changes"></a>
<a id="cum-protejăm-criteriul-de-acceptare"></a>
<a id="guvernanță-și-reutilizare"></a>
<a id="engineering-observation"></a>
<a id="cum-susținem-o-concluzie"></a>
<a id="cum-verificăm-o-schimbare"></a>

### De la contract la verdict

**Codul** păstrează implementarea. **Documentația** păstrează intenția. **Testele** păstrează așteptările.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"17px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":96}}}%%
flowchart LR
    accTitle: Două verificări susțin aceeași revizuire
    accDescr: Controlul de aliniere compară cerințele documentate cu sursa sau configurația de build. Proba nativă observă comportamentul. Omul și Codex examinează dovezile rezultate.
    Contract["Contract"] -->|cere aliniere| Align["Aliniere"]
    Contract -->|fixează regula| Run["Probă nativă"]
    Align -->|raportează| Evidence["Dovezi"]
    Run -->|consemnează| Evidence
    classDef audit fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Evidence audit
```

<details>
<summary>Legendă — ce verificăm și ce păstrăm</summary>

- **Aliniere** — Compară cerințele și selecția documentată cu sursa sau configurația de build.
- **Probă nativă** — Compară comportamentul așteptat cu observația testului.
- **Dovezi** — Păstrează împreună sursa rulării, cazurile executate, condițiile și rezultatul original.

</details>

[Sincronizează codul, testele și ghidurile](docs/testing/README.md#contract-continuity)

<a id="engineering-reuse"></a>
<a id="învățare-și-autoritate"></a>
<a id="reluarea-unei-revizuiri"></a>
<a id="ce-rămâne-util-la-următoarea-revizuire"></a>

### Ce putem reutiliza

- **Practica** — Verifică ipotezele ei în componenta care o va adopta.
- **Dovada** — Refolosește-o pentru aceeași afirmație când intrările relevante sunt echivalente și poți identifica rularea originală.
