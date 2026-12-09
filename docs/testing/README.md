# Strategia de testare Atlas

## Pe scurt

Atlas este harta publică a proiectelor, a contractelor de verificare și a dovezilor lor. În Atlas verificăm documentația și navigarea. Fiecare proiect își rulează testele și decide dacă rezultatul se califică.

[Atlas](../../README.md) · [Paritate ATF-J8](j8-parity.md#latest-qualification) · [Verificări Atlas](#verificări-atlas) · [Model comun de testare](#model-comun-de-testare) · [Exemple Whist și Chess](#exemple-din-whist-și-chess) · [RAG și LangGraph](#rag-și-langgraph) · [Dovezi și responsabili](#dovezi-și-responsabili)

## Verificări Atlas

Atlas trimite la secțiunile din README-urile proiectelor responsabile pentru implementare și dovezi. În indexul de testare, trimite direct la `ATF_TestingStrategy.md` pentru perimetru și acceptare și la `ATF_TestingGuide.md` pentru matrice, comenzi și citirea dovezilor. Păstrează Artefacte la final și leagă un dosar public de rapoarte, un index de dovezi sau de suite executabile. Verifică destinațiile și ancorele în ambele ediții.

| Când se schimbă Atlas | Verificare minimă | Acceptare |
| --- | --- | --- |
| Se mută un link, o secțiune sau o dovadă | Verifică destinațiile și ancorele în ambele ediții. Deschide destinațiile publice afectate. | Secțiunea README explică afirmația și indică dovada în proiectul responsabil. |
| Se schimbă o dependență sau o afirmație despre teste | Citește ghidurile curente, configurația de build și testele relevante din proiectul responsabil. | Textul identifică responsabilul, perimetrul verificat și precondițiile care influențează rezultatul. |
| Se schimbă o diagramă sau o ediție lingvistică | Compară relațiile dintre noduri, destinațiile și legenda în cele două ediții. Verifică lectura pe ecran îngust. | Diagrama și legenda transmit aceleași relații. Cititorul poate urmări explicația cu diagrama pliată. |
| Se schimbă contractul Shop sau perimetrul unui raport | Recompară identitățile și regulile observabile cu manifestul Java, apoi verifică selecția nativă pe fiecare motor. | Actualizează commiturile, notele și dovezile în [auditul J8](j8-parity.md#latest-qualification). |

Scrie ghidurile astfel încât să fie valabile între rulări. Citează dovezile prin revizia producătoare și selecție. Păstrează datele și identificatorii rulărilor în dovezile de calificare.

Rulează întâi `git diff --check` în fiecare checkout. Aplică regulile J0 de structură, proză, diagrame și legături, apoi verifică afirmațiile afectate în proiectele responsabile. Verificarea Atlas are perimetru editorial, iar execuția aplicațiilor are loc în proiectele indicate. [Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

## Model comun de testare

Pornește de la comportamentul care poate fi afectat. Alege cel mai mic test care îl poate observa și derivă rezultatul așteptat dintr-o regulă, un invariant sau o referință independentă.

![Alegerea verificării după comportamentul afectat](../diagrams/test-selection.svg)

<details>
<summary>Legendă — ce observă fiecare traseu</summary>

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
| Guvernanță | Limite de sursă, documentație, selecția testelor sau admiterea dovezilor | Poarta respinge o recepție care aparține altei rulări. |

Păstrează împreună cerința, rezultatul așteptat și cazul nativ.

- Pornește de la un test unitar pentru o regulă și de la o componentă pentru un ecran sau o salvare.
- Adaugă o probă pe platformă când comportamentul depinde de randare, interacțiune sau repornire.
- Auditează rezultatele așteptate și observate, inclusiv cazul negativ. [Contract, test și dovadă în Shop](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md#contract-test-și-dovadă).

## Exemple din Whist și Chess

Whist pornește de la modul și nivelul de testare. Chess indexează probele și după parcursul jucătorului. Folosește ambele perspective ca să ajungi de la un defect observat pe ecran la cel mai mic caz care îl poate reproduce.

| Comportament afectat | Verificare minimă | Când adaugi o probă pe platformă |
| --- | --- | --- |
| Chenarele sau cărțile se deplasează când se schimbă tura în Whist | Trimite aceleași stări publice ale mesei către componenta de prezentare. Verifică poziția fixă a chenarelor și amplasarea cărților de-a lungul tranziției. Un control negativ deplasează sau elimină un loc pentru a verifica oracolul. [Continuitatea mesei](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) | Observă un profil de ecran afectat când se schimbă compoziția nativă, dimensiunea fontului sau interacțiunea în browser. |
| Comenzile de reluare restrâng tabla Chess | Folosește un ecran compact și mărește textul explicației. Verifică dacă tabla rămâne pătrată și își păstrează dimensiunea alocată. [Strategia Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Deschide reluarea pe profilul afectat când se schimbă resursele native sau tratarea interacțiunii. |
| Analiza finală din Chess reia o căutare salvată | Restaurează analiza salvată și verifică dacă solicită doar calculele rămase. O cerere repetată pentru un calcul deja terminat trebuie să pice testul. [Strategia Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/testing/README.md#choosing-the-test-level) | Rulează proba semnată când verifici repornirea procesului sau furnizorul livrat în APK. |

<details>
<summary>Cazuri executabile — o secvență controlată și o tranziție pe platformă</summary>

| Proiect | Ce reproduci și ce respingi | Ce verifici pe platformă |
| --- | --- | --- |
| Whist | `WebTableContinuityComponentTest` trimite oracolului Web de producție stări controlate pentru trei până la șase locuri. Cazul valid păstrează chenarele fixe și permite recentrarea cărților din mână numai după o depunere confirmată. Cazul negativ injectează o deplasare de o unitate și respinge secvențele invalide sau retragerea neconfirmată a unei cărți. | Deschide un profil afectat când se schimbă randarea sau interacțiunea. Observă trecerea reală a turei și păstrează comparația relevantă. Transcrierea Node TAP importată în componentă acoperă secvența controlată. [Verificarea Card Table Core](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) |
| Chess | `ReplayCheckpointTest#rotationRoundTripKeepsTheBranchAndEveryIndependentCursor` restaurează ramura și cursoarele. `rejectsChangedSourceOrderedLinesAndReplayMode` verifică respingerea stării devenite invalide. | Proba Android semnată verifică recrearea Activity, măsoară din nou tabla și confirmă că partida salvată a rămas intactă. Oprirea procesului și TalkBack au nevoie de dovezi proprii. [Strategia de reluare Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md#native-source-sized-replay-sanity) |

</details>

### Mută o verificare la un nivel inferior

1. Păstrează datele de test, rezultatul așteptat stabilit independent și un caz negativ care eșuează din motivul urmărit. Consemnează identificatorii selecțiilor veche și nouă pentru revizuire.
2. Rulează noua verificare pe codul de producție. Dacă două adaptoare implementează același contract, dă-le aceeași intrare și compară ieșirea fiecăruia cu rezultatul așteptat.
3. Păstrează cea mai scurtă tranziție care mai cere platforma reală. Pentru scor sau reluare, pornește dintr-un checkpoint legal când acesta verifică același comportament. Folosește o partidă completă când verifici integritatea întregii partide sau forța de joc. [Arhitectura testelor Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md#transferul-verificărilor)

### Compară execuțiile aceluiași contract

ATF J8 rulează aceleași scenarii Shop cu Playwright și Selenium. Confruntă clasa, metoda, revizia sursei și perimetrul declarat înainte de a compara rezultatele. Citește rezultatul nativ al fiecărui motor și folosește Extent ca să găsești comparațiile care îl susțin. [Strategia J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes)

## RAG și LangGraph

RAG recuperează contextul proiectului cu citări. LangGraph poate consemna starea revizuirii și coordona reluarea ei. Verificările proiectului furnizează rezultatul folosit la acceptanță.

![Revizuire consultativă și calificare nativă](../diagrams/langgraph-decision.svg)

<details>
<summary>Legendă — cine deține decizia</summary>

- **Săgețile continue** arată cum circulă sursa, starea revizuirii și rezultatele native. **Săgeata întreruptă** arată contribuția consultativă la decizia de acceptare.
- **La reluare**, confruntă sursa fixată și dovezile legate de checkpoint. O intrare schimbată cere o nouă revizuire sau o nouă rulare, conform contractului proiectului.
- **Acceptanța** citește documentele și rezultatele native care dețin verdictul. Un checkpoint reușit atestă verificările efectuate de acel flux.

</details>

| Proiect | Ce produce fluxul | Cine decide acceptanța |
| --- | --- | --- |
| ATF TypeScript | Checkpointul leagă citările Git și dovezile. Reluarea revalidează intrările și returnează rezultatul verificatorului nativ. | Verificatorul nativ furnizează `PASS` sau `BLOCKED`. [Contractul RAG și al revizuirii](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| Whist Lab | Pilotul opțional compară traseele. Recuperarea opțională a verdictului coordonează etapele existente de admitere și evaluare după validarea rulării și a recepțiilor. | Runnerul nativ execută testele, iar evaluatorul calculează dacă ediția este pregătită. Echipa decide promovarea. [Orchestrarea Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| Chess Lab | Pilotul reconciliază planul JVM ordonat și receipt-urile. `RECEIPTS_MATCHED` descrie reconcilierea consultativă. | `ReleaseGate` deține calificarea și publicarea. [Pilotul LangGraph Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md#langgraph-pilot) |

### Reia o rulare de calificare

Un checkpoint consemnează ce se poate relua. Fiecare proiect revalidează dovezile cerute de propriul proces de calificare.

- **Whist** leagă recuperarea de manifestul sursei, inventarul release-ului și indexul edițiilor. Pilotul LangGraph compară traseele. Recuperarea opțională pornește etapele existente de admitere și verdict.
- **Chess** compară planul JVM ordonat cu recepțiile și lasă calificarea în seama `ReleaseGate`. [Execuție și recuperare în Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) · [Procesul de release Chess](https://github.com/crististefanita/chess/blob/3b95bace0946389f089e4db46007b01ca98d4bc4/docs/release/README.md#langgraph-pilot)

![Recuperarea din checkpoint](../diagrams/checkpoint-recovery.svg)

<details>
<summary>Legendă — când se pot reutiliza dovezile</summary>

- **Revalidarea** confruntă sursa, selecția și recepțiile originale cu contextul salvat.
- **Potrivirea** păstrează recepțiile acceptate cu identitatea rulării originale și permite reluarea lucrului rămas.
- **Diferența** cere un plan nou sau un verdict de blocare, conform politicii proiectului. Verificările native stabilesc dacă ediția se califică.

</details>

### Decide ce poți reutiliza

| Observație la reluare | Decizie |
| --- | --- |
| Whist are intrări identice și o recepție de etapă admisă | Păstrează recepția. Recuperarea opțională rulează etapele existente care nu au dovezi acceptate. [Ghidul Whist de execuție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) |
| O recepție planificată lipsește încă în Chess | Pilotul poate afișa `PENDING` cu valoarea de ieșire 0. Completează selecția lipsă și reia cu aceleași intrări fixate. |
| O recepție deja înregistrată în Chess a fost modificată sau ștearsă | Pilotul o marchează invalidă. Pentru înlocuire pornește un plan și o rulare noi. Un checkpoint reconciliat rămâne consultativ. [Instrumentele de release Chess](https://github.com/crististefanita/chess/blob/main/release-tools/README.md#langgraph-pilot) |

## Dovezi și responsabili

Citește rezultatul nativ înaintea prezentării. Confruntă commitul Git, selecția, mediul și identitatea rulării. Pentru un release, verifică și artefactul testat împreună cu hash-ul lui.

| Dovadă | Ce stabilește |
| --- | --- |
| Rezultat nativ și receipt de execuție | Cazurile cerute și rulate, condițiile, verdictele și omisiunile consemnate. |
| Extent și capturi | Comparațiile așteptat/observat și imaginile înregistrate în rulare. Raportul trebuie să ducă la dovada originală. |
| Ediție publicată | Catalogul sau manifestul identifică artefactul calificat și dovezile lui. O rulare ulterioară pe sursă își păstrează propria identitate. |

![Urmărește o afirmație de release până la dovada nativă](../diagrams/release-evidence-chain.svg)

<details>
<summary>Legendă — de la ediția publicată la rezultatul observat</summary>

- **Indexul ediției** identifică artefactul calificat și hash-ul.
- **Recepția rulării** leagă revizia sursei, selecția exactă și rezultatul original de calificare.
- **Extent** prezintă comparațiile și capturile pe care cititorul le poate verifica față de rezultatul nativ.

</details>

### Închide auditul

| Întrebare | Verificare |
| --- | --- |
| Au rulat verificările cerute? | Compară identificatorii cazurilor cerute și executate. Consemnează blocajele și omisiunile împreună cu motivul. |
| Raportul reprezintă acea rulare? | Confruntă recepția, hash-ul raportului și rezultatele cazurilor. Deschide HTML-ul publicat și verifică accesul la comparații, detalii și capturile originale promise. [Auditul unui motor J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) |
| Artefactul publicat este cel calificat? | Urmează indexul de release până la artefactul și recepția exacte. Confirmă hash-ul, platforma și varianta pentru care s-a consemnat rezultatul. |

Reconstruirea raportului păstrează identitatea execuției originale. Numără o singură dată cazul care apare în mai multe prezentări ale aceleiași rulări. Înregistrează explicit eșecurile, blocajele și verificările nerulate.

| Proiect | Alege ce să rulezi | Auditează rezultatul |
| --- | --- | --- |
| Whist | [Strategie și hartă de selecție](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Dovezi de release](https://github.com/crististefanita/whist/blob/main_RO/release/README.md) |
| Rentz | [Strategie și niveluri de verificare](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) | [Catalogul de release](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| Chess | [Strategie după parcursul jucătorului](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Catalogul de release](https://github.com/crististefanita/chess/blob/main_RO/release/README.md) |
| ATF Shop | [J8](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#rulare-și-înțelegere) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) | [Indexul de rapoarte J8](https://github.com/crististefanita/atf_j8/blob/main/artifacts/reports/README.md) · [Contractul de raportare C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/README.md) |
| ATF-PY | [Strategie de testare](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) | [Rapoarte Extent și proveniență](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |
