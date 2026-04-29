# Semana 12 — Sprint 2

## 1. Commits y Pull Requests

| Repositorio | Commits | Pull Requests |
|-------------|---------|---------------|
| Backend  | [Ver commits](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/commits/main/) | [Ver PRs cerrados](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/pulls?q=is%3Apr+is%3Aclosed) |
| Frontend | [Ver commits](https://github.com/jjpenad/Travelhub-frontend/commits/main/) | [Ver PRs cerrados](https://github.com/jjpenad/Travelhub-frontend/pulls?q=is%3Apr+is%3Aclosed) |

[Reporte Commits](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/reporte-commits-backend-sprint2)


##  2. Pruebas

### Estrategia general (frontend)

- **[Estrategia de Prueba — Semana 12 (Frontend)](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Estrategia-de-Prueba-%E2%80%90-Semana-12-(Frontend))**
  Pirámide de pruebas adoptada (unit / integración / E2E), herramientas
  por app (Vitest, Maestro, Playwright, Kover), gate de cobertura del
  80%, paridad de contrato web ↔ móvil y métricas de cierre.

### Pruebas automatizadas

- **Unit tests web** — Vitest + Testing Library — 99 casos verdes,
  cobertura 89.68% líneas sobre la capa lógica.
  `npm run test:coverage` desde `travelhub-web/`.
- **Unit tests móvil** — JUnit + MockK + Kover — 159 casos, gate 80%.
  `./gradlew koverVerify` desde `travelhub-mobile/`.

- **E2E móvil (Maestro)** — 8 flujos críticos contra emulador API 30.
  Workflow manual `Mobile E2E` en GitHub Actions.
  [Link evidencia ejecución](https://drive.google.com/file/d/1aLVBslOUEVm7SNr29MPD9--gG9jDrKc6/view?usp=drive_link)

- **E2E web (Playwright)** — login y signup.
  `npm run test:e2e` desde `travelhub-web/`.

### Pruebas manuales

- **[Disponibilidad de habitaciones](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Escenario-de-prueba-disponiblidad-de-habitaciones)** — escenario de prueba manual con pasos, datos esperados y criterios de aceptación.

## 3. Releases y versionado

- **[Versiones Sprint 2](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/versiones-sprint-2)** — tags publicados,
  changelog y artefactos adjuntos a cada release.

## 🔗 Recursos rápidos

## Datos ingreso aplicacion
1. * [Listado usuarios con contrasena](https://github.com/user-attachments/files/27109433/Result_19.json)
2. * [Listado administradores hoteles](https://github.com/user-attachments/files/27109475/admin_hoteles.json)
3. * [admin_hoteles.json](https://github.com/user-attachments/files/27110035/admin_hoteles.json)



| Qué necesito | Dónde está |
|---|---|
| Convenciones de tags + flujo de release | `RELEASING.md` en la raíz del repo |
| Changelog detallado por app | `travelhub-web/CHANGELOG.md`, `travelhub-mobile/CHANGELOG.md` |
| Workflow de CI (web) | `.github/workflows/frontend-ci.yml` |
| Workflow de CI (móvil) | `.github/workflows/mobile-ci.yml` |
| Workflow de E2E móvil (manual) | `.github/workflows/mobile-e2e.yml` |
| Convenciones Maestro + troubleshooting | `travelhub-mobile/.maestro/README.md` |


# 4. Gráficos

* Burndown chart 

<img src="https://github.com/user-attachments/assets/85d0d014-5be9-4c5a-a0e5-e88e6e2c07a1" />

* Velocity chart   

<img src="https://github.com/user-attachments/assets/0ea8d10f-f1cc-416a-881f-9aac51df78a2" />


* Value chart  

Datos del reporte: [Link filtro Jira](https://uniandes-team-travelhub.atlassian.net/issues/?filter=10099)

<img src="https://github.com/user-attachments/assets/ca54a35f-c4d5-46a9-a76d-25e5b74e59d0" />

## 5. Retrospectiva 

[retrospectiva](https://miro.com/app/board/uXjVGj6uQJE=/)


## 6.  Video con evidencias  

 https://voicethread.com/myvoice/thread/33217546/188876156