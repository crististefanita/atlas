# Paritatea Shop în ATF

Java J8 este referința pentru contractul comun Shop. Fiecare ediție îl verifică pe Playwright și Selenium și păstrează dovezile originale în propriul proiect.

```mermaid
%%{init: {"theme":"neutral","htmlLabels":false,"themeVariables":{"fontSize":"15px","lineColor":"#647282"},"flowchart":{"curve":"linear","nodeSpacing":14,"rankSpacing":4,"padding":3,"diagramPadding":128}}}%%
flowchart LR
    accTitle: De la contractul Shop la recipisă
    accDescr: Același contract ghidează ambele probe native. Fiecare execuție are propria recipisă, păstrată de ediția care a executat-o.
    Contract["Contract"] -->|ghidează| Playwright["Playwright"]
    Contract -->|ghidează| Selenium["Selenium"]
    Playwright -->|emite| PlaywrightReceipt["Recipisă"]:::evidence
    Selenium -->|emite| SeleniumReceipt["Recipisă"]:::evidence
    PlaywrightReceipt --> Project["Proiectul de origine"]
    SeleniumReceipt --> Project
    classDef evidence fill:#edf3f8,stroke:#7d98ae,color:#17354c
```

<details>
<summary>Legendă — contract, probă și recipisă</summary>

- **Contract.** Compară aceleași scenarii, identitatea produsului, prețul unitar, cantitatea și observațiile așteptate pe ambele motoare.
- **Probă.** Fiecare motor rulează cazurile selectate și compară comportamentul observat cu cel din contract.
- **Recipisă.** Leagă rezultatul nativ, auditul și raportul original de execuția care le-a produs.

</details>

[Contractul scenariilor](#observable-rules) · [Dovezile aceleiași rulări](#same-run-evidence) · [Rezultate pe ediții](#latest-qualification) · [Paritatea documentației J8](#architecture-and-governance)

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

### Aliniază codul, testele și ghidul

**Codul** păstrează implementarea. **Documentația** păstrează intenția. **Testele** păstrează așteptările.

La schimbarea unui scenariu, actualizează împreună implementarea, așteptările și ghidul. Verifică selecția documentată în configurația de testare a proiectului și ruleaz-o pe ambele motoare cu aceleași intrări. [Reguli de sincronizare](README.md#contract-continuity)

**Exemplu din catalog.** [Contractul documentat](https://github.com/crististefanita/atf_j8/blob/main_RO/docs/PracticeShop.md) → [Verificarea rutei produsului](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/src/main/java/com/atf/shop/pages/CatalogPage.java) → [Refuzul produsului cu același nume și alt ID](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-shop/src/test/java/com/atf/shop/pages/CatalogNavigationTest.java)

<a id="same-run-evidence"></a>

## Dovezile aceleiași rulări

Verifică dovezile fiecărei execuții înainte de a compara motoarele.

| Dovadă | Ce confirmă |
| --- | --- |
| Rezultat nativ | Cazurile executate și verdictele lor |
| Audit și raport | Observațiile și comparațiile afișate pentru aceste cazuri |
| Recipisa rulării | Sursa, motorul și selecția care au produs dovezile originale |

Deschide [manifestul ediției](#latest-qualification) și urmează intrarea motorului până la recipisă și dovezile originale.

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

<a id="auditul-inițial"></a>
<a id="note-pe-axe"></a>
<a id="arhitectură-și-guvernanță"></a>
<a id="architecture-and-governance"></a>

## Paritatea documentației J8

Edițiile în engleză și română au aceeași structură a documentației și trasee către cod, teste și dovezi. [Ediția în engleză](https://github.com/crististefanita/atf_j8/blob/main/README.md) · [Ediția în română](https://github.com/crististefanita/atf_j8/blob/main_RO/README.md)
