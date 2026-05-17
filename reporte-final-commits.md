# Commits y Pull Requests por Persona

## Resumen de Actividad
- **Período Analizado:** 2026-04-27 al 2026-05-17
- **Rama Analizada:** main 
- **Total de Commits Analizados:** 33
- **Contribuidores principales:**
  - Sebastian Betancourth / sebastian Betancourth Zapata *(múltiples variantes de nombre en el CSV)*
  - apohies
  - jj.penad

---

## Desarrolladores

### 👨‍💻 Sebastian Betancourth / sebastian Betancourth Zapata
- **Total de Commits (main):** 28

**Enfoque Principal:**

**Integración por Pull Request (alto volumen):**
- Merge PR **#319** desde `feature/deployment_canary`
- Merge PR **#318** desde `feature/desactivar_usuario`
- Merge PR **#317** desde `final`
- Merge PR **#316** desde `feature/deployment_canary`
- Merge PR **#315** desde `feat/push-notifications`
- Merge PR **#314**, **#313**, **#312**, **#311**, **#310** desde `feat_cancelar_reserva`
- Merge PR **#309** desde `WEB-F14-HU01`
- Merge PR **#308** desde `WEB-F14-HU01`
- Merge PR **#307** desde `feat/agregar_versiones_de_api`

**Infra / Deploy / Kubernetes (múltiples iteraciones de fixes):**
- `fix: se ajustan manifiestos para que manejen canary y demas https` *(muy repetido entre 2026-05-14, 2026-05-16 y 2026-05-17)*
- `fix: se ajustan manifiestos para autoescalado` *(2026-05-17, varias iteraciones)*
- `fix: se ajusta imagen de despliegue del servicio core` *(2026-05-17)*
- `fix: se cambia imagen del servicio core` *(2026-05-09)*
- `fix: se ajusta desplieuge para manejo del pod del worker` *(2026-05-09, varias iteraciones)*

**Funcionalidad (Usuarios):**
- `feature: se agrega logica para desactivar un usuaruio y anonimizar` *(2026-05-17, varias iteraciones)*

**Funcionalidad (Reservas / Cancelación):**
- `feat: se agrega logica para enviar correo de confirmaciòn de cancelaciòn de reserva` *(2026-05-09, varias iteraciones)*
- `fix: se ajusta el envio de correo de cancelacion` *(2026-05-09, varias iteraciones)*
- `fix: se ajusta el token de secciòn` *(2026-05-09, varias iteraciones)*
- `fix: se agrega token de secciòn a la cancelaciòn de una reserva` *(2026-05-09)*

**Versionado / Observabilidad simple:**
- `feat: se agregan endpoint que retorna la versiòn de cada ms` *(2026-05-02)*

---

### 👨‍💻 apohies
- **Total de Commits (main):** 4

**Enfoque Principal:**
- Features relacionadas a **reservas + usuarios** (según mensajes):
  - `feature reserva and users.` *(2026-05-08, 2 commits)*
  - `feature usuarios en reservas perfil.` *(2026-05-17, 1 commit)*
- En general, los mensajes no detallan lo técnico, pero el foco es **funcionalidad de reservas/usuarios**.

---

### 👨‍💻 jj.penad
- **Total de Commits (main):** 1

**Enfoque Principal:**
- **Notificaciones push (backend):**
  - `feat(TRAVEL-173): push notifications backend (device tokens + FCM)` *(2026-05-10)*

---

## 📝 Detalle de Rama
### 🌿 Rama main
- **Autor principal (por volumen):** Sebastian Betancourth (incl. variantes)
- **Actividad (2026-04-27 al 2026-05-17):**
  - Alta concentración de cambios alrededor de:
    - **Infra/Deploy (canary + https + manifiestos + autoescalado)**
    - **Cancelación de reservas (correo + token de sesión)**
    - **Desactivación/anominización de usuario**
  - Integración frecuente mediante **merges de PR** (muchos PRs consecutivos).

---

## 📈 Métricas de Commits
- **Día con mayor actividad:** **2026-05-17** (22 commits)
- **Segundo día relevante:** **2026-05-09** (16 commits)
- **Tercer día relevante:** **2026-05-16** (6 commits)
- **Promedio actividad diaria:** ~**1.6 commits/día** *(33 commits / 21 días del 27-abr al 17-may; incluyendo días sin commits)*

**Patrón observado:**
- Actividad **muy concentrada** cerca de integraciones (muchos merges + fixes repetidos).
- Predominan:
  - **Merges de PR** (integración)
  - **Fixes iterativos** sobre manifiestos/infra y sobre una misma funcionalidad (cancelación).

---

## Resumen
- **Commits totales analizados (2026-04-27 a 2026-05-17):** 33
- **Contribuidores:** 3
- **Rama clave:** main *(asumida por contexto)*
- **Patrón de trabajo:**
  - Integración intensiva mediante PRs.
  - Iteración rápida de fixes sobre despliegue (manifiestos, canary/https, autoescalado) y sobre cancelación (correo/token).