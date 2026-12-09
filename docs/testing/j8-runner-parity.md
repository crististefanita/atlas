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
| Calificarea sursei curente | 79 | 83 | 93 |

## Remedieri și diferențe rămase

| Responsabil | Remediere și acceptanță | Diferență rămasă |
|---|---|---|
| Java J8 | Catalogul de rapoarte admite dosarul Pliers declarat. Cere inventarul exact de fișiere și verifică SHA-256 și revizia sursei pentru ambele motoare. | Calificarea Shop originală rămâne legată de commitul pe care a fost executată. |
| C# | NUnit măsoară fazele cu `Stopwatch` și atașează măsurătorile împreună cu HTML-ul și auditul. Probele de componentă verifică diferența dintre eșecul din setup și omiterea din corp. Guvernanța implicită verifică manifestul, TRX-ul nativ și dovezile ambelor motoare. | NUnit deține un raport per fixture. O selecție cu mai multe fixture-uri nu are un document de sesiune echivalent cu Java. TRX-ul și arhiva leagă dovezile publicate. J8 verifică și inventarul curent de fișiere sursă și binare la calificare. |
| TypeScript | Node măsoară fazele cu `performance.now()`. Raportorul rezervă cazul aflat în deschidere, iar cererile concurente de închidere așteaptă aceeași operație. Comenzile implicite și de guvernanță compară cele două rulări arhivate de șase cazuri și verifică Extentul original. | Calificarea reține revizia Git și hashurile fișierelor de raport. Lipsește verificarea J8, înainte și după rulare, a intrărilor guvernate din runner și biblioteci. |
| Python | Pytest impune execuție secvențială pentru selecțiile cu browser și măsoară fazele cu `perf_counter_ns()`. Dovada nativă leagă fișierul de măsurători prin SHA-256. Verificarea offline compară ambele dosare Shop, iar CI include originalele Extent curente. | Fixture-ul auditat deține o sesiune pytest. Inventarul sursei acoperă runtime-ul, testele, configurarea și sursele bridge-urilor. Selecția și admiterea dovezilor la revizie diferă în continuare de politica completă J8. |

[Regula de catalog Java](https://github.com/crististefanita/atf_j8/blob/main_RO/atf-governance/src/main/java/com/atf/governance/evidence/ReportCatalogRules.java) · [Runner NUnit](https://github.com/crististefanita/atf_CS/blob/main_RO/atf-nunit/src/main/BaseUiTest.cs) · [Runner Node](https://github.com/crististefanita/atf_ts/blob/main_RO/atf-node/src/index.ts) · [Runner pytest](https://github.com/crististefanita/atf_py/blob/main_RO/src/atf_py/pytest_adapter.py)

Cele șase scenarii existente și cele 48 de rezultate originale rămân în calificarea din 9 decembrie. Auditul remediilor folosește verificări unitare și de componentă și reanalizează offline dovezile publicate. [Indexul dovezilor](j8-parity.md#latest-qualification)
