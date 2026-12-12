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
- **Dovada fiecărui motor** aparține rulării sale. În catalogul proiectului, alege motorul pentru rezultatul nativ și raportul original.

</details>

<a id="latest-qualification"></a>
<a id="calificarea-curentă"></a>
<a id="calificarea-cu-dovada-sursei"></a>
<a id="cohorta-de-referință-pliers"></a>

<a id="rezultate"></a>

## Lot calificat

În lotul publicat, cele trei porturi au trecut **36/36** de verificări. Rândul Java arată rulările de referință.

Fiecare rulare a folosit un cont sintetic nou. La cumpărare, testele au folosit două bucăți Pliers din stoc și au verificat același preț, aceeași cantitate și aceeași plată ca J8.

| Ediție | Playwright | Selenium | Dovezi |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Rezultatele de referință](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md#shop-pliers-20261209) |
| C# | 6/6 | 6/6 | [Rapoartele C#](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |
| TypeScript | 6/6 | 6/6 | [Rapoartele TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |
| Python | 6/6 | 6/6 | [Rapoartele Python](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |

Fiecare rezultat se aplică sursei consemnate pentru rularea lui. Pentru o revizie ulterioară, consultă dovezile rulării corespunzătoare.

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

Când se schimbă un scenariu, compară precondițiile, rezultatul așteptat independent și observațiile UI sau API cerute. Caută același caz în rezultatul original al fiecărui motor. [Contractul Java Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/PracticeShop.md)

Consemnează regula verificată în ghidul proiectului responsabil. [Verifică legătura dintre cod, teste și ghiduri](README.md#contract-continuity)

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="dovezi-păstrate-și-acceptare"></a>

[Notele lotului și dovezile runnerului](j8-runner-parity.md#evaluare) · [Shop pe harta proiectelor](../../README.md#automatizare)
