# Atlas — ecosistem de Quality Engineering

## Pe scurt

Atlas transformă regulile de domeniu în verificări pe care echipele le pot reutiliza și audita.

[Model](#model-executabil) · [Harta proiectelor ATF](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Schimbări ATF](#lectii) · [Filozofie](#philosophy)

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

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":12,"rankSpacing":4,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Cadrele ATF, porturile Shop și bibliotecile comune
    accDescr: atf_j0 publică bibliotecile comune. Cadrele Java consumă direct pachete atf_j0. Porturile Shop urmează contractul de scenarii atf_j8 și folosesc o punte JVM pentru raportare.
    subgraph Java["Cadre Java"]
        J8["atf_j8"]
        AI["ATF_AI"]
        Peers["atf_j1 · atf_j2"]
    end
    subgraph Ports["Porturi Shop"]
        CS["atf_CS"]
        TS["atf_ts"]
        Python["atf_py"]
    end
    J0["atf_j0"]
    Java -->|folosesc| J0
    Ports -->|prin JVM| J0
    Ports -.->|reper Shop| J8
```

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
| [atf_j1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Fluxuri API și UI definite de suitele Shop și AutoEx. |
| [atf_j2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Eventuate pe transport simulat, cu observator separat pentru Kafka real. |

</details>

<a id="runtime-references"></a>
<a id="automatizare"></a>
<a id="același-contract-shop-patru-limbaje"></a>

<details>
<summary>Același contract Shop, patru limbaje</summary>

J8 definește scenariile Practice Shop. Fiecare ediție verifică același contract UI cu Playwright și Selenium și înregistrează verdictul runnerului. [Contractul scenariilor](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/README.md).

| Ediție | Tehnologii | Teste și raportare |
| --- | --- | --- |
| [Java · atf_j8](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md) | JUnit · [Maven](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md)<br>ATF Reporting direct |
| [C# · atf_CS](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md) | NUnit · [.NET](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_CS/blob/main_RO/README.md#rulare-și-înțelegere) · [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [TypeScript · atf_ts](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md) | `node:test` · [Node.js](https://github.com/crististefanita/atf_ts/blob/main_RO/README.md#technology-stack) | [Strategie](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |
| [Python · atf_py](https://github.com/crististefanita/atf_py/blob/main_RO/README.md) | pytest · [uv](https://github.com/crististefanita/atf_py/blob/main_RO/README.md#tehnologii) | [Strategie](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md) · [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md)<br>Punte JVM |

</details>

<a id="publication-references"></a>
<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

| Bibliotecă | Mecanism comun | Politică locală |
| --- | --- | --- |
| [Core](https://github.com/crististefanita/atf_j0/blob/main/atf-core/README.md) | Contracte și porturi | Adaptoare și setări |
| [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) | Verificări | Reguli și praguri |
| [Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) | Dovezi în Extent | Aserțiuni și verdict |

<details>
<summary>Legendă — publicare și verificare locală</summary>

- [J0](https://github.com/crististefanita/atf_j0/blob/main_RO/README.md) califică și publică bibliotecile versionate.
- [J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală) verifică pachetul și aplică politica locală.
- Diagnosticul indică regula, locul și cauza.

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## RAG și calificarea livrării

### Schema comună de release

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Calificarea livrării pe baza dovezilor
    Plan["Plan RAG"]
    Tests["Probe native"]
    Artifact["APK + manifest"]
    Gate["Poarta de release"]
    Plan -.->|orientează| Tests
    Tests -->|emit dovezi| Gate
    Artifact -->|se verifică| Gate
```

<details>
<summary>Legendă — selecție și dovezi</summary>

- RAG propune verificări pentru fiecare schimbare.
- Rulările native emit [recepții](#release-evidence).
- Manifestul identifică revizia sursei și APK-ul.
- Poarta de release admite dovezile pentru candidat.

</details>

<a id="revizuire-reluabilă-cu-langgraph"></a>

<a id="evidence-contract"></a>

### De la sursă la dovadă verificabilă

Leagă fiecare constatare de revizia sursei, de rezultatul așteptat și de dovada disponibilă. Precizează dacă observația vine din analiza sursei sau dintr-o rulare nativă.

| Context | Dovezi de păstrat |
| --- | --- |
| [Analiza sursei · ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes) | Sursa citată pentru comportamentul descris și identitatea testului executat, dacă există. |
| [Adoptarea bibliotecii · ATF J8](https://github.com/crististefanita/atf_j8/blob/main_RO/lib/README.md#guvernanță-comună) | Proveniența bibliotecii încărcate și rezultatele verificărilor native ale consumatorului. |
| [Reluare · ATF TS](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/README.md#limita-operațională) | Sursa și inventarul dovezilor, reverificate înainte și după proba nativă. Un checkpoint LangGraph păstrează contextul revizuirii. |
| Release-uri de jocuri | Artefactul candidat și recepțiile originale admise pentru el. [Dovezi din release-uri](#release-evidence) · [Calificare Chess](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#calificare-și-publicare). |

<a id="test-levels"></a>
<a id="nivelurile-de-testare"></a>

<details>
<summary>Niveluri de testare · exemple pe proiect</summary>

Fiecare celulă arată un exemplu documentat, o selecție sau starea verificării. La același nivel pot exista mai multe tipuri de probe și suite. Vezi [modelul comun de testare](docs/testing/README.md#model-comun-de-testare) și ghidurile proiectelor pentru perimetru și selecție.

**Framework-uri și biblioteci ATF**

| Proiect | Unitar | Componente | Integrare | E2E |
| --- | --- | --- | --- | --- |
| ATF J8 | [Configurare](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-core/README.md#verificare) | [Cont și checkout](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/README.md#dovezi-de-componentă-pentru-cont-și-checkout) | [Lansare JUnit](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-junit/README.md#responsabilitate) | [Catalog și achiziții](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#selecția-existentă-a-aplicației) |
| ATF C# | [Configurare](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-core/README.md#at-a-glance) | [Cont și checkout](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-shop/README.md#dovezi-de-componentă-pentru-cont-și-checkout) | [Punte Java de raportare](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/README.md#at-a-glance) | [Identitatea din catalog](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#catalogul-rapoartelor) |
| ATF TypeScript | [Reguli de configurare](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md#test-coverage) | [Pagină locală în browser](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md#alege-motorul) | [Publicare raport prin JVM](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-reporting/README.md#limita-operațională) | [Cumpărături Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/README.md#califică-cele-cinci-cazuri-de-cumpărare-shop) |
| ATF Python | [Bugete invalide](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md#contract-test-și-dovadă) | [Pagină locală în browser](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md#selecții-cu-browser) | [Punte Java și audit](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/README.md#verificare-automată) | [Catalog și achiziții](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md#catalogul-rapoartelor) |
| ATF J0 | [Reguli de execuție](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md#teste) | [Contracte de randare](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting-tests/README.md#alege-nivelul-dovezii) | [Consumator JAR publicat](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting-tests/README.md#gate-ul-bibliotecii-distribuite) | [Achiziție în browser](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-test-practice-shop/README.md#variantele-e2e) |
| ATF AI | [Registrul de furnizori](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-core/src/main/java/com/ui/engine/README.md#verificare) | [Validarea produsului](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-tests/README.md#package-map) | [Trafic HTTP din browser](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-playwright/README.md#verificare) | [Scenarii UI la cerere](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-tests/README.md#execution) |
| ATF J1 | [Reguli API](https://github.com/crististefanita/atf_j1/blob/main_RO/atf-test-practice-shop/README.md#verificare-rapidă) | [Suită Shop locală](https://github.com/crististefanita/atf_j1/blob/main_RO/atf-test-practice-shop/docs/api/README.md#cum-se-verifică-modulul) | [Contract Shop HTTP live](https://github.com/crististefanita/atf_j1/blob/main_RO/atf-test-practice-shop/docs/api/README.md#boundary-ul-probelor-api) | [Achiziții cu și fără cont](https://github.com/crististefanita/atf_j1/blob/main_RO/atf-test-practice-shop/docs/journeys/README.md#variantele-e2e) |
| ATF J2 | [Istoricul convergenței](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#istoricul-convergenței--snapshot-terminal) | [Mock și SQL încorporat](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#verificare-și-navigare) | [Observator Kafka și SQL](https://github.com/crististefanita/atf_j2/blob/master/atf-test-eventuate/README.md#live-și-sql-generic--intrări-curente) | [Saga nedemonstrată](https://github.com/crististefanita/atf_j2/blob/master/README.md#harta-straturilor-de-test) |

**Laboratoare de arhitectură**

| Proiect | Unitar | Componente | Integrare | E2E |
| --- | --- | --- | --- | --- |
| Whist | [Reguli de punctaj](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/game-core/src/test/README.md#colecții-și-oracole) | [Editarea numelui](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/atf-card-table-ui/src/test/README.md#pe-scurt) | [Biblioteci comune](https://github.com/crististefanita/whist/blob/main_RO/atf-tests/src/test/README.md#cum-se-aleg-probele) | [Reluare pe APK semnat](https://github.com/crististefanita/whist/blob/main_RO/atf-test-android/src/test/java/atf/android/e2e/release/README.md#pe-scurt) |
| Rentz | [Reguli de levată](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/game-core/README.md#contracte) | [Reluarea sesiunii](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/app/README.md#verificare) | [Adopția binarelor UI comune](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#pe-scurt) | [Mâini și istoric pe Android](https://github.com/crististefanita/rentz/blob/main_RO/atf-tests/README.md#acceptanța-android-locală) |
| Chess | [Scor la remiză](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/README.md#verificări-de-conservare) | [Recuperarea arhivei](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/README.md#acoperirea-persistenței) | [Paritate JVM și Web](https://github.com/crististefanita/chess/blob/main_RO/web/README.md#build-și-verificare) | [Reluare Game Review](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md#reluarea-game-review-pe-android-și-web) |

</details>

<a id="release-evidence"></a>
<a id="dovezile-de-release"></a>

<details>
<summary>Dovezile de release</summary>

Indexul public Rentz descrie recepțiile și rapoartele Extent originale păstrate în arhiva locală.

| Laborator | Recepții | Extent | Manifest |
| --- | --- | --- | --- |
| Whist | [Verdicte Android](https://github.com/crististefanita/whist/blob/main_RO/release/0.26.0/reports/e2e/README.md#fluxuri) | [Rapoarte de componentă](https://github.com/crististefanita/whist/blob/main_RO/release/0.26.0/reports/README.md#rapoarte-de-componentă) | [Identitatea ediției](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) |
| Rentz | [Index probe native](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) | [Index arhivă Extent](https://github.com/crististefanita/rentz/blob/main_RO/release/0.34.0/reports/README.md#dovezi-de-calificare-pentru-rentz-lab-0340) | [Sursă și APK semnat](https://github.com/crististefanita/rentz/blob/main_RO/release/0.34.0/README.md#rentz-lab-0340) |
| Chess | [Identități de execuție](https://github.com/crististefanita/chess/blob/main_RO/release/0.18.1/reports/README.md#identitățile-execuțiilor-și-probele-înlocuitoare) | [Pași și capturi](https://github.com/crististefanita/chess/blob/main_RO/release/0.18.1/reports/README.md#acceptare) | [Calificare și build](https://github.com/crististefanita/chess/blob/main_RO/release/0.18.1/reports/README.md#proveniență-și-audit-offline) |

</details>

<a id="games"></a>

## Laboratoare de arhitectură

Laboratoarele arată unde reutilizăm un modul, unde păstrăm reguli locale și cum verificăm fiecare graniță.

| Laborator | Graniță | Joacă | Teste | RAG | Dovezi |
| --- | --- | --- | --- | --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main_RO/README.md) | Contract masă comună | [Web](https://github.com/crististefanita/whist/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/whist/blob/main_RO/release-tools/scripts/README.md#ordinea-calificării) | [Audit](https://github.com/crististefanita/whist/blob/main_RO/release/0.26.0/reports/README.md) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main_RO/README.md) | [Masă comună](https://github.com/crististefanita/rentz/blob/main_RO/rentz-lab-app/ui-library/README.md#responsabilități), punctaj separat | [Web](https://github.com/crististefanita/rentz/blob/main_RO/README.md#jocul) | [Strategie](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/README.md#ghiduri) | [Ghid](https://github.com/crististefanita/rentz/blob/main_RO/README.md#verificare-și-livrare) | [Audit](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main_RO/README.md) | Paritate JVM, Android și Web | [Web](https://github.com/crististefanita/chess/blob/main_RO/README.md#play) | [Strategie](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/README.md) | [Ghid](https://github.com/crististefanita/chess/blob/main_RO/docs/release/README.md#context-consultativ) | [Audit](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#dovezi-și-arhivare) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

<a id="dovezi-și-limite"></a>

<a id="lecții-de-proiectare"></a>

<a id="infrastructura-pentru-verificare-cu-ai"></a>

## De la idee la o schimbare ATF verificată

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: De la criteriul de acceptanță la o decizie pe dovezi
    accDescr: Echipa stabilește un criteriu observabil. Planul consemnează revizia și sursele. Testele native produc dovezi. Echipa le verifică față de criteriu și decide dacă acceptă schimbarea.
    Criterion["Criteriu"] -->|ghidează| Plan["Plan cu surse"]
    Plan -->|cere| Proof["Dovezi native"]
    Proof -->|susține| Decision["Decizie"]
```

<details>
<summary>Legendă — responsabilitatea verificării</summary>

- O revizie nouă cere [revalidarea probelor](#evidence-contract).
- Dacă lipsesc probe obligatorii, feedback-ul rămâne deschis.

</details>

<details>
<summary>Pași și repere</summary>

1. **Criteriu.** Consemnează în feedback diferența observată, responsabilul și un criteriu de acceptanță observabil.
2. **Plan cu surse.** Fixează revizia și citează codul, aserțiunile și README-ul. Clarifică diferențele cu proprietarul înainte de implementare.
3. **Dovezi native.** Reproduce problema cu un test la [nivelul de testare](#test-levels) potrivit. Actualizează local codul, testele și README-ul unde este cazul, apoi rulează regresia afectată și cazul negativ relevant. Păstrează verdictul nativ și raportul Extent când suita îl emite.
4. **Decizie.** Aplică guvernanța locală și consemnează revizia acceptată prin [revizuirea umană](#philosophy) înainte de a închide feedback-ul.

Consultăm proiectele adiacente în regim de citire și consemnăm versiunea sau revizia folosită. Propunerile pentru un mecanism comun merg la proprietar, iar consumatorul preia versiunea calificată. [Regulile comune J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#mecanisme-și-politică-locală) · [Corespondența schimbare–dovadă în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#potrivește-schimbarea-cu-dovada-sa) · [Mentenanță și feedback în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#maintenance-and-feedback).

</details>

<a id="philosophy"></a>

## Filozofie de inginerie

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: AI propune, ATF verifică, HITL decide
    accDescr: AI formulează recomandări pe baza surselor citate. ATF consemnează verificările native față de criteriul convenit. În revizuirea umană, echipa confruntă propunerile cu dovezile și decide acceptarea.
    AI["AI propune"] -.->|recomandare| HITL["HITL decide"]
    ATF["ATF verifică"] -->|dovezi native| HITL
```

<details>
<summary>Legendă — propunere, dovezi și decizie</summary>

- AI formulează propuneri pe baza surselor citate.
- ATF verifică comportamentul și regulile de admitere.
- HITL (human-in-the-loop) examinează probele și decide acceptarea.

</details>

<details>
<summary>Principii și exemple</summary>

<a id="contract-și-verificare"></a>

### Stabilește criteriul înainte de probă

- **Criteriu.** Definește rezultatul așteptat și ce l-ar infirma.
- **Observație.** Scenariul fixează așteptarea. Adaptorul consemnează ce s-a întâmplat.
- **Verdict.** Compară observația cu așteptarea. Runnerul consemnează rezultatul.

[Ciclul unei verificări în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#how-a-check-runs) · [Scenariu și verdict în J1](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict).

<a id="guvernanță-și-reutilizare"></a>

### Testează regulile de acceptare

- **Regulă.** Verifică un caz admis, unul respins și corecția. [Verificările J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#verificare-și-publicare).
- **Reutilizare.** Proprietarul califică pachetul. Consumatorul verifică versiunea și aplică politica locală. [Verificarea locală](#platforma-atf).
- **Portabilitate.** Shop păstrează criteriul în toate limbajele. Fiecare runner înregistrează propriul verdict. [Cele patru ediții Shop](#automatizare).

<a id="învățare-și-autoritate"></a>

### Decide pe dovezi și păstrează ce ai învățat

- **Decizie.** Echipa judecă dacă dovezile susțin acceptarea.
- **Învățare.** Păstrează defectele confirmate ca regresii sau cazuri citabile în revizuiri asistate de AI. [Trasabilitatea în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#traceability-contract).

### Ce susțin dovezile

- **Determinismul** ajută la reproducerea unui rezultat, inclusiv a unei erori.
- **Consistența** arată acordul între implementări.
- **Validitatea** depinde de criteriul independent și de ce poate observa proba.

J2 separă transportul simulat de observațiile pe Kafka real. [Modelul de verificare J2](https://github.com/crististefanita/atf_j2/blob/master/README.md#model-de-evoluție-și-verificare) · [Verificările din laboratoare](#games) · [Dovezile de release](#release-evidence).

</details>
