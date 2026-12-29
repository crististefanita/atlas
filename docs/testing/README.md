# Strategia de testare Atlas

## Pe scurt

Folosește [indexul proiectelor](#project-test-index) pentru a găsi selecția, dovezile originale și registrul schimbărilor la responsabilii lor.

[Alege proba](#model-comun-de-testare) · [Verifică schimbarea](#contract-continuity) · [Reia calificarea](#reia-o-rulare-de-calificare) · [Urmărește dovada](#dovezi-și-responsabili)

<a id="project-test-index"></a>
<a id="test-change-registers"></a>

## Strategii și matrice de testare pe proiecte

Strategia explică ce probă poate verifica comportamentul urmărit. Matricea indică selecția executabilă. Dovezile și registrul duc la rezultatele originale și la controalele pentru schimbările protejate.

| Proiect | Strategie și matrice | Dovezi | Registru |
| --- | --- | --- | --- |
| ATF J8 | [Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/README.md) | [Registru](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md#module-test-matrix) | [Rapoarte Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_py/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Biblioteci](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md#test-matrix) | [Verdictul și proba Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting-tests/README.md#identical-preview-fail-proof) | [Registru](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Niveluri de probă](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md#test-matrix) | [Rapoarte native](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Shop și AutoEx](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md#detailed-module--test-level-matrix) | [Rapoarte publicate](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) | [Registru](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [MOCK, H2 și LIVE](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) · [Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [Catalog Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) | [Registru](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) · [Module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Registru](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md#matrice-detaliată-modul--nivel-de-testare) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/artifacts/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) · [Niveluri](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/artifacts/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md#matricea-de-testare) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/artifacts/releases/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

## Model comun de testare

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Alegerea probei după comportamentul afectat
    accDescr: Alege un test focalizat pentru un contract izolabil sau o probă pe platforma reală când comportamentul depinde de ea. Rularea încheiată are propriul rezultat nativ.
    Risk["Comportament afectat"] -->|stabilește| Boundary{"Ce trebuie observat?"}
    Boundary -->|contract izolabil| Focus["Test focalizat"]
    Boundary -->|platformă reală| Platform["Probă pe platformă"]
    Focus -->|consemnează| Result["Rezultat nativ"]
    Platform -->|consemnează| Result
```

<details>
<summary>Legendă — alege cea mai mică probă care observă comportamentul</summary>

- Derivă rezultatul așteptat dintr-o regulă, un invariant sau o referință independentă. Folosește un contraexemplu care eșuează din motivul urmărit.
- Păstrează în selecție browserul, dispozitivul sau buildul semnat când comportamentul depinde de el. Consemnează platforma și condițiile observate.
- Runnerul identifică testele rulate și verdictele lor. Raportul explică observațiile prin comparații și capturi.

</details>

| Nivel | Ce verifică | Exemplu |
| --- | --- | --- |
| Unitar | Un calcul sau o regulă deterministă | Whist verifică limitele de afișare ale mesei. [Card Table Core](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) |
| Componentă | Starea, persistența, proiecția UI sau adaptorul | Rentz reface o tactică salvată și o creditează o singură dată la repetarea comenzii. [Probe executabile](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_ExecutableTests.md) |
| Integrare | O limită dintre module sau servicii reale | J2 urmărește un eveniment sintetic prin Kafka și MySQL reale. Matricea arată separat probele de componentă MOCK și H2 încorporat. [Matricea Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) |
| Sanity pe platformă | O observație țintită pe platforma reală | Chess redeschide analiza unei partide după repornirea procesului aplicației instalate. [Game Review pe Android](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/android/apk-review.md#calificarea-android-a-analizei-partidei) |
| E2E | Un parcurs al utilizatorului prin aplicație | Shop urmărește cumpărarea din browser până la confirmarea comenzii. [Scenariile Shop](j8-parity.md#reguli-observabile) |

### Exemple din Whist și Chess

<details>
<summary>Probe focalizate și limite de platformă</summary>

| Comportament afectat | Probă focalizată | Când contează platforma |
| --- | --- | --- |
| Locurile sau cărțile se deplasează când se schimbă tura în Whist | Verifică limitele fixe ale locurilor și pozițiile așteptate ale cărților între stările controlate. Un loc deplasat arată dacă proba detectează regresia. [Continuitatea mesei](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) | Folosește profilul de ecran afectat când se schimbă compoziția nativă, dimensiunea fontului sau interacțiunea în browser. |
| Comenzile de rejucare restrâng tabla Chess | Verifică dacă o explicație lungă lasă pătratul tablei la dimensiunea alocată. [Testul de geometrie](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/src/test/java/ro/atf/chess/board/ReplayBoardLayoutTest.java) | Folosește profilul de randare afectat când se schimbă aspectul sau adaptorul de intrare. [Rejucare pe Android](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/android/android-replay.md#proba-compactă-de-release) |
| Analiza finală din Chess repetă o căutare salvată | Restaurează colectorul salvat și verifică dacă cere doar calculele rămase. [Strategia Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md#alegerea-nivelului) | Folosește proba semnată când afirmația privește APK-ul distribuit și furnizorul pe care îl include. [Game Review pe Android](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/android/apk-review.md#calificarea-android-a-analizei-partidei) |

</details>

### Mută o verificare la un nivel inferior

1. Păstrează datele de test, rezultatul așteptat independent și contraexemplul relevant. Consemnează selecția veche și pe cea care protejează acum comportamentul.
2. Rulează proba focalizată pe contractul de producție. Dă adaptoarelor echivalente aceeași intrare și compară fiecare rezultat cu aceeași așteptare.
3. Păstrează cea mai scurtă tranziție care mai cere platforma reală. Folosește un checkpoint legal când acoperă schimbarea și o partidă completă când afirmația depinde de ea. [Arhitectura testelor Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md#transferul-verificărilor)

### Compară execuțiile aceluiași contract

[Scenariile Shop și rezultatele așteptate](j8-parity.md#reguli-observabile) · [Dovezile aceleiași rulări](j8-parity.md#same-run-evidence)

<a id="contract-continuity"></a>

## Păstrează continuitatea dintre cod, teste și ghiduri

Urmărește același contract în implementare, în proba selectată și în ghidul proiectului responsabil.

| Ce se schimbă | Ce reverifici | Ce actualizezi |
| --- | --- | --- |
| Contractul sau declarația de build | Rulează proba focalizată pe comportamentul schimbat. Compară selecțiile și cerințele documentate cu configurația de build. | Aliniază ghidul la comportamentul, configurația și selecția reale. |
| Un test protejat sau un selector | Găsește controlul eligibil pentru baza și calea revizuite. Rulează selecția nativă cerută de proiect. [Revizuirea testelor J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) | Leagă schimbarea de rezultatul original și consemnează controlul în registrul proiectului. |
| Dovada sau contextul pe care îl reutilizezi | Identifică sursa, selecția executată și rezultatul. Compară intrările inițiale cu cele ale schimbării în curs de revizuire. | Păstrează citarea sursei, rezultatul nativ și condițiile de reutilizare. |

[Când putem reutiliza o dovadă](../../README.md#engineering-reuse) · [Exemplu — timeout-ul de navigare în C# Selenium](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#selenium-stalled-page)

## RAG și LangGraph

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cum ajung citările și rezultatul nativ în revizuire
    accDescr: RAG regăsește citări, iar LangGraph aduce contextul în revizuire. Rezultatul nativ furnizează dovada, iar politica proiectului guvernează decizia.
    Sources["Surse"] -.->|citări| Context["RAG · LangGraph"]
    Context -.->|orientează| Review["Revizuire"]
    Native["Rezultat nativ"] -->|susține| Review
    Review -->|fundamentează| Decision["Decizie"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legendă — ce susține decizia proiectului</summary>

- Controlul local indică selecția nativă pentru o schimbare protejată. [Registrele proiectelor](#test-change-registers)
- Săgețile întrerupte aduc context citat în revizuire. Proiectul confruntă rezultatul nativ cu selecția și decide dacă dovada respectă politica sa.

</details>

| Proiect | Revizuire sau reluare | Acceptare |
| --- | --- | --- |
| ATF TypeScript | La reluare, verifică sursa și inventarul dovezilor înainte și după proba nativă. | Verificatorul proiectului decide dacă dovada se califică. [Ghidul de reluare](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| Whist | Pilotul consultativ compară traseele înregistrate. Pilotul opțional de verdict reia etapele rămase. | Evaluatorul furnizează verdictul, iar responsabilul ediției decide promovarea. [Recuperarea verdictului Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| Chess | Pilotul compară ordinea probelor JVM și fișele rulărilor. `RECEIPTS_MATCHED` consemnează reconcilierea consultativă. | `ReleaseGate` califică ediția candidată și validează dovezile publicării. [Pilotul Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) · [Instrumentele de release](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#responsabilități) |

<a id="decide-ce-poți-reutiliza"></a>

### Reia o rulare de calificare

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Ce putem folosi dintr-o rulare salvată
    accDescr: Confruntă sursa, selecția și fișele păstrate cu checkpointul. Reutilizează rezultatul complet admis, reia proba rămasă sau revizuiește intrările care diferă.
    Saved["Checkpoint"] -->|compară| Inputs{"Intrări și fișe"}
    Inputs -->|dovadă admisă| Reuse["Reutilizează"]
    Inputs -->|de completat| Continue["Reia proba"]
    Inputs -->|diferențe| Review["Revizuiește"]
```

<details>
<summary>Legendă — ce înseamnă fiecare rezultat la reluare</summary>

| Observație | Acțiune |
| --- | --- |
| Intrările și fișele de etapă Whist coincid | Păstrează rularea originală. Reia de la prima etapă fără fișă, iar dacă lanțul e complet folosește verdictul deja admis. [Reluarea în Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| În Chess lipsește fișa unei rulări JVM planificate | `PENDING`. Completează proba planificată. |
| Fișa unei rulări Chess deja admise s-a schimbat sau a dispărut | `RECEIPTS_INVALID`. Reconciliază fișa originală înainte de a te baza pe ea. [Regulile Chess pentru checkpoint](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#pilotul-langgraph) |

Pentru o schimbare protejată, confirmă eligibilitatea controlului pentru domeniul revizuit.

</details>

## Dovezi și responsabili

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Urmărește ediția calificată până la rularea originală
    accDescr: Indexul identifică ediția și trimite la fișa rulării. Fișa leagă rularea de rezultatul nativ și de raport, când acesta există.
    Edition["Indexul ediției"] -->|trimite la| RunRecord["Fișa rulării"]
    RunRecord -->|identifică| Native["Rezultat nativ"]
    RunRecord -->|leagă| Report["Raport"]
```

<details>
<summary>Legendă — ce poți susține din dovezi</summary>

- Potrivește ediția, platforma și varianta cu rularea originală înainte să compari rezultatele.
- Rezultatul nativ consemnează cazurile executate și verdictele. Raportul explică observațiile prin comparațiile și capturile acelei rulări, când sunt disponibile.

</details>

### Închide auditul

- **Selecția.** Compară cazurile cerute și executate. Consemnează eșecurile, blocajele și cazurile nerulate, cu motivul lor.
- **Concordanța.** Leagă verdictele și observațiile de rularea originală. Numără o singură dată fiecare caz prezentat în rezultatul nativ și în raport. [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor)

## Verificări Atlas

| Când se schimbă Atlas | Verificare | Acceptare |
| --- | --- | --- |
| Se mută un link sau o secțiune | Deschide destinația și ancora fără autentificare. Verifică ambele ediții. | Ghidurile curente trimit la ramura proiectului. Dovezile istorice trimit la sursa care le-a produs. |
| Se schimbă o afirmație | Citește ghidul proiectului, sursa relevantă și rezultatul original. | Textul identifică comportamentul observat, selecția și condițiile. |
| Se schimbă o diagramă sau o traducere | Compară nodurile, legăturile și legenda. Verifică lectura pe ecran îngust. | Ambele ediții transmit aceleași relații și referințe. |
| Se schimbă selecția sau dovezile Shop | Compară comportamentul așteptat cu reperul Java. | [Comparația J8](j8-parity.md#latest-qualification) trimite la rezultatele corespunzătoare. |

[Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/practices/README_Atf_DocumentationBestPractices.md#diagrame-o-întrebare-o-perspectivă)

## Feedback pentru documentația ATF

În feedbackul proiectului responsabil, consemnează afirmația, sursa, observația care lipsește și verificarea care poate clarifica situația.
