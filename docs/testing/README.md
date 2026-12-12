# Strategia de testare Atlas

## Pe scurt

Alege o probă, reia o calificare sau urmărește dovezile unei ediții publicate.

[Indexul proiectelor](../../README.md#testing-and-governance) · [Model de testare](#model-comun-de-testare) · [Verifică schimbarea](#contract-continuity) · [Exemple](#exemple-din-whist-și-chess) · [RAG și LangGraph](#rag-și-langgraph) · [Dovezi](#dovezi-și-responsabili)

## Verificări Atlas

Folosește [indexul proiectelor](../../README.md#testing-and-governance) pentru a găsi matricea, strategia, dovezile și registrul fiecărui proiect.

| Când se schimbă Atlas | Verificare | Acceptare |
| --- | --- | --- |
| Se mută un link sau o secțiune | Deschide destinația și ancora fără autentificare. Verifică ambele ediții. | Ghidurile curente trimit la ramura proiectului. Dovezile istorice trimit la sursa care le-a produs. |
| Se schimbă o afirmație | Citește ghidul proiectului, sursa relevantă și rezultatul original. | Textul identifică comportamentul observat, selecția și condițiile. |
| Se schimbă o diagramă sau o traducere | Compară nodurile, legăturile și legenda. Verifică lectura pe ecran îngust. | Ambele ediții transmit aceleași relații și referințe. |
| Se schimbă selecția sau dovezile Shop | Compară comportamentul așteptat cu reperul Java. | [Comparația J8](j8-parity.md#latest-qualification) trimite la rezultatele corespunzătoare. |

[Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/practices/README_Atf_DocumentationBestPractices.md#diagrame-o-întrebare-o-perspectivă)

<a id="contract-continuity"></a>

### Păstrează continuitatea dintre cod, teste și ghiduri

Urmărește același contract în implementare, în proba selectată și în ghidul proiectului responsabil.

| Ce se schimbă | Ce reverifici | Ce actualizezi |
| --- | --- | --- |
| Contractul sau declarația de build | Rulează proba focalizată pe comportamentul schimbat. J3 confruntă și matricea cu declarațiile Maven și JDK. [Verificările de documentație J3](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/README.md#shared-documentation-governance) | Aliniază ghidul la comportamentul, configurația și selecția reale. |
| Un test protejat sau un selector | Găsește controlul eligibil pentru baza și calea revizuite. Rulează selecția nativă cerută de proiect. [Revizuirea testelor J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) | Leagă schimbarea de rezultatul original și consemnează controlul în registrul proiectului. |
| Dovada sau contextul pe care îl reutilizezi | Verifică din nou domeniul și sursa rulării. La reluare, TypeScript confruntă sursa și inventarul dovezilor înainte și după proba nativă. [Reluarea în TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) | Păstrează citarea sursei, rezultatul care susține afirmația și condițiile de reutilizare. |

După o schimbare limitată la fișiere Markdown din `docs/`, Rentz verifică recipisa originală și compară intrările Gradle înainte să reutilizeze XML-ul JVM. Gradle rulează din nou testele dacă intrările diferă. [Reutilizarea dovezilor în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

[Exemplu — timeout-ul de navigare în C# Selenium](j8-runner-parity.md#de-la-idee-la-o-schimbare-atf-verificată)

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

Admiterea dovezilor ține de guvernanță. Verificatorul C# respinge un rezultat nativ care aparține altei rulări. [Controalele pentru dovezi NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-governance/src/test/NativeRunEvidenceTests.cs)

## Exemple din Whist și Chess

| Comportament afectat | Probă focalizată | Când contează platforma |
| --- | --- | --- |
| Locurile sau cărțile se deplasează când se schimbă tura în Whist | Verifică limitele fixe ale locurilor și pozițiile așteptate ale cărților între stările controlate. Un loc deplasat arată dacă proba detectează regresia. [Continuitatea mesei](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) | Folosește profilul de ecran afectat când se schimbă compoziția nativă, dimensiunea fontului sau interacțiunea în browser. |
| Comenzile de rejucare restrâng tabla Chess | Verifică dacă o explicație lungă lasă pătratul tablei la dimensiunea alocată. [Testul de geometrie](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/src/test/java/ro/atf/chess/board/ReplayBoardLayoutTest.java) | Folosește profilul de randare afectat când se schimbă aspectul sau adaptorul de intrare. [Rejucare pe Android](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/android/android-replay.md#proba-compactă-de-release) |
| Analiza finală din Chess repetă o căutare salvată | Restaurează colectorul salvat și verifică dacă cere doar calculele rămase. [Strategia Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md#alegerea-nivelului) | Folosește proba semnată când afirmația privește APK-ul distribuit și furnizorul pe care îl include. [Game Review pe Android](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/android/apk-review.md#calificarea-android-a-analizei-partidei) |

### Mută o verificare la un nivel inferior

1. Păstrează datele de test, rezultatul așteptat independent și contraexemplul relevant. Consemnează selecția veche și pe cea care protejează acum comportamentul.
2. Rulează proba focalizată pe contractul de producție. Dă adaptoarelor echivalente aceeași intrare și compară fiecare rezultat cu aceeași așteptare.
3. Păstrează cea mai scurtă tranziție care mai cere platforma reală. Folosește un checkpoint legal când acoperă schimbarea și o partidă completă când afirmația depinde de ea. [Arhitectura testelor Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md#transferul-verificărilor)

### Compară execuțiile aceluiași contract

[Scenariile Shop și rezultatele așteptate](j8-parity.md#reguli-observabile) · [Rezultate native și rapoarte](j8-runner-parity.md)

## RAG și LangGraph

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: De la o schimbare protejată la decizia proiectului
    accDescr: Baza și calea revizuite identifică un control. Controlul indică proba nativă, iar rezultatul susține decizia proiectului. LangGraph poate semnala lipsuri folosind contextul revizuit.
    Scope["Bază și cale"] -->|identifică| Control["Control local"]
    Control -->|cere| Native["Probă nativă"]
    Native -->|susține| Decision["Decizia proiectului"]
    Scope -.->|oferă context| Review["LangGraph"]
    Review -.->|semnalează lipsuri| Decision
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legendă — ce susține decizia proiectului</summary>

- Controlul eligibil leagă calea protejată de selecție și de proba cerută. [Registrele proiectelor](../../README.md#test-change-registers)
- Proiectul confruntă rezultatul original cu selecția. Traseul întrerupt indică observațiile consultative din contextul revizuit.

</details>

| Proiect | Revizuire sau reluare | Acceptare |
| --- | --- | --- |
| ATF TypeScript | La reluare, verifică sursa și inventarul dovezilor înainte și după proba nativă. | Verificatorul proiectului decide dacă dovada se califică. [Ghidul de reluare](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| Whist | Pilotul consultativ compară traseele înregistrate. Pilotul opțional de verdict reia etapele rămase. | Evaluatorul furnizează verdictul, iar responsabilul ediției decide promovarea. [Recuperarea verdictului Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| Chess | Pilotul compară planul JVM ordonat și recipisele. `RECEIPTS_MATCHED` consemnează reconcilierea consultativă. | `ReleaseGate` califică ediția candidată și validează dovezile publicării. [Pilotul Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) · [Instrumentele de release](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#responsabilități) |

<a id="decide-ce-poți-reutiliza"></a>

### Reia o rulare de calificare

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Ce se poate reutiliza după o pauză
    accDescr: Confruntă sursa, selecția și recipisele cu checkpointul. Reutilizează rezultatul admis, completează proba rămasă sau revizuiește diferența în proiect.
    Saved["Checkpoint"] -->|confruntă| Inputs{"Sursă și recipise"}
    Inputs -->|admise| Resume["Reia lucrul rămas"]
    Inputs -->|în așteptare| Complete["Completează proba"]
    Inputs -->|schimbate| Review["Revizuiește diferența"]
```

<details>
<summary>Legendă — ce înseamnă fiecare rezultat la reluare</summary>

| Observație | Acțiune |
| --- | --- |
| Intrările și recipisele de etapă Whist coincid | Păstrează rularea originală. Reia de la prima etapă fără recipisă, iar dacă lanțul e complet folosește verdictul deja admis. [Reluarea în Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| În Chess încă lipsește o recipisă JVM planificată | `PENDING`. Completează proba planificată. |
| O recipisă Chess deja admisă s-a schimbat sau a dispărut | `RECEIPTS_INVALID`. Reconciliază recipisa originală înainte de a te baza pe ea. [Regulile Chess pentru checkpoint](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#pilotul-langgraph) |

Pentru o schimbare protejată, confirmă eligibilitatea controlului pentru domeniul revizuit.

</details>

## Dovezi și responsabili

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Urmărește ediția calificată până la rularea originală
    accDescr: Indexul identifică ediția și trimite la recipisă. Recipisa leagă rularea de rezultatul nativ și de raport, când acesta există.
    Edition["Indexul ediției"] -->|trimite la| Receipt["Recipisa rulării"]
    Receipt -->|identifică| Native["Rezultat nativ"]
    Receipt -->|leagă| Report["Raport"]
```

<details>
<summary>Legendă — ce poți susține din dovezi</summary>

- Potrivește ediția, platforma și varianta cu rularea originală înainte să compari rezultatele.
- Rezultatul nativ consemnează cazurile executate și verdictele. Raportul explică observațiile prin comparațiile și capturile acelei rulări, când sunt disponibile.

</details>

### Închide auditul

| Întrebare | Verificare |
| --- | --- |
| Au rulat cazurile selectate? | Compară identitățile cazurilor cerute și executate. Consemnează eșecurile, blocajele și cazurile nerulate, cu motivul lor. |
| Raportul și rezultatul nativ coincid? | Potrivește verdictele, comparațiile și capturile originale cu rularea. Numără o singură dată fiecare caz prezentat în mai multe forme. [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) |

## Feedback pentru documentația ATF

În feedbackul proiectului responsabil, consemnează afirmația, sursa, observația care lipsește și verificarea care poate clarifica situația.
