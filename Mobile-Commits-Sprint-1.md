# Commits y Pull Requests por Persona

## Resumen de Actividad

- **Período Analizado:** 2026-04-10 al 2026-04-12
- **Ramas Analizadas:** `main`, `develop`
- **Total de Commits Analizados:**
  - main: 45 commits
  - develop: 42 commits
- **Contribuidores principales:**
  - Juan José Peña Delgado / jj.penad
  - alejandra.pinzon / AlejaRck
  - sebastian Betancourth Zapata

---

## Desarrolladores

### 👨‍💻 Juan José Peña Delgado / jj.penad
- **Total de Commits:**
  - main: 23 (19 como jj.penad + 4 como Juan José Peña Delgado)
  - develop: 20 (18 como jj.penad + 2 como Juan José Peña Delgado)
- **Ramas Trabajadas:** `main`, `develop`, `feature/deploy-web`, `feature/mobile-start-up`, `hotfix/amplify-issue`
- **Enfoque Principal:**
  - Mobile: setup de arquitectura Android (domain models, repos, use cases, DI, data layer)
  - Deploy: configuración Amplify, fixes de lint, deploy a web
  - DevOps: hotfix de Amplify, backend API collection, docs generales
  - Merge/PR management: PRs #3, #4, #5, #6

---

### 👩‍💻 alejandra.pinzon / AlejaRck
- **Total de Commits:**
  - main: 21 (19 como alejandra.pinzon + 2 como AlejaRck)
  - develop: 21 (19 como alejandra.pinzon + 2 como AlejaRck)
- **Ramas Trabajadas:** `develop`, `feature/dev_web_ui`, `feature/validations-ui`
- **Enfoque Principal:**
  - Frontend Web UI: implementación de HomePage, SearchPage, DetailPage, CheckoutPage, ConfirmPage
  - Validaciones: formularios de checkout, búsqueda, detalle (HU01, HU04)
  - CI: configuración de workflow frontend
  - PRs #1 y #2

---

### 👨‍💻 sebastian Betancourth Zapata
- **Total de Commits:**
  - main: 1
  - develop: 1
- **Ramas Trabajadas:** `main`
- **Enfoque Principal:**
  - Revisión y aprobación de PR #3 (feature/mobile-start-up)

---

## 📝 Detalle de Ramas

### 🌿 Rama main
- **Actividad:** merges desde develop y feature branches, hotfix de Amplify
- **PRs mergeados:** #1, #2, #3, #4, #5, #6
- **Estado:** activa, rama de producción

### 🛣️ Rama develop
- **Actividad:** integración de features web UI, validaciones, mobile setup
- **Estado:** activa, rama de desarrollo

### 🌿 Feature Branches
| Rama | Autor | Propósito |
|------|-------|-----------|
| `feature/dev_web_ui` | alejandra.pinzon | Implementación UI web (Home, Search, Detail, Checkout, Confirm) |
| `feature/validations-ui` | alejandra.pinzon | Validaciones de formularios web |
| `feature/mobile-start-up` | jj.penad | Setup arquitectura Android |
| `feature/deploy-web` | jj.penad | Configuración deploy Amplify |
| `hotfix/amplify-issue` | jj.penad | Fix de configuración Amplify |

---

## 📊 Análisis de Commits por Categoría

- `feat/implementación`: UI web (páginas, componentes), arquitectura mobile, data layer
- `fix`: lint errors, condiciones, deploy Amplify
- `validaciones`: formularios de checkout, búsqueda, detalle
- `Merge/PR`: 6 Pull Requests mergeados, 3 merges internos de branches
- `CI/DevOps`: workflow frontend, configuración Amplify
- `docs`: Backend API collection, docs generales

---

## 📈 Métricas de Commits

- **Pico de actividad:** 2026-04-12 (31 commits en main, 28 en develop)
- **Actividad por día:**
  - 2026-04-10: 6 commits (setup inicial web)
  - 2026-04-11: 8 commits (validaciones y CI)
  - 2026-04-12: 31 commits (integración masiva, mobile, deploy)
- **Patrón:** Concentración extrema de actividad en un solo día (69% de los commits)

---

## Resumen

- **Commits totales (3 días activos):** 45 en main, 42 en develop
- **Contribuidores:** 3 (2 principales activos)
- **Branches clave:** main, develop, 4 feature branches, 1 hotfix
- **Patrón de trabajo:**
  - alejandra.pinzon: desarrollo web frontend completo (UI + validaciones)
  - jj.penad: setup mobile Android + deploy/DevOps
  - sebastian Betancourth Zapata: revisión de PRs

---

## ⚠️ Factores a Mejorar

- **Concentración de Commits en un Solo Día**:
  El 69% de los commits (31 de 45 en main) se realizaron el 2026-04-12. Esto indica trabajo acumulado e integración de último momento, lo cual incrementa el riesgo de conflictos y errores en producción.

- **Commits Directos a Main**:
  Se detectaron 2 commits directos a `main` sin pasar por PR ni `develop`: `first commit` y `Limpieza rama` por alejandra.pinzon. Todos los cambios deben integrarse vía Pull Request desde feature branches hacia develop y luego a main.

- **Mensajes de Commit Poco Descriptivos**:
  Varios commits tienen mensajes genéricos como `comment this`, `remove condition`, `repos`, `di setup`. Los mensajes deben describir el qué y el por qué del cambio para facilitar la trazabilidad.

- **Commits Granulares Excesivos**:
  La rama `feature/mobile-start-up` tiene 13 commits separados para setup de arquitectura (`domain models`, `domain repos`, `domain use cases`, etc.) que podrían haberse consolidado en 2-3 commits más significativos usando squash antes del merge.

- **Identidades Git Inconsistentes**:
  jj.penad aparece como "jj.penad" y "Juan José Peña Delgado"; alejandra.pinzon aparece como "alejandra.pinzon" y "AlejaRck". Se recomienda unificar la configuración de `user.name` y `user.email` en Git.
