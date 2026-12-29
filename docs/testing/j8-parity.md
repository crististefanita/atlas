# Paritatea Shop în ATF

Java J8 stabilește comportamentul așteptat și dovezile cerute pentru scenariile Shop. Fiecare ediție aplică acest contract pe Playwright și Selenium și își păstrează rezultatele în propriul proiect.

[Contractul scenariilor](#reguli-observabile) · [Dovezile aceleiași rulări](#same-run-evidence) · [Rezultate pe ediții](#latest-qualification) · [Paritatea documentației J8](#arhitectură-și-guvernanță)

```mermaid
%%{init: {"theme":"neutral","themeVariables":{"fontSize":"15px"},"flowchart":{"curve":"linear","nodeSpacing":24,"rankSpacing":20,"padding":8}}}%%
flowchart LR
    accTitle: Contractul Shop și dovezile sale
    accDescr: Același contract ghidează ambele motoare. Fiecare motor produce dovezi pentru propria rulare, păstrate de ediția care a executat-o.
    Contract["Contract Shop"] -->|se verifică pe| Playwright["Playwright"]
    Contract -->|se verifică pe| Selenium["Selenium"]
    Playwright -->|produce| Project["Dovezi în proiect"]
    Selenium -->|produce| Project
```

<details>
<summary>Legendă — contract și dovezi</summary>

- **Contract.** Compară același scenariu, identitatea produsului, prețul unitar, cantitatea și observațiile așteptate pe ambele motoare.
- **Dovadă.** Asociază fiecare rezultat nativ cu raportul original al aceleiași rulări.
- **Responsabilitate.** Catalogul proiectului păstrează rezultatele, iar ghidurile lui explică regulile care le-au produs.

</details>

<details>
<summary>Referințe — contract și verificări</summary>

- [Contractul Java Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/PracticeShop.md)
- [Verificarea identității produsului](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/src/test/java/com/atf/shop/pages/CatalogNavigationTest.java)

</details>

<a id="identitățile-scenariilor"></a>
<a id="reguli-observabile"></a>
<a id="observable-rules"></a>

## Ce acoperă cele șase scenarii

| Scenariu | Comportament așteptat | Dovadă cerută |
| --- | --- | --- |
| Catalog | Primul produs își păstrează identitatea din listă până în pagina de detaliu. | Produsul în UI |
| Cumpărare ca invitat | Vizitatorul finalizează cumpărarea. | UI și schimburi API observate pasiv |
| Cumpărare ca invitat cu dovadă din interfață | Vizitatorul finalizează cumpărarea cu observații la fiecare checkpoint. | UI la fiecare checkpoint |
| Cumpărare ca invitat într-un singur flux | Un checkpoint grupează verificările vizibile ale cumpărării. | Un checkpoint UI consolidat |
| Cont nou | Pregătirea înregistrează și autentifică un cont nou. | Cumpărarea în UI și API |
| Cont existent | Pregătirea autentifică un cont existent. | Cumpărarea în UI și API |

<a id="păstrăm-contractul-între-limbaje"></a>

La schimbarea unui scenariu, compară precondițiile, comportamentul așteptat și observațiile cerute. Consemnează decizia lângă componenta responsabilă. [Ghidul de testare Atlas](README.md#contract-continuity)

<a id="same-run-evidence"></a>

## Dovezile aceleiași rulări

Asociază rezultatul nativ, auditul și raportul original cu aceeași selecție și execuție. Califică fiecare rulare, apoi compară rezultatele între motoare.

| Dovadă | Ce confirmă |
| --- | --- |
| Rezultat nativ | Cazurile executate și verdictele lor |
| Audit și raport | Observațiile și comparațiile afișate pentru aceste cazuri |
| Recipisa rulării | Sursa, motorul și dovezile originale ale execuției |

Proiectul păstrează implementarea și controalele mediului său de execuție. [Exemplu — timeout de navigare în Selenium](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#selenium-stalled-page)

<a id="latest-qualification"></a>
<a id="calificarea-curentă"></a>
<a id="calificarea-cu-dovada-sursei"></a>
<a id="același-produs-pe-ambele-motoare"></a>
<a id="cohorta-de-referință-pliers"></a>
<a id="rezultate"></a>
<a id="lot-calificat"></a>
<a id="loturi-de-referință"></a>
<a id="configured-product-qualification"></a>
<a id="lotul-cu-produs-configurat"></a>
<a id="dovezi-păstrate-și-acceptare"></a>

## Rezultate pe ediții

| Ediție | Catalogul proiectului | Recipise |
| --- | --- | --- |
| Java J8 | [Dovezi Shop](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/README.md#shop-checkpoint-parity) | [Ambele motoare](https://github.com/crististefanita/atf_j8/blob/main_RO/artifacts/shop-checkpoint-parity/manifest.json) |
| C# | [Dovezi Shop](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/README.md#shop-checkpoint-parity) | [Ambele motoare](https://github.com/crististefanita/atf_CS/blob/main_RO/artifacts/reports/shop-checkpoint-parity/manifest.json) |
| TypeScript | [Dovezi Shop](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/README.md#shop-checkpoint-parity) | [Ambele motoare](https://github.com/crististefanita/atf_ts/blob/main_RO/artifacts/reports/shop-checkpoint-parity/manifest.json) |
| Python | [Dovezi Shop](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/README.md#shop-checkpoint-parity) | [Ambele motoare](https://github.com/crististefanita/atf_py/blob/main_RO/artifacts/reports/shop-checkpoint-parity/manifest.json) |

Cataloagele proiectelor păstrează și rulările anterioare.

Folosește [regula dovezilor aceleiași rulări](#same-run-evidence) pentru a citi rezultatele originale.

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="architecture-and-governance"></a>

## Paritatea documentației J8

Edițiile în engleză și română au aceeași structură a documentației și trasee către cod, teste și dovezi. [Ediția în engleză](https://github.com/crististefanita/atf_j8/blob/main/README.md) · [Ediția în română](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md)
