# Cum acceptă ATF dovezile Shop

Dovezile Shop se califică atunci când rezultatul nativ aparține selecției verificate, iar raportul Extent descrie aceeași rulare.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cum se confruntă dovezile Shop
    accDescr: Proiectul confruntă cazurile native selectate cu raportul Extent. Recipisa identifică sursa rulării și leagă fișierele păstrate.
    Native["Rezultat nativ"] -->|se compară| Match["Control"]
    Extent["Extent"] -->|se compară| Match
    Receipt["Recipisa rulării"] -->|leagă sursa| Match
    Match -->|admite| Catalog["Catalog"]
```

<details>
<summary>Legendă — ce trebuie să corespundă</summary>

- **Rezultatul nativ** identifică testele executate și verdictele lor. Compară-l cu selecția cerută.
- **Extent** adaugă comparațiile și capturile. Proiectul le confruntă cu rezultatele native înainte să admită raportul în catalog.
- **Recipisa rulării** leagă sursa de inventarul dovezilor. Jurnalul de execuție consemnează pornirea și închiderea browserului.

</details>

## Evaluare

Notele sintetizează rezultatele [lotului calificat](j8-parity.md#lot-calificat). Adunăm scenariile trecute pe Playwright și Selenium. Numărăm o verificare a sursei pentru fiecare motor al cărui manifest consemnează `currentSource: PASSED`.

| Port | Scenarii trecute | Rulări cu sursa verificată | Manifest |
| --- | ---: | ---: | --- |
| C# | 100 (12/12) | 100 (2/2) | [C#](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-native-evidence/manifest.json) |
| TypeScript | 100 (12/12) | 100 (2/2) | [TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-native-evidence/manifest.json) |
| Python | 100 (12/12) | 100 (2/2) | [Python](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-native-evidence/manifest.json) |

[Dovezile pe mediu de execuție](#dovezi-pe-mediu-de-execuție) descriu verificările pentru verdict, raportare și închidere.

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
| C# · Selenium | Adaptorul are limite separate pentru navigare și transportul WebDriver. [Proba de componentă](#de-la-idee-la-o-schimbare-atf-verificată) · [Implementarea limitelor](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-selenium/src/main/SeleniumProvider.cs) |

## De la idee la o schimbare ATF verificată

<details>
<summary>Legendă — schimbarea Selenium în practică</summary>

| Revizuire | Ce a arătat verificarea |
| --- | --- |
| Observație | În C# Selenium, expirarea apelului HTTP putea ascunde timeout-ul de navigare dat de ChromeDriver. |
| Probă de componentă | O pagină locală ține conexiunea deschisă fără să răspundă. NUnit confirmă că Selenium returnează timeout-ul nativ de navigare. [Dovada NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#selenium-stalled-page) |
| Limita dovezii | Cauza întârzierii paginii din rularea inițială a rămas neconfirmată. |

</details>

[Păstrarea deciziei drept context pentru următoarea revizuire](../../README.md#învățare-și-autoritate)

<a id="dovada-sursei-care-a-produs-rularea"></a>

## Unde găsești detaliile

[Scenariile Shop și rezultatele originale](j8-parity.md#latest-qualification) · [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) · [Citirea rezultatelor native în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/quality/Review_Evidence.md#interpretarea-rezultatelor-native)
