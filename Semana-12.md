# Semana 12 — Sprint 2

> Cierre de la sprint. Esta página es el índice de los artefactos
> entregados: estrategia de pruebas, evidencias manuales y
> versionado de releases. Cada enlace lleva a su página dedicada en
> el wiki.

## 🧪 Pruebas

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
- **E2E web (Playwright)** — login y signup.
  `npm run test:e2e` desde `travelhub-web/`.

### Pruebas manuales

- **[Disponibilidad de habitaciones](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Escenario-de-prueba-disponiblidad-de-habitaciones)** — escenario de prueba manual con pasos, datos esperados y criterios de aceptación.

## 🚢 Releases y versionado

- **[Versiones Sprint 2](versiones-sprint2)** — tags publicados,
  changelog y artefactos adjuntos a cada release.

## Reporte de Commits

- **[Commits Backend](reporte-commits-backend-sprint2)**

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