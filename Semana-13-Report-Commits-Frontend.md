# Commits y Pull Requests por Persona

## Resumen de Actividad

- **Período Analizado:** 2026-04-26 al 2026-05-03 (última semana — Sprint 2 → inicio Sprint 3)
- **Repo Analizado:** Travelhub-frontend (monorepo: travelhub-web + travelhub-mobile)
- **Ramas Analizadas:** main y develop
- **Total de Commits Analizados:** 9 en main (idéntico set en develop, las dos ramas están al día)
- **PRs cerrados a main:** 7 (#25, #26, #27, #28, #29, #30, #31)
- **Contribuidores principales:**
  - alejandra.pinzon / AlejaRck
  - Juan José Peña Delgado (jjpenad)
  - hvlopez-uniandes

---

## Desarrolladores

### Juan José Peña Delgado (jjpenad)

- **Total de Commits (main):** 2
- **Total de Commits (develop):** 3
- **PRs cerrados:** #25, #27, #31
- **Enfoque Principal:**
  - DevOps / versionado: bootstrap del flujo SemVer, simplificación del CI mobile a APK debug (#25 "removing signature from apk and versioning for both").
  - Cierre de Sprint 2 (#27 "Entrega Sprint 2"): integración del trabajo del sprint en main.
  - Mobile features: HU de push notifications con foundation testeable (#31 "Feat/travel 173 push notifications") — interfaces, ViewModel + 11 tests unitarios, integración en Profile.

---

### alejandra.pinzon / AlejaRck

- **Total de Commits (main):** 3
- **Total de Commits (develop):** 3
- **PRs cerrados:** #29, #30
- **Enfoque Principal:**
  - Web feature: detalle de booking del usuario (#29 "WEB-F09-HU02-Detail booking") — nueva vista en el portal del viajero.
  - Versionado web/mobile: TRAVEL-196 — implementación del componente de versión combinada (Product · Frontend · backend microservices) en cliente.
  - Integración: merge de main → develop resolviendo conflictos a favor de develop (#30) para mantener las ramas alineadas tras los releases del sprint.

---

### hvlopez-uniandes

- **Total de Commits (main):** 2
- **Total de Commits (develop):** 2
- **PRs cerrados:** #26, #28
- **Enfoque Principal:**
  - Mobile feature: integración del flujo de notificaciones de reserva con backend (#26 — TRAVEL-29).
  - i18n: implementación de internacionalización en web (#28 — TRAVEL-174) — soporte multi-idioma con i18next + react-i18next, locale persistence, formatos por idioma para fechas y monedas.

---

## Detalle por Rama

### Rama main

- **Autores principales:** alejandra.pinzon, Juan José Peña Delgado, hvlopez-uniandes
- **Actividad:** 9 commits — release de cierre de Sprint 2 (#27), integración del trabajo de Sprint 3 vía PRs aislados, merge de develop (#30) tras estabilizar features.
- **Estado:** activa, sin tags publicados todavía (la infraestructura SemVer está montada pero `git ls-remote --tags` está vacío — pendiente cortar `travelhub-web-v0.1.0` y `travelhub-mobile-v0.1.0`).

### Rama develop

- **Autores principales:** los mismos tres + el merge automático de main resuelto por alejandra.pinzon.
- **Actividad:** ahora al día con main (último merge develop ← main, luego "feat/travel 173 push notifications" (#31) sumado de vuelta a develop el mismo 2026-05-03).
- **Estado:** activa, lista como base para los siguientes feature branches del Sprint 3.

---

## Análisis de Commits por Categoría

- `feat` (~55%): nuevas funcionalidades — push notifications, internationalization, detail booking, versioning component, reservation notifications flow.
- `Merge` (~33%): integraciones de PRs (#25 … #31) y resolución del merge main → develop post-sprint.
- `chore/devops` (~11%): cleanup de pipeline (firma APK, gating SemVer).
- `fix` y `test`: 0 commits aislados esta semana — los fixes y tests viajan dentro de los PRs de feature, no como commits separados a main.

---

## Métricas de Commits

- **Días con mayor actividad:**
  - 2026-05-03: 5 commits (cierre coordinado del Sprint 3 hito 1 — push notifications + detail booking + versioning + merge develop)
  - 2026-04-26: 3 commits (cierre Sprint 2)
  - 2026-05-02: 1 commit (i18n)
- **Promedio actividad diaria:** ~1.3 commits/día con ráfagas concentradas los días de PR-day (viernes 2026-05-03).
- **Patrón:**
  - Trabajo concentrado en feature branches; los PRs caen en bloques los días de sincronización del equipo.
  - La rama main solo recibe commits vía PR — no hay commits directos en este período.
  - Cada commit en main corresponde a un PR cerrado, lo que da trazabilidad 1:1.

---

## Pull Requests destacados de la semana

| PR | Autor | Tema | Apps afectadas |
|----|---|---|---|
| #25 | jjpenad | Bootstrap versionamiento SemVer + APK debug en CI mobile | both |
| #26 | hvlopez | TRAVEL-29 — flow notificaciones de reserva | mobile |
| #27 | jjpenad | Entrega Sprint 2 (release roll-up) | both |
| #28 | hvlopez | TRAVEL-174 — i18n con i18next | web |
| #29 | AlejaRck | WEB-F09-HU02 — detalle de booking del viajero | web |
| #30 | AlejaRck | Merge main → develop post Sprint 2 | both |
| #31 | jjpenad | TRAVEL-173 — push notifications foundation | mobile |

---

## Resumen

- **Commits totales (main, 2026-04-26 al 2026-05-03):** 9
- **PRs mergeados:** 7
- **Contribuidores activos:** 3
- **Rama clave:** main (releases) + develop (integración)
- **Patrón de trabajo:**
  - Feature-branch + PR review estricto, sin commits directos a main.
  - Distribución equilibrada entre los 3 contribuidores; cada uno con ownership claro (mobile vs. web vs. devops).
  - Sprint cierra con merge develop → main + reabre con merge inverso para que ambas ramas no diverjan.

---

## Factores positivos

- **Convención de commit messages**: la mayoría de PRs llevan el ticket de Jira en el subject (`[TRAVEL-XX]`, `WEB-F09-HU02`, `TRAVEL-29`, `TRAVEL-173`, `TRAVEL-174`, `TRAVEL-196`) — trazabilidad directa con el backlog.
- **Cero commits directos a main**: 100% del histórico viene por PR. Disciplina de revisión sólida.
- **Cierre de sprint formal**: el commit "Entrega Sprint 2 (#27)" deja un punto de auditoría claro entre sprints.
- **Cobertura de pruebas alineada**: cada feature técnico ya viene con sus tests (push notifications llega con 11 unit tests + Kover gate del 80% verde).

