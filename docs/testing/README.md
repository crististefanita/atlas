# Strategia de testare Atlas

## Pe scurt

Ghidul arată cum alegem nivelul de testare, reluăm o calificare sau audităm dovezile unui proiect.

[Indexul proiectelor](../../README.md#test-levels) · [Paritate ATF-J8](j8-parity.md#latest-qualification) · [Verificări Atlas](#verificări-atlas) · [Model comun de testare](#model-comun-de-testare) · [Exemple Whist și Chess](#exemple-din-whist-și-chess) · [RAG și LangGraph](#rag-și-langgraph) · [Dovezi și responsabili](#dovezi-și-responsabili) · [Feedback pentru documentația ATF](#feedback-pentru-documentația-atf)

## Verificări Atlas

Leagă matricea proiectului responsabil pentru selecție, strategia pentru perimetru și acceptare, iar catalogul pentru rezultatul original. Pentru o schimbare protejată, leagă registrul care indică proba cerută.

Numește inventarele și ghidurile de execuție după rolul lor. Consemnează golurile de trasabilitate în [feedbackul documentației](#feedback-pentru-documentația-atf).

| Când se schimbă Atlas | Verificare minimă | Acceptare |
| --- | --- | --- |
| Se mută un link, o secțiune sau o dovadă | Verifică destinațiile și ancorele în ambele ediții. Deschide destinațiile afectate fără autentificare. | Linkul duce la matricea, strategia, sursa dovezii sau registrul numit. Folosește ramura proiectului pentru ghidurile curente și revizia care a produs dovezile istorice. |
| Se schimbă o dependență sau o afirmație despre teste | Citește ghidurile curente, configurația de build și testele relevante din proiectul responsabil. | Textul identifică responsabilul, perimetrul verificat și precondițiile care influențează rezultatul. |
| Se schimbă o diagramă sau o ediție lingvistică | Compară relațiile dintre noduri, destinațiile și legenda în cele două ediții. Verifică lectura pe ecran îngust. | Diagrama și legenda transmit aceleași relații. Cititorul poate urmări explicația cu diagrama pliată. |
| Se schimbă scenariile Shop sau dovezile | Compară ce verifică fiecare runner cu reperul Java. | Actualizează rezultatele și legăturile din [comparația J8](j8-parity.md#latest-qualification). |

[Bune practici J0 pentru documentație](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/practices/README_Atf_DocumentationBestPractices.md#diagrame-o-întrebare-o-perspectivă)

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

## Exemple din Whist și Chess

Whist pornește de la modul și nivelul de testare. Chess indexează probele și după parcursul jucătorului. Folosește ambele perspective ca să ajungi de la un defect observat pe ecran la cel mai mic caz care îl poate reproduce.

| Comportament afectat | Verificare minimă | Când adaugi o probă pe platformă |
| --- | --- | --- |
| Chenarele sau cărțile se deplasează când se schimbă tura în Whist | Trimite aceleași stări publice ale mesei către componenta de prezentare. Verifică poziția fixă a chenarelor și amplasarea cărților de-a lungul tranziției. Un control negativ deplasează sau elimină un loc pentru a verifica oracolul. [Continuitatea mesei](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) | Observă un profil de ecran afectat când se schimbă compoziția nativă, dimensiunea fontului sau interacțiunea în browser. |
| Comenzile de reluare restrâng tabla Chess | Folosește un ecran compact și mărește textul explicației. Verifică dacă tabla rămâne pătrată și își păstrează dimensiunea alocată. [Strategia Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md#alegerea-nivelului) | Deschide reluarea pe profilul afectat când se schimbă resursele native sau tratarea interacțiunii. |
| Analiza finală din Chess reia o căutare salvată | Restaurează analiza salvată și verifică dacă solicită doar calculele rămase. O cerere repetată pentru un calcul deja terminat trebuie să pice testul. [Strategia Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md#alegerea-nivelului) | Rulează proba semnată când verifici repornirea procesului sau furnizorul livrat în APK. |

<details>
<summary>Cazuri executabile — o secvență controlată și o probă de platformă</summary>

- **Whist.** `WebTableContinuityComponentTest` trimite stări controlate oracolului Web de producție și folosește un loc deplasat drept control negativ. Rezultatul Node TAP importat acoperă acea secvență. [Verificarea Card Table Core](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare)
- **Chess.** `ReplayCheckpointTest` verifică restaurarea ramurii și a cursoarelor independente, precum și respingerea unei surse, ordini a liniilor sau a unui mod de reluare schimbat. Proba Android semnată verifică recrearea activității, geometria tablei și partida salvată. [Proba Chess pentru reluare](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md#sanity-nativ-la-dimensiunea-sursei)

</details>

### Mută o verificare la un nivel inferior

1. Păstrează datele de test, rezultatul așteptat stabilit independent și un caz negativ care eșuează din motivul urmărit. Consemnează identificatorii selecțiilor veche și nouă pentru revizuire.
2. Rulează noua verificare pe codul de producție. Dacă două adaptoare implementează același contract, dă-le aceeași intrare și compară ieșirea fiecăruia cu rezultatul așteptat.
3. Păstrează cea mai scurtă tranziție care mai cere platforma reală. Pentru scor sau reluare, pornește dintr-un checkpoint legal când acesta verifică același comportament. Folosește o partidă completă când verifici integritatea întregii partide sau forța de joc. [Arhitectura testelor Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md#transferul-verificărilor)

### Compară execuțiile aceluiași contract

[Scenariile Shop și criteriile lor](j8-parity.md#reguli-observabile) · [Concordanța dintre rezultate și rapoarte](j8-runner-parity.md)

## RAG și LangGraph

![De la schimbarea unui test protejat la decizia proiectului](../diagrams/langgraph-decision.svg)

<details>
<summary>Legendă — cine deține decizia</summary>

- **Bază și cale.** Pentru un test protejat, proiectul identifică intrarea eligibilă pentru baza și calea revizuite. [Registrele proiectelor](../../README.md#test-change-registers)
- **Probă nativă.** Proiectul verifică dacă rezultatul original corespunde selecției cerute de control.
- **Checkpoint LangGraph.** Păstrează contextul revizuit și poate semnala lipsuri în selecție sau dovezi.

</details>

| Proiect | Ce produce fluxul | Cine decide acceptanța |
| --- | --- | --- |
| ATF TypeScript | Revizuirea păstrează sursele și dovezile consultate. Le verifică din nou la reluare. | Verificatorul proiectului decide dacă dovada se califică. [Ghidul RAG și al revizuirii](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) |
| Whist Lab | Pilotul opțional compară traseele. Recuperarea verdictului reia etapele existente de admitere și evaluare. [Recuperarea verdictului Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) | Runnerul nativ execută testele. Evaluatorul furnizează verdictul, iar responsabilul ediției decide promovarea. |
| Chess Lab | Pilotul verifică planul JVM ordonat și recepțiile. `RECEIPTS_MATCHED` descrie reconcilierea consultativă. [Pilotul LangGraph Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) | `ReleaseGate` califică ediția candidată și validează dovezile publicării. [Instrumentele de release](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#responsabilități) |

<a id="decide-ce-poți-reutiliza"></a>

### Reia o rulare de calificare

![Reluarea calificării din checkpoint](../diagrams/checkpoint-recovery.svg)

<details>
<summary>Legendă — când se pot reutiliza dovezile</summary>

La reluare, confruntă sursa, selecția și recepțiile originale cu contextul salvat. Pentru o cale de test protejată, verifică dacă intrarea mai este eligibilă pentru domeniul revizuit.

| Observație la reluare | Decizie |
| --- | --- |
| Intrările Whist coincid, iar recepția etapei este admisă | Păstrează identitatea rulării originale și reia etapele rămase. [Recuperarea verdictului Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/ATF_QualificationExecution.md#rag-verdict-recovery) |
| În Chess lipsește un rezultat JVM planificat | `PENDING`. Completează verificarea planificată și reia revizuirea. |
| O recepție înregistrată în Chess s-a schimbat sau a dispărut | Pilotul marchează recipisa ca invalidă. Înlocuirea ei cere un plan și o rulare noi. [Regulile Chess pentru checkpoint](https://github.com/crististefanita/chess/blob/main_RO/release-tools/README.md#pilotul-langgraph) |

</details>

## Dovezi și responsabili

![De la ediția publicată la rezultatul nativ](../diagrams/release-evidence-chain.svg)

<details>
<summary>Legendă — de la ediția publicată la rezultatul observat</summary>

- **Indexul ediției** identifică artefactul calificat și trimite la recepția rulării.
- **Rezultatul nativ** consemnează cazurile rulate și verdictele lor.
- **Extent** explică observațiile, comparațiile și capturile din aceeași rulare.

</details>

### Închide auditul

| Întrebare | Verificare |
| --- | --- |
| Au rulat verificările cerute? | Compară identificatorii cazurilor cerute și executate. Consemnează blocajele și omisiunile împreună cu motivul. |
| Raportul explică rularea? | Compară verdictele cu rezultatul runnerului. Urmărește comparațiile, detaliile pliabile și capturile originale. [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) |
| Ce acoperă dovada ediției publicate? | Urmează indexul până la rezultatul pentru ediția, platforma și varianta pe care le verifici. |

Reconstruirea raportului păstrează identitatea execuției originale. Numără o singură dată cazul care apare în mai multe prezentări ale aceleiași rulări. Înregistrează explicit eșecurile, blocajele și verificările nerulate.

[Indexul proiectelor](../../README.md#test-levels) · [Rularea și raportarea Shop](j8-runner-parity.md)

## Feedback pentru documentația ATF

**ATF J2 · Eventuate.** Matricea leagă selecția nativă, comanda și dovada așteptată pentru rulările locale, cele cu infrastructură și selecțiile LIVE pregătite. [Matricea J2](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix)
