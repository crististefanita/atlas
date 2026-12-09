# Paritatea runnerului, raportării și guvernanței cu J8

Java J8 definește reperul funcțional. Comparația urmărește garanțiile oferite de NUnit, runnerul nativ Node și pytest prin punctele lor native de intrare. [Selecțiile calificate și dovezile originale](j8-parity.md#latest-qualification)

## Evaluare

Nota 100 indică o garanție echivalentă cu J8 în perimetrul indicat, prin punctul obișnuit de intrare al portului.

Nota din stânga descrie controalele care însoțeau matricea Shop verificată. Nota din dreapta include verificările de catalog și de runner descrise mai jos.

| Axă | C# | TypeScript | Python |
|---|---:|---:|---:|
| Selecția Shop existentă și identitatea cazurilor | 100 | 100 | 100 |
| Verdict nativ, setup și eliberare | 96 → 98 | 94 → 97 | 93 → 97 |
| Extent original și dovadă nativă | 98 → 99 | 98 → 99 | 98 → 99 |
| Măsurarea ciclului browserului și raportului | 95 → 98 | 95 → 98 | 94 → 97 |
| Admiterea dosarului Shop publicat | 95 → 100 | 96 → 100 | 96 → 100 |
| Calificarea sursei pentru intrările declarate | 100 | 100 | 100 |

## Remedieri și diferențe rămase

| Responsabil | Remediere și acceptanță | Diferență rămasă |
|---|---|---|
| Java J8 | Catalogul admite dosarul declarat prin verificarea fișierelor exacte, a amprentelor SHA-256 și a reviziei producătoare. | JUnit păstrează XML-ul original al suitei ca rezultat nativ. |
| C# | Suita NUnit de guvernanță admite dosarul prin TRX-ul original, dovada sursei și ciclul de viață. Eliberarea amânată a browserului produce un eșec când testul a trecut sau a fost omis. | NUnit emite un raport per fixture. O selecție cu mai multe fixture-uri are nevoie de o dovadă comună a sesiunii. |
| TypeScript | Comanda obișnuită de guvernanță admite dosarul prin dovada originală a runnerului Node și ciclul de viață. Runnerul marchează eliberarea amânată ca eșec. | Fluxul de evenimente Node rămâne în directorul de lucru. Dovada publicată consemnează verdictele native folosite la admitere. |
| Python | Catalogul confruntă XML-ul pytest, fazele native, inventarele sursei, ciclul de viață și Extent. O sesiune auditată poate reuși dacă fiecare test selectat a intrat în runner. | Runnerul măsoară pornirea, pregătirea și eliberarea. Măsurarea separată a închiderii browserului și a curățării profilului ar face întârzierile mai ușor de diagnosticat. |

Fiecare verificare de catalog rulează pe arhivele din Git, fără să pornească un browser. C# și TypeScript folosesc comenzi locale de guvernanță. Python rulează aceleași verificări și în workflow-ul Windows și Linux pentru ambele ediții.

[Catalog C#](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-governance/src/main/QualifiedShopCohort.cs) · [Catalog TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/scripts/shop-cohort.mjs) · [Catalog Python](https://github.com/crististefanita/atf_py/blob/main_RO/src/atf_py/governance.py)

[Regula de catalog Java](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [Runner NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-nunit/src/main/BaseUiTest.cs) · [Runner Node](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-node/src/index.ts) · [Runner pytest](https://github.com/crististefanita/atf_py/blob/main_RO/src/atf_py/pytest_adapter.py)

## Dovada sursei care a produs rularea

Nota 100 acoperă inventarul declarat al selecției și verificările Git și SHA-256 folosite de J8. Cele trei porturi apelează același verificator fixat din GovernanceKit. Dovada include commitul producător și inventarul exact al artefactelor declarate pentru execuție.

Runnerul reverifică întregul profil înainte să accepte raportul. `--current-source` confruntă fișierele și binarele din checkoutul producător cu amprentele înregistrate.

Rezultatele arhivate păstrează reviziile producătoare. Verificările de componentă și de guvernanță acoperă schimbările aduse verificatorului sau runnerului.

[Regulile Java pentru sursă](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/src/main/java/com/atf/governance/evidence/EvidenceInputRules.java) · [Profilul C#](https://github.com/crististefanita/atf_CS/blob/main_RO/config/execution-owners.json) · [Profilul TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/config/execution-owners.json) · [Profilul Python](https://github.com/crististefanita/atf_py/blob/main_RO/config/execution-owners.json)

Verificările unitare și de componentă acoperă comportamentul runnerului. Dovezile originale leagă verdictul și domeniul fiecărei calificări Shop de revizia care a produs rularea. [Indexul dovezilor](j8-parity.md#latest-qualification)
