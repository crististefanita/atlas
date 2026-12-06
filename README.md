# Atlasul proiectelor publice

Harta proiectelor publice ale contului [crististefanita](https://github.com/crististefanita). Reunește jocurile care pot fi deschise în browser, proiectele ATF de automatizare și modulele pe care acestea le reutilizează. Regulile, codul, rapoartele și livrările rămân documentate în proiectele care le dețin.

[Jocuri](#jocuri) · [Automatizare și biblioteci](#automatizare) · [Harta reutilizării](#reutilizare) · [Cum verificăm](#verificare) · [RAG și LangGraph](#rag-langgraph)

```mermaid
flowchart TD
    Atlas["Atlasul proiectelor publice"]
    Atlas --> Jocuri["Jocuri · Whist, Rentz, Șah"]
    Atlas --> Java["ATF Java · J0, J1, J2, J8, ATF_AI"]
    Atlas --> Alte["ATF C# și TypeScript"]
```

**Legendă.** Săgețile grupează proiectele după scop. Relațiile tehnice au propria hartă mai jos.

## Jocuri

| Proiect | Ce poți face | Acces | Unde citești mai mult |
| --- | --- | --- | --- |
| [Whist Lab](https://github.com/crististefanita/whist) | Joacă Whist românesc sau Oh Hell cu adversari locali. Motorul Java deservește Android și Web. | [Joacă în browser](https://crististefanita.github.io/whist/) · [Android](https://github.com/crististefanita/whist/releases) | [Documentație](https://github.com/crististefanita/whist/blob/main/docs/README.md) |
| [Rentz Lab](https://github.com/crististefanita/rentz) | Joacă cele opt subjocuri Rentz cu adversari AI. Motorul comun gestionează regulile și punctajul, iar profilul și partidele se păstrează local. | [Joacă în browser](https://crististefanita.github.io/rentz/) · [Android](https://github.com/crististefanita/rentz/releases) | [Documentație](https://github.com/crististefanita/rentz/blob/main/docs/README.md) |
| [Chess Lab](https://github.com/crististefanita/chess) | Joacă șah, rezolvă probleme și studiază deschideri. Basic, Advanced și Hard folosesc motorul nativ. Stockfish Lite oferă indicii, analiză și un adversar opțional. | [Joacă în browser](https://crististefanita.github.io/chess/) · [Android](https://github.com/crististefanita/chess/releases) | [Arhitectură](https://github.com/crististefanita/chess/blob/main/docs/architecture.md) · [Stockfish Lite](https://github.com/crististefanita/chess/blob/main/web/stockfish.md) |

<a id="automatizare"></a>

## Automatizare și biblioteci

| Depozit | Ce găsești | Intrare tehnică |
| --- | --- | --- |
| [atf_j0](https://github.com/crististefanita/atf_j0) | Fundația Java pentru execuție, validare, rapoarte auditabile și guvernanță. Include integrări de referință pentru Shop și AutoEx. | [Arhitectură](https://github.com/crististefanita/atf_j0/blob/main/docs/architecture/ATF_Architecture.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) |
| [atf_j1](https://github.com/crististefanita/atf_j1) | Scenarii API și browser pentru Practice Shop și Automation Exercise, cu JUnit și Playwright. Fiecare aplicație definește rezultatele așteptate. | [Biblioteci consumate](https://github.com/crististefanita/atf_j1/blob/main/lib/README.md) |
| [atf_j2](https://github.com/crististefanita/atf_j2) | Mesagerie Eventuate cu transport simulat, Kafka și verificări SQL. Documentația separă probele pe fixture de dovezile pe servicii reale. | [Scop și limite](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |
| [atf_j8](https://github.com/crististefanita/atf_j8) | Automatizare UI în Java. Același scenariu JUnit folosește un contract neutru, cu Playwright sau Selenium selectat din configurație. | [Raportare](https://github.com/crististefanita/atf_j8/blob/main/docs/Reporting.md) · [POM](https://github.com/crististefanita/atf_j8/blob/main/pom.xml) |
| [ATF_AI](https://github.com/crististefanita/ATF_AI) | Cadru Java modular pentru REST API și browser, cu REST Assured, Playwright, Selenium și TestNG. Include arhitectura și regulile de guvernanță. | [Ghiduri și arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/README.md) |
| [atf_CS](https://github.com/crististefanita/atf_CS) | Suită Shop în C# și NUnit, cu Playwright sau Selenium. O punte locală transmite dovezile către biblioteca Java care generează Extent. | [Contractul de raportare](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| [atf_ts](https://github.com/crististefanita/atf_ts) | Suită Shop în TypeScript, cu runnerul nativ Node, Playwright sau Selenium, biblioteca Java de raportare și revizuire asistată prin LangGraph. | [Arhitectură](https://github.com/crististefanita/atf_ts/blob/main/docs/architecture/Architecture.md) · [RAG](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/README.md) |

<a id="reutilizare"></a>

## Harta reutilizării

```mermaid
flowchart TD
    J0["atf_j0 · producător"]
    J0 --> R["ATF Reporting"]
    J0 --> G["Biblioteci de guvernanță"]
    R --> J["J1, J2 și J8"]
    R --> P["Whist, Rentz și Chess"]
    R --> C["C# și TypeScript"]
    G --> A["ATF_AI"]
```

**Legendă.** Săgeata merge de la producător, prin biblioteca publicată, către utilizările selectate. Gruparea ajută lectura, iar fiecare proiect își declară propria versiune și propriul scop de dependență. Harta ilustrează reutilizarea de biblioteci. Relațiile dintre motoarele de joc și interfețele lor sunt în documentația fiecărui joc.

**Surse de proveniență.** [J1](https://github.com/crististefanita/atf_j1/blob/main/lib/README.md) · [J2](https://github.com/crististefanita/atf_j2/blob/master/lib/README.md) · [J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.md) · [Whist](https://github.com/crististefanita/whist/blob/main/lib/README.Reporting.md) · [Rentz](https://github.com/crististefanita/rentz/blob/main/lib/README.Reporting.md) · [Chess](https://github.com/crististefanita/chess/blob/main/lib/README.Reporting.md) · [C#](https://github.com/crististefanita/atf_CS/blob/main/lib/library-provenance.json) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main/lib/library-provenance.json) · [ATF_AI](https://github.com/crististefanita/ATF_AI/blob/main/lib/README.md).

<a id="verificare"></a>

## Cum verificăm un rezultat

```mermaid
flowchart LR
    Contract["Scenariu și rezultat așteptat"] --> Executie["Execuție și observații"]
    Executie --> Verdict["Comparație și verdict"]
    Verdict --> Raport["Dovezi în Extent HTML"]
    Raport --> Audit["Inspecție și verificări de publicare"]
```

**Legendă.** Săgețile arată ordinea informației. Suita care cunoaște domeniul decide verdictul. Reporting publică verdictul și dovezile pe care le primește. Fiecare proiect stabilește ce probe sunt obligatorii înainte de publicare. [Contractul ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md).

| Întrebare | Dovada potrivită | Reper |
| --- | --- | --- |
| Regula sau punctajul sunt corecte? | Test de componentă pe poziții ori stări controlate. | [Strategia Chess Lab](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |
| Interfața se vede și răspunde corect pe platforma țintă? | Probă executată pe platformă, cu aserțiuni și capturi relevante. | [Ghidul Whist Lab](https://github.com/crististefanita/whist/blob/main/docs/testing/ATF_TestingGuide.md) |
| Ce versiune și ce dovezi au fost publicate împreună? | Dosarul proiectului, cu sursa, artefactul și verificările ediției. | [Whist](https://github.com/crististefanita/whist/blob/main/release/README.md) · [Rentz](https://github.com/crististefanita/rentz/blob/main/release/README.md) · [Chess](https://github.com/crististefanita/chess/blob/main/release/README.md) |

<a id="rag-langgraph"></a>

## RAG și LangGraph

În proiectele de mai jos, RAG caută fragmente relevante din surse pentru o revizuire. LangGraph ordonează pașii și păstrează starea fluxului. Diagrama Mermaid descrie două implementări documentate.

```mermaid
flowchart TD
    subgraph TS["ATF TS · revizuirea surselor"]
        T1["Întrebare și commit"] --> T2["Fragmente citate din Git"]
        T2 --> T3["Verdictul verificării proiectului"]
    end
    subgraph CH["Chess Lab · pilot de release"]
        C1["Verifică reluarea"] --> C2["Compară selecția de suite"]
        C2 --> C3["Reconciliază dovezile"]
        C3 --> C4["Rezultat consultativ"]
    end
```

**Legendă.** Fiecare traseu se citește de sus în jos. În ATF TS, fluxul preia verdictul produs de verificarea proiectului. În Chess Lab, pilotul reconciliază selecția și dovezile, iar `ReleaseGate` decide calificarea livrării. [Nodurile ATF TS](https://github.com/crististefanita/atf_ts/blob/main/atf-rag/src/index.ts) · [Pilotul Chess Lab](https://github.com/crististefanita/chess/blob/main/release-tools/langgraph/pilot.mjs) · [Ghidul de release Chess Lab](https://github.com/crististefanita/chess/blob/main/docs/release/README.md).

## Inventar și actualizare

Inventarul din **6 decembrie 2026** acoperă cele **10 depozite publice de proiect** ale contului, plus acest atlas ca punct de intrare. Pentru versiunea disponibilă, urmează pagina de release a jocului. Pentru o relație nouă, verifică declarația din proiect și adaugă sursa lângă diagramă. [Profilul public și depozitele](https://github.com/crististefanita?tab=repositories) · [Diagrame Mermaid în GitHub](https://docs.github.com/en/get-started/writing-on-github/working-with-advanced-formatting/creating-diagrams).
