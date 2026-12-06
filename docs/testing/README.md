# Strategia de testare Atlas

## Pe scurt

Atlas este harta publică a proiectelor, a contractelor de verificare și a dovezilor lor. În Atlas verificăm documentația și navigarea. Fiecare proiect își rulează testele și decide dacă rezultatul se califică.

[Atlas](../../README.md) · [Verificări Atlas](#verificări-atlas) · [Model comun de testare](#model-comun-de-testare) · [RAG și LangGraph](#rag-și-langgraph) · [Dovezi și responsabili](#dovezi-și-responsabili)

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
| ATF TypeScript | Checkpointul leagă citările Git și dovezile. Reluarea revalidează intrările și returnează rezultatul verificatorului nativ. | Verificatorul nativ furnizează `PASS` sau `BLOCKED`. [Contractul RAG și al revizuirii](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md#langgraph-review) |
| Chess Lab | Pilotul reconciliază planul JVM ordonat și receipt-urile. `RECEIPTS_MATCHED` descrie reconcilierea consultativă. | `ReleaseGate` deține calificarea și publicarea. [Pilotul LangGraph Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

## Dovezi și responsabili

Citește rezultatul nativ înaintea prezentării. Confruntă commitul Git, selecția, mediul și identitatea rulării. Pentru un release, verifică și artefactul testat împreună cu hash-ul lui.

| Dovadă | Ce stabilește |
| --- | --- |
| Rezultat nativ și receipt de execuție | Cazurile cerute și rulate, condițiile, verdictele și omisiunile consemnate. |
| Extent și capturi | Comparațiile așteptat/observat și imaginile înregistrate în rulare. Raportul trebuie să ducă la dovada originală. |
| Ediție publicată | Catalogul sau manifestul identifică artefactul calificat și dovezile lui. O rulare ulterioară pe sursă își păstrează propria identitate. |

Reconstruirea raportului păstrează identitatea execuției originale. Numără o singură dată cazul care apare în mai multe prezentări ale aceleiași rulări. Înregistrează explicit eșecurile, blocajele și verificările nerulate.

| Proiect | Alege ce să rulezi | Auditează rezultatul |
| --- | --- | --- |
| Whist | [Strategie și hartă de selecție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Dovezi de release](https://github.com/crististefanita/whist/blob/main_RO/release/README.md) |
| Rentz | [Strategie și niveluri de verificare](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Catalogul de release](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| Chess | [Strategie după parcursul jucătorului](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Catalogul de release](https://github.com/crististefanita/chess/blob/main_RO/release/README.md) |
| ATF Shop | [J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) | [Indexul de rapoarte J8](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) · [Contractul de raportare C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF-PY | [Strategie de testare](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) | [Rapoarte Extent și proveniență](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |
