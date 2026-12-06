# Atlas — ecosistem de Quality Engineering

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## Pe scurt

Framework-urile ATF execută testele. Bibliotecile comune publică dovezile, iar guvernanța verifică regulile. Proiectele își păstrează verdictul. Jocurile pun aceste contracte la probă pe Android și Web.

[Framework-uri](#frameworks) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Patru limbaje](#automatizare) · [Laboratoare](#games)

Pentru o lectură rapidă, începe cu [arhitectura](#architecture). Pentru o evaluare tehnică, urmărește [regula și testul](#verificare), apoi [dovada](#indicators).

<a id="architecture"></a>
<a id="frameworks"></a>

## 1. Framework-uri ATF

Scenariul stabilește așteptarea. Adaptorul observă sistemul. Testul compară cele două și emite verdictul.

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Cum se formează verdictul testului
    Contract["Așteptare"]
    Evidence["Observații"]
    Verdict["Verdict"]
    Contract -->|oferă reper| Verdict
    Evidence -->|susțin| Verdict
```

<details>
<summary><strong>Legendă — cine decide</strong></summary>

- Scenariul definește criteriul înainte de rulare. Playwright, Selenium sau adaptorul API furnizează observația.
- Verdictul aparține testului. Extent păstrează comparația și contextul rulării.

</details>

| Proiect | Atu demonstrat |
| --- | --- |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Contracte UI/API cu adaptoare Playwright și Selenium, REST Assured și TestNG. [Arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Teste API și Web pentru Shop și AutoEx, cu contracte proprii fiecărei aplicații. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Separă probele Eventuate pe transport simulat de observarea Kafka reală. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |
| [ATF Shop](#automatizare) | Același model de verificare în patru limbaje. |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## 2. Biblioteci și guvernanță

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) publică mecanismele comune. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) verifică surse, dependențe și documentație. [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publică rezultatul furnizat de proiect. Politica locală și acceptanța rămân la consumator.

<details>
<summary><strong>Exemple de guvernanță</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Politică și reverificare
    Policy["Politică"]
    Check["Verificare"]
    Finding["Constatare"]
    Repair["Reverificare"]
    Policy -->|ghidează| Check
    Finding -->|orientează| Repair
```

<details>
<summary><strong>Legendă — abatere și reverificare</strong></summary>

- Testul de guvernanță respinge cazul invalid și acceptă remedierea.
- Constatarea păstrează regula, observația și selecția de reverificare.

</details>

- **J0.** Testul respinge o copie a mecanismului de guvernanță ascunsă în Core. [Regula și proprietarul](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)
- **ATF AI.** `IMPORT-WILDCARD` păstrează calea Java și indică testul de reverificare. [Diagnostic și remediere](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/guides/Failure_Diagnostics.md)

</details>

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## 3. AI, RAG și dovezi

AI propune schimbări. RAG leagă răspunsul de sursa citată, iar LangGraph ordonează pașii. Acceptanța aparține verificării native a proiectului.

- **ATF TS · implementat.** Commitul și dovezile rulării sunt legate în checkpoint. La reluare, fluxul verifică aceste intrări și preia verdictul nativ. [Contract RAG](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Strategie de testare](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md)
- **Chess Lab · pilot.** LangGraph reconciliază suitele și dovezile. `ReleaseGate` califică livrarea. [Pilot](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Calificare și dovezi](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

<details>
<summary><strong>Schema LangGraph · ATF TS</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; } @media (max-width: 400px) { g.root { transform: translate(-22px, 0) scale(.85); transform-origin: 0 0; } } @media (max-width: 260px) { g.root { transform: translate(-25px, -2px) scale(.73); } }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Sursele checkpointului ATF TS
    subgraph Flow[" "]
        direction TB
        Input["Commit Git<br/>Dovezi native"]
        Resume["Checkpoint"]
        Input -->|leagă| Resume
    end
    style Flow fill:none,stroke:none
```

<details>
<summary><strong>Legendă — sursă, dovadă, verdict</strong></summary>

- Checkpointul păstrează identitatea sursei și a dovezilor. La reluare se reconfirmă ambele.
- Verificarea nativă decide verdictul. LangGraph îl returnează împreună cu citările.

</details>

[Implementarea checkpointului și a reluării](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)

</details>

<a id="automatizare"></a>

## 4. Același contract, patru limbaje

În Practice Shop, scenariul deține comparația, Playwright sau Selenium observă browserul, iar runnerul păstrează rezultatul nativ. Extent este suprafața comună de audit.

| Variantă | Atu |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java, JUnit și raportare directă. [Cohortă pe ambele motoare](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit păstrează verdictul, iar o punte apelează biblioteca Java originală. [Contract de raportare](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| ATF Python (`atf_py`) | pytest și uv, cu același contract Shop. README public neconfirmat. |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | Scenarii cu `node:test` și revizuire RAG legată de dovezi. [Descrierea fluxului](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) |

<details>
<summary><strong>Schema raportării comune</strong></summary>

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; } .flowchart-link { stroke: #78828e !important; } .marker { fill: #78828e !important; stroke: #78828e !important; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8,"diagramPadding":12}}}%%
flowchart LR
    accTitle: Adaptoarele de raportare
    Direct["J8"]
    Bridge["Punte locală"]
    Report["ATF Reporting"]
    Direct -->|apelează| Report
    Bridge -->|apelează| Report
```

<details>
<summary><strong>Legendă — integrare și raport</strong></summary>

- J8 apelează direct biblioteca. C#, Python și TypeScript o folosesc printr-o punte.
- Rapoartele sunt comparabile prin scenariile selectate și dovezile native ale fiecărui runner.

</details>

[Exemplu de dovadă Extent în J8](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md)

</details>

<a id="games"></a>

## 5. Laboratoare de validare

Jocurile verifică reutilizarea regulilor Java, diferențele dintre Android și Web și trasabilitatea livrării.

| Laborator | Atu verificat |
| --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) · [Joacă](https://crististefanita.github.io/whist/) | Levate și continuitatea mesei pe platforme. [Strategie](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) · [Joacă](https://crististefanita.github.io/rentz/) | Punctajul celor opt subjocuri și dovada asociată ediției. [Manifest și rapoarte](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) · [Joacă](https://crististefanita.github.io/chess/) | Reluarea partidei și Game Review pe Android și Web. [Strategie](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |

<a id="status"></a>

## Stadiu și direcții

- **Implementat:** framework-uri, biblioteci, suitele Shop documentate, revizuirea RAG din ATF TS și jocurile publicate.
- **Experimental:** pilotul LangGraph din Chess. În J2, probele Kafka rămân distincte de acceptanța aplicației Eventuate complete.
- **Direcții:** calificare Shop comparabilă între limbaje și indicatori legați de commit și selecția testată.

<a id="indicators"></a>

## Indicatori și dovezi

Fiecare reper are un perimetru explicit. Comparațiile noi păstrează commitul, selecția, mediul și rezultatul brut.

| Indicator | Reper public |
| --- | --- |
| Mentenabilitate | 13 module în perimetrul J0. [Inventar și controale](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) |
| Fiabilitate | J8: 12/12 execuții trecute în cohorta 20261203-082131. [Rapoarte](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| Acoperire | J8: 6 scenarii pe fiecare motor. [Cohortă](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) · [Metoda JaCoCo](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Test_Coverage.md) |
| Costul guvernanței | J0: 1.949 fișiere, 75,3 s → 17,4 s, aceleași constatări. Suma vârfurilor de heap a crescut. [Măsurători brute](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json) |

<a id="lectii"></a>

## Lecții de proiectare

<details>
<summary><strong>Din probe în decizii</strong></summary>

- **Alege testul care vede defectul.** Componente pentru reguli și stare, probe pe platformă pentru afișare sau reluare. [Strategia Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md)
- **Leagă dovada de sursă.** Păstrează commitul, selecția și raportul original. [Procesul de calificare](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
- **Măsoară separat AI.** Poziții noi pentru transfer, dueluri pereche și incertitudine pentru Elo. [Protocol Hard A/B](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md)
- **Extrage un mecanism când se repetă contractul.** Regula locală rămâne la proiectul care o verifică.

</details>

Inventar public verificat la 6 decembrie 2026. [Depozite](https://github.com/crististefanita?tab=repositories).
