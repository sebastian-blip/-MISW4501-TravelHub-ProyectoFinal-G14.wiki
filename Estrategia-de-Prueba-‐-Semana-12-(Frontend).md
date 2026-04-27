> Documento de cierre de la sprint 12 del frontend de TravelHub.
> Cubre las dos apps cliente: **travelhub-web** (React + Vite) y
> **travelhub-mobile** (Kotlin + Jetpack Compose).

## 1. Objetivos de la semana

- Completar y estabilizar la suite de pruebas E2E de la app móvil contra
  un emulador real, validando los flujos críticos del producto
  (reserva anónima, signup, login, link de reservas, logout, reset de
  sesión, check-in con QR).
- Establecer en la app web una red de pruebas unitarias mínima que
  cubra la capa de lógica (cliente HTTP, autenticación, scopes locales)
  y conectarla a un **gate de cobertura del 80%** en CI, alineado con
  la app móvil.
- Cerrar la paridad de comportamiento entre web y móvil en los puntos
  sensibles a identidad: cabecera `X-Guest-Id`, token Bearer y scope
  del cache local de reservas.
- Detectar y corregir bugs reales aflorados por la propia suite (no
  solo "tests verdes", sino tests que encontraron problemas y se
  corrigieron en el código de producción).

## 2. Pirámide de pruebas adoptada

```
                ┌─────────────────────┐
                │   E2E (Maestro)     │   8 flows · móvil
                ├─────────────────────┤
                │   E2E (Playwright)  │   web (login + signup)
                ├─────────────────────┤
                │ Integración / UI    │   Vitest + Testing Library
                │  (componentes)      │   web — GuestForm
                │ Compose UI (junit4) │   móvil (slot reservado)
                ├─────────────────────┤
                │  Unitarias          │   Vitest (web) · JUnit + MockK (móvil)
                │  (lógica pura)      │   ViewModels, Repos, helpers, API client
                └─────────────────────┘
```

| Capa | Web | Móvil |
|---|---|---|
| Unit | Vitest + jsdom + Testing Library | JUnit 4 + MockK + kotlinx-coroutines-test |
| Integración / UI | `@testing-library/react` con harness propios | Compose UI Test (definido, próximo sprint) |
| E2E | Playwright (`npm run test:e2e`) | Maestro YAML (`maestro test .maestro/`) |
| Cobertura | Vitest + v8 (`npm run test:coverage`) | Kover (`./gradlew koverVerify`) |

## 3. App móvil — suite Maestro E2E

### 3.1 Flujos cubiertos

8 flows en `travelhub-mobile/.maestro/`. Cada uno arranca con
`clearState + launchApp` y genera un email único por corrida
(`utils/unique_email.js`):

1. `01_anonymous_booking.yaml` — guest reserva sin cuenta.
2. `02_signup_new_user.yaml` — registro y autenticación.
3. `03_link_anonymous_to_account.yaml` — el flujo "claim my
   reservations": reserva anónima → signup con el mismo email →
   `_link_guest_reservations` migra la reserva al user_id del JWT.
4. `04_logout.yaml` — logout desde Profile, vuelve a estado anónimo.
5. `05_reset_guest_session.yaml` — reset del `X-Guest-Id` desde Profile.
6. `06_login_existing_user.yaml` — login de usuario ya registrado
   (camino distinto al signup).
7. `07_email_exists_dialog.yaml` — signup con email duplicado dispara
   error 409 con mensaje correcto.
8. `08_qr_checkin_flow.yaml` — booking → QR firmado HMAC → diálogo de
   payload → `Complete Check-In` → badge "Checked in".

> El flow #9 (auto-refresh de My Trips por `OnResumeEffect`) se quitó
> del set para esta semana — su lógica está cubierta por unit tests
> del ViewModel; volverá a Maestro cuando se estabilice.

### 3.2 Workflow de ejecución

- **Local**: `maestro test travelhub-mobile/.maestro/` contra un
  emulador o dispositivo conectado.
- **CI manual**: workflow `Mobile E2E` (`workflow_dispatch: {}`).
  Bootea un AVD API 30 x86_64, instala el APK, corre la suite con
  `--debug-output` y publica capturas + JUnit XML como artefactos.
  Es **manual on-demand** porque cada corrida toma ~20-25 min.

### 3.3 Bugs reales encontrados por la suite (corregidos en producción)

| Síntoma E2E | Causa | Fix |
|---|---|---|
| `tapOn: "First name"` no enfocaba el input | `TravelHubTextField` ponía el label como `Text` aparte del `OutlinedTextField` → el label no estaba en el a11y tree del input | Mover label al slot nativo `OutlinedTextField(label = ...)` |
| `tapOn: "Select a city"` no encontraba el control | `OutlinedTextField` deshabilitado no expone semantics | Box capturador con `Modifier.semantics(mergeDescendants = true)` |
| Campos del form quedaban tapados por el IME | `verticalScroll(fillMaxSize)` ignoraba el inset del teclado | `Modifier.imePadding()` + `WindowCompat.setDecorFitsSystemWindows(false)` + `adjustResize` en manifest |
| `tapOn: "Trips"` fallaba tras booking | BookingConfirmation no es ruta de tab → bottom nav escondido | Reemplazado por `tapOn: "View My Trips"` (botón de la pantalla) |
| Badge "Checked in" se perdía al refrescar My Trips | `BookingRepositoryImpl` usaba el `guestSessionId` heredado como scope local; `deleteByUserIdNot(guestId)` borraba la fila marcada | Preferir `userPreferences.currentUserId()` cuando hay JWT |

## 4. App web — red unitaria + gate de cobertura

### 4.1 Punto de partida

- 1 único archivo de tests: `tests/components/checkout/GuestForm.test.jsx` (3 tests).
- Sin gate de cobertura en CI; `npm run test:ci` solo rompía si un
  test fallaba, no por cobertura insuficiente.

### 4.2 Cobertura nueva

6 archivos de tests, **99 casos verdes**:

| Archivo | Casos | Foco |
|---|---|---|
| `tests/services/api.test.js` | 33 | Cliente HTTP (`publicFetch`, `authFetch`), generación de `X-Guest-Id`, login/register, listado autenticado de reservas, mappers, query strings. |
| `tests/auth/sessionAuth.test.js` | 23 | Token storage, role mapping, `persistSessionFromLogin`, `clearSessionUser`, `getCurrentUserClaims`. |
| `tests/bookings/localReservations.test.js` | 22 | Get/append, scoping por identidad (anonymous, authenticated A vs B), migración del key legado. |
| `tests/bookings/bookingDetailSlug.test.js` | 8 | Round-trip del slug, lookup tolerante a malformados. |
| `tests/components/checkout/GuestForm.test.jsx` | 7 | Validación + pre-fill desde sesión + readOnly de campos del JWT. |
| Total | **99** | |

### 4.3 Gate del 80% (paridad con Kover de móvil)

`vitest.config.js`:

```js
coverage: {
  provider: "v8",
  // Misma filosofía que Kover en móvil: scope solo a la capa lógica.
  // La UI React (pages, components) se valida con E2E (Playwright),
  // no con tests unitarios.
  include: [
    "src/services/**/*.{js,jsx}",
    "src/auth/**/*.{js,jsx}",
    "src/bookings/**/*.{js,jsx}",
    "src/constants/**/*.{js,jsx}",
  ],
  thresholds: {
    lines: 80,
    statements: 80,
    functions: 80,
    // branches NO se gatea — Kover en móvil tampoco lo hace, y
    // tiende a penalizar código defensivo (try/catch, ?? fallbacks).
  },
}
```

Resultado actual:

| Métrica | % |
|---|---|
| Statements | 86.55 |
| Functions | 92.30 |
| Lines | **89.68** |
| Branches | 75.12 (no gateado) |

CI: `npm run test:coverage` reemplaza al viejo `npm run test:ci`. Si
cualquier métrica gateada baja del 80%, Vitest sale con código distinto
de 0 y el step falla. El reporte HTML/JSON solo se sube como artifact
**on-failure** para no saturar el storage en runs verdes (mismo patrón
que el workflow móvil).

## 5. Paridad de contrato web ↔ móvil

Fixes aplicados a la web esta semana para igualar lo que el cliente
Android ya hacía:

### 5.1 `X-Guest-Id` con JWT presente

```js
// src/services/api.js
function buildAuthHeaders() {
  const headers = buildPublicHeaders();
  const token = getAuthToken()?.trim();
  if (token) {
    headers.Authorization = `Bearer ${token}`;
    headers["X-Guest-Id"] = ""; // ← antes mandaba el guest id heredado
  }
  return headers;
}
```

Sin esto, el guest id de búsquedas anónimas previas se enviaba en
llamadas autenticadas y contaminaba el scope del usuario en el backend
— mismo bug que se había corregido en la app móvil semanas antes.

### 5.2 "Mis viajes" contra el endpoint backend

Nueva `listUserReservations({ limit, offset })` que llama
`GET /reservations/user` con Bearer. El backend deriva el `user_id` del
JWT (no va en el path). `MyTripsPage` la dispara en `useEffect` al
montar y al volver a `focus`, mergea con las reservas locales por id
(las del backend ganan en duplicados).

### 5.3 Cache local segmentado por identidad

`localStorage` ya no usa una clave global (`travelhub-reservations`).
La clave se deriva del estado de sesión en cada lectura/escritura:

- `travelhub-reservations:user:<email>` cuando hay JWT.
- `travelhub-reservations:guest:<guestId>` cuando es anónimo.

Hay una **migración one-shot** del key legado para no perder datos en
el upgrade. Cuando user A hace logout y user B hace login en el mismo
navegador, B no ve nada de A (test explícito).

### 5.4 Pre-fill del checkout

`GuestForm` lee `getCurrentUserClaims()` al montar. Esos claims salen
del **response** de `/auth/login` (`first_name`, `last_name`, `email`)
y se persisten en `localStorage` con `persistSessionFromLogin`.
Decisión consciente: el cliente NO decodifica el JWT — los datos vienen
del body del response, igual que la app Android los obtiene de su
`AuthRepository.getSession()`.

Los campos pre-rellenados quedan `readOnly` con un cue visual
(`.guest-form__input--locked`). Teléfono y peticiones especiales siguen
editables porque son contextuales a la reserva, no al usuario.

## 6. Integración con CI

### 6.1 Workflow `Frontend CI` (PR + push a develop/main + tags)

```yaml
- name: Run ESLint
  run: npm run lint
- name: Run unit tests + coverage gate (Vitest)
  run: npm run test:coverage
- name: Upload coverage report (on failure)
  if: failure()
  uses: actions/upload-artifact@v4
  ...
- name: Production build
  run: npm run build
```

En tags `travelhub-web-v*` además se empaqueta `dist/` y se adjunta a
una GitHub Release vía `softprops/action-gh-release@v2`.

### 6.2 Workflow `Mobile CI`

- Push a `main` / `develop` / `feat/**`: lint + tests + Kover gate +
  APK debug como artifact.
- Tag `travelhub-mobile-v*`: lo mismo + APK adjunto al GitHub Release.

### 6.3 Workflow `Mobile E2E` (manual)

`workflow_dispatch: {}`. Bootea AVD, instala APK, corre Maestro con
`--format junit`. Se publica como reporte JUnit + screenshots por step.

## 7. Decisiones de diseño relevantes

| Decisión | Por qué |
|---|---|
| Cobertura solo sobre la capa lógica | La UI React/Compose se valida con E2E. Medir cobertura de JSX/Compose con tests unitarios da números engañosos. |
| Branches no se gatea | Penaliza código defensivo (try/catch, fallbacks `??`) que está validado en otros tests. Kover en móvil tampoco lo gatea. |
| Web no decodifica JWT | El backend ya devuelve los datos del usuario en el response de login. Decodificar el token agrega superficie de error sin valor (el cliente no verifica firma de todas formas). |
| Maestro en lugar de Espresso para E2E | Black-box: no requiere `testTag` en el código de producción, YAML legible, primera-clase de soporte para iOS si la app crece. |
| Mobile E2E manual, no en cada commit | Cada corrida toma ~25 min. Disparar on-demand desde Actions UI es suficiente para PRs de riesgo. |
| Outside-tap-to-clear-focus en SignUp/Login | Tanto `pressKey: Back` como `hideKeyboard` de Maestro disparaban navegación de Android en API 29 cuando el IME no estaba activo. La solución de UI (`pointerInput` + `focusManager.clearFocus()`) es robusta y además mejora la UX real. |

## 8. Cómo correr todo localmente

### Web

```bash
cd travelhub-web
npm test                  # unit tests, sin gate
npm run test:coverage     # con gate del 80%
npm run test:watch        # modo watch
npm run lint
npm run build
npm run test:e2e          # Playwright (necesita `npm run setup:e2e` la primera vez)
```

### Móvil

```bash
cd travelhub-mobile
./gradlew testDebugUnitTest             # unit tests
./gradlew koverHtmlReport koverVerify   # cobertura + gate
./gradlew assembleDebug                 # APK debug
maestro test .maestro/                  # E2E (requiere device/emulador)
```

## 9. Métricas de cierre

| Métrica | Valor |
|---|---|
| Tests unitarios web | **99** (de 3 al inicio) |
| Líneas cubiertas web (capa lógica) | **89.68%** |
| Tests unitarios móvil | **159** (cubierta capa data + domain + VMs) |
| Cobertura móvil (Kover) | **≥80% (gate)** |
| Flujos E2E móvil | **8** (todos verdes contra emulador API 30) |
| Tiempo de CI Frontend en PR | ~2 min |
| Tiempo de CI Mobile en PR | ~5 min |
| Tiempo de Mobile E2E (manual) | ~20-25 min |

## 10. Pendientes / próximos pasos

- Subir cobertura branches de `api.js` (hoy 70%) testeando paths de
  error de los wrappers `authFetchAbsolute`.
- Reactivar el flow Maestro de auto-refresh (`09_auto_refresh_my_trips`)
  cuando el `OnResumeEffect` se vuelva a poner en producción.
- Añadir Compose UI tests para los componentes con lógica no trivial
  (`TravelHubTextField`, `BookingPaymentScreen`).
- Conectar `develop` a Amplify para tener un entorno de staging real.
- Workflow auxiliar que genere el cuerpo de la GitHub Release a partir
  de la sección correspondiente del `CHANGELOG.md`.

## Referencias internas

- `travelhub-web/CHANGELOG.md` — historial detallado de cambios web.
- `travelhub-mobile/CHANGELOG.md` — historial detallado de cambios móvil.
- `travelhub-mobile/.maestro/README.md` — convenciones y troubleshooting de E2E.
- `RELEASING.md` — recipe operativa para cortar releases.
- `vitest.config.js` — config del gate de cobertura web.
- `travelhub-mobile/app/build.gradle.kts` — config de Kover.