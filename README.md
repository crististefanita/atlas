# Atlasul proiectelor publice

Trei familii în portofoliul [crististefanita](https://github.com/crististefanita). Jocurile se deschid direct în browser, variantele ATF Shop arată aceeași abordare în patru limbaje, iar platforma ATF reunește bibliotecile și integrările de referință.

[Jocuri](#jocuri) · [ATF Shop](#automatizare) · [Platforma ATF](#platforma-atf) · [RAG și LangGraph](#rag-langgraph)

```mermaid
flowchart TD
    Atlas["Portofoliu"]
    Atlas --> Jocuri["Jocuri<br/>Whist · Rentz · Șah"]
    Atlas --> Shop["ATF Shop<br/>Java · C# · Python · TypeScript"]
    Atlas --> Platforma["Platforma ATF<br/>Biblioteci · integrări · cadre"]
```

**Legendă.** Săgețile grupează proiectele după scop. Legăturile către README-urile proiectelor sunt în tabele.

## Jocuri

| Joc și README principal | Ce găsești | Joacă online |
| --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist/blob/main/README.md) | Whist românesc și Oh Hell, cu adversari locali. | [Deschide Whist](https://crististefanita.github.io/whist/) |
| [Rentz Lab](https://github.com/crististefanita/rentz/blob/main/README.md) | Opt subjocuri Rentz, cu reguli și punctaje proprii. | [Deschide Rentz](https://crististefanita.github.io/rentz/) |
| [Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md) | Șah cu AI, probleme, deschideri și analiză cu Stockfish Lite. | [Deschide Chess Lab](https://crististefanita.github.io/chess/) |

README-ul fiecărui joc este punctul de plecare pentru arhitectură și livrările Android.

<a id="automatizare"></a>

## ATF Shop în patru limbaje

Variantele urmăresc același tip de suită pentru Practice Shop. Scenariul definește rezultatul așteptat, configurația selectează Playwright sau Selenium, iar runnerul propriu limbajului înregistrează verdictul. Extent explică rezultatul prin acțiuni, comparații și capturi, acolo unde acestea sunt colectate.

| Variantă | Runner | README principal |
| --- | --- | --- |
| Java · `atf_j8` | JUnit | [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) |
| C# · `atf_CS` | NUnit | [ATF C#](https://github.com/crististefanita/atf_CS/blob/main/README.md) |
| Python · `atf_py` | pytest | Fără README public verificat |
| TypeScript · `atf_ts` | Node.js | [ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) |

<a id="verificare"></a>

```mermaid
flowchart TD
    Scenariu["Scenariu Shop"] --> Browser["Playwright sau Selenium"]
    Browser --> Comparatie["Observații comparate"]
    Comparatie --> Verdict["Verdictul runnerului"]
    Comparatie --> Extent["Raport Extent"]
```

**Legendă.** Săgețile arată cum ajung observațiile din browser la comparații. Runnerul păstrează verdictul, iar Extent prezintă dovezile. J8 folosește biblioteca Java de raportare direct. Variantele C#, Python și TypeScript o apelează printr-o punte locală.

<a id="platforma-atf"></a>
<a id="reutilizare"></a>

## Platforma ATF și integrările de referință

J0 publică biblioteci reutilizate în proiecte de automatizare și jocuri, printre care ATF Reporting. Fiecare proiect își declară dependențele și își verifică propriile scenarii.

| Proiect și README principal | Rol |
| --- | --- |
| [ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) | Fundație Java pentru execuție, validare, raportare Extent și guvernanță. |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Teste API și browser pentru Practice Shop și Automation Exercise. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Integrare Eventuate, Kafka și SQL, cu verificări pe transport simulat și pe servicii reale. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Cadru Java modular pentru REST API și browser, cu REST Assured, Playwright, Selenium și TestNG. |

<a id="rag-langgraph"></a>

## RAG și LangGraph

În ATF TS, fluxul caută fragmente în sursele Git și le asociază verdictului produs de verificarea proiectului. În Chess Lab, pilotul de release compară suitele și dovezile într-un flux consultativ. Calificarea livrării rămâne la `ReleaseGate`.

```mermaid
flowchart LR
    T["ATF TS · revizuire"] --> C["Citări din Git și verdictul verificării"]
    S["Chess Lab · pilot de release"] --> D["Selecția suitelor și verificarea dovezilor"]
```

**Legendă.** Fiecare ramură arată rezultatul unui flux documentat în proiectul său. [README ATF TypeScript](https://github.com/crististefanita/atf_ts/blob/main/README.md) · [README Chess Lab](https://github.com/crististefanita/chess/blob/main/README.md).

**Inventar public verificat la 6 decembrie 2026.** Zece proiecte cu README public, plus atlasul. [Toate depozitele publice](https://github.com/crististefanita?tab=repositories).
