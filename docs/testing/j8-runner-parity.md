# Cum acceptă ATF dovezile Shop

Java J8 oferă reperul funcțional. Fiecare port folosește runnerul propriu. [Rezultatele Shop și dovezile originale](j8-parity.md#latest-qualification)

```mermaid
flowchart LR
    accTitle: De la rezultatul unui test la dovada publicată
    accDescr: Runnerul dă verdictul. Proiectul compară verdictul cu raportul și decide ce poate publica. Revizuirea opțională cu LangGraph ajută la găsirea dovezilor lipsă.
    Runner["Runnerul de teste"] --> Verdict["Rezultatele cazurilor"]
    Raport["Raportul Extent"] --> Control["Verificarea proiectului"]
    Verdict --> Control
    Control --> Catalog["Dovada publicată"]
    Graph["Revizuire opțională cu LangGraph"] -.->|semnalează ce lipsește| Control
```

<details>
<summary>Legendă — cine decide la fiecare pas</summary>

- **Runnerul** consemnează ce a rulat, cu ce rezultat și dacă browserul s-a închis.
- **Extent** arată comparațiile și capturile care explică rezultatul.
- **Verificarea proiectului** confruntă rezultatul original cu raportul înainte de publicare.
- **LangGraph** ajută la găsirea dovezilor și la semnalarea lipsurilor. Proiectul decide ce se califică. [Modelul de revizuire Atlas](README.md#rag-și-langgraph)

</details>

## Evaluare

Nota 100 arată o garanție echivalentă cu J8 în perimetrul indicat. Săgeata arată nota înainte și după corecții.

| Axă | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Cele șase scenarii Shop | 100 | 100 | 100 |
| Verdictul runnerului și închiderea browserului | 96 → 98 | 94 → 97 | 93 → 97 |
| Concordanța dintre rezultat și raport | 98 → 99 | 98 → 99 | 98 → 99 |
| Vizibilitatea pornirii și închiderii | 95 → 98 | 95 → 98 | 94 → 97 |
| Admiterea dovezilor Shop publicate | 95 → 100 | 96 → 100 | 96 → 100 |
| Legătura cu rularea originală | 100 | 100 | 100 |

<a id="remedieri-și-diferențe-rămase"></a>

## Ce s-a îmbunătățit

- **C#** verifică dovezile Shop publicate în suita de guvernanță. O operație rămasă activă și care ține browserul deschis produce un verdict de eșec. [Ghidul de raportare C#](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Reporting.md)
- **TypeScript** verifică dovezile publicate prin comanda obișnuită de guvernanță. Runnerul Node marchează eliberarea amânată a browserului ca eșec. [Ghidul de raportare TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/Reporting.md)
- **Python** confruntă selecția pytest cu testele care au intrat în runner. Verificarea de guvernanță compară și dovezile dintre cele două motoare. [Ghidul de raportare Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md)

## Diferențe rămase

| Ediție | Ce mai lipsește |
| --- | --- |
| C# | Fiecare fixture are propriul raport. Pentru o selecție care traversează mai multe fixture-uri lipsește o dovadă comună a sesiunii. |
| TypeScript | Fluxul detaliat de evenimente Node rămâne cu rularea. Catalogul publică verdictele și rapoartele. |
| Python | Măsurarea eliberării grupează închiderea browserului și curățarea profilului. Separarea lor ar face întârzierile mai ușor de diagnosticat. |

<a id="dovada-sursei-care-a-produs-rularea"></a>

## Unde găsești detaliile

Rapoartele proiectelor arată comparațiile originale și condițiile în care au rulat. Ghidurile explică regulile de acceptare a dovezilor. [Rezultatele Shop](j8-parity.md#latest-qualification) · [Ghidul de raportare Java](https://github.com/crististefanita/atf_j8/blob/main/docs/testing/README.md#interpret-outcomes) · [Ghidul de dovezi ATF-AI](https://github.com/crististefanita/ATF_AI/blob/edff91b9d9f643280ebdcf37a819def1eb5607fe/docs/quality/Review_Evidence.md#native-test-evidence)
