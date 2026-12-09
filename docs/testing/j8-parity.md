# Paritatea Shop în ATF

Java J8 definește cele șase scenarii Practice Shop. C#, TypeScript și Python rulează aceeași selecție pe Playwright și Selenium.

```mermaid
flowchart LR
    accTitle: Cum se verifică aceeași selecție Shop cu două motoare
    accDescr: Java J8 furnizează scenariile. Playwright și Selenium rulează aceeași selecție și produc rezultate proprii.
    J8["Reperul Java J8"] --> Cazuri["Șase scenarii Shop"]
    Cazuri --> Playwright["Playwright"]
    Cazuri --> Selenium["Selenium"]
    Playwright --> Dovezi["Dovezile proiectelor"]
    Selenium --> Dovezi
```

<details>
<summary>Legendă — cum se citește comparația</summary>

- **Reperul** stabilește ce comportament așteptăm în fiecare scenariu.
- **Playwright și Selenium** acoperă aceeași selecție prin rulări separate.
- **Dovezile** leagă fiecare rezultat de raportul publicat de proiect.

</details>

<a id="latest-qualification"></a>
<a id="calificarea-curentă"></a>
<a id="calificarea-cu-dovada-sursei"></a>
<a id="cohorta-de-referință-pliers"></a>

## Rezultate

Cele trei porturi au trecut toate cele 36 de verificări.

Fiecare rulare a folosit un cont sintetic nou. La cumpărare, testele au folosit două bucăți Pliers din stoc și au verificat același preț, aceeași cantitate și aceeași plată ca J8.

| Ediție | Playwright | Selenium | Dovezi |
| --- | ---: | ---: | --- |
| Java J8 | 6/6 | 6/6 | [Rezultatele de referință](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/reports/README.md#shop-pliers-20261209) |
| C# | 6/6 | 6/6 | [Rapoartele C#](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |
| TypeScript | 6/6 | 6/6 | [Rapoartele TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |
| Python | 6/6 | 6/6 | [Rapoartele Python](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md#shop-pliers-native-evidence) |

Verificarea sursei a confirmat fiecare pereche de rulări. Rapoartele păstrează dovada proprie fiecărui ecosistem, de la raportul comun NUnit și ieșirea originală Node până la timpii de eliberare din pytest.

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

Java J8 stabilește scenariul, rezultatul așteptat și observațiile API relevante. Portul C# exprimă aceleași garanții în NUnit, TypeScript folosește runnerul Node, iar Python folosește pytest. Fiecare proiect păstrează rularea și raportarea nativă pentru ambele motoare de browser. [Paritatea de rulare și raportare](j8-runner-parity.md#evaluare)

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="dovezi-păstrate-și-acceptare"></a>

[Note pentru runner, raportare și guvernanță](j8-runner-parity.md#evaluare) · [Strategia de testare Atlas](README.md)
