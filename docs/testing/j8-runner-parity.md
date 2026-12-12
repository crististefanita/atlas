# Cum acceptă ATF dovezile Shop

Dovezile Shop se califică atunci când rezultatul nativ aparține selecției verificate, iar raportul Extent descrie aceeași rulare.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cum se confruntă dovezile Shop
    accDescr: Proiectul confruntă cazurile native selectate cu raportul Extent. Concordanța dintre rulare, selecție și rezultate susține publicarea.
    Native["Rezultat nativ"] -->|se compară| Match["Control"]
    Extent["Extent"] -->|se compară| Match
    Match -->|admite| Catalog["Catalog"]
```

<details>
<summary>Legendă — ce trebuie să corespundă</summary>

- **Rezultatul nativ** stabilește rularea, identitatea cazurilor executate, verdictele și starea ciclului de viață. Compară-l cu selecția cerută și cu sursa care l-a produs.
- **Extent** adaugă comparațiile și capturile. Proiectul le confruntă cu rezultatele native înainte să admită raportul în catalog.

</details>

## Evaluare

Nota 100 arată o garanție echivalentă cu J8 în perimetrul indicat. Valorile intermediare exprimă aprecierea din revizuire. [Dovezile pe mediu de execuție](#dovezi-pe-mediu-de-execuție) arată ce schimbări au fost verificate.

| Axă | C# | TypeScript | Python |
| --- | ---: | ---: | ---: |
| Cele șase scenarii Shop | 100 | 100 | 100 |
| Verdictul runnerului și închiderea browserului | 98 | 97 | 97 |
| Concordanța dintre rezultat și raport | 99 → 100 | 99 → 100 | 99 |
| Vizibilitatea pornirii și închiderii | 98 | 98 | 97 → 100 |
| Admiterea dovezilor Shop publicate | 100 | 100 | 100 |
| Legătura cu rularea originală | 100 | 100 | 100 |

<a id="remedieri-și-diferențe-rămase"></a>

<a id="ce-s-a-îmbunătățit"></a>

## Dovezi pe mediu de execuție

| Ediție | Ce păstrează rularea | Cum se verifică |
| --- | --- | --- |
| C# | Un raport Extent și un set de măsurători pentru toate clasele UI selectate în sesiunea NUnit a unui motor. | Două clase cu rezultate native diferite apar în același audit. [Raportarea C#](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Reporting.md) |
| TypeScript | Ieșirea originală Node în format TAP lângă rezultatele structurate și Extent. | Verificarea confruntă cazurile, totalurile și identitatea raportului cu selecția. [Raportarea TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/Reporting.md) |
| Python | Timpii și starea eliberării pentru ambele motoare. Cazurile de mai jos arată cum se interpretează. | Probele de componentă verifică ordinea, durata și rezultatul fiecărei faze, inclusiv după erori. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |

<a id="diferențe-rămase"></a>

## Închiderea browserului și navigarea

| Mediu | Ce distinge verificarea |
| --- | --- |
| Python · Playwright | Python și Java închid contextul, browserul și runtime-ul în această ordine. Urma browserului arată cât din închidere se consumă până iese Chromium. [Măsurătorile Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| Python · Selenium | Comanda W3C închide sesiunea. Adaptorul oprește direct driverul local și verifică ieșirea lui înainte de a curăța profilul. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| C# · Selenium | Adaptorul are limite separate pentru navigare și transportul WebDriver. [Proba de componentă](#de-la-idee-la-o-schimbare-atf-verificată) · [Adaptorul C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-selenium/README.md) |

## De la idee la o schimbare ATF verificată

<details>
<summary>Legendă — schimbarea Selenium în practică</summary>

| Revizuire | Ce a arătat verificarea |
| --- | --- |
| Observație | În C# Selenium, expirarea apelului HTTP putea ascunde timeout-ul de navigare dat de ChromeDriver. |
| Probă | Cu o pagină locală blocată, proba de componentă a confirmat că NUnit primește eroarea nativă de navigare după separarea celor două limite. |
| Limita dovezii | Cauza întârzierii paginii din rularea inițială a rămas neconfirmată. |

</details>

[Păstrarea deciziei drept context pentru următoarea revizuire](../../README.md#învățare-și-autoritate)

<a id="dovada-sursei-care-a-produs-rularea"></a>

## Unde găsești detaliile

[Scenariile Shop și rezultatele originale](j8-parity.md#latest-qualification) · [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) · [Citirea rezultatelor native în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/quality/Review_Evidence.md#interpretarea-rezultatelor-native)
