# Commits y Pull Requests por Persona — Frontend

## Resumen de Actividad
- **Período Analizado:** 2026-04-27 al 2026-05-17
- **Repositorio:** Travelhub-frontend (web + mobile Android)
- **Rama Analizada:** main
- **Total de Commits Analizados:** 17
- **Contribuidores principales:**
  - Juan José Peña Delgado / jj.penad *(jjpenad — múltiples variantes de nombre)*
  - AlejaRck / alejandra.pinzon *(múltiples variantes de nombre)*
  - hvlopez-uniandes / Hector lopez

---

## Desarrolladores

### 👨‍💻 Juan José Peña Delgado / jj.penad
- **Total de Commits (main):** 10

**Enfoque Principal:**

**Mobile — Push Notifications (TRAVEL-173):**
- `Config assets` *(2026-05-03)*
- `di module` *(2026-05-03)*
- `vm, dispatcher and permission gate` *(2026-05-03)*
- `test and main activity config` *(2026-05-03)*
- `Notifications permissions and fcm for push notifications` *(2026-05-10)*
- `adding google services` *(2026-05-10)* — integración Firebase Cloud Messaging

**Mobile — Internacionalización (i18n):**
- PR **#39** `feat: i18n mobile and fixes to push` *(2026-05-17)*
- PR **#44** `fix: language switch bug` *(2026-05-17)* — fix Samsung One UI 8 (in-app picker)
- PR **#46** `fix: missing i18n labels` *(2026-05-17)* — BottomNavBar, banners, PropertyCard

**Mobile — Fixes de contrato/API:**
- PR **#48** `fix: not nulls in hotels contract change` *(2026-05-17)* — nullability en HotelDto/AmenityDto

---

### 👨‍💻 AlejaRck / alejandra.pinzon
- **Total de Commits (main):** 7

**Enfoque Principal:**

**Integración por Pull Request (rol de maintainer/merger):**
- Merge PR **#29** desde `feature/detail_booking_user_UI` *(2026-05-03)*
- Merge PR **#30** desde `develop` *(2026-05-03)*
- Merge PR **#35** desde `feat/TRAVEL-173-push-notifications` *(2026-05-11)*
- PR **#41** `feat: i18n mobile and hotels changes` *(2026-05-17)*

**Web — Booking & Versionado:**
- `WEB-F09-HU02-Detail booking` *(2026-05-03)* — detalle de reserva del usuario
- `TRAVEL-196-versioning` *(2026-05-03)* — versionamiento del front
- `Merge branch 'main' into develop; resolve conflicts favoring develop` *(2026-05-03)*

---

### 👨‍💻 hvlopez-uniandes / Hector lopez
- **Total de Commits (main):** 1

**Enfoque Principal:**
- **Web — Internacionalización:**
  - PR **#28** `[TRAVEL-174]: internationalization` *(2026-05-02)* — i18next, archivos `translation.json` (es/en), integración con `/currency`

> Nota: en ramas (`develop`, feature branches) hay actividad adicional de **apohies / MigApaz** (perfil de usuario, tarifas, traducciones, tests de cobertura) y de **alejandra.pinzon** (TRAVEL-169 cancelaciones, TRAVEL-170 status booking, TRAVEL-171 reports hotels, TRAVEL-177/181/183/184 fixes), que no se contabilizan aquí porque aún no han llegado a `main`.

---

## 📝 Detalle de Rama
### 🌿 Rama main
- **Autor principal (por volumen):** Juan José Peña Delgado / jj.penad (incl. variantes)
- **Actividad (2026-04-27 al 2026-05-17):**
  - Alta concentración de cambios alrededor de:
    - **Mobile push notifications (TRAVEL-173)** — set-up FCM, permission gate, DI, ViewModel
    - **Mobile i18n** — soporte es/en, AppCompatDelegate, fix Samsung One UI 8
    - **Web i18n (TRAVEL-174)** — i18next + traducciones
    - **Web booking detail + versionado**
  - Integración mediante **merges de PR** centralizada por AlejaRck (maintainer del repo upstream).

---

## 📈 Métricas de Commits
- **Día con mayor actividad:** **2026-05-03** (9 commits) — landing inicial de push notifications + booking detail
- **Segundo día relevante:** **2026-05-17** (5 commits) — sprint final de i18n mobile + fixes
- **Tercer día relevante:** **2026-05-10** (2 commits) — FCM + Google Services
- **Otros días con commits en main:** 2026-05-11 (1), 2026-05-02 (1)
- **Promedio actividad diaria:** ~**0.8 commits/día** *(17 commits / 21 días del 27-abr al 17-may; incluyendo días sin commits)*

**Patrón observado:**
- Actividad **muy concentrada en dos ráfagas** (2026-05-03 y 2026-05-17), alineadas con cierres de sprint.
- Trabajo en **ramas largas** (`feat/i18n`, `feat/TRAVEL-173-push-notifications`, `develop`) que se integran a `main` en lotes grandes.
- Predominan dos tipos de commits:
  - **Features completas** (push notifications, i18n web/mobile, booking detail)
  - **Fixes de calidad post-merge** (nullability, labels faltantes, switch de idioma en Samsung)

---

## Resumen
- **Commits totales analizados (2026-04-27 a 2026-05-17):** 17
- **Contribuidores en main:** 3 (jj.penad, AlejaRck, hvlopez-uniandes)
- **Contribuidores activos en ramas:** 5+ (suma apohies/MigApaz y variantes)
- **Rama clave:** main
- **Patrón de trabajo:**
  - Desarrollo en ramas feature, integración a `main` vía PRs revisadas por la maintainer (AlejaRck).
  - Dos frentes paralelos: **web** (i18n, booking, versionado) y **mobile** (push notifications, i18n, fixes de contrato).
  - Iteración rápida de fixes en el mismo día tras el merge inicial (caso típico: i18n mobile el 2026-05-17 con 4 PRs consecutivos).