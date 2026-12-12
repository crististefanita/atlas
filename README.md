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

Harta leagă porturile Shop și proiectele Java de bibliotecile pe care le folosesc.

<a id="java-examples"></a>

```mermaid
%%{init: {"theme":"neutral","look":"classic","layout":"dagre","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":10,"rankSpacing":8,"padding":5,"diagramPadding":8,"minNodeWidth":12}}}%%
flowchart LR
    accTitle: Cum folosesc proiectele ATF bibliotecile comune
    accDescr: Porturile Shop urmează Java J8 și folosesc bibliotecile J0 prin puntea JVM. Java J8 și celelalte proiecte Java le folosesc direct.
    Ports["Porturi Shop"] -.->|urmează| J8["Java J8"]
    Ports -->|prin JVM| J0["Biblioteci J0"]
    J8 -->|consumă| J0
    Java["Cadre Java"] -->|consumă| J0
    classDef reference fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class J8 reference
```

<details>
<summary>Legendă — dependențe și ghiduri de proiect</summary>

- **Săgețile continue** arată folosirea bibliotecilor [atf_j0](#platforma-atf). Java J8 și celelalte proiecte Java le încarcă direct. Porturile Shop folosesc puntea JVM.
- **Săgeata întreruptă** leagă porturile de [reperul scenariilor Shop](#automatizare).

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

<a id="test-change-registers"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: De la selecția testelor la decizia proiectului
    accDescr: Strategia orientează selecția din matrice. Pentru o cale protejată, registrul indică proba cerută. Rezultatul nativ susține decizia proiectului. LangGraph poate semnala lipsuri.
    Strategy["Strategie"] -->|orientează| Selection["Selecție din matrice"]
    Register["Control din registru"] -->|indică proba| Selection
    Review["RAG · LangGraph"] -.->|semnalează lipsuri| Selection
    Selection -->|prin rulare| Evidence["Rezultat nativ"]
    Evidence -->|susține| Decision["Decizia proiectului"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Review advisory
```

<details>
<summary>Legendă — matrice, strategie, dovezi și registru pe proiect</summary>

- **Matrice** arată ce probe există și cum le selectezi. **Strategie** arată ce probă poate verifica comportamentul urmărit.
- **Dovezi** duc la catalogul de rezultate sau la ghidul de reproducere. **Registru** leagă schimbarea unui test protejat de control și de proba cerută.

| Proiect | Matrice | Strategie | Dovezi | Registru |
| --- | --- | --- | --- | --- |
| ATF J8 | [Module și niveluri](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF C# | [Module și niveluri](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-module--niveluri-de-testare) | [NUnit și Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF TypeScript | [Limite și selecții](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [Node și Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF Python | [Limite și selecții](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingGuide.md#alege-proba) | [pytest și Extent](https://github.com/crististefanita/atf_py/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/atf_py/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J0 | [Suite și niveluri](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingGuide.md#test-matrix) | [Biblioteci](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/ATF_TestingStrategy.md) | [Rețete de rulare](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/execution/runnable-tests/README.md) | [Registru](https://github.com/crististefanita/atf_j0/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF AI | [Selecții native](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingGuide.md#test-matrix) | [Niveluri de probă](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte native](https://github.com/crististefanita/ATF_AI/blob/main_RO/artifacts/reports/README.md) | [Registru](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J1 | [Module și niveluri](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Shop și AutoEx](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Rapoarte publicate](https://github.com/crististefanita/atf_j1/blob/main_RO/release/test-evidence/README.md) | [Registru](https://github.com/crististefanita/atf_j1/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| ATF J2 · Eventuate | [Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Testing_Guide.md#j2-test-matrix) | [MOCK, H2 și LIVE](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/ATF_TestingStrategy.md) | [Catalog Eventuate](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/testing/ATF_Evidence_Catalog.md) | [Registru](https://github.com/crististefanita/atf_j2/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| ATF J3 · Speech | [Module și niveluri](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing.md#detailed-module--test-level-matrix) | [Audio și dispozitive](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/execution/ATF_Speech_Testing_Strategy.md) | [Verdict și Extent](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/handbook/Testing.md#evidence) | [Registru](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review) |
| Whist | [Maven, Gradle, Web](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingGuide.md#matrice-detaliată-modul--nivel-de-testare) | [Probe pe platforme](https://github.com/crististefanita/whist/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Audit Android](https://github.com/crististefanita/whist/blob/main_RO/release/README.md#parcurgerea-auditului) | [Registru](https://github.com/crististefanita/whist/blob/main_RO/docs/governance/ATF_TestChangesBaseline.md#test-change-proof-flow) |
| Rentz | [Niveluri](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestMatrix.md) | [Reguli și Android](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) | [Ediții calificate](https://github.com/crististefanita/rentz/blob/main_RO/release/README.md#ultima-ediție-calificată) | [Registru](https://github.com/crististefanita/rentz/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |
| Chess | [Module și niveluri](https://github.com/crististefanita/chess/blob/main_RO/atf-tests/test-matrix.md#modul--nivel-de-testare) | [Fluxuri de joc](https://github.com/crististefanita/chess/blob/main_RO/docs/testing/ATF_TestingStrategy.md) | [Dovezi de livrare](https://github.com/crististefanita/chess/blob/main_RO/release/README.md#ediția-publicată) | [Registru](https://github.com/crististefanita/chess/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md) |

</details>

<details>
<summary>Biblioteci comune, responsabilități locale</summary>

- [Core](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-core/README.md) definește porturile și contractele pe care proiectul le conectează la adaptoarele și configurația locală.
- [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md) evaluează schimbările protejate pe baza profilului de căi și a controalelor proiectului.
- [Reporting](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-reporting/README.md) publică în Extent observațiile și verdictele furnizate de proiectul consumator.

J8 verifică biblioteca pe care o încarcă și aplică politica proprie. [Integrarea bibliotecii în J8](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/README.md#biblioteca-comună-și-politica-locală)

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

În dezvoltarea asistată de AI, proiectăm cu aceeași grijă implementarea și verificarea ei. O decizie trebuie să poată fi urmărită până la regula aprobată, verdictul nativ și dovada din rularea respectivă.

<a id="engineering-test-changes"></a>

### Cum protejăm criteriul de acceptare

Proiectul deține criteriul de acceptare. O propunere care schimbă un test protejat trece prin aprobarea și verificarea stabilite de proiect.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Revizuirea unei schimbări de test protejate
    accDescr: Schimbarea unui test protejat cere un control eligibil al proiectului. Domeniul aprobat stabilește proba nativă. O schimbare respinsă revine la revizuire.
    Change["Schimbare de test"] -->|cere| Control{"Control eligibil?"}
    Control -->|admis| Proof["Probă nativă"]
    Control -->|respins| Review["Revizuire"]
```

<details>
<summary>Legendă — aprobarea și dovada schimbării</summary>

- **Controlul urmărește schimbarea concretă.** `TestChangeGate` cere un singur control în termen pentru baza revizuită și calea exactă. Ștergerea unui test protejat cere permisiune explicită. [Controlul J0](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/src/main/java/atf/governance/changes/TestChangeGate.java)
- **Registrul leagă aprobarea de dovadă.** J8 păstrează refuzul așteptat cu aprobarea retrasă și rezultatul nativ după restabilirea ei. Responsabilul de guvernanță verifică ambele rezultate înainte de a închide revizuirea. [Registrul J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/governance/ATF_Test_Changes_Baseline.md#test-change-review)

</details>

<a id="engineering-context"></a>
<a id="contextul"></a>
<a id="guvernanță-și-reutilizare"></a>
<a id="engineering-observation"></a>

### Cum susținem o concluzie

Contractul spune ce comportament așteptăm. Runnerul nativ consemnează verdictul, iar politica proiectului stabilește dacă dovada susține calificarea.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: De la observație la decizia proiectului
    accDescr: Contractul fixează rezultatul așteptat, iar proba produce o observație. Verdictul nativ rezultă din compararea lor. Decizia se sprijină pe dovada admisă conform politicii proiectului.
    Contract["Contract"] -->|fixează| Expected["Așteptat"]
    Test["Probă"] -->|produce| Observed["Observat"]
    Expected -->|criteriu| Verdict["Verdict nativ"]
    Observed -->|fapt| Verdict
    Verdict -->|dovadă admisă| Decision["Decizie"]
```

<details>
<summary>Legendă — de la regula comună la dovada admisă</summary>

| Zonă | Model | Ce păstrăm |
| --- | --- | --- |
| Cod | Porturi și adaptoare | În J1, acțiunile comune întorc observații. Shop și AutoEx păstrează regula care le dă sens. [J1, de la observație la verdict](https://github.com/crististefanita/atf_j1/blob/main_RO/README.md#de-la-observație-la-verdict) |
| Teste | Oracol independent | În Shop, așteptarea funcțională rămâne aceeași între limbaje și runnere native. În Whist, un loc deplasat verifică dacă oracolul detectează regresia. [Contractul Shop](docs/testing/j8-parity.md#reguli-observabile) · [Probele mesei Whist](https://github.com/crististefanita/whist/blob/main_RO/whist-lab-app/card-table-core/README.md#verificare) |
| Documentație | Documentație ca cod | J3 verifică matricea față de declarațiile Maven și JDK. Controlul semnalează abaterile dintre ghid și configurația de build. [Verificările J3](https://github.com/crististefanita/atf_j3/blob/main_RO/docs/governance/README.md#shared-documentation-governance) |

Calificarea cere dovezi din rularea originală și din scenariul verificat. Testele de guvernanță C# resping un raport HTML modificat, un rezultat nativ din altă rulare sau o observație API împrumutată din alt scenariu. [Testele de admitere a dovezilor în C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-governance/src/test/NativeRunEvidenceTests.cs)

</details>

<a id="engineering-reuse"></a>
<a id="învățare-și-autoritate"></a>
<a id="reluarea-unei-revizuiri"></a>

### Ce rămâne util la următoarea revizuire

O dovadă rămâne utilă cât timp îi putem regăsi sursa și rularea și îi putem confirma valabilitatea pentru schimbarea curentă.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Când rămâne valabilă o dovadă
    accDescr: RAG și LangGraph aduc contextul citat. Revizuirea compară sursa, selecția și dovada. Concordanța permite reutilizarea, iar o diferență trimite la domeniul de reverificat.
    Evidence["Dovadă"] -->|de evaluat| Review{"Se aplică?"}
    Context["RAG · LangGraph"] -.->|orientează| Review
    Review -->|da| Retain["Reutilizează"]
    Review -->|altfel| Recheck["Reverifică"]
    classDef advisory fill:#edf3f8,stroke:#7d98ae,color:#17354c
    class Context advisory
```

<details>
<summary>Legendă — citare, rezultat și condiții de reutilizare</summary>

**Săgeata întreruptă** indică aportul consultativ al RAG și LangGraph. Proiectul verifică valabilitatea dovezii.

- **Citarea ancorează afirmația.** În ATF AI, comportamentul citit are o sursă. Comportamentul observat la execuție păstrează și identitatea testului executat, cu verdictul său. [Sursa și dovada în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/atf-atlas/README.md#review-breadth-and-quality-axes)
- **Orchestrarea păstrează verdictul nativ.** TypeScript regăsește sursele prin potrivirea termenilor. Fluxul LangGraph aduce citările, apoi invocă proba nativă. Reluarea compară sursa și inventarul dovezilor înainte și după execuție. [Fluxul TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-rag/src/index.ts)
- **Reutilizarea depinde de intrări.** Pentru o schimbare limitată la Markdown din `docs/`, Rentz verifică recipisa originală și intrările Gradle. Dacă intrările coincid, păstrează XML-ul JVM. Dacă diferă, Gradle rulează din nou testele. [Reutilizarea în Rentz](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_Qualification.md#engine-editorial-reuse)

</details>

**Ce merită măsurat.** Urmărim o schimbare asistată de AI de la propunere la calificare. Evaluăm relevanța surselor regăsite, măsurăm efortul revizuirii și verificăm dacă altcineva poate reproduce rezultatul.
