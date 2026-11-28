# PROJECT VELOCITY

### Dincolo de compatibilitate. Performanță fără compromisuri inutile.

Project VELOCITY este un proiect independent de cercetare și dezvoltare, dedicat optimizării performanței și fidelității grafice pentru jocurile de consolă rulate pe PC.

**Direcții de dezvoltare:**

- Creșterea performanței native.
- Optimizarea tehnologiilor DLSS și Frame Generation.
- Ray Tracing și reconstrucția avansată a imaginii.
- Eficientizarea pipeline-ului CPU/GPU.
- Eliminarea sacadărilor și îmbunătățirea frame pacing-ului.
- Optimizarea consumului de RAM și VRAM.
- Îmbunătățirea iluminării, texturilor și materialelor.
- Stabilitate și compatibilitate pe configurații NVIDIA RTX.

**Stadiul proiectului:** Dezvoltare activă.
## Development Updates

Jurnalul oficial de dezvoltare Project VELOCITY. Actualizările documentează rezultatele măsurate, îmbunătățirile validate și obiectivele tehnice în curs.

---

### UPDATE #003 — 28.11.2026 | 20:17 EET

**Native Performance Improvements**

Am obținut o nouă creștere a performanței fără Frame Generation, prin eliminarea overhead-ului asociat pregătirii NVIDIA Streamline pentru generarea cadrelor.

| Metrică | Anterior | Actual |
|---|---:|---:|
| FPS fără FG | 41,8–43,6 | **46,5–48,3** |
| Pregătire comenzi GPU | 25,6 ms | **21,8 ms** |
| Câștig mediu de performanță | — | **~11%** |

**Rezultate:**

- Pragul de 45 FPS fără Frame Generation a fost depășit în scena de test.
- DLSS Super Resolution rămâne funcțional.
- Reducerea overhead-ului de prezentare.
- Configurația funcțională anterioară a fost păstrată.
- Nicio modificare asupra executabilului proprietar.

**Limitări:** rezultatele provin dintr-o scenă statică. Stabilitatea pe termen lung, integritatea grafică și performanța în scene dinamice necesită validare suplimentară.

**Următorul obiectiv:** 50–60 FPS fără Frame Generation și reducerea sacadărilor reziduale.

---

### UPDATE #002 — 28.11.2026 | 15:05 EET

**Extended Gameplay & Stability Testing**

A fost finalizată o sesiune de gameplay de aproximativ 24 de minute, utilizând DLSS Performance și Frame Generation 2×.

- **34 FPS** medie fără interpolare.
- **~68 FPS** afișați, valoare estimată.
- Zero crash-uri.
- Zero pierderi ale dispozitivului grafic.
- P99 frametime: 64 ms.
- Cel mai lung blocaj: 550 ms.

Au fost identificate 29 de cadre cu durata peste 300 ms. Investigațiile ulterioare indică o asociere cu pregătirea pipeline-urilor grafice pentru conținut întâlnit prima dată.

Eliminarea acestor sacadări rămâne o prioritate.

---

### UPDATE #001 — 28.11.2026 | 14:23 EET

**60 FPS Milestone**

Project VELOCITY a depășit pragul de 60 FPS raportați cu DLSS Frame Generation 2× pe platforma NVIDIA de test.

| Metrică | Rezultat |
|---|---:|
| FPS fără Frame Generation | 40,3 |
| FPS redate cu FG activ | 32,2 |
| FPS afișate raportate | **63,7** |
| P99 frametime | 36,6 ms |
| Cadre peste 100 ms | 0 |
| VRAM utilizată | 8,3–8,8 GB |

Testul a fost realizat într-o fereastră de măsurare de 110 secunde.

A fost identificat și eliminat conflictul de performanță dintre NVIDIA Smooth Motion și DLSS Frame Generation.

---

*Toate rezultatele sunt experimentale și reflectă configurația hardware, scenele și condițiile specifice de testare. Performanța poate varia.*

Acest repository reprezintă pagina publică de prezentare a proiectului, unde vor fi publicate periodic rezultate, benchmarkuri, demonstrații video și informații despre progresul tehnic.

## Pe ce se sprijină

Proiectul lucrează peste un strat de compatibilitate open-source (GPL-3.0-or-later), dezvoltat de o comunitate de autori și fork-uri. Stratul traduce apelurile grafice și shaderele consolei în Direct3D 12 și nu este scris de noi.

Contribuția Project VELOCITY este măsurarea, instrumentarea, reglajul și diagnosticarea pe hardware NVIDIA RTX. Modificările noastre experimentale rămân momentan private.

Repository-ul nu conține cod, fișiere de joc, shadere extrase sau alte date derivate din joc.

## Platforma de test

| Componentă | Model |
|---|---|
| Procesor | Ryzen 7 9800X3D |
| Placă video | GeForce RTX 4070 SUPER 12 GB |
| Memorie | 32 GB DDR5 6000 MHz |
| Sistem | Windows 11 |

## Rezultate până acum

Titlul de test este un open-world de generație curentă, lansat deocamdată doar pe console.

Profilul măsurat: rezoluție internă 1280x720, DLSS Performance, NVIDIA Smooth Motion oprit.

| Măsurătoare | Rezultat |
|---|---|
| Fără Frame Generation (rulare de 110 s) | 40,3 FPS, P99 36 ms, niciun cadru peste 100 ms |
| Cu DLSS Frame Generation 2× (rulare de 110 s) | 32,2 FPS redate, 63,7 FPS afișate, P99 36,6 ms |
| Sesiune de joc de 24 de minute, cu FG 2× | 34 FPS redate, P99 64 ms, 29 de cadre peste 300 ms |
| Stabilitate în sesiunea de 24 de minute | zero crash-uri, nicio pierdere de dispozitiv |
| Utilizare GPU | 94–99% |

### Evoluție

| Etapă | Medie | Coada distribuției |
|---|---|---|
| Punctul de plecare | 20–23 FPS | P99 235–442 ms, 152–204 cadre peste 100 ms în 220 s |
| Profil redus + mapare grupată a paginilor | 27–28 FPS | P99 67–75 ms, 15–32 cadre peste 100 ms în 220 s |
| Bază reglată pentru NVIDIA, DLSS Performance | 40,3 FPS | P99 36 ms, niciun cadru peste 100 ms |

## Ce am învățat

- **Două interpolatoare simultan strică frame pacing-ul.** Cu Smooth Motion din driver pornit peste DLSS Frame Generation, rezultatul era 23 FPS redate și 44 afișate. Cu el oprit: 32,2 redate și 63,7 afișate.
- **O singură rulare nu decide nimic.** Variația de la o rulare la alta în coada distribuției este mare, așa că variantele se compară în aceeași rulare, pe faze A/B.
- **Placa video este limita actuală.** La 94–99% utilizare, generarea de cadre costă o parte din cadrele redate (40,3 fără, 32,2 cu).
- **RTX 40 primește cel mult 2× la generarea de cadre.**

## Sacadările rămase

Cele 29 de cadre peste 300 ms din sesiunea de 24 de minute au o cauză identificată:

- fiecare cade într-o secundă în care s-au creat pipeline-uri grafice noi, pentru conținut întâlnit prima dată;
- durata lor se strânge în jurul a 330–550 ms, iar bugetul de așteptare pentru un pipeline nou este de 500 ms pe cadru.

Sunt sacadări de primă întâlnire, nu de regim staționar. Remediul în lucru este precompilarea pipeline-urilor notate în rulările anterioare; efectul lui nu este încă măsurat.

## Ray Tracing

Titlul își calculează lumina indirectă, reflexiile și umbrele lămpilor prin ray tracing scris în propriile shadere de calcul, fără un API dedicat. În baza actuală acest drum este oprit implicit, fiind lent și cu imagine incorectă; în locul lui rulează o estimare a luminii indirecte și a reflexiilor.

Evaluarea pe platforma noastră de test nu a fost încă făcută. Cu placa la 94–99%, ray tracing-ul cere mai întâi rezervă de GPU.

## Metodă

- Orice schimbare se validează prin măsurare, pe aceeași scenă, înainte de a fi păstrată.
- Înainte de orice modificare se salvează versiunea funcțională.
- Rulările de test folosesc date separate, ca salvarea de joc să rămână neatinsă.
- Executabilul jocului nu este modificat de noi, iar mecanismele de protecție nu sunt atinse.

## Urmează

- Precompilarea pipeline-urilor, validată printr-o nouă sesiune lungă.
- Verificarea corectitudinii imaginii cu capturi, nu doar a timpilor de cadru.
- Evaluarea ray tracing-ului și a modurilor DLSS de calitate mai mare.
- Reducerea costului de procesor pe cadru, pas necesar spre 60 FPS redate.

## Notă legală

Rularea cere o copie proprie, obținută legal, a titlului. DLSS și Frame Generation aparțin NVIDIA.
