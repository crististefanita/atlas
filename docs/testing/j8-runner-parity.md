# Cum acceptă ATF dovezile Shop

Leagă selecția, sursa rulării și raportul Extent de rezultatul nativ original. Calificarea se referă la acea rulare.

[Aceeași rulare](#same-run-evidence) · [Evaluarea lotului](#evaluare) · [De la E2E la Extent](#e2e-to-extent) · [Dovezi pe mediu de execuție](#dovezi-pe-mediu-de-execuție) · [Proba de componentă Selenium](#de-la-idee-la-o-schimbare-atf-verificată)

<a id="same-run-evidence"></a>

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cum se leagă cele trei dovezi de aceeași rulare Shop
    accDescr: Manifestul identifică motorul, rularea și fișierele originale. Controlul compară cazurile și verdictele native cu auditul și confruntă amprenta HTML din audit cu raportul Extent.
    Run["Manifest<br/>motor · rulare"] -->|indexează| Native["Rezultat nativ"]
    Run -->|indexează| Audit["audit.json"]
    Run -->|indexează| Html["Extent HTML"]
    Native -->|cazuri · verdict| Match["Concordanță"]
    Audit -->|ID · amprentă| Match
    Html -->|original| Match
```

<details>
<summary>Legendă — aceeași rulare, aceleași fișiere</summary>

- **Identitate.** Manifestul fixează motorul, ID-ul și amprentele fișierelor. `audit.json` păstrează ID-ul și amprenta HTML-ului.
- **Verdict.** Rezultatul nativ consemnează cazurile și verdictele. Auditul păstrează comparațiile pe care Extent le afișează.
- **Fișa rulării.** În Java, `source-receipt.json` leagă sursa testată de JUnit XML și Extent. În C#, leagă datele de intrare și ID-ul rulării de TRX, audit și Extent.
- **Rezultate structurate în TypeScript și Python.** `native.json` consemnează rezultatele runnerului și amprentele auditului și ale raportului Extent.

</details>

### Fișierele originale pe Playwright

| Ediție | Rezultat nativ | Audit | Raport | Legătura rulării |
| --- | --- | --- | --- | --- |
| Java J8 | [JUnit XML](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/playwright/playwright-20261218-202721118-76aa101a/TEST-com.atf.shop.ui.ShopPurchaseUiIT.xml) | [audit.json](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/playwright/playwright-20261218-202721118-76aa101a/audit.json) | [Extent](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/playwright/playwright-20261218-202721118-76aa101a/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/playwright/playwright-20261218-202721118-76aa101a/source-receipt.json) |
| C# | [NUnit TRX](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-20261218-203610661-4a5873f2/Shop.trx) | [audit.json](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-20261218-203610661-4a5873f2/audit.json) | [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-20261218-203610661-4a5873f2/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-20261218-203610661-4a5873f2/source-receipt.json) |
| TypeScript | [Node TAP](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-cec94c9b-014e-469e-adf1-4ad96e49bc5f/node-test.tap) | [audit.json](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-cec94c9b-014e-469e-adf1-4ad96e49bc5f/audit.json) | [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-cec94c9b-014e-469e-adf1-4ad96e49bc5f/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-cec94c9b-014e-469e-adf1-4ad96e49bc5f/native.json) |
| Python | [pytest XML](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-b3d819e7-daca-4a24-b382-f9a51596364e/pytest.xml) | [audit.json](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-b3d819e7-daca-4a24-b382-f9a51596364e/audit.json) | [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-b3d819e7-daca-4a24-b382-f9a51596364e/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/playwright/playwright-b3d819e7-daca-4a24-b382-f9a51596364e/native.json) |

## Evaluare

[Tabelul calificării](j8-parity.md#latest-qualification) arată verdictul pentru cele șase cazuri pe fiecare motor. Manifestul fiecărei ediții confirmă separat sursa celor două rulări.

<a id="e2e-to-extent"></a>

## De la E2E la Extent

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cum ajung dovezile E2E Shop în Extent
    accDescr: Java apelează adaptorul de raportare în același JVM. Porturile C#, TypeScript și Python schimbă mesaje JSON pe linii cu o punte Java. Raportarea din JVM produce HTML-ul Extent și păstrează un fișier separat de audit.
    Java["E2E Java"] -->|apeluri directe| Reporting["Raportare<br/>în JVM"]
    Ports["C# · TS · Python"] -->|punte JSON| Reporting
    Reporting -->|randează| Html["Extent HTML"]
    Reporting -->|păstrează| Audit["audit.json"]
```

<details>
<summary>Legendă — JSON pentru transport și audit</summary>

- **Transport.** Java transmite obiecte direct. Porturile schimbă câte un mesaj JSON pe linie cu procesul Java, prin `stdin` și `stdout`. [Java](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-reporting/src/main/java/com/atf/reporting/ReportRun.java) · [C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/src/main/JavaReportTransport.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-reporting/src/transport.ts) · [Python](https://github.com/crististefanita/atf_py/blob/main_RO/src/atf_py/reporting/__init__.py)
- **Audit.** Fiecare ediție păstrează `audit.json` lângă HTML-ul original. Verificarea confruntă cazurile și comparațiile cu raportul, iar verdictele cu rezultatul nativ al aceleiași rulări.

</details>

<a id="remedieri-și-diferențe-rămase"></a>

<a id="ce-s-a-îmbunătățit"></a>

## Dovezi pe mediu de execuție

| Ediție | Ce păstrează rularea | Cum se verifică |
| --- | --- | --- |
| Java J8 | XML JUnit, Extent și un jurnal de execuție cu timpii fazelor de eliberare pentru fiecare motor. | Cazurile selectate și raportul original sunt legate de sursa folosită la rulare. [Raportarea J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) |
| C# | TRX NUnit, un raport Extent și un jurnal de execuție pe selecție și motor. | Verificarea sursei leagă verdictele din TRX și auditul de HTML-ul original. Pe fiecare motor, verificarea a confruntat cu auditul trei cazuri mixte UI/API și trei cazuri exclusiv UI. [Probă NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/src/test/ReportAdapterTests.cs) · [Raportarea C#](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Reporting.md) · [Dovezi calificate pe ambele motoare](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-pliers-driver-trace) |
| TypeScript | TAP Node original și rezultatele structurate ale runnerului în `native.json`. | Verificarea confruntă raportul cu selecția nativă. Finalizarea are un termen propriu și păstrează eșecul. [Raportarea TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/Reporting.md#eșec-și-rapoarte-păstrate) · [Dovezi calificate pe ambele motoare](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-pliers-driver-trace) |
| Python | XML pytest, rezultatele structurate în `native.json` și timpii fazelor. | XML-ul pytest poartă ID-ul rulării. Verificarea respinge XML-ul celuilalt motor. Verificarea compară checkpointurile în ordine, după admiterea ambelor rulări. [Probă pytest](https://github.com/crististefanita/atf_py/blob/main_RO/tests/governance/test_shop_report_parity.py) · [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |

<a id="diferențe-rămase"></a>

## Închiderea browserului și navigarea

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Cele două intervale din închiderea browserului Playwright
    accDescr: La termen, driverul poate forța oprirea. Urma arată ieșirea procesului și sfârșitul curățării directoarelor.
    Close["Cerere de închidere"] -->|așteaptă ieșirea| Exit["Ieșirea procesului"]
    Exit -->|curăță directoarele| Cleanup["Sfârșitul curățării"]
    Close -->|la termen| Forced["Oprire forțată"] --> Exit
```

<details>
<summary>Legendă — unde apare așteptarea</summary>

- **Faze măsurate.** În Playwright, Java și Python consemnează `context-close`, `browser-close` și `playwright-stop`. În Selenium consemnează `webdriver-quit` și `profile-cleanup`.
- **Urma driverului.** `pw:browser` separă așteptarea după procesul Chromium și fluxurile lui de curățarea directoarelor. [Comparația de componentă](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/playwright-close-component/measurement.json) · [Urmele din calificarea Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace-playwright-close/measurement.json)
- **Oprire forțată.** O probă Java blochează închiderea normală. Verifică dacă driverul forțează ieșirea procesului și șterge profilul temporar. [Dovezi de componentă](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/README.md#browser-release-component)

</details>

| Mediu | Ce distinge verificarea |
| --- | --- |
| Python · Playwright | Pytest păstrează prima eroare de eliberare și consemnează erorile ulterioare în ordinea execuției. [Probe de componentă](https://github.com/crististefanita/atf_py/blob/main_RO/tests/test_pytest_adapter.py) |
| Python · Selenium | Pytest păstrează eșecul închiderii WebDriver chiar dacă profilul a fost curățat. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| C# · Selenium | Adaptorul are limite separate pentru navigare și transportul WebDriver. [Proba de componentă](#de-la-idee-la-o-schimbare-atf-verificată) · [Implementarea limitelor](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-selenium/src/main/SeleniumProvider.cs) |

## De la idee la o schimbare ATF verificată

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Verificarea izolată a timeout-ului de navigare Selenium
    accDescr: Expirarea apelului HTTP putea ascunde timeout-ul nativ de navigare. O pagină locală blocată permite verificarea cu NUnit a timeout-ului când navigarea și transportul WebDriver au limite separate.
    Risk["Timeout mascat"] -->|izolat pe| Probe["Pagină blocată"]
    Probe -->|verifică| Fix["Limite separate"]
```

<details>
<summary>Legendă — proba și domeniul ei</summary>

- **Observație.** Expirarea apelului HTTP putea ascunde timeout-ul de navigare al ChromeDriver.
- **Dovadă.** O pagină locală ține conexiunea deschisă. NUnit confirmă că Selenium returnează timeout-ul de navigare cu limitele separate. [Dovada NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#selenium-stalled-page)
- **Domeniu.** Proba stabilește răspunsul adaptorului în condiții controlate. Cauza întârzierii din rularea inițială rămâne deschisă.

</details>

[Păstrarea deciziei drept context pentru următoarea revizuire](../../README.md#învățare-și-autoritate)

<a id="dovada-sursei-care-a-produs-rularea"></a>

## Unde găsești detaliile

[Scenariile Shop și rezultatele originale](j8-parity.md#latest-qualification) · [Ghidul de raportare J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) · [Citirea rezultatelor native în ATF AI](https://github.com/crististefanita/ATF_AI/blob/main_RO/docs/quality/Review_Evidence.md#interpretarea-rezultatelor-native)
