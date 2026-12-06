# Strategia de testare Atlas

## Pe scurt

Atlas este harta publică a proiectelor, a contractelor de verificare și a dovezilor lor. În Atlas verificăm documentația și navigarea. Fiecare proiect își rulează testele și decide dacă rezultatul se califică.

[Atlas](../../README.md) · [Verificări Atlas](#verificări-atlas) · [Model comun de testare](#model-comun-de-testare) · [Exemple Whist și Chess](#exemple-din-whist-și-chess) · [RAG și LangGraph](#rag-și-langgraph) · [Dovezi și responsabili](#dovezi-și-responsabili)

## Verificări Atlas

| Când se schimbă Atlas | Verificare minimă | Acceptare |
| --- | --- | --- |
| Se mută un link, o secțiune sau o dovadă | Verifică destinațiile și ancorele în ambele ediții. Deschide destinațiile publice afectate. | Linkul duce la ghidul, artefactul sau rularea promisă. O pagină de autentificare sau rădăcina depozitului este insuficientă când linkul promite un fișier anume. |
| Se schimbă o dependență sau o afirmație despre teste | Citește ghidurile curente, configurația de build și testele relevante din proiectul responsabil. | Textul identifică responsabilul, perimetrul verificat și precondițiile care influențează rezultatul. |
| Se schimbă o diagramă sau o ediție lingvistică | Compară relațiile dintre noduri, destinațiile și legenda în cele două ediții. Verifică lectura pe ecran îngust. | Diagrama și legenda transmit aceleași relații. Cititorul poate urmări explicația cu diagrama pliată. |

Rulează întâi `git diff --check` în fiecare checkout. Aplică regulile J0 de structură, proză, diagrame și legături, apoi verifică afirmațiile afectate în proiectele responsabile. Verificarea Atlas are perimetru editorial, iar execuția aplicațiilor are loc în proiectele indicate. [Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

## Model comun de testare

Pornește de la comportamentul care poate fi afectat. Alege cel mai mic test care îl poate observa și derivă rezultatul așteptat dintr-o regulă, un invariant sau o referință independentă.

```mermaid
%%{init: {"flowchart":{"rankSpacing":20,"nodeSpacing":20,"padding":8,"diagramPadding":28}}}%%
flowchart LR
    accTitle: Alegerea verificării după comportamentul afectat
    accDescr: O schimbare selectează un test focalizat sau o probă de platformă. Runnerul consemnează ce dovedește fiecare probă.
    Risk["Comportament afectat"] -->|selectează| Focus["Test focalizat"]
    Risk -->|poate cere| Platform["Probă pe platformă"]
    Focus -->|consemnează| Evidence["Rezultat nativ"]
    Platform -->|consemnează| Evidence
```

<details>
<summary><strong>Legendă — ce observă fiecare traseu</strong></summary>

- **Testul focalizat** folosește o regulă, o poziție, o tranziție sau o intrare de adaptor controlată. Pune lângă cazul valid un contraexemplu care distinge defectul.
- **Proba pe platformă** observă intrarea reală, randarea, repornirea procesului ori actualizarea la o versiune semnată. Păstrează scenariul scurt și declară browserul, dispozitivul sau buildul verificat.
- **Rezultatul nativ** consemnează comportamentul așteptat și observat, verdictul și perimetrul lui. Raportul prezintă această dovadă.

</details>

| Nivel | Ce verifică | Exemplu |
| --- | --- | --- |
| Unitar | O regulă sau un calcul determinist | O poziție Chess refuză mutarea care își lasă propriul rege în șah. |
| Componentă | Starea, persistența, proiecția UI, adaptorul sau raportarea | Jurnalul Rentz reface o tactică încheiată și păstrează o singură creditare la repetarea comenzii. |
| Integrare | O limită dintre module reale, o punte sau o capabilitate externă | O rulare Shop confruntă identitățile testelor native cu comparațiile primite de puntea de raportare. |
| Sanity sau E2E pe platformă | Interacțiunea reală în browser, lifecycle Android, accesibilitate, randare sau publicare | O probă Android redeschide jocul salvat după repornirea procesului. |
| Guvernanță | Limite de sursă, documentație, selecția testelor sau admiterea dovezilor | Poarta refuză un receipt modificat al cărui hash diferă de înregistrarea admisă. |

La portarea unui contract Shop, compară scenariul, rezultatul așteptat, fixture-ul și platforma declarată de fiecare runner. Compară Playwright și Selenium pe selecția comună. Păstrează partidele complete și benchmarkurile AI pentru întrebările care depind de rezultatul final și declară separat intrările, bugetul și populația măsurată.

## Exemple din Whist și Chess

Whist pornește de la modul și nivelul de testare. Chess indexează probele și după parcursul jucătorului. Folosește ambele perspective ca să ajungi de la un defect observat pe ecran la cel mai mic caz care îl poate reproduce.

| Comportament afectat | Verificare minimă | Când adaugi o probă pe platformă |
| --- | --- | --- |
| Chenarele sau cărțile se deplasează când se schimbă tura în Whist | Trimite aceleași stări publice ale mesei către componenta de prezentare. Verifică poziția fixă a chenarelor și amplasarea cărților de-a lungul tranziției. Whist mută un chenar cu un pixel sau îl elimină pentru a demonstra că oracolul comun respinge schimbarea. [Continuitatea mesei](https://github.com/crististefanita/whist/blob/0ff073cb309b5c7d455ec8517ab2264bcd212b92/docs/testing/components/ATF_TableContinuity.md) | Observă un profil de ecran afectat când se schimbă compoziția nativă, dimensiunea fontului sau interacțiunea în browser. |
| Comenzile de reluare restrâng tabla Chess | Folosește un ecran compact și mărește textul explicației. Verifică dacă tabla rămâne pătrată și își păstrează dimensiunea alocată. Pornește de la `ReplayBoardLayoutTest#longExplanationsCannotReallocateTheMeasuredSquare`. [Strategia Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Deschide reluarea pe profilul afectat când se schimbă resursele native sau tratarea interacțiunii. |
| Analiza finală din Chess reia o căutare salvată | Restaurează analiza salvată și verifică dacă solicită doar calculele rămase. O cerere repetată pentru un calcul deja terminat trebuie să pice testul. [Strategia Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Rulează proba semnată când verifici repornirea procesului sau furnizorul livrat în APK. |

### Compară execuțiile aceluiași contract

ATF J8 rulează aceleași scenarii Shop cu Playwright și Selenium. Confruntă clasa, metoda, revizia sursei și perimetrul declarat înainte de a compara rezultatele. Citește rezultatul nativ al fiecărui motor și folosește Extent ca să găsești comparațiile care îl susțin. [Strategia J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes)

### Mută o verificare la un nivel inferior

1. Păstrează datele de test, rezultatul așteptat stabilit independent și un caz negativ care eșuează din motivul urmărit. Consemnează identificatorii selecțiilor veche și nouă pentru revizuire.
2. Rulează noua verificare pe codul de producție. Dacă două adaptoare implementează același contract, dă-le aceeași intrare și compară ieșirea fiecăruia cu rezultatul așteptat.
3. Păstrează cea mai scurtă tranziție care mai cere platforma reală. Pentru scor sau reluare, pornește dintr-un checkpoint legal când acesta verifică același comportament. Folosește o partidă completă când verifici integritatea întregii partide sau forța de joc. [Arhitectura testelor Whist](https://github.com/crististefanita/whist/blob/0ff073cb309b5c7d455ec8517ab2264bcd212b92/docs/testing/ATF_Architecture.md#moving-the-checks-from-e2e-to-components)

## RAG și LangGraph

RAG recuperează contextul proiectului cu citări. LangGraph poate consemna starea revizuirii și coordona reluarea ei. Verificările proiectului furnizează rezultatul folosit la acceptanță.

```mermaid
%%{init: {"flowchart":{"rankSpacing":20,"nodeSpacing":20,"padding":8,"diagramPadding":28}}}%%
flowchart LR
    accTitle: Revizuire consultativă și calificare nativă
    accDescr: Traseul consultativ leagă sursa Git de un checkpoint. Rezultatele native ajung direct la responsabilul acceptanței.
    Source["Sursă Git fixată"] -->|prin RAG| Checkpoint["Checkpoint LangGraph"]
    Checkpoint -.->|informează| Decision["Decizia proiectului"]
    Native["Verificare nativă"] -->|furnizează| Decision
```

<details>
<summary><strong>Legendă — cine deține decizia</strong></summary>

- **Săgețile continue** arată cum circulă sursa, starea revizuirii și rezultatele native. **Săgeata întreruptă** arată contribuția consultativă la decizia de acceptare.
- **La reluare**, confruntă sursa fixată și dovezile legate de checkpoint. O intrare schimbată cere o nouă revizuire sau o nouă rulare, conform contractului proiectului.
- **Acceptanța** citește documentele și rezultatele native care dețin verdictul. Un checkpoint reușit atestă verificările efectuate de acel flux.

</details>

| Proiect | Ce produce fluxul | Cine decide acceptanța |
| --- | --- | --- |
| Whist Lab | Pilotul opțional compară traseele. Recuperarea opțională a verdictului coordonează etapele existente de admitere și evaluare după validarea rulării și a recepțiilor. | Runnerul nativ deține execuția, iar evaluatorul existent deține verdictul de release. [Orchestrarea Whist](https://github.com/crististefanita/whist/blob/main/docs/testing/execution/ATF_QualificationExecution.md#orchestration-and-the-langgraph-adoption-gate) |
| ATF TypeScript | Checkpointul leagă citările Git și dovezile. Reluarea revalidează intrările și returnează rezultatul verificatorului nativ. | Verificatorul nativ furnizează `PASS` sau `BLOCKED`. [Contractul RAG și al revizuirii](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md#langgraph-review) |
| Chess Lab | Pilotul reconciliază planul JVM ordonat și receipt-urile. `RECEIPTS_MATCHED` descrie reconcilierea consultativă. | `ReleaseGate` deține calificarea și publicarea. [Pilotul LangGraph Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

### Reia o rulare de calificare

Un checkpoint consemnează ce se poate relua. Fiecare proiect revalidează dovezile cerute de propriul proces de calificare.

- **Whist** leagă recuperarea de manifestul sursei, inventarul release-ului și indexul edițiilor. Pilotul LangGraph compară traseele. Recuperarea opțională pornește etapele existente de admitere și verdict.
- **Chess** compară planul JVM ordonat cu recepțiile și lasă calificarea în seama `ReleaseGate`. [Execuție și recuperare în Whist](https://github.com/crististefanita/whist/blob/0ff073cb309b5c7d455ec8517ab2264bcd212b92/docs/testing/execution/ATF_QualificationExecution.md#orchestration-and-the-langgraph-adoption-gate) · [Procesul de release Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/release/README.md#langgraph-pilot)

```mermaid
%%{init: {"flowchart":{"rankSpacing":20,"nodeSpacing":20,"padding":8,"diagramPadding":28}}}%%
flowchart LR
    accTitle: Recuperarea din checkpoint
    accDescr: Recuperarea verifică intrările și recepțiile anterioare. Dovezile compatibile lasă de executat doar lucrul rămas. O diferență se tratează după politica proiectului.
    Checkpoint["Checkpoint"] -->|revalidează| Review["Intrări și recepții"]
    Review -->|coincid| Resume["Reia lucrul rămas"]
    Review -->|diferă| Policy["Aplică politica proiectului"]
```

<details>
<summary><strong>Legendă — când se pot reutiliza dovezile</strong></summary>

- **Revalidarea** confruntă sursa, selecția și recepțiile originale cu contextul salvat.
- **Potrivirea** păstrează recepțiile acceptate cu identitatea rulării originale și permite reluarea lucrului rămas.
- **Diferența** cere un plan nou sau un verdict de blocare, conform politicii proiectului. Verificările native stabilesc dacă ediția se califică.

</details>

## Dovezi și responsabili

Citește rezultatul nativ înaintea prezentării. Confruntă commitul Git, selecția, mediul și identitatea rulării. Pentru un release, verifică și artefactul testat împreună cu hash-ul lui.

| Dovadă | Ce stabilește |
| --- | --- |
| Rezultat nativ și receipt de execuție | Cazurile cerute și rulate, condițiile, verdictele și omisiunile consemnate. |
| Extent și capturi | Comparațiile așteptat/observat și imaginile înregistrate în rulare. Raportul trebuie să ducă la dovada originală. |
| Ediție publicată | Catalogul sau manifestul identifică artefactul calificat și dovezile lui. O rulare ulterioară pe sursă își păstrează propria identitate. |

### Închide auditul

| Întrebare | Verificare |
| --- | --- |
| Au rulat verificările cerute? | Compară identificatorii cazurilor cerute și executate. Consemnează blocajele și omisiunile împreună cu motivul. |
| Raportul reprezintă acea rulare? | Confruntă recepția, hash-ul raportului și rezultatele cazurilor. Deschide HTML-ul publicat și verifică accesul la comparații, detalii și capturile originale promise. [Auditul unui motor J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/Results.md#read-one-engine-report) |
| Artefactul publicat este cel calificat? | Urmează indexul de release până la artefactul și recepția exacte. Confirmă hash-ul, platforma și varianta pentru care s-a consemnat rezultatul. |

Reconstruirea raportului păstrează identitatea execuției originale. Numără o singură dată cazul care apare în mai multe prezentări ale aceleiași rulări. Înregistrează explicit eșecurile, blocajele și verificările nerulate.

| Proiect | Alege ce să rulezi | Auditează rezultatul |
| --- | --- | --- |
| Whist | [Strategie și hartă de selecție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Dovezi de release](https://github.com/crististefanita/whist/blob/main_RO/release/README.md) |
| Rentz | [Strategie și niveluri de verificare](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Catalogul de release](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| Chess | [Strategie după parcursul jucătorului](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Catalogul de release](https://github.com/crististefanita/chess/blob/main_RO/release/README.md) |
| ATF Shop | [J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) | [Indexul de rapoarte J8](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) · [Contractul de raportare C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF-PY | [Strategie de testare](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) | [Rapoarte Extent și proveniență](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |
