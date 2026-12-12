# Paritatea Shop în ATF

Comparația folosește Java J8 ca reper pentru comportamentul urmărit în fiecare scenariu Shop.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#78828e"},"flowchart":{"curve":"linear","nodeSpacing":16,"rankSpacing":14,"padding":5,"diagramPadding":8}}}%%
flowchart LR
    accTitle: Aceeași selecție Shop pe două motoare
    accDescr: Java J8 furnizează șase scenarii. Fiecare motor rulează selecția separat și produce dovezi proprii.
    Cases["J8 · 6 scenarii"] -->|rulează pe| Playwright["Playwright"]
    Cases -->|rulează pe| Selenium["Selenium"]
    Playwright -->|produce| Results["Dovezi"]
    Selenium -->|produce| Results
```

<details>
<summary>Legendă — cum se citește comparația</summary>

- **Reperul** fixează comportamentul așteptat înainte de rulare.
- **Rezultatele celor două motoare** se citesc separat. Linkul din fiecare rând duce la rapoartele originale ale proiectului.

</details>

<a id="latest-qualification"></a>
<a id="calificarea-curentă"></a>
<a id="calificarea-cu-dovada-sursei"></a>
<a id="cohorta-de-referință-pliers"></a>

<a id="rezultate"></a>

## Lot calificat

În acest lot publicat, cele trei porturi au trecut 36/36 verificări. Rândul Java arată rulările de referință.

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

| Scenariu | Ce urmărește verificarea |
| --- | --- |
| Catalog | Primul produs își păstrează identitatea din listă până în pagina de detaliu. |
| Cumpărare ca invitat | Pașii din browser se potrivesc cu schimburile API observate. |
| Cumpărare ca invitat cu dovadă din interfață | Parcursul vizibil se încheie cu confirmarea comenzii. |
| Cumpărare ca invitat într-un singur flux | Un singur traseu din raport grupează verificările vizibile ale cumpărării. |
| Cont nou | Înregistrarea și cumpărarea duc la aceeași comandă în browser și în API. |
| Cont existent | Autentificarea, facturarea și plata duc la aceeași comandă în browser și în API. |

## Păstrăm contractul între limbaje

Când se schimbă un scenariu, compară precondițiile, rezultatul așteptat independent și observațiile UI sau API cerute cu [contractul Java Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/PracticeShop.md). Confruntă apoi cazurile selectate cu rezultatul nativ al fiecărui motor.

Păstrează aceleași observații prin mecanismele firești fiecărui mediu de execuție. Consemnează regula verificată la proiectul responsabil. [Verifică legătura dintre cod, teste și ghiduri](README.md#contract-continuity)

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="dovezi-păstrate-și-acceptare"></a>

[Notele lotului și dovezile runnerului](j8-runner-parity.md#evaluare) · [Shop pe harta proiectelor](../../README.md#automatizare)
