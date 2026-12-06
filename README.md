# Atlasul proiectelor publice

Joacă Whist, Rentz sau șah direct în browser. Apoi vezi cum sunt verificate regulile și interfețele, cum arată același model de testare în patru limbaje și cum devine un rezultat o dovadă pe care o poți inspecta. Atlasul reunește proiectele publice ale contului [crististefanita](https://github.com/crististefanita).

[Jocuri](#jocuri) · [ATF Shop](#automatizare) · [Platforma ATF](#platforma-atf) · [AI și verificare](#ai-si-verificare) · [Lecții învățate](#lectii)

```mermaid
flowchart TD
    Atlas["Atlasul proiectelor"]
    Atlas --> Jocuri["Jocuri<br/>Whist · Rentz · Șah"]
    Atlas --> Shop["ATF Shop<br/>Java · C# · Python · TypeScript"]
    Atlas --> Platforma["Platforma ATF<br/>Biblioteci · integrări · cadre"]
```

**Legendă.** Săgețile grupează proiectele după scop. Legăturile către README-urile proiectelor sunt în tabele.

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

```mermaid
flowchart TD
    Variante["J8 · C# · Python · TypeScript"] --> Scenariu["Scenarii Practice Shop"]
    Scenariu --> Browser["Playwright sau Selenium"]
    Browser --> Comparatie["Observații comparate"]
    Comparatie --> Verdict["Verdictul runnerului"]
    Comparatie --> Extent["Raport Extent"]
```

**Legendă.** Variantele folosesc același model de testare. Runnerul păstrează verdictul, iar Extent prezintă dovezile. J8 folosește direct biblioteca Java de raportare. Variantele C#, Python și TypeScript o apelează printr-o punte locală. [Playwright](https://playwright.dev/) · [Selenium](https://www.selenium.dev/documentation/).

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

### RAG și LangGraph

În ATF TS, fluxul caută fragmente în sursele Git și le asociază verdictului produs de verificarea proiectului. În Chess Lab, pilotul de release compară suitele și dovezile într-un flux consultativ. Calificarea livrării rămâne la `ReleaseGate`.

```mermaid
flowchart LR
    T["ATF TS · revizuire"] --> C["Citări din Git și verdictul verificării"]
    S["Chess Lab · pilot de release"] --> D["Selecția suitelor și verificarea dovezilor"]
```

**Legendă.** Fiecare ramură arată rezultatul unui flux documentat în proiectul său. [README ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) · [README Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) · [Documentație LangGraph](https://docs.langchain.com/oss/javascript/langgraph/overview).

<a id="lectii"></a>

## Lecții învățate

```mermaid
flowchart TD
    Schimbare["Schimbare în proiect"] --> Criteriu["Alege comportamentul de verificat"]
    Criteriu -->|reguli sau stare| Componente["Teste de componentă"]
    Criteriu -->|afișare sau reluare| Platforma["Probă pe platformă"]
    Componente --> Dovezi["Aserțiuni, raport și sursa rulării"]
    Platforma --> Dovezi
```

**Legendă.** Nivelul probei urmează comportamentul schimbat. Dacă actualizarea afectează și regulile, și interfața, sunt necesare dovezi din ambele ramuri.

| Lecție | Cum se aplică |
| --- | --- |
| **Verifică la nivelul care poate observa defectul.** | Testează regulile pe stări controlate. Rezervă probele pe Android sau Web pentru comportamente dependente de platformă, cum ar fi afișarea, interacțiunea tactilă și reluarea. [Strategia Chess](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| **Păstrează așteptarea independentă de observație.** | Scenariul definește criteriul înainte de execuție. Adaptorul aduce observația, testul decide, iar Extent publică informația necesară pentru audit. [Contractul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md) |
| **Verifică și ce trebuie respins.** | Păstrează un caz negativ și un control valid. Revizuiește față de baza Git dacă se schimbă un test care protejează o regulă existentă. [Guvernanța J8](https://github.com/crististefanita/atf_j8/blob/main/docs/governance/Governance.md) · [Registrul Chess](https://github.com/crististefanita/chess/blob/main/docs/governance/ATF_Test_Changes_Baseline.md) |
| **Leagă dovada de versiunea publicată.** | Păstrează sursa verificată, selecția de teste și rapoartele originale împreună în dosarul de livrare. [Release și RAG în Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md) |
| **Măsoară separat îmbunătățirea AI.** | Folosește poziții noi pentru transfer și dueluri pereche pentru Elo. Păstrează configurația comparației și raportează incertitudinea și partidele neterminate. [Protocolul Hard A/B](https://github.com/crististefanita/chess/blob/main/docs/testing/hard-ab-elo.md) |

**Inventar public verificat la 6 decembrie 2026.** Zece proiecte cu README public, plus atlasul. [Toate depozitele publice](https://github.com/crististefanita?tab=repositories).
