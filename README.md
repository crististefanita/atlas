# Atlas — ecosistem de Quality Engineering

[English](https://github.com/crististefanita/atlas/blob/main/README.md) · [Română](https://github.com/crististefanita/atlas/blob/main_RO/README.md)

## Pe scurt

Atlas leagă framework-uri de automatizare, biblioteci comune și aplicații care verifică aceste contracte pe platforme reale. **ATF J8 este referința Java.** Porturile C#, TypeScript și Python preiau contractele Shop în propriile medii de execuție.

[Dependențe](#architecture) · [Guvernanță](#platforma-atf) · [AI și RAG](#rag-langgraph) · [Porturi](#automatizare) · [Laboratoare](#games) · [Strategie de testare](docs/testing/README.md) · [Dovezi](#indicators)

<a id="architecture"></a>
<a id="frameworks"></a>

## Harta modulelor

- **Execuție.** J8 oferă referința Shop. Toate cele patru ediții rulează același contract de browser cu Playwright sau Selenium.
- **Integrare.** Suitele JVM folosesc direct J0. C#, TypeScript și Python îl apelează prin punți Java.
- **Verificare.** Governance Kit execută regulile comune. ATF Reporting publică în Extent verdictul nativ și dovezile rulării.

<details>
<summary>Schema dependențelor</summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Referința J8, runnerele native și bibliotecile comune de verificare
    Ports["C# · TS · Python"]
    Bridge["Punți Java"]
    J8["J8 · Java · JUnit"]
    subgraph J0["ATF J0"]
        Governance["Governance Kit"]
        Reporting["ATF Reporting"]
    end
    Ports -.->|urmează| J8
    Ports -->|apelează| Bridge
    J8 -->|consumă| J0
    Bridge -->|încarcă| J0
```

<details>
<summary>Legendă — runnere, dependențe și guvernanță</summary>

- **Referința și runnerele.** Săgeata întreruptă indică portarea contractelor J8 în runnerul nativ care deține scenariul și verdictul. [Java · JUnit](https://github.com/crististefanita/atf_j8/blob/main/README.md#technology-stack) · [C# · NUnit](https://github.com/crististefanita/atf_CS/blob/main/README.md#technology-stack) · [TypeScript · node:test](https://github.com/crististefanita/atf_ts/blob/main/README.md#technology-stack) · Python cu [pytest](https://docs.pytest.org/en/stable/) (proiect local).
- **Dependențele de biblioteci.** Săgețile continue arată accesul la bibliotecile publicate. Fiecare consumator declară artefactele și scope-urile pe care le folosește. [Proveniența J8](https://github.com/crististefanita/atf_j8/blob/main/lib/library-provenance.json) · [Punte C#](https://github.com/crististefanita/atf_CS/blob/main/atf-reporting/bridge/pom.xml) · [Punte TypeScript](https://github.com/crististefanita/atf_ts/blob/main/atf-reporting/bridge/pom.xml)
- **Regulile și dovezile.** J0 furnizează mecanismele. Fiecare proiect stabilește politica și criteriile de acceptanță. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) · [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) · [Integrarea guvernanței în J8](https://github.com/crististefanita/atf_j8/blob/main/lib/README.Governance.md)

</details>

</details>

| Framework | Rol în ecosistem |
| --- | --- |
| [ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | Referința Java pentru Practice Shop. JUnit rulează același contract UI cu Playwright și Selenium. |
| [ATF AI](https://github.com/crististefanita/ATF_AI/blob/main/README.md) | Verificare UI și API cu contracte, adaptoare și dovezi separate. [Arhitectură](https://github.com/crististefanita/ATF_AI/blob/main/docs/architecture/README.md) |
| [ATF J1](https://github.com/crististefanita/atf_j1/blob/main/README.md) | Contracte proprii aplicațiilor Shop și AutoEx pentru fluxuri API și UI. |
| [ATF J2](https://github.com/crististefanita/atf_j2/blob/master/README.md) | Teste Eventuate pe transport simulat și observator separat pentru Kafka real. [Perimetru](https://github.com/crististefanita/atf_j2/blob/master/docs/ATF_J2_Scope.md) |

<a id="platforma-atf"></a>
<a id="reutilizare"></a>
<a id="verificare"></a>

## Biblioteci comune și guvernanță executabilă

[ATF J0](https://github.com/crististefanita/atf_j0/blob/main/README.md) deține mecanismele reutilizabile. [Governance Kit](https://github.com/crististefanita/atf_j0/blob/main/atf-governance-kit/README.md) verifică regulile declarate pentru cod, dependențe și documentație. [ATF Reporting](https://github.com/crististefanita/atf_j0/blob/main/atf-reporting/README.md) publică în Extent rezultatele native și dovezile lor.

Fiecare consumator deține politica locală, selecția testelor și criteriile de acceptanță.

O verificare eșuată indică regula și observația. Proiectul responsabil corectează sursa și rulează din nou testul. [Reutilizare și proprietarii regulilor](https://github.com/crististefanita/atf_j0/blob/main/docs/governance/Shared_Governance_Reuse_Map.md) · [Guvernanța documentației](https://github.com/crististefanita/atf_j0/blob/main/docs/practices/README_Atf_DocumentationBestPractices.md)

<a id="ai-si-verificare"></a>
<a id="rag-langgraph"></a>

## AI și acceptanță

RAG leagă recomandările de sursele Git. LangGraph poate păstra starea revizuirii. Verificările native produc dovezile, iar fiecare proiect decide dacă schimbarea se califică.

<details>
<summary><strong>Schema — de la commit la acceptanță</strong></summary>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":16,"padding":6,"diagramPadding":10}}}%%
flowchart LR
    accTitle: Revizuirea consultativă și dovezile native pentru o schimbare
    Commit["Commit Git"]
    Review["RAG · LangGraph"]
    Checks["Dovezi native"]
    Gate["Acceptanță"]
    Commit -->|alimentează| Review
    Commit -->|identifică| Checks
    Review -.->|informează| Gate
    Checks -->|susțin| Gate
```

<details>
<summary>Legendă — revizuire consultativă și verdict nativ</summary>

- Traseele se întâlnesc la decizia proiectului. Traseul întrerupt oferă recomandări, iar cel continuu leagă dovada execuției de schimbare.
- În ATF TS, LangGraph leagă citările și dovezile într-un checkpoint, le revalidează la reluare și returnează verdictul nativ. În Chess Lab, pilotul oferă recomandări, iar `ReleaseGate` califică livrarea.

</details>

</details>

[Contractul de revizuire ATF TS](https://github.com/crististefanita/atf_ts/blob/main/docs/RAG.md) · [Pilotul și calificarea Chess](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)

<a id="automatizare"></a>

## Același contract Shop, patru limbaje

Comparația urmărește același scenariu, rezultatul așteptat și dovada păstrată. Fiecare port își păstrează limbajul, adaptoarele și runnerul.

| Ediție | Verificare nativă |
| --- | --- |
| [Java · ATF J8](https://github.com/crististefanita/atf_j8/blob/main/README.md) | JUnit, Playwright și Selenium. Referința raportează direct prin ATF Reporting. |
| [C# · ATF CS](https://github.com/crististefanita/atf_CS/blob/main/README.md) | NUnit păstrează verdictul, iar puntea publică dovezile. [Contract de raportare](https://github.com/crististefanita/atf_CS/blob/main/docs/Reporting.md) |
| Python · ATF Py | pytest și uv, cu contractele Shop și punți locale. README-ul public este în așteptare. |
| [TypeScript · ATF TS](https://github.com/crististefanita/atf_ts/blob/main/README.md) | `node:test` rulează scenariile. Revizuirea RAG își leagă afirmațiile de dovezile native. [Strategie de testare](https://github.com/crististefanita/atf_ts/blob/main/docs/testing/README.md) |

<a id="games"></a>

## Laboratoare de arhitectură

Jocurile aplică aceleași principii de verificare la livrări reale. Suitele de componentă verifică regulile și starea salvată. Probele pe platformă verifică comportamentul afișat și califică artefactul Android sau Web.

| Laborator | Ce validează |
| --- | --- |
| [Whist](https://github.com/crististefanita/whist/blob/main/README.md) · [Joacă](https://crististefanita.github.io/whist/) | Motor Java comun și prezentare reutilizabilă a mesei de cărți. [Strategie de testare](https://github.com/crististefanita/whist/blob/main/docs/testing/README.md) |
| [Rentz](https://github.com/crististefanita/rentz/blob/main/README.md) · [Joacă](https://crististefanita.github.io/rentz/) | Reutilizează componentele mesei din Whist și păstrează reguli și punctaj proprii pentru opt subjocuri. [Proveniența UI](https://github.com/crististefanita/rentz/blob/main/rentz-lab-app/ui-library/provenance.json) · [Strategie de testare](https://github.com/crististefanita/rentz/blob/main_RO/docs/rentz/verification/ATF_TestingStrategy.md) · [Dovezi de release](https://github.com/crististefanita/rentz/blob/main/release/README.md) |
| [Chess](https://github.com/crististefanita/chess/blob/main/README.md) · [Joacă](https://crististefanita.github.io/chess/) | Motor de șah comun pe Android și Web, cu probe distincte de platformă pentru joc, analiză și release. [Strategie de testare](https://github.com/crististefanita/chess/blob/main/docs/testing/README.md) |

<a id="status"></a>
<a id="indicators"></a>
<a id="lectii"></a>

## Dovezi și limite

- **Compară execuțiile pe același perimetru.** Cohorta J8 conține șase scenarii pe fiecare motor de browser și 12 rezultate. O nouă comparație păstrează commitul, selecția și rezultatele originale. [Dovezi J8](https://github.com/crististefanita/atf_j8/blob/071fc310f56612463ab26e64820e2c76b392c7c4/artifacts/reports/README.md)
- **Măsoară guvernanța pe același perimetru.** Harta J0 declară ce intră sub reguli. Benchmarkul păstrează intrările, constatările, durata și măsurătorile de heap. [Măsurători J0](https://github.com/crististefanita/atf_j0/blob/5c1ac08f7e574408bf896ec9bff1c2f1818f0c95/atf-governance-kit/tools/evidence/benchmark.json)
- **Califică fiecare livrare pe baza dovezilor ei.** Chess leagă decizia de release de artefactul construit și de recepțiile native. [Calificarea livrării](https://github.com/crististefanita/chess/blob/main/docs/release/README.md)
