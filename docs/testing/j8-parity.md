# Paritatea clusterului ATF-J8

Java J8 definește cele șase scenarii Practice Shop pentru Playwright și Selenium. C#, TypeScript și Python califică aceleași decizii observabile prin runner-ele native. [Manifestul Java](https://github.com/crististefanita/atf_j8/blob/a882c8b259c78d0e6d89efcdff9ac72455c714e7/atf-governance/contracts/shop/evidence-contract.json) · [Strategia Atlas](README.md) · [Atlas](../../README.md)

[Auditul runnerului, raportării și guvernanței](j8-runner-parity.md)

<a id="latest-qualification"></a>

## Calificarea cu dovada sursei

Cele 36 de rezultate verificate acoperă selecția Shop existentă în C#, TypeScript și Python. Fiecare rulare a folosit două bucăți din produsul Pliers aflat în stoc și un cont sintetic nou.

| Port | Playwright | Selenium | Commit producător | Manifest |
|---|---:|---:|---|---|
| C# · NUnit | 6/6 | 6/6 | [`733c343`](https://github.com/crististefanita/atf_CS/commit/733c3435a10de8b4a28f1587165e646134a7a53d) | [SHA-256](https://github.com/crististefanita/atf_CS/blob/a12ddbe1bf2adeaacb852432ec91149a4c30bca9/artifacts/reports/shop-pliers-current-source-20261209/manifest.json) |
| TypeScript · Node | 6/6 | 6/6 | [`f9c2524`](https://github.com/crististefanita/atf_ts/commit/f9c2524f1a787c0295369b8913061c47abdf37d4) | [SHA-256](https://github.com/crististefanita/atf_ts/blob/41aec4d6ada5685945be1381a59763f1b28aeea6/artifacts/reports/shop-pliers-current-source-20261209/manifest.json) |
| Python · pytest | 6/6 | 6/6 | [`2f2af3d`](https://github.com/crististefanita/atf_py/commit/2f2af3d951991489155f1ea99dd9fc6710f9de57) | [SHA-256](https://github.com/crististefanita/atf_py/blob/6cf85b63efc154669e7cc42bf12852cbff4d4cae/artifacts/reports/shop-pliers-current-source-20261209/manifest.json) |

Calibrarea cu J8 a confirmat identitatea celor șase cazuri, metodele, rutele și statusurile HTTP în ordinea capturată, prețul, cantitatea și plata ramburs. Scenariul de catalog păstrează verificarea primului produs. [Dovezile Java](https://github.com/crististefanita/atf_j8/tree/e209ab60dc68a02d06d27116bade6a2b88f5a036/artifacts/reports/shop-pliers-20261209)

Fiecare pereche a trecut `--current-source`. Verificarea a confruntat rezultatele native, rapoartele și eliberarea browserelor. Manifestele leagă fișierele originale de commit, selecție și de amprentele SHA-256.

Manifestele consemnează costul bcrypt 6 al instanței Toolshop izolate. Calificarea verifică funcționalitatea autentificării și a cumpărării.

Contractul ATF-AI reglementează păstrarea originalelor și descrierea perimetrului fiecărui verdict. Tentativele și logurile operaționale rămân în directorul local al rulării. [Contractul ATF-AI](https://github.com/crististefanita/ATF_AI/blob/edff91b9d9f643280ebdcf37a819def1eb5607fe/docs/quality/Review_Evidence.md#native-test-evidence)

<a id="calificarea-curentă"></a>

## Cohorta de referință Pliers

Cele patru ediții au trecut fiecare cele șase scenarii Java existente, pe fiecare motor. Rulările au folosit aceeași instanță izolată Toolshop Sprint 5 cu MariaDB 10.6.11, Chrome for Testing 159.0.8154.59 și viewport 1440 × 900. Cumpărăturile au folosit produsul **Pliers** din stoc, două bucăți la 12,01. Fiecare rulare a avut un cont sintetic proaspăt. Scenariul de catalog și-a păstrat verificarea primului produs afișat. [Toolshop Sprint 5](https://github.com/testsmith-io/practice-software-testing/tree/d397d9c627691b186497e218436934c196288059/sprint5)

| Ediție și runner | Playwright | Selenium | Identități | Semantică | Selecții publicate | Dovezi | Arhitectură | Guvernanță | Revizie testată și dovezi |
| --- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | --- |
| Java J8 · Maven + JUnit | 6/6 | 6/6 | 100 | 100 | 100 | 100 | 100 | 80 | [a882c8b](https://github.com/crististefanita/atf_j8/commit/a882c8b259c78d0e6d89efcdff9ac72455c714e7) · [Dovezi](https://github.com/crististefanita/atf_j8/tree/e209ab60dc68a02d06d27116bade6a2b88f5a036/artifacts/reports/shop-pliers-20261209) |
| C# · .NET + NUnit | 6/6 | 6/6 | 100 | 100 | 100 | 100 | 100 | 80 | [c934bb4](https://github.com/crististefanita/atf_CS/commit/c934bb4aa03f083fab505b1b35d54e32af06ff70) · [Dovezi](https://github.com/crististefanita/atf_CS/tree/655f1fbdb2a5fd24bc01982f4551172d7ae4e7e8/artifacts/reports/shop-pliers-20261209) |
| TypeScript · Node.js + node:test | 6/6 | 6/6 | 100 | 100 | 100 | 100 | 100 | 80 | [2f416c1](https://github.com/crististefanita/atf_ts/commit/2f416c13dbc92c77e0cf877405c8eb99ad498f22) · [Dovezi](https://github.com/crististefanita/atf_ts/tree/3090bba1374017111c195b3eefb103510d1c8be1/artifacts/reports/shop-pliers-20261209) |
| Python · uv + pytest | 6/6 | 6/6 | 100 | 100 | 100 | 100 | 100 | 100 | [fc5cc38](https://github.com/crististefanita/atf_py/commit/fc5cc38ef4e29bbabb76bf80dc0366d5cf449a9a) · [Dovezi](https://github.com/crististefanita/atf_py/tree/ba81ff6e84e12b76fb680d990889045e4195f740/artifacts/reports/shop-pliers-20261209) |

Semantica se referă la cele zece reguli din matricea de mai jos. Fixture-ul comun verifică în fiecare limbaj lexemul întreg, depășirea intervalului, identificatorii de comandă goi sau nuli și corelarea facturii. Verificarea de catalog acoperă acțiunea vizibilă de cumpărare. Java, TypeScript și Python așteaptă popularea adresei salvate înainte de editarea facturării.

Auditurile originale confirmă același produs, aceeași cantitate, plata ramburs și totalul de 24,02. În cele trei scenarii UI și API din fiecare rulare, factura afișată în browser corespunde răspunsului original al comenzii. C# pe Playwright a folosit serverul Angular de dezvoltare. Celelalte rulări au folosit buildul static de dezvoltare din aceeași revizie Toolshop.

<a id="auditul-inițial"></a>

## Paritatea la reviziile de referință

Notele și diferențele de mai jos folosesc reviziile sursă legate în această secțiune. Manifestele de calificare de mai sus consemnează verdictele la reviziile care le-au produs.

### Note pe axe

| Ediție | Identități | Semantică | Selecții publicate | Dovezi verificabile | Cazuri pe fiecare motor |
| --- | ---: | ---: | ---: | ---: | --- |
| [Java J8](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md) | 100 | 100 | 100 | 50 | 6/6 × 2 |
| [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/README.md) | 100 | 100 | 17 | 75 | 1/6 × 2 |
| [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/README.md) | 100 | 70 | 83 | 100 | 5/6 × 2 |
| [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/artifacts/reports/README.md) | 100 | 60 | 100 | 100 | 6/6 × 2 |

- **Identități.** Procentul celor șase perechi scenariu–politică identificate în sursă. C# folosește un fixture NUnit comun și nume PascalCase. TypeScript și Python păstrează aliasurile Java în identitățile de raport.
- **Semantică.** Zece puncte pentru fiecare regulă verificată în cod față de Java, conform matricei de mai jos. Nota măsoară acordul în acest eșantion. Diferențele rămân vizibile chiar dacă toate testele dintr-un raport au trecut.
- **Selecții publicate.** Procentul celor 12 perechi scenariu–motor reprezentate în cohorta publică, rotunjit la întreg. Pentru Java am verificat numele și verdictele din ambele rapoarte Extent și lista metodelor din catalog.
- **Dovezi verificabile.** Câte 25 de puncte pentru fiecare element accesibil pe ambele motoare, raport Extent public, revizie producătoare identificabilă, verdict nativ public și audit al comparațiilor cu hash care îl leagă de rulare.

### Identitățile scenariilor

Cazul de catalog și cele două achiziții exclusiv UI au politică UI. Celelalte trei probe reconciliază UI cu traficul API observat în browser. Varianta cu un singur flux grupează separat dovezile UI ale achiziției.

| Scenariu | Metodă de referință | Dovezi |
| --- | --- | --- |
| Catalog | `CatalogUiIT#selectedProductKeepsItsIdentityOnTheDetailPage` | UI |
| Cumpărător fără cont | `ShopPurchaseUiIT#configuredGuestCanCompletePurchase` | UI + API |
| Cumpărător fără cont, cu dovezi UI | `ShopUiOnlyPurchaseUiIT#configuredGuestCanCompletePurchaseWithUiEvidenceOnly` | UI |
| Cumpărător fără cont, într-un singur flux de audit | `ShopSingleFlowUiIT#configuredGuestCompletesOneUiOnlyFlow` | UI |
| Cont nou | `ShopNewAccountUiIT#newAccountCanCompletePurchase` | UI + API |
| Cont existent | `ShopAuthenticatedUiIT#existingAccountCanCompletePurchase` | UI + API |

### Reguli observabile

| Familie verificată în cod | Java J8 | C# | TypeScript | Python |
| --- | :---: | :---: | :---: | :---: |
| Nume și acțiune de cumpărare în catalog | ✓ | ✓ | — | — |
| Produsul selectat în căutarea și detaliul API | ✓ | ✓ | ✓ | ✓ |
| Produs și cantitate întreagă JSON în cererea de coș | ✓ | ✓ | — | — |
| Produs și cantitate întreagă JSON în coșul salvat | ✓ | ✓ | — | — |
| Dovezi de înregistrare și autentificare după scenariu | ✓ | ✓ | ✓ | ✓ |
| Plata configurată și răspunsul de succes | ✓ | ✓ | ✓ | ✓ |
| O singură mutație de comandă în scenariile API | ✓ | ✓ | ✓ | ✓ |
| Total numeric verificat din prețul și cantitatea configurate | ✓ | ✓ | ✓ | ✓ |
| Coșul activ și identificator de comandă cu conținut | ✓ | ✓ | ✓ | — |
| O singură factură completă, corelată UI/API | ✓ | ✓ | ✓ | ✓ |

- **Catalog.** Java și C# verifică numele, ruta de produs și textul `Add to cart`. TypeScript și Python adaugă egalitatea rutei cu linkul cardului. Un produs cu nume și rută corecte, dar fără acțiunea de cumpărare, poate trece aceste două implementări. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop/src/main/java/com/atf/shop/pages/ProductPage.java) · [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop/src/main/Pages/ProductPage.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop/src/catalog.ts) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop.py)
- **Cantitate.** Java cere un nod JSON întreg în cererea de coș și în linia returnată. TypeScript distinge șirul `"1"` de numărul `1`. După `JSON.parse`, `1.0` și `1e0` devin același `number` ca `1`. Python acceptă și `true` pentru cantitatea așteptată `1`, prin egalitatea nativă. C# cere valoare numerică citibilă ca `int`. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) · [C#](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop-contracts/src/main/ShopApiRules.cs) · [TypeScript](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop-contracts/src/index.ts) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py)
- **Identificator de comandă.** Java eșuează pentru un ID alcătuit din spații, în timp ce condiția Python `bool(order_id)` îl admite. Criteriul de acceptare poate fi verificat cu o comandă altfel validă, păstrând același coș, aceeași factură și același total. [Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) · [Python](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py)

### Arhitectură și guvernanță

| Ediție și runner | Arhitectură | Guvernanță | Verificare |
| --- | ---: | ---: | --- |
| Java J8 · Maven + JUnit | 100 | 80 | [Ghid](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/docs/testing/ATF_TestingGuide.md) · [Guvernanță](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/docs/governance/ATF_Test_Changes_Baseline.md) |
| C# · .NET + NUnit | 100 | 80 | [Ghid](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/testing/ATF_TestingGuide.md) · [Guvernanță](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/governance/ATF_Test_Changes_Baseline.md) |
| TypeScript · Node.js + node:test | 100 | 80 | [Ghid](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/docs/testing/ATF_TestingGuide.md) · [Guvernanță](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/docs/governance/ATF_Test_Changes_Baseline.md) |
| Python · uv + pytest | 100 | 100 | [Ghid](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/docs/testing/ATF_TestingGuide.md) · [Guvernanță](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/.github/workflows/verify.yml) |

**Arhitectură.** Câte 20 de puncte pentru contractul UI neutru, adaptoare Playwright și Selenium, runner nativ, probe de componentă cu ambii provideri și publicare Extent.

Java declară module Maven și publică direct pe JVM. C# urmează structura pe proiecte .NET. TypeScript folosește workspaces, iar Python folosește pachete și selecții pytest. Cele trei porturi produc raportul prin puntea JVM.

**Guvernanță.** Câte 20 de puncte pentru biblioteci cu proveniență fixată, strategie și ghid dedicate, verificări executabile ale documentației, registru protejat al schimbărilor și un workflow GitHub Windows/Linux pentru ambele ediții.

În reviziile auditate, Python include workflow-ul pentru main și main_RO. Celelalte trei oferă selecții documentate de rulare locală. Axa măsoară controalele publicate în Git, inclusiv prezența automatizării.

### Dovezi păstrate și acceptare

| Ediție | Sursă auditată | Sursa rulării arhivate | Rapoarte |
| --- | --- | --- | --- |
| Java J8 | [`21ad72a`](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/atf-shop-contracts/src/main/java/com/atf/shop/contracts/ShopApiRules.java) | `2395ba2` | [Catalog](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md) |
| C# | [`d78d951`](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/atf-shop-contracts/src/main/ShopApiRules.cs) | `2c17624` | [Catalog](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/README.md) |
| TypeScript | [`b73fd48`](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/atf-shop-contracts/src/index.ts) | `f639c42` | [Catalog](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/README.md) |
| Python | [`9ab10ad`](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/src/atf_py/shop_contracts.py) | `f40447e` | [Catalog](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/artifacts/reports/README.md) |

Dovezile de referință provin din cohortele și commiturile din tabel. Cataloagele C#, TypeScript și Python leagă verdictele native și amprentele fișierelor. Catalogul Java de referință indică dosarul extern pentru probele native. Calificarea unei schimbări de sursă cere o rulare la revizia care o conține.

Criteriile de acceptare de mai jos descriu perimetrul constatărilor de referință. Manifestele de calificare consemnează selecțiile care au trecut.

- **J8.** Publică un manifest pe cohortă cu sursa, configurația anonimă și maparea cazurilor, plus verdicte native și audituri redactate sau o rută de acces verificabilă. Catalogul indică dosarul extern pentru XML, audit și capturi. [Catalogul Java](https://github.com/crististefanita/atf_j8/blob/21ad72a93064a7e813f57f615fc816f230ed34b9/artifacts/reports/README.md)
- **C#.** Închide F-034 cu toate cele șase cazuri în aceeași selecție NUnit pe fiecare motor. Păstrează TRX, auditul comparațiilor și Extent, cu probe de respingere pentru o selecție parțială și un TRX străin. [Manifestul acceptat](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/artifacts/reports/accepted/manifest.json) · [F-034](https://github.com/crististefanita/atf_CS/blob/d78d9513325b12b8f835f6fca17a6f49fcc346e7/docs/feedback/README.md)
- **TypeScript.** Păstrează cohorta istorică de achiziții și califică separat selecția completă, incluzând catalogul. Verifică mai întâi catalogul și cantitatea în teste fără browser. [Selectorul publicatorului](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/scripts/qualify-shop.mjs) · [Indexul acceptat](https://github.com/crististefanita/atf_ts/blob/b73fd4897d04fb514d311250247185ff38526556/artifacts/reports/shop-qualification-20261205.json)
- **Python.** Adaugă cazuri negative pentru cantitate și ID în pytest și o probă de componentă pentru acțiunea de cumpărare. Recapturează toate cele șase cazuri după corectare și compară aceleași identități și aceleași așteptări pe ambele motoare. [Probe pytest](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/tests/test_contracts.py) · [Reconcilierea rapoartelor](https://github.com/crististefanita/atf_py/blob/9ab10ade5185503be2761e2ee2ecc38fd8c7e165/tests/governance/test_shop_report_parity.py)
