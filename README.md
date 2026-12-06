# Atlas — ecosistem de Quality Engineering

> **„Un sistem matur de inginerie nu trebuie doar să producă rezultate verificabile, ci să permită verificarea mecanismelor prin care ajunge să considere acele rezultate corecte.”**

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Framework-uri ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi între limbaje](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Schimbări ATF](#lectii) · [Filozofie](#philosophy)

<a id="model-executabil"></a>

## Modelul reutilizabil

Urmărește traseul unei reguli de la implementare la dovezile folosite pentru verificare.

![Model reutilizabil de la reguli de domeniu la dovezi](docs/diagrams/verification-model.svg)

<details>
<summary>Legendă — responsabilitate și dovezi</summary>

- [Codul și testele](#test-levels) fac regula executabilă.
- Regula fixează rezultatul așteptat.
- Producătorul califică pachetul.
- Consumatorul verifică [pachetul încărcat](#publication-references).
- RAG și LangGraph oferă recomandări.
- Verificările proiectului stabilesc rezultatul.

</details>

<a id="publication-references"></a>

<details>
<summary>Referințe — publicare și verificare</summary>

- [Publicarea bibliotecilor J0](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#verification-and-publication).
- [Verificarea binarului în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md).

</details>

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta modulelor

Săgețile continue arată dependențele față de J0. Săgeata întreruptă arată referința pentru Shop.

![Cadrele Java, porturile Shop și dependențele J0](docs/diagrams/module-map.svg)

<details>
<summary>Legendă — cadre Java și porturi Shop</summary>

- [J8, J1 și ATF AI sunt cadre Java](#java-examples).
- J2 acoperă mesageria și datele.
- [J8 este reperul porturilor Shop](#automatizare).
- Suitele JVM folosesc direct J0.
- Porturile folosesc punți Java.
- UI cu Playwright sau Selenium.
- [Runnere și surse de bibliotecă](#runtime-references).

</details>

<a id="runtime-references"></a>

<details>
<summary>Referințe — runnere și biblioteci</summary>

- [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack).
- [TS · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · [ATF-PY · pytest](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii).
- [Punte C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/README.md#technology-stack) · [Punte TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-reporting/README.md#limita-operațională).
- [Proveniență J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md) · [Guvernanță J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală).
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

</details>

<a id="java-examples"></a>

<details>
<summary>Exemple Java</summary>

| Framework Java | Rol în ecosistem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Referința Java pentru Practice Shop. JUnit rulează același contract UI cu Playwright și Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Verificare UI și API cu contracte, adaptoare și dovezi separate. [Arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Contracte proprii aplicațiilor Shop și AutoEx pentru fluxuri API și UI. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Teste Eventuate pe transport simulat și observator separat pentru Kafka real. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#limite-curente-ale-scaffold-ului) |

</details>

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

| Bibliotecă | Mecanism comun | Decizie locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi neutre | Adaptoare și configurație |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări executabile și diagnostice | Reguli active și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi native în Extent | Aserțiuni și verdictul execuției |

<details>
<summary>Legendă — publicare și verificare locală</summary>

- [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) califică și publică bibliotecile versionate. Fiecare consumator verifică versiunea folosită și aplică politica proprie.
- J8 verifică biblioteca primită și rulează profilul propriu prin JUnit. Diagnosticul arată regula, locul și cauza.
- O rădăcină greșită, un inventar obligatoriu gol sau o regulă nerulată blochează acceptarea. [Verificarea în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) · [Proprietarii regulilor](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md#mechanisms-and-local-policy)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG și calificarea livrării

### Schema comună de release

Poarta de release citește recepțiile native și verifică identitatea candidatului pe care îl susțin.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":18,"padding":6,"diagramPadding":38}}}%%
flowchart LR
    accTitle: Calificarea livrării pe baza dovezilor
    accDescr: RAG orientează selecția testelor. Recepțiile native și manifestul APK-ului furnizează intrările pentru poarta proiectului.
    Tests["Recepții native"] -->|dau rezultate| Gate["Poarta de release"]
    APK["Manifest APK"] -->|identifică| Gate
```

<details>
<summary>Legendă — selecție și dovezi</summary>

- RAG propune ce să verifici.
- Proiectul își aplică politica de selecție.
- Poarta confruntă recepțiile cu buildul.
- [Dovezile de release](#release-evidence) identifică buildul.
- [Release Whist](https://github.com/crististefanita/whist/blob/main/release/README.md#reading-the-audit) · [Release Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare).
- [Release Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Revizuire TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională).
- [Probe pe patru niveluri](#test-levels).

</details>

### Revizuire reluabilă cu LangGraph

ATF TypeScript ilustrează o revizuire în mod citire care pornește dintr-un checkpoint existent și returnează rezultatul verificatorului nativ.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":14,"width":62,"height":32,"diagramMarginX":22,"diagramMarginY":46,"boxMargin":4,"boxTextMargin":2,"noteMargin":5,"messageMargin":14,"actorFontSize":14,"messageFontSize":14,"wrap":true,"mirrorActors":false}}}%%
sequenceDiagram
    accTitle: Reluarea unei revizuiri ATF TypeScript
    accDescr: Graful citește checkpointul și confruntă sursa și dovezile. Intrările care coincid permit verificarea nativă. O schimbare oprește reluarea.
    participant G as LangGraph
    participant C as Checkpoint
    participant N as Verificator
    G->>C: Citește starea
    C-->>G: Sursă + probe
    alt Intrări identice
        G->>N: Verifică dovezile
        N-->>G: Verdict nativ
    else Intrări schimbate
        Note over G: Oprește reluarea
    end
```

<details>
<summary>Legendă — reluare și verdict nativ</summary>

- [ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) revalidează revizia, citările și dovezile.
- Verificatorul nativ emite verdictul.
- [Whist](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/execution/README.md#pe-scurt) reia etapele pe baza recepțiilor admise.
- [Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#pilotul-langgraph) confruntă planul JVM cu dovezile.
- ReleaseGate califică și publică.

</details>

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Nivelurile de testare</summary>

| Nivel | Exemplu din laborator |
| --- | --- |
| Unitar | [Whist · calculează punctajul](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/game-core/src/test/README.md#colecții-și-oracole) |
| Componente | [Rentz · verifică reluarea sesiunii](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/app/README.md#verificare) |
| Integrare | [Chess · paritate JVM și worker Web](https://github.com/crististefanita/chess/blob/main_RO/web/README.md#build-și-verificare) |
| E2E | [Whist · reia partida pe Android](https://github.com/crististefanita/whist/blob/main_RO/scripts/README.md#alegerea-intrării) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Dovezile de release</summary>

| Artefact | Dovadă din laborator |
| --- | --- |
| Recepție | [Whist · verdict nativ Android](https://github.com/crististefanita/whist/blob/main_RO/release/0.26.0/reports/e2e/README.md#fluxuri) |
| Extent | [Chess · pași și capturi](https://github.com/crististefanita/chess/blob/main_RO/release/0.18.1/reports/README.md#acceptare) |
| Manifest | [Rentz · commit și APK](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) |

</details>

<a id="automatizare"></a>

## Același contract Shop, patru limbaje

J8 definește scenariile Practice Shop. Fiecare port implementează contractul și emite verdictul prin propriul runner. [Contractul scenariilor](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/README.md).

| Ediție | Runner | Verificare |
| --- | --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#rulare-și-înțelegere) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | `node:test` | [Strategie](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) |
| [Python · ATF-PY](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest | [Strategie](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) |

<details>
<summary>Tehnologii și raportare</summary>

Toate cele patru ediții verifică UI-ul cu Playwright și Selenium. Java folosește direct ATF Reporting. Porturile publică printr-o punte JVM.

- [Java · Maven](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md#technology-stack).
- [C# · .NET](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#technology-stack).
- [TypeScript · Node.js](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md#technology-stack).
- [Python · uv](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii).

</details>

<a id="games"></a>

## Laboratoare de arhitectură

Laboratoarele arată unde reutilizăm un modul, unde păstrăm reguli locale și cum verificăm fiecare graniță.

| Laborator | Ce verifică | Joacă | Verificare |
| --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract de masă reutilizabilă | [Web](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Teste](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) · [RAG](https://github.com/crististefanita/whist/blob/main_RO/release-tools/scripts/README.md#ordinea-calificării) · [Dovezi](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități), punctaj separat | [Web](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Teste](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) · [RAG](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare) · [Dovezi](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritatea motorului pe JVM, Android și Web | [Web](https://github.com/crististefanita/chess/blob/main_RO/README.md#play) | [Teste](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) · [RAG](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) · [Dovezi](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

<a id="lecții-de-proiectare"></a>

<a id="infrastructura-pentru-verificare-cu-ai"></a>

## De la idee la o schimbare ATF verificată

AI-ul pornește de la revizia curentă a proiectului. RAG găsește sursele relevante, iar LangGraph poate păstra revizia, planul și dovezile. Prin revizuire umană (HITL), echipa clarifică așteptările înainte de schimbarea implementării.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"sequence":{"actorMargin":14,"width":62,"height":32,"diagramMarginX":22,"diagramMarginY":46,"boxMargin":4,"boxTextMargin":2,"noteMargin":5,"messageMargin":14,"actorFontSize":14,"messageFontSize":14,"wrap":true,"mirrorActors":false}}}%%
sequenceDiagram
    accTitle: Cerințe ATF, calibrare locală și verificare
    accDescr: Cerința se confruntă cu codul, testele și documentația live. Reperele externe ajută calibrarea în regim de citire. Echipa aprobă schimbarea locală, apoi testele și guvernanța o verifică.
    participant L as Proiect
    participant H as Echipă
    participant N as Suită
    L->>L: Verifică sursa
    L->>L: Consultă repere
    L-->>H: Propune o schimbare
    H->>N: Aprobă probele
    N-->>L: Dovezi de audit
```

<details>
<summary>Legendă — ce stabilește fiecare pas</summary>

- Cerința fixează comportamentul observabil.
- Sursele live arată comportamentul curent.
- Reperele externe ajută decizia locală.
- Verificările native produc dovezi.

</details>

1. **Fixează cerința.** Consemnează în feedback diferența observată, responsabilul și un criteriu de acceptanță verificabil.
2. **Calibrează pe sursa live.** Confruntă codul, aserțiunile și README-ul la aceeași revizie. Când diferă, clarifică regula cu proprietarul.
3. **Dovedește schimbarea locală.** Reproduce problema, agreează rezultatul și actualizează local codul, testele și README-ul unde este cazul. Rulează regresia afectată și cazul negativ relevant.
4. **Revizuiește dovezile.** Rulează politica de guvernanță a proiectului. Verifică verdictul nativ și dovezile Extent, consemnează revizia acceptată și închide feedback-ul.

Consultăm proiectele adiacente în regim de citire și consemnăm versiunea sau revizia folosită. Propunerile pentru un mecanism comun merg la proprietar, iar consumatorul preia versiunea calificată. [Regulile comune J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#mecanisme-și-politică-locală) · [Corespondența schimbare–dovadă în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#potrivește-schimbarea-cu-dovada-sa) · [Mentenanță și feedback în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#maintenance-and-feedback).

<a id="philosophy"></a>

## Filozofie de inginerie

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":18,"padding":6,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Două verificări susțin o decizie de inginerie
    accDescr: Un criteriu independent ghidează proba nativă. Cazurile de control testează guvernanța. Rezultatul observat și dovada calificată susțin decizia.
    Criterion["Criteriu"] -->|fixează așteptarea| Native["Probă nativă"]
    Native -->|dă rezultatul| Decision["Decizie"]
    Controls["Cazuri de control"] -->|testează| Governance["Guvernanță"]
    Governance -->|califică dovada| Decision
```

<details>
<summary>Legendă — comportament și verificare</summary>

- Criteriul fixează comportamentul așteptat.
- Proba nativă consemnează rezultatul.
- Cazurile de control testează admiterea.
- Echipa decide în perimetrul probelor.

</details>

### Contract și verificare

- **Calitatea traversează întregul ciclu de dezvoltare.** Criteriul de acceptanță leagă cerința de implementare, regresie și dovada livrării. [Verificările J8 pe tip de schimbare](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#potrivește-schimbarea-cu-dovada-sa).
- **Codul și testele păstrează cunoașterea executabilă.** Un defect de raportare confirmat devine o regresie nativă care îl poate reproduce. [Regresiile J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting-tests/README.md#permanent-regression-of-each-reporting-defect).
- **Criteriul se stabilește înainte de execuție.** ATF AI distinge așteptarea declarată în test, observația adaptorului și verdictul runnerului. [Execuția unui test în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#how-a-check-runs).

### Guvernanță și reutilizare

- **Guvernanța se verifică.** J0 își califică mecanismele prin cazuri admise, respinse și corectate. [Verificarea publicațiilor J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#verificare-și-publicare).
- **Reutilizăm mecanisme, păstrăm răspunderea locală.** J8 verifică biblioteca partajată și își execută politica proprie prin JUnit. [Politica locală J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală).
- **Sensul contractului traversează tehnologia.** Porturile Shop păstrează scenariul și rezultatul așteptat, cu verdict propriu pentru fiecare runner. [Contractul Shop în patru limbaje](#automatizare).

### Învățare și autoritate

- **AI-ul recomandă, proiectul decide acceptarea.** În ATF TS, LangGraph aduce rezultatul verificatorului nativ în revizuire. [Rolurile în revizuirea ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională).
- **Verificările și revizuirile cu AI evoluează împreună.** Confruntăm explicația asistată cu sursa și dovezile live. Corecțiile validate devin context pentru următoarea revizuire. [Calibrarea explicațiilor](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#artifact-calibration).
- **Cunoașterea devine accesibilă echipei.** Legăturile explicite între cerință, sursă, test și dovadă permit colaboratorilor să le găsească și să le verifice. [Contractul de trasabilitate](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#traceability-contract).

### Ce susțin dovezile

- **Determinismul** ajută la reproducerea unui rezultat, inclusiv a unei erori.
- **Consistența** arată dacă implementările sunt de acord.
- **Validitatea** depinde de criteriul independent și de reprezentativitatea probelor. Interpretează verdictul favorabil în limitele scenariilor, datelor și mediilor rulate. [Perimetrul dovezilor](docs/testing/README.md#dovezi-și-responsabili).

> **Pe măsură ce integrăm inteligența artificială în practicile noastre de inginerie, nu devenim oare, colectiv, parte din mecanismul de asigurare a calității inteligenței artificiale?**
