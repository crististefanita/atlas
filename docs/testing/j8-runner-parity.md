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

Nota 100 arată o garanție echivalentă cu J8 în perimetrul indicat. Săgețile marchează schimbările de notă pentru raportare și măsurarea eliberării.

| Axă | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Cele șase scenarii Shop | 100 | 100 | 100 |
| Verdictul runnerului și închiderea browserului | 98 | 97 | 97 |
| Concordanța dintre rezultat și raport | 99 → 100 | 99 → 100 | 99 |
| Vizibilitatea pornirii și închiderii | 98 | 98 | 97 → 100 |
| Admiterea dovezilor Shop publicate | 100 | 100 | 100 |
| Legătura cu rularea originală | 100 | 100 | 100 |

<a id="remedieri-și-diferențe-rămase"></a>

## Ce s-a îmbunătățit

| Ediție | Ce păstrează o rulare nouă | Cum este verificată |
| --- | --- | --- |
| C# | Un raport Extent și un set de măsurători pentru toate clasele UI selectate în sesiunea NUnit a unui motor. | Două clase cu rezultate native diferite apar în același audit. [Raportarea C#](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Reporting.md) |
| TypeScript | Ieșirea originală Node în format TAP lângă rezultatele structurate și Extent. | Verificarea confruntă cazurile, totalurile și identitatea raportului cu selecția. [Raportarea TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/Reporting.md) |
| Python | Timpi separați pentru oprirea WebDriver și curățarea profilului Selenium, precum și pentru închiderea contextului, a browserului și a runtime-ului Playwright. | Probele de componentă verifică ordinea, durata și rezultatul fiecărei faze, inclusiv după erori. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |

<a id="diferențe-rămase"></a>

Calificarea Shop pe ambele motoare a verificat raportul comun NUnit, ieșirea originală Node și timpii pytest. Cataloagele trimit la dovezile originale ale fiecărei rulări.

## Închiderea browserului și navigarea

| Mediu | Ce distinge verificarea |
| --- | --- |
| Python · Playwright | Python și Java închid contextul, browserul și runtime-ul în această ordine. Urma browserului arată cât din închidere se consumă până iese Chromium. [Măsurătorile Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| Python · Selenium | Comanda W3C închide sesiunea. Adaptorul oprește direct driverul local și verifică ieșirea lui înainte de a curăța profilul. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| C# · Selenium | ChromeDriver păstrează limita configurată pentru navigare. Cu transportul separat, NUnit primește timeout-ul nativ când o pagină rămâne blocată. [Adaptorul C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-selenium/README.md) |

## De la idee la o schimbare ATF verificată

<details>
<summary>Legendă — schimbarea Selenium în practică</summary>

| Revizuire | Ce a arătat verificarea |
| --- | --- |
| Observație | În C# Selenium, expirarea apelului HTTP putea ascunde timeout-ul de navigare dat de ChromeDriver. |
| Criteriu | Dacă o pagină locală rămâne blocată, NUnit trebuie să primească eroarea de navigare de la ChromeDriver. |
| Probă | O probă de componentă a blocat o pagină locală și a confirmat că eroarea nativă ajunge în NUnit după separarea celor două limite. |
| Întinderea dovezii | Proba a stabilit ce eroare se întoarce. Cauza întârzierii paginii din rularea inițială a rămas neconfirmată. |

În ATF AI, feedbackul consemnează observația, comportamentul așteptat și componenta responsabilă. Pentru controalele comune, J0 păstrează refuzul și rezultatul după corecție, ambele din runnerul proiectului. [Mentenanță și feedback în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/README.md#maintenance-and-feedback) · [Controalele J0 pentru schimbări de teste](https://github.com/crististefanita/atf_j0/blob/main_RO/atf-governance-kit/README.md#test-change-controls)

</details>

Filozofia urmărește ce rămâne dintr-o schimbare verificată și poate orienta următoarea revizuire. [Filozofie de inginerie](../../README.md#philosophy)

<a id="dovada-sursei-care-a-produs-rularea"></a>

## Unde găsești detaliile

Rapoartele proiectelor arată comparațiile originale și condițiile în care au rulat. Ghidurile explică regulile de acceptare a dovezilor. [Rezultatele Shop](j8-parity.md#latest-qualification) · [Ghidul de raportare Java](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) · [Ghidul de dovezi ATF-AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/quality/Review_Evidence.md#interpretarea-rezultatelor-native)
