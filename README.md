# Atlas — ecosistem de Quality Engineering

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## Pe scurt

Atlas reunește framework-uri ATF, biblioteci comune și reguli executabile pentru Quality Engineering. Arhitectura separă scenariul, adaptorul de execuție, verdictul și publicarea dovezilor. Echipele pot reutiliza mecanismele și își pot păstra propriile reguli de acceptanță. Jocurile arată cum se aplică aceste contracte în produse cu stare, interfață și livrare pe mai multe platforme.

[Framework-uri ATF](#frameworks) · [Biblioteci și guvernanță](#platforma-atf) · [AI și orchestrare](#ai-si-verificare) · [Consistență între limbaje](#automatizare) · [Laboratoare](#games)

- **Recrutori:** [Arhitectura pe scurt](#architecture) și [reperele măsurate](#indicators).
- **Ingineri:** [contractul comun Shop](#automatizare) și [dovezile de execuție](#indicators).
- **Arhitecți:** [proprietatea bibliotecilor și a regulilor](#platforma-atf), plus [stadiul inițiativelor](#status).

<a id="architecture"></a>
<a id="frameworks"></a>

## 1. Framework-uri de automatizare a testării

Contractul definește așteptarea înainte de execuție. Adaptorul observă sistemul, verificarea proiectului calculează verdictul, iar raportarea păstrează comparațiile și contextul rulării. Selecția de teste pornește de la comportamentul care poate eșua.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Contract["Contract"]
    Exec["Execuție"]
    Evidence["Observații"]
    Verdict["Verdict"]
    Contract -->|configurează| Exec
    Evidence -->|susțin| Verdict
```

<details>
<summary><strong>Legendă — contract și dovadă</strong></summary>

- Fluxul de execuție produce observații în limitele contractului și ale configurației.
- Testul compară observațiile cu așteptarea. Extent păstrează comparația și rezultatul furnizat.

</details>

| Proiect | Ce demonstrează |
| --- | --- |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Framework Java modular pentru REST API și browser, cu TestNG, REST Assured, Playwright și Selenium. |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Teste API și browser pentru Practice Shop și Automation Exercise, cu Java, JUnit și Playwright. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Mesagerie Eventuate cu Java, Kafka și JDBC. Scope-ul separă transportul simulat, observerul Kafka probat și aplicația completă. |
| [ATF Shop](#automatizare) | O familie de suite de browser care păstrează același model de verificare în patru limbaje. |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## 2. Biblioteci comune și guvernanță executabilă

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) publică mecanismele reutilizabile. Governance Kit inspectează surse, dependențe și documentație prin politici explicite. ATF Reporting publică în Extent comparațiile și verdictul furnizate de proiect. Consumatorul deține politica locală, inventarul testelor și decizia de acceptanță.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    J0["ATF J0"]
    Kit["Governance Kit"]
    Project["Proiect"]
    Policy["Politică locală"]
    J0 -->|publică| Kit
    Project -->|definește| Policy
```

<details>
<summary><strong>Legendă — proprietate și control</strong></summary>

- Biblioteca deține regulile reutilizabile. Proiectul fixează versiunea și configurează perimetrul.
- Testele de guvernanță verifică atât cazul invalid, cât și remedierea lui. Raportul păstrează regula și observația.

</details>

- **Dependențe:** în J0, testul respinge o copie a mecanismului de guvernanță ascunsă în Core și acceptă sursa reparată. [Harta reutilizării și a responsabilităților](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md)
- **Diagnostic:** în ATF AI, o încălcare `IMPORT-WILDCARD` păstrează calea Java și regula. Mesajul indică proprietarul contractului și selecția de reverificare. [Exemplul și procedura de remediere](https://github.com/crististefanita/ATF_AI/blob/main/docs/governance/guides/Failure_Diagnostics.md)
- **Raportare:** biblioteca publică rezultatul evaluat de consumator. Contractul descrie conținutul raportului și limitele verificării lui. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## 3. Integrare AI și orchestrare

AI asistă analiza codului și propune schimbări, teste sau documentație. Decizia urmează criteriile proiectului și dovezile produse de verificări independente. RAG aduce context citabil din surse. LangGraph ordonează pașii și face vizibil rezultatul fiecărui flux.

- **ATF TS · implementat.** Fluxul citează fragmente dintr-un commit Git și preia verdictul verificării native a proiectului.
- **Chess Lab · pilot.** Fluxul verifică reluarea, selecția suitelor și dovezile. Rezultatul este consultativ. `ReleaseGate` decide calificarea livrării.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    TS["ATF TS"]
    Native["Verdict nativ"]
    Chess["Chess Lab"]
    State["Stare pilot"]
    TS -->|preia| Native
    Chess -->|raportează| State
```

<details>
<summary><strong>Legendă — autoritatea verdictului</strong></summary>

- ATF TS păstrează decizia verificării native și citările care permit urmărirea ei.
- Pilotul Chess raportează concordanța dintre selecție și dovezi. Controlul de release își păstrează propriul verdict.

</details>

<details>
<summary><strong>Referințe LangGraph</strong></summary>

- [Contractul RAG ATF TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Implementarea ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)
- [Pilotul Chess Lab](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Calificarea livrării](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

</details>

<a id="automatizare"></a>

## 4. Consistență arhitecturală între limbaje

Practice Shop oferă un punct comun de comparație. Scenariul deține așteptarea, Playwright sau Selenium furnizează observațiile, runnerul nativ consemnează verdictul, iar Extent păstrează dovada. Versiunile și implementările adaptoarelor se aleg în fiecare proiect.

| Variantă | Limbaj · runner · build sau pachete |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java · JUnit · Maven |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | C# · NUnit · .NET |
| ATF Python (`atf_py`) | Python · pytest · uv |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript · Node.js (`node:test`) · npm |

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Observed["Observații"]
    Verdict["Verdict"]
    Extent["Extent"]
    Observed -->|susțin| Verdict
    Observed -->|alimentează| Extent
```

<details>
<summary><strong>Legendă — verdict și raport</strong></summary>

- J8 apelează direct biblioteca Java de raportare. C#, Python și TypeScript o folosesc printr-o punte locală.
- Paritatea se verifică prin scenarii și rezultate comparabile. Fiecare runner își păstrează dovezile native.

</details>

Varianta Python există local. Un README public GitHub rămâne de confirmat. [Strategia C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [Strategia TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md)

<a id="games"></a>

## 5. Jocuri și medii experimentale

Jocurile sunt laboratoare arhitecturale cu utilizare directă. Ele exercită reutilizarea regulilor Java între Android și Web, diferența dintre testele de componentă și probele pe platformă, precum și legătura dintre o versiune și dovezile sale.

| Laborator | Ce validează | Joacă online |
| --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) | Reguli, punctaj și continuitatea mesei pe platforme. [Strategie](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) | [Joacă Whist](https://crististefanita.github.io/whist/) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) | Punctajul celor opt subjocuri și trasabilitatea livrării. [Manifest și dovezi](https://github.com/crististefanita/rentz/blob/main/release/README.md) | [Joacă Rentz](https://crististefanita.github.io/rentz/) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) | Reguli, stare, Game Review și acceptanța Android/Web. [Strategie](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) | [Joacă șah](https://crististefanita.github.io/chess/) |

Java păstrează regulile, Gradle construiește aplicațiile Android, iar TeaVM aduce motorul în browser. Ediția web Chess rulează și Stockfish Lite prin WebAssembly. [TeaVM](https://teavm.org/)

<a id="status"></a>

## Stadiu și direcții

| Stadiu | Perimetru |
| --- | --- |
| Implementat | Framework-urile și bibliotecile publicate, suitele Shop documentate, revizuirea RAG din ATF TS, jocurile publicate pe Web. |
| Experimental | Pilotul LangGraph din Chess. În J2, probele pentru observerul Kafka au propriul perimetru, iar aplicația Eventuate completă rămâne neexecutată. [Scope J2](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |
| Direcții | Calificare Shop comparabilă între limbaje, cu aceeași selecție și dovezi native. Serii de indicatori legate de commit și perimetru. Teste de platformă pentru riscurile care cer un mediu real. |

<a id="indicators"></a>

## Indicatori și dovezi

Valorile de mai jos provin din selecții identificabile. Pentru comparații între versiuni, păstrăm commitul, inventarul, mediul și rezultatul brut. Scopul fiecărui exemplu limitează concluzia.

| Axă | Ce urmărim | Reper verificabil |
| --- | --- | --- |
| Mentenabilitate | Abateri de graniță pe schimbare și adopția bibliotecilor cu versiune fixată. | J0 declară 13 module în perimetrul guvernanței. [Inventar și controale](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) |
| Fiabilitate | Teste trecute din totalul selectat, cu eșecuri, erori și cazuri sărite vizibile. | J8: 12/12 execuții Shop trecute în cohorta 20261203-082131. [Rapoarte originale](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) |
| Acoperire | Scenarii funcționale acoperite pe motor. Liniile și ramurile sunt o măsurătoare distinctă. | J8: șase scenarii selectate pe fiecare dintre cele două motoare. [Cohorta J8](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md) · [Metoda JaCoCo](https://github.com/crististefanita/ATF_AI/blob/main/docs/quality/Test_Coverage.md) |
| Eficiența guvernanței | Durată pe același inventar, rezultate echivalente și cost de memorie. | J0, 1.949 fișiere: 75,3 s → 17,4 s, cu aceleași amprente pentru fapte și constatări. Suma vârfurilor de heap a crescut. [Recepția brută](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json) |

<a id="lectii"></a>

## Lecții de proiectare

- **Testează la nivelul care observă defectul.** Folosește componente pentru reguli și stare, apoi probe pe platformă pentru afișare, interacțiune sau reluare. [Strategia Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md)
- **Leagă dovada de versiune.** Păstrează commitul, selecția de teste și rapoartele originale. Verifică și cazul respins, și remedierea. [Calificarea Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) · [Guvernanța J8](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md)
- **Măsoară separat îmbunătățirea AI.** Folosește poziții noi pentru transfer și dueluri pereche pentru Elo. Raportează incertitudinea și partidele neterminate. [Protocolul Hard A/B](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md)
- **Păstrează mecanismul simplu.** Extrage o bibliotecă atunci când două proiecte au nevoie de același contract. O regulă locală rămâne la proiectul care o verifică.

**Inventar public verificat la 6 decembrie 2026.** Zece proiecte cu README public, plus Atlas. [Depozite publice](https://github.com/crististefanita?tab=repositories).
