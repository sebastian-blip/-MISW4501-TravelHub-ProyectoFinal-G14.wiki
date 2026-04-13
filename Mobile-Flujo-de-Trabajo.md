# Guía de Desarrollo — Monorepo Frontend (Web + Mobile)

Esta plataforma usa:
- **Monorepo** con dos aplicaciones frontend: `travelhub-web/` (React) y `travelhub-mobile/` (Android/Kotlin)
- **Documentación de API** centralizada en `backend-docs/`
- **CI/CD** con GitHub Actions (lint, test, build para web)
- **Despliegue continuo** con AWS Amplify para la aplicación web

---

## 1. Estructura del Repositorio

### 1.1 Vista General

```
Travelhub-frontend/
├── .github/
│   └── workflows/
│       └── frontend-ci.yml        ← CI para travelhub-web
├── travelhub-web/                 ← Aplicación web (React + Vite)
├── travelhub-mobile/              ← Aplicación móvil (Android/Kotlin)
├── backend-docs/                  ← Documentación API (Postman collection)
├── amplify.yml                    ← Configuración de deploy AWS Amplify
└── .gitignore
```

### 1.2 Aplicación Web — `travelhub-web/`

**Stack:** React 19 + Vite 8 + React Router 7 + React Hook Form

```
travelhub-web/
├── src/
│   ├── components/
│   │   ├── checkout/              ← Flujo de reserva (GuestForm, PaymentForm, etc.)
│   │   ├── confirmation/          ← Ticket de confirmación
│   │   ├── home/                  ← Hero, DestinationCard, FeaturedDestinations
│   │   ├── hotel/                 ← Detalle de hotel (BookingWidget, Gallery, etc.)
│   │   ├── search/                ← Resultados (HotelCard, ResultsToolbar)
│   │   └── layout/                ← Navbar, PageContainer
│   ├── pages/                     ← Páginas (Home, Search, Detail, Checkout, Confirmation)
│   ├── services/
│   │   └── api.js                 ← Capa de servicio centralizada (fetch al backend)
│   ├── data/                      ← Mock data (mockHotels, searchResultsCopy)
│   ├── utils/                     ← Helpers (hotelDetailHelpers, searchUrlParams)
│   ├── App.jsx                    ← Componente raíz con rutas
│   └── main.jsx                   ← Entry point
├── tests/                         ← Tests con Vitest + Testing Library
├── package.json
├── vite.config.js
├── vitest.config.js
└── eslint.config.js
```

**Scripts disponibles:**
```bash
npm run dev          # Servidor de desarrollo con HMR
npm run build        # Build de producción (dist/)
npm run lint         # Verificación ESLint
npm run test         # Ejecutar tests (Vitest)
npm run test:ci      # Tests en modo CI
npm run test:coverage # Tests con cobertura
```

### 1.3 Aplicación Móvil — `travelhub-mobile/`

**Stack:** Kotlin 1.8.10 + Jetpack Compose + Material 3 + Hilt + Clean Architecture (MVVM)

```
travelhub-mobile/
├── app/src/main/java/com/example/travelhub/
│   ├── di/                        ← Inyección de dependencias (Hilt)
│   ├── domain/
│   │   ├── model/                 ← Modelos de dominio (Booking, Property, Room, etc.)
│   │   ├── repository/            ← Interfaces de repositorios
│   │   └── usecase/               ← Casos de uso (CancelBooking, Checkin, Search, etc.)
│   ├── data/
│   │   ├── mock/                  ← Datos mock (a reemplazar con API real)
│   │   ├── local/                 ← Room DB + DataStore
│   │   ├── remote/api/            ← Stubs de API (Retrofit, listos para integración)
│   │   ├── mapper/                ← Mappers DTO → Dominio
│   │   └── repository/            ← Implementaciones de repositorios
│   └── ui/
│       ├── theme/                 ← Material 3 theme
│       ├── navigation/            ← NavHost, Screen routes, BottomNavBar
│       ├── components/            ← Composables reutilizables
│       └── screens/               ← Pantallas por feature (auth, home, search, booking, etc.)
├── app/src/test/                  ← 7 archivos de test (JUnit + MockK)
├── build.gradle.kts
├── ARCHITECTURE.md                ← Documentación de arquitectura
└── README.md
```

**Requisitos:**
- Android Studio Hedgehog+
- JDK 17
- SDK 34, min SDK 24

### 1.4 Documentación Backend — `backend-docs/`

```
backend-docs/
└── ProyectoFinalMISW.postman_collection.json   ← Colección Postman con endpoints del API
```

Endpoints principales:
- `GET /service-core/accommodations/search?city=&check_in=&check_out=`
- `GET /service-core/accommodations/hotels`
- `GET /service-core/accommodations/hotels/{id}/availability`
- `POST /service-core/reservation-flow/create`

---

## 2. Flujo de Trabajo

Usamos **Git Flow simplificado** con dos ramas principales:
- `main` debe estar **siempre en estado desplegable** (producción).
- `develop` es la rama de integración y pruebas.
- Todo cambio entra por **Pull Request**.

### 2.1 Pasos Típicos

1. **Crear una rama desde `develop`:**
   ```
   feature/<app>-<descripcion>      ← Nueva funcionalidad
   fix/<app>-<descripcion>          ← Corrección de bug
   hotfix/<descripcion>             ← Fix urgente desde main
   ```
   Ejemplo: `feature/dev_web_ui`, `feature/validations-ui`, `hotfix/amplify-issue`

2. **Realizar cambios:**
   - Código web en `travelhub-web/src/...`
   - Código móvil en `travelhub-mobile/app/src/...`
   - Documentación API en `backend-docs/...` si aplica

3. **Abrir PR hacia `develop`.**

4. **Revisión de código y merge a `develop`.**

5. **Abrir PR de `develop` a `main`.**

6. **CI corre automáticamente** (lint + test + build).

7. **Merge a `main`** → despliegue automático vía Amplify.

---

## 3. Qué Pasa al Hacer Merge a Main (CI/CD)

### 3.1 GitHub Actions (`frontend-ci.yml`)

Se activa en push/PR a `main` o `develop` cuando hay cambios en `travelhub-web/**`:

1. **Lint** — `npm run lint` (ESLint)
2. **Test** — `npm run test:ci` (Vitest)
3. **Build** — `npm run build` (Vite → `dist/`)

> Si algún paso falla, el PR no puede mergearse.

### 3.2 AWS Amplify (Deploy)

Configurado en `amplify.yml` con `appRoot: travelhub-web`:

1. Amplify detecta merge a `main`.
2. Instala Node.js 20 y dependencias (`npm ci`).
3. Ejecuta `npm run build`.
4. Publica el contenido de `dist/` en CDN.

> **Resultado:** cambios mergeados a `main` se despliegan automáticamente en `https://main.d2e1uk4zhxzl45.amplifyapp.com`.

### 3.3 Aplicación Móvil

Actualmente **sin CI/CD automatizado**. El build se realiza manualmente con Gradle:
```bash
cd travelhub-mobile
./gradlew assembleDebug
```

---

## 4. Cómo Agregar una Nueva Feature

### 4.1 Feature Web

1. Crear componentes en `travelhub-web/src/components/<feature>/`
2. Crear página en `travelhub-web/src/pages/<FeaturePage>.jsx`
3. Agregar ruta en `App.jsx`
4. Si requiere API: agregar función en `services/api.js`
5. Agregar tests en `travelhub-web/tests/`

### 4.2 Feature Mobile

1. Crear modelos en `domain/model/`
2. Crear repositorio (interfaz en `domain/repository/`, impl en `data/repository/`)
3. Crear caso de uso en `domain/usecase/`
4. Crear pantalla en `ui/screens/<feature>/`
5. Agregar ruta en `ui/navigation/`
6. Agregar tests en `app/src/test/`

---

## 5. Integración con Backend

Ambas aplicaciones están **preparadas para integración** con el backend:

### Web (`travelhub-web/src/services/api.js`)
- URL base configurable via `VITE_API_URL` (env var en Amplify)
- Fallback a URL del ELB para desarrollo local
- CloudFront como proxy HTTPS en producción

### Mobile (`travelhub-mobile/`)
- Stubs de Retrofit en `data/remote/api/`
- DTOs en `data/remote/dto/`
- Mappers en `data/mapper/`
- 11 puntos de integración marcados con `TODO(backend)` en `ARCHITECTURE.md`

---

## 6. Variables de Entorno

### Web (Vite)
| Variable | Descripción | Dónde se configura |
|----------|-------------|-------------------|
| `VITE_API_URL` | URL base del backend API | Amplify Console → Environment variables |

> Las variables `VITE_*` se inyectan en **build time** (no runtime). Requieren redeploy para tomar efecto.

### Mobile
| Variable | Descripción | Dónde se configura |
|----------|-------------|-------------------|
| `BASE_URL` | URL base del API | `data/remote/api/` (hardcoded, pendiente externalizar) |

---

## 7. Estándares y Convenciones

### 7.1 Commits
Mensajes de commit descriptivos con prefijo:
```
feat(web): add checkout page validation
fix(mobile): handle null room price
docs: update Postman collection
ci: add coverage step to workflow
```

Referenciar la HU cuando aplique:
```
WEB-F06-HU01-Add checkout validations
```

### 7.2 Branches
```
feature/<app>-<descripcion>
fix/<app>-<descripcion>
hotfix/<descripcion>
```

### 7.3 Pull Requests
- PRs pequeños y enfocados en una sola feature/fix
- Siempre hacia `develop` primero, luego `develop` → `main`
- Requieren revisión de al menos un miembro del equipo

---

## 8. Desarrollo Local

### Web
```bash
cd travelhub-web
npm install
npm run dev           # http://localhost:5173
```

### Mobile
```bash
# Abrir travelhub-mobile/ en Android Studio
# O desde terminal:
cd travelhub-mobile
./gradlew assembleDebug
```

Credenciales mock para login: `admin` / `admin`

---

## 9. Testing

### Web (Vitest + Testing Library)
```bash
cd travelhub-web
npm run test          # Ejecutar tests
npm run test:watch    # Modo watch
npm run test:coverage # Con cobertura
```

### Mobile (JUnit + MockK)
```bash
cd travelhub-mobile
./gradlew test
```

**Archivos de test actuales:**
- Web: 1 test (`GuestForm.test.jsx`)
- Mobile: 7 tests (Repositories, UseCases, ViewModels, Mappers)

---

## 10. Infraestructura de Despliegue

```
┌──────────────┐     merge     ┌──────────────┐     merge     ┌──────────────┐
│  Feature BR  │  ──────────>  │   develop    │  ──────────>  │    main      │
└──────────────┘     PR        └──────────────┘     PR        └──────────────┘
                                                                     │
                                                              ┌──────┴──────┐
                                                              │  CI (GH     │
                                                              │  Actions)   │
                                                              │  lint+test  │
                                                              │  +build     │
                                                              └──────┬──────┘
                                                                     │
                                                              ┌──────┴──────┐
                                                              │  AWS        │
                                                              │  Amplify    │
                                                              │  Deploy     │
                                                              └──────┬──────┘
                                                                     │
                                                              ┌──────┴──────┐
                                                              │  CloudFront │
                                                              │  (API Proxy)│
                                                              └──────┬──────┘
                                                                     │
                                                              ┌──────┴──────┐
                                                              │  ELB        │
                                                              │  Backend    │
                                                              └─────────────┘
```
