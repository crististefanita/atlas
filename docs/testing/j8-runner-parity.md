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
| Java J8 | [JUnit XML](https://github.com/crististefanita/atf_j8/tree/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/playwright/playwright-20261218-150547926-a998499c) | [audit.json](https://github.com/crististefanita/atf_j8/blob/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/playwright/playwright-20261218-150547926-a998499c/audit.json) | [Extent](https://github.com/crististefanita/atf_j8/blob/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/playwright/playwright-20261218-150547926-a998499c/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_j8/blob/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/playwright/playwright-20261218-150547926-a998499c/source-receipt.json) |
| C# | [NUnit TRX](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-20261218-141121825-9de07508/Shop.trx) | [audit.json](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-20261218-141121825-9de07508/audit.json) | [Extent](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-20261218-141121825-9de07508/extent-report.html) | [Fișa rulării](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-20261218-141121825-9de07508/source-receipt.json) |
| TypeScript | [Node TAP](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-1601925c-2fe6-4456-a00f-991d99c55941/node-test.tap) | [audit.json](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-1601925c-2fe6-4456-a00f-991d99c55941/audit.json) | [Extent](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-1601925c-2fe6-4456-a00f-991d99c55941/extent-report.html) | [native.json](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-1601925c-2fe6-4456-a00f-991d99c55941/native.json) |
| Python | [pytest XML](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-489372e7-3b2a-4f86-a535-08576f4ba834/pytest.xml) | [audit.json](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-489372e7-3b2a-4f86-a535-08576f4ba834/audit.json) | [Extent](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-489372e7-3b2a-4f86-a535-08576f4ba834/extent-report.html) | [native.json](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-configured-product/playwright/playwright-489372e7-3b2a-4f86-a535-08576f4ba834/native.json) |

## Evaluare

Pentru [lotul de referință calificat cu Pliers](j8-parity.md#latest-qualification), tabelul arată proporția scenariilor trecute și a rulărilor cu sursa verificată.

| Ediție | Scenarii trecute | Rulări cu sursa verificată | Dovezi |
| --- | ---: | ---: | --- |
| Java J8 | 100 (12/12) | 100 (2/2) | [Manifestul rulărilor](https://github.com/crististefanita/atf_j8/blob/9948b064a4774fbefcb52034633b2131dbb8e33a/artifacts/reports/shop-pliers-flow-parity/manifest.json) |
| C# | 100 (12/12) | 100 (2/2) | [Manifestul rulărilor](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-flow-parity/manifest.json) |
| TypeScript | 100 (12/12) | 100 (2/2) | [Manifestul rulărilor](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-flow-parity/manifest.json) |
| Python | 100 (12/12) | 100 (2/2) | [Manifestul rulărilor](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-flow-parity/manifest.json) |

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
| Java J8 | XML JUnit, Extent și un jurnal de execuție pentru fiecare motor. | Cazurile selectate și raportul original sunt legate de sursa folosită la rulare. [Raportarea J8](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/testing/README.md#interpretarea-rezultatelor) |
| C# | TRX NUnit, un raport Extent și un jurnal de execuție pe selecție și motor. | Verificarea sursei leagă verdictele din TRX și auditul de HTML-ul original. Puntea verifică valorile, verdictele și capturile UI/API la checkpointul lor. [Probă NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-reporting/src/test/ReportAdapterTests.cs) · [Raportarea C#](https://github.com/crististefanita/atf_CS/blob/main_RO/docs/Reporting.md) · [Dovezi calificate pe ambele motoare](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-configured-product) |
| TypeScript | TAP Node original și rezultatele structurate ale runnerului în `native.json`. | Verificarea confruntă raportul cu selecția nativă. Finalizarea are un termen propriu și păstrează eșecul. [Raportarea TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/docs/Reporting.md#eșec-și-rapoarte-păstrate) · [Dovezi calificate pe ambele motoare](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-configured-product) |
| Python | XML pytest, rezultatele structurate în `native.json` și timpii fazelor. | Identitatea din XML leagă verdictul de raport. Verificarea compară checkpointurile în ordine, după admiterea ambelor rulări. [Probă pytest](https://github.com/crististefanita/atf_py/blob/main_RO/tests/governance/test_shop_report_parity.py) · [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |

<a id="diferențe-rămase"></a>

## Închiderea browserului și navigarea

| Mediu | Ce distinge verificarea |
| --- | --- |
| Python · Playwright | Python și Java închid contextul, browserul și runtime-ul în această ordine. Urma browserului arată cât din închidere se consumă până iese Chromium. [Măsurătorile Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
| Python · Selenium | Închiderea WebDriver și curățarea profilului se măsoară separat. Pytest păstrează eșecul închiderii chiar dacă profilul a fost curățat. [Raportarea Python](https://github.com/crististefanita/atf_py/blob/main_RO/docs/Reporting.md) |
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
