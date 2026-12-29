# Strategia de testare Atlas

<a id="model-comun-de-testare"></a>
<a id="pe-scurt"></a>

Alege nivelul de testare în funcție de comportamentul pe care trebuie să-l observi și păstrează rezultatul rulării.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":8,"padding":3,"diagramPadding":14}}}%%
flowchart LR
    accTitle: Alegerea probei după comportamentul afectat
    accDescr: Alege un test focalizat pentru un contract izolabil sau o probă pe platforma reală când comportamentul depinde de ea. Rularea încheiată are propriul rezultat nativ.
    Boundary{"Nivel?"} -->|izolabil| Focus["Test focalizat"]
    Boundary -->|platformă| Platform["Probă reală"]
    Focus -->|produce| Result["Rezultat"]:::result
    Platform -->|produce| Result
    classDef result fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legendă — alegerea nivelului de testare</summary>

- Derivă rezultatul așteptat dintr-o regulă, un invariant sau o referință independentă. Folosește un contraexemplu care eșuează din motivul urmărit.
- Păstrează în selecție browserul, dispozitivul sau buildul semnat când comportamentul depinde de el. Consemnează platforma și condițiile observate.
- Runnerul identifică testele rulate și verdictele lor. Raportul explică observațiile prin comparații și capturi.

</details>

[Niveluri de testare](#niveluri-de-testare) · [Verifică schimbarea](#contract-continuity) · [Reia calificarea](#reia-o-rulare-de-calificare) · [Urmărește dovada](#dovezi-și-responsabili)

<a id="project-test-index"></a>
<a id="test-change-registers"></a>

## Strategii și matrice de testare pe proiecte

Consultă [tabelul proiectelor](../../README.md#project-test-index) pentru strategia de testare, dovezile și registrul fiecărui responsabil.

## Niveluri de testare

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

- **Contract sau configurație de build.** Actualizează împreună codul, așteptările testelor și ghidul proiectului. Verifică cerințele și selecția documentate în configurația de build, apoi rulează proba focalizată.
- **Test protejat sau selector.** Folosește controlul eligibil pentru baza și calea revizuite. Rulează selecția nativă cerută și leagă controlul de rezultatul original în registru. [Revizuirea testelor J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review)
- **Reutilizarea dovezii.** Verifică dacă sursa, selecția executată și intrările relevante susțin aceeași afirmație. [Când putem reutiliza o dovadă](../../README.md#engineering-reuse)

[Exemplul din catalogul Shop](j8-parity.md#aliniază-codul-testele-și-ghidul)

## RAG și LangGraph

RAG găsește sursele relevante, LangGraph le aduce în revizuire, iar proiectul aplică regula de acceptare rezultatului nativ.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":10,"rankSpacing":4,"padding":3,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Cum ajung citările și rezultatul nativ în revizuire
    accDescr: RAG regăsește citări, iar LangGraph aduce contextul în revizuire. Rezultatul nativ furnizează dovada, iar politica proiectului guvernează decizia.
    subgraph Context [Surse citate]
        direction TB
        Retriever["RAG"] -.->|citări| Coordinator["LangGraph"]
    end
    Context -.->|context| Review["Revizuire"]
    Native["Rezultat nativ"] -->|dovadă| Review
    Review -->|susține| Decision["Decizie"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Retriever,Coordinator advisory
```

<details>
<summary>Legendă — ce susține decizia proiectului</summary>

- **Săgeți întrerupte.** Contextul citat ajută proiectul să interpreteze rezultatul în timpul revizuirii.
- **Săgeți continue.** Proiectul confruntă rezultatul nativ cu selecția cerută înainte de a aplica regula de acceptare.
- **Schimbări protejate.** Controlul local precizează selecția nativă cerută.

</details>

[Registrele proiectelor](../../README.md#test-change-registers)

| Proiect | Revizuire sau reluare | Acceptare |
| --- | --- | --- |
| ATF TypeScript | La reluare, verifică sursa și inventarul dovezilor înainte și după proba nativă. | Verificatorul proiectului decide dacă dovada se califică. [Ghidul de reluare](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| Whist | Pilotul consultativ compară traseele înregistrate. Pilotul opțional de verdict reia etapele rămase. | Evaluatorul furnizează verdictul, iar responsabilul ediției decide promovarea. [Recuperarea verdictului Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| Chess | Pilotul compară ordinea probelor JVM și fișele rulărilor. `RECEIPTS_MATCHED` consemnează reconcilierea consultativă. | `ReleaseGate` califică ediția candidată și validează dovezile publicării. [Pilotul Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) · [Instrumentele de release](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#responsabilități) |

<a id="decide-ce-poți-reutiliza"></a>

### Reia o rulare de calificare

Compară sursa, selecția și fișele rulării cu checkpointul înainte să decizi ce poți reutiliza sau relua.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":10,"rankSpacing":4,"padding":3,"diagramPadding":36}}}%%
flowchart LR
    accTitle: Ce putem folosi dintr-o rulare salvată
    accDescr: Confruntă sursa, selecția și fișele păstrate cu checkpointul. Reutilizează rezultatul complet admis, reia proba rămasă sau revizuiește intrările care diferă.
    Saved["Checkpoint"] -->|compară| Inputs("Stare")
    Inputs -->|admisă| Reuse["Reutilizare"]
    Inputs -->|restantă| Continue["Reluare"]
    Inputs -->|diferă| Review["Revizuire"]
```

<details>
<summary>Legendă — ce înseamnă fiecare rezultat la reluare</summary>

| Observație | Acțiune |
| --- | --- |
| Intrările și fișele de etapă Whist coincid | Păstrează rularea originală. Reia de la prima etapă fără fișă, iar dacă lanțul e complet folosește verdictul deja admis. |
| În Chess lipsește fișa unei rulări JVM planificate | `PENDING`. Completează proba planificată. |
| Fișa unei rulări Chess deja admise s-a schimbat sau a dispărut | `RECEIPTS_INVALID`. Reconciliază fișa originală înainte de a te baza pe ea. |

Pentru o schimbare protejată, confirmă eligibilitatea controlului pentru domeniul revizuit.

</details>

[Reluarea în Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) · [Regulile Chess pentru checkpoint](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#pilotul-langgraph)

## Dovezi și responsabili

Pornește de la ediția calificată și urmărește fișa rulării până la rezultatul nativ și la raport, când acesta este disponibil.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":8,"padding":3,"diagramPadding":36}}}%%
flowchart LR
    accTitle: Urmărește ediția calificată până la rularea originală
    accDescr: Indexul identifică ediția și trimite la fișa rulării. Fișa leagă rularea de rezultatul nativ și de raport, când acesta există.
    Edition["Index"] -->|trimite| RunRecord["Fișa rulării"]
    RunRecord -->|arată| Native["Rezultat nativ"]:::result
    RunRecord -->|leagă| Report["Raport"]
    classDef result fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legendă — ce poți susține din dovezi</summary>

- Potrivește ediția, platforma și varianta cu rularea originală înainte să compari rezultatele.
- Rezultatul nativ consemnează cazurile executate și verdictele. Raportul explică observațiile prin comparațiile și capturile acelei rulări, când sunt disponibile.

</details>

### Închide auditul

- **Selecția.** Compară cazurile cerute și executate. Consemnează eșecurile, blocajele și cazurile nerulate, cu motivul lor.
- **Concordanța.** Leagă verdictele și observațiile de rularea originală. Numără o singură dată fiecare caz prezentat în rezultatul nativ și în raport.

[Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor)

## Verificări Atlas

**Ordinea secțiunilor cu diagramă.** Context scurt fără linkuri → diagramă → legendă închisă implicit imediat sub ea → linkuri de detaliu.

| Când se schimbă Atlas | Verificare | Acceptare |
| --- | --- | --- |
| Se mută un link sau o secțiune | Deschide destinația și ancora fără autentificare. Verifică ambele ediții. | Ghidurile curente trimit la ramura proiectului. Dovezile istorice trimit la sursa care le-a produs. |
| Se schimbă o afirmație | Citește ghidul proiectului, sursa relevantă și rezultatul original. | Textul identifică comportamentul observat, selecția și condițiile. |
| Se schimbă o diagramă sau o traducere | Compară nodurile, legăturile și legenda. Verifică lectura pe ecran îngust. | Ambele ediții transmit aceleași relații și referințe. |
| Se schimbă selecția sau dovezile Shop | Compară comportamentul așteptat cu reperul Java. | [Comparația J8](j8-parity.md#latest-qualification) trimite la rezultatele corespunzătoare. |

[Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/practices/README_Atf_DocumentationBestPractices.md#diagrame-o-întrebare-o-perspectivă)

## Feedback pentru documentația ATF

În feedbackul proiectului responsabil, consemnează afirmația, sursa, observația care lipsește și verificarea care poate clarifica situația.
