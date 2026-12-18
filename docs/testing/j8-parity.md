# Paritatea Shop în ATF

Java J8 stabilește comportamentul așteptat și dovezile cerute pentru cele șase scenarii Shop. Fiecare ediție rulează selecția cu Playwright și Selenium.

[Rezultate calificate](#latest-qualification) · [Contractul scenariilor](#reguli-observabile) · [Admiterea dovezilor](j8-runner-parity.md)

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Un contract Shop, cu rezultate proprii fiecărui motor
    accDescr: Cele șase scenarii Java J8 definesc reperul pentru fiecare ediție. Playwright și Selenium rulează selecția separat și produc dovezi pentru propriile rulări.
    Cases["Contract J8"] -->|verificat cu| Playwright["Playwright"]
    Cases -->|verificat cu| Selenium["Selenium"]
    Playwright -->|produce| Results["Dovezi de rulare"]
    Selenium -->|produce| Results
```

<details>
<summary>Legendă — cum se citește comparația</summary>

- **Reperul** fixează comportamentul așteptat și dovezile UI și API cerute în fiecare caz.
- **Datele cumpărării.** Alege un produs din stoc înainte de calificare. Consemnează identitatea, prețul unitar și cantitatea. Folosește aceleași date pe ambele motoare.
- **Dovada fiecărui motor** aparține rulării sale. În catalogul proiectului, alege motorul pentru rezultatul nativ și raportul original.

</details>

<a id="latest-qualification"></a>
<a id="calificarea-curentă"></a>
<a id="calificarea-cu-dovada-sursei"></a>

## Același produs pe ambele motoare

**48/48** pe Playwright și Selenium, cu Pliers din aceeași instanță ToolShop, două bucăți pe comandă și câte un cont proaspăt pe rulare.

| Ediție | Playwright | Selenium | Dovadă |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_j8/blob/12adb22a9dd39a7f4d2fa9469b445508d0fd2ebe/manifest.json) |
| C# | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/manifest.json) |
| TypeScript | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/manifest.json) |
| Python | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-pliers-driver-trace/manifest.json) |

<a id="cohorta-de-referință-pliers"></a>

<a id="rezultate"></a>

<a id="lot-calificat"></a>

## Loturi de referință

Lotul de referință cu Pliers a înregistrat **48/48** pe Playwright și Selenium. Cumpărările au folosit două bucăți Pliers din stoc, iar scenariile de cont au folosit conturi sintetice proaspete. Sursa fiecărei rulări a fost verificată.

| Ediție | Playwright | Selenium | Dovezi |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Rapoartele de referință](https://github.com/crististefanita/atf_j8/blob/9948b064a4774fbefcb52034633b2131dbb8e33a/artifacts/reports/README.md#shop-pliers-flow-parity) |
| C# | 6/6 | 6/6 | [Rapoartele C#](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-pliers-flow-parity) |
| TypeScript | 6/6 | 6/6 | [Rapoartele TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-pliers-flow-parity) |
| Python | 6/6 | 6/6 | [Rapoartele Python](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md#shop-pliers-flow-parity) |

<a id="configured-product-qualification"></a>

### Lotul cu produs configurat

**48/48** pe Playwright și Selenium, cu sursa fiecărei rulări verificată.

| Ediție | Produs | Playwright | Selenium | Dovezi |
| --- | --- | ---: | ---: | --- |
| Java J8 | Pliers | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_j8/blob/8b0018e6fd7a3e272d93e34e28bc2a1950176c5f/manifest.json) |
| C# | Hammer | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-configured-product/manifest.json) |
| TypeScript | Slip Joint Pliers | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-configured-product/manifest.json) |
| Python | Mini Screwdriver | 6/6 | 6/6 | [Manifestul rulărilor](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-configured-product/manifest.json) |

Java a folosit Pliers înainte și după o resetare a catalogului. Fiecare audit confirmă numele, prețul, cantitatea și ruta ID-ului observat în propria rulare.

<a id="identitățile-scenariilor"></a>
<a id="reguli-observabile"></a>

## Ce acoperă cele șase scenarii

| Scenariu | Ce îl distinge | Dovadă cerută |
| --- | --- | --- |
| Catalog | Primul produs își păstrează identitatea din listă până în pagina de detaliu. | Produsul în UI |
| Cumpărare ca invitat | Vizitatorul finalizează cumpărarea. | UI și schimburi API observate pasiv |
| Cumpărare ca invitat cu dovadă din interfață | Vizitatorul finalizează cumpărarea cu observații la fiecare checkpoint. | UI la fiecare checkpoint |
| Cumpărare ca invitat într-un singur flux | Un checkpoint grupează verificările vizibile ale cumpărării. | Un checkpoint UI consolidat |
| Cont nou | Pregătirea înregistrează și autentifică un cont nou. | Cumpărarea în UI și API |
| Cont existent | Pregătirea autentifică un cont existent. | Cumpărarea în UI și API |

## Păstrăm contractul între limbaje

Identitatea produsului se verifică separat de eticheta ECO de lângă nume. [Probă de componentă](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/src/test/java/com/atf/shop/flow/ProductNameTest.java)

Când se schimbă un scenariu, compară precondițiile, rezultatul așteptat independent și observațiile UI sau API cerute. Caută același caz în rezultatul original al fiecărui motor. [Contractul Java Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/PracticeShop.md)

Consemnează regula verificată în ghidul proiectului responsabil. [Verifică legătura dintre cod, teste și ghiduri](README.md#contract-continuity)

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="dovezi-păstrate-și-acceptare"></a>

[Notele lotului și dovezile runnerului](j8-runner-parity.md#evaluare) · [Shop pe harta proiectelor](../../README.md#automatizare)
