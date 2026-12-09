# Paritatea runnerului, raportării și guvernanței cu J8

Audit din 9 decembrie 2026. Java J8 este reperul funcțional. Notele compară garanțiile oferite de NUnit, runnerul nativ Node și pytest prin punctele lor obișnuite de intrare. [Calificarea celor șase cazuri și dovezile originale](j8-parity.md#latest-qualification)

## Evaluare

Nota 100 indică o garanție echivalentă cu J8 la punctul obișnuit de intrare al portului. Notele între 90 și 99 indică o diferență delimitată. Notele între 75 și 89 indică un gol semnificativ în verificare sau în ciclul de viață. Săgețile arată evaluarea înainte și după remediere.

| Axă | C# | TypeScript | Python |
|---|---:|---:|---:|
| Selecția Shop existentă și identitatea cazurilor | 100 | 100 | 100 |
| Verdict nativ, setup și eliberare | 89 → 96 | 85 → 94 | 85 → 93 |
| Extent original și dovadă nativă | 95 → 98 | 94 → 98 | 94 → 98 |
| Măsurarea ciclului browserului și raportului | 74 → 95 | 72 → 95 | 72 → 94 |
| Guvernanța dosarului Shop publicat | 81 → 95 | 82 → 96 | 85 → 96 |
| Calificarea sursei curente | 79 → 100 | 83 → 100 | 93 → 100 |

## Remedieri și diferențe rămase

| Responsabil | Remediere și acceptanță | Diferență rămasă |
|---|---|---|
| Java J8 | Catalogul de rapoarte admite dosarul Pliers declarat. Cere inventarul exact de fișiere și verifică SHA-256 și revizia sursei pentru ambele motoare. | Calificarea Shop originală rămâne legată de commitul pe care a fost executată. |
| C# | NUnit măsoară fazele cu `Stopwatch`. Calificarea Shop verifică sursele din commit înaintea recompilării. Fiecare rezultat TRX original poartă amprenta inventarului de dinaintea rulării, iar dovada finală îl leagă de raport. | NUnit păstrează un raport per fixture. O selecție cu mai multe fixture-uri are în continuare nevoie de o dovadă comună a sesiunii. |
| TypeScript | Node măsoară fazele cu `performance.now()`. Calificarea verifică sursele înaintea recompilării, captează JavaScript-ul compilat și îl reverifică după selecție. Dovada nativă versiunea 3 păstrează inventarele. | Calificarea cumpărăturilor și calificarea celor șase cazuri păstrează selectorii expliciți existenți. |
| Python | Pytest măsoară fazele cu `perf_counter_ns()` și verifică sursele înainte de colectare și după raportare. Dovada nativă versiunea 2 leagă testul selectat, sursele Python din instalarea editabilă și puntea de raportare compilată. | Pytest păstrează identificatorii nativi ai cazurilor și selecțiile distincte pentru Shop și componenta cu browser. |

[Regula de catalog Java](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [Runner NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-nunit/src/main/BaseUiTest.cs) · [Runner Node](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-node/src/index.ts) · [Runner pytest](https://github.com/crististefanita/atf_py/blob/main_RO/src/atf_py/pytest_adapter.py)

## Dovada sursei care a produs rularea

Nota 100 acoperă inventarul declarat al selecției și verificările Git și SHA-256 folosite de J8. Cele trei porturi apelează același verificator fixat din GovernanceKit. Dovada include commitul producător și inventarul exact al artefactelor declarate pentru execuție.

Runnerul reverifică întregul profil înainte să accepte raportul. `--current-source` cere dovada nouă și confruntă fișierele și binarele curente cu amprentele înregistrate. Rulările deja arhivate rămân verificabile offline.

[Regulile Java pentru sursă](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/src/main/java/com/atf/governance/evidence/EvidenceInputRules.java) · [Profilul C#](https://github.com/crististefanita/atf_CS/blob/main_RO/config/execution-owners.json) · [Profilul TypeScript](https://github.com/crististefanita/atf_ts/blob/main_RO/config/execution-owners.json) · [Profilul Python](https://github.com/crististefanita/atf_py/blob/main_RO/config/execution-owners.json)

Cele șase scenarii existente și cele 48 de rezultate originale rămân în calificarea din 9 decembrie. Auditul remediilor folosește verificări unitare și de componentă și reanalizează offline dovezile publicate. [Indexul dovezilor](j8-parity.md#latest-qualification)
