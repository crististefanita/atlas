# Atlasul proiectelor publice

## Pe scurt

Joacă Whist, Rentz sau șah direct în browser. Apoi vezi cum sunt verificate regulile și interfețele, cum arată același model de testare în patru limbaje și cum devine un rezultat o dovadă pe care o poți inspecta. Atlasul reunește proiectele publice ale contului [crististefanita](https://github.com/crististefanita).

[Jocuri](#jocuri) · [ATF Shop](#automatizare) · [Platforma ATF](#platforma-atf) · [AI și verificare](#ai-si-verificare) · [Lecții învățate](#lectii)

### Harta portofoliului

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Atlas["Atlas"]
    Jocuri["Jocuri"]
    ATF["Automatizare"]
    Shop["ATF Shop"]
    Platforma["Platforma ATF"]
    Atlas -->|prezintă| Jocuri
    Atlas -->|grupează| ATF
    ATF -->|include| Shop
    ATF -->|include| Platforma
```

<details>
<summary><strong>Legendă — familiile din atlas</strong></summary>

- Primele săgeți separă jocurile de proiectele de automatizare, astfel încât cititorul să poată alege unde începe.
- Ramura ATF distinge variantele suitei Shop de bibliotecile și integrările reutilizabile. Relațiile sunt editoriale.

</details>

## Jocuri

Trei jocuri pentru browser și Android, cu reguli Java comune între cele două ediții ale fiecărui joc. Poți începe cu o partidă sau poți urmări, în README-ul jocului, traseul de la reguli la testare și livrare.

| Joc și README principal | Ce găsești | Joacă online |
| --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) | Whist românesc și Oh Hell, cu adversari locali. | [Deschide Whist](https://crististefanita.github.io/whist/) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) | Opt subjocuri Rentz, cu reguli și punctaje proprii. | [Deschide Rentz](https://crististefanita.github.io/rentz/) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) | Șah cu AI, probleme, deschideri și analiză cu Stockfish Lite. | [Deschide Chess Lab](https://crististefanita.github.io/chess/) |

**Tehnologii comune.** Java pentru regulile jocului, Gradle pentru aplicația Android și TeaVM pentru motorul rulat în browser. Ediția Web Chess folosește și Stockfish Lite prin WebAssembly. [Documentație TeaVM](https://teavm.org/).

<a id="automatizare"></a>

## ATF Shop în patru limbaje

Runnerul și integrarea cu browserul se adaptează la fiecare limbaj. Modelul de testare rămâne comun. Scenariul definește rezultatul așteptat, configurația selectează Playwright sau Selenium, iar Extent prezintă dovezile rulării.

| Variantă și README principal | Limbaj · runner · build sau pachete |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Java · JUnit · Maven |
| [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) | C# · NUnit · .NET |
| ATF Python (`atf_py`, README public neconfirmat) | Python · pytest · uv |
| [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) | TypeScript · Node.js (`node:test`) · npm |

<a id="verificare"></a>

### De la scenariul Shop la dovadă

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Scenariu["Scenariu Shop"]
    Browser["Browser"]
    Probe["Observații"]
    Verdict["Verdict"]
    HTML["Extent HTML"]
    Scenariu -->|controlează| Browser
    Browser -->|furnizează| Probe
    Probe -->|susțin| Verdict
    Probe -->|alimentează| HTML
```

<details>
<summary><strong>Legendă — execuție, verdict și raportare</strong></summary>

- În J8, C#, Python și TypeScript, Playwright sau Selenium furnizează observațiile. Scenariul le compară cu așteptările, iar runnerul consemnează verdictul.
- Raportul păstrează comparațiile și dovezile. J8 apelează direct biblioteca Java, iar celelalte variante folosesc o punte locală.

</details>

[Playwright](https://playwright.dev/) · [Selenium](https://www.selenium.dev/documentation/)

<a id="platforma-atf"></a>
<a id="reutilizare"></a>

## Platforma ATF și integrările de referință

Aici poți urmări reutilizarea de la bibliotecă la aplicație. J0 publică mecanisme comune, inclusiv ATF Reporting. J1 și J2 arată cum sunt aplicate în domenii diferite, iar ATF AI oferă un cadru modular pentru teste API și browser.

| Proiect și README principal | Rol | Tehnologii reprezentative |
| --- | --- | --- |
| [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) | Biblioteci de execuție, validare, raportare și guvernanță. | Java · Maven · JUnit · ExtentReports |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Teste API și browser pentru Practice Shop și Automation Exercise. | Java · Maven · JUnit · Playwright |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Verificări Eventuate pe transport simulat și pe servicii reale. | Java · JUnit · Kafka · JDBC |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Cadru modular pentru REST API și browser. | Java · TestNG · REST Assured · Playwright · Selenium |

<a id="ai-si-verificare"></a>

## AI în dezvoltare și verificare

Folosim AI pentru analiza schimbărilor și pentru propuneri de cod, teste și documentație. Verificarea urmărește comportamentul executat, prin aserțiuni și dovezi din proiectul care îl deține. În jocuri, adversarii AI și analiza Stockfish au roluri distincte de asistența folosită la dezvoltare.

| Ce vrei să verifici | De unde începi |
| --- | --- |
| Reguli de joc, componente și probe pe Android sau Web | [Strategia Whist](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) · [Strategia Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| Adaptoare de browser, comparații Shop și rapoarte | [Strategia ATF C#](https://github.com/crististefanita/atf_CS/blob/main/docs/Testing.md) · [Strategia ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |
| Reguli comune și controale specifice proiectului | [Harta guvernanței J0](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) · [Guvernanța J8](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md) · [Guvernanța Rentz](https://github.com/crististefanita/rentz/blob/main/docs/governance/README.md) |

<a id="rag-langgraph"></a>

### Ce orchestrează LangGraph

ATF TS folosește RAG pentru a găsi surse relevante și LangGraph pentru a lega citările de verificarea nativă. În Chess Lab, pilotul de release verifică reluarea, compară selecția de suite și reconciliază dovezile.

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    TS["ATF TS"]
    Citate["Citări Git"]
    Nativ["Verdict nativ"]
    Chess["Chess · reluare"]
    Suite["Selecție suite"]
    Dovezi["Dovezi"]
    Stare["Stare pilot"]
    TS -->|extrage| Citate
    Citate -->|precedă| Nativ
    Chess -->|precedă| Suite
    Suite -->|delimitează| Dovezi
    Dovezi -->|determină| Stare
```

<details>
<summary><strong>Legendă — citări și autoritate</strong></summary>

- ATF TS citează fragmente dintr-un commit și preia verdictul calculat de verificarea proiectului. Săgețile indică ordinea etapelor.
- În Chess, pilotul leagă suitele selectate de dovezile disponibile și raportează o stare consultativă. `ReleaseGate` stabilește calificarea livrării.

</details>

<details>
<summary><strong>Referințe — implementări și verificare</strong></summary>

- [Contractul RAG ATF TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Fluxul LangGraph ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts)
- [Pilotul Chess Lab](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Procedura de release Chess Lab](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
- [Documentație LangGraph](https://docs.langchain.com/oss/javascript/langgraph/overview)

</details>

<a id="lectii"></a>

## Lecții învățate

### Cum alegem nivelul de verificare

```mermaid
%%{init: {"themeVariables":{"fontSize":"15px"},"themeCSS":".nodeLabel, .nodeLabel p { font-size: 15px !important; line-height: 1.35 !important; } .edgeLabel, .edgeLabel p { font-size: 14px !important; font-weight: 400 !important; line-height: 1.2 !important; } .edgeLabel foreignObject { transform: translateY(-18px); overflow: visible; } .node rect { rx: 6px; ry: 6px; }","flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":40,"padding":10,"diagramPadding":24}}}%%
flowchart LR
    Schimbare["Schimbare"]
    Componente["Componente"]
    Platforma["Platformă"]
    Dovezi["Dovezi"]
    Schimbare -->|alege proba| Componente
    Schimbare -->|alege proba| Platforma
    Componente -->|produc| Dovezi
    Platforma -->|produce| Dovezi
```

<details>
<summary><strong>Legendă — acoperirea unei schimbări</strong></summary>

- Componentele verifică reguli și stare pe intrări controlate. Probele pe platformă urmăresc afișarea, interacțiunea și reluarea în mediul țintă.
- Când o schimbare atinge ambele responsabilități, verificăm ambele ramuri. Dovezile păstrează rezultatul și sursa rulării.

</details>

| Lecție | Cum se aplică |
| --- | --- |
| **Verifică la nivelul care poate observa defectul.** | Testează regulile pe stări controlate. Rezervă probele pe Android sau Web pentru comportamente dependente de platformă, cum ar fi afișarea, interacțiunea tactilă și reluarea. [Strategia Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| **Păstrează așteptarea independentă de observație.** | Scenariul definește criteriul înainte de execuție. Adaptorul aduce observația, testul decide, iar Extent publică informația necesară pentru audit. [Contractul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md) |
| **Verifică și ce trebuie respins.** | Păstrează un caz negativ și un control valid. Revizuiește față de baza Git dacă se schimbă un test care protejează o regulă existentă. [Guvernanța J8](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md) · [Registrul Chess](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| **Leagă dovada de versiunea publicată.** | Păstrează sursa verificată, selecția de teste și rapoartele originale împreună în dosarul de livrare. [Release și RAG în Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) |
| **Măsoară separat îmbunătățirea AI.** | Folosește poziții noi pentru transfer și dueluri pereche pentru Elo. Păstrează configurația comparației și raportează incertitudinea și partidele neterminate. [Protocolul Hard A/B](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md) |

**Inventar public verificat la 6 decembrie 2026.** Zece proiecte cu README public, plus atlasul. [Toate depozitele publice](https://github.com/crististefanita?tab=repositories).
