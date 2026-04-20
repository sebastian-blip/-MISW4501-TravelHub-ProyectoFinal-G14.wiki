# Estrategia de Versionamiento para el Frontend de TravelHub

## Resumen

Este repositorio contiene el frontend de TravelHub, compuesto por la aplicación web (`travelhub-web`, React + Vite) y, a futuro, por clientes adicionales como la app móvil. El versionamiento es **independiente por aplicación cliente**: cada app tiene su propio ciclo de releases, tags y despliegues. No se usan tags de "plataforma" porque el repo no tiene recursos compartidos entre apps; cada cliente es autónomo. La web se despliega de forma desacoplada mediante [AWS Amplify Hosting](https://docs.aws.amazon.com/amplify/latest/userguide/welcome.html), manteniendo trazabilidad clara entre tags, builds y entornos.

---

## Convenciones de versionado

- **Cada aplicación cliente** tiene su propio ciclo de versiones y utiliza [SemVer](https://semver.org/lang/es/):  
  `<nombre-app>-v<major>.<minor>.<patch>`
  - _Ejemplo:_ `travelhub-web-v1.2.0`, `travelhub-mobile-v0.3.5`

- **Criterios SemVer aplicados al frontend**:
  - **MAJOR**: cambios incompatibles con la API del backend o rediseños que rompen flujos existentes (login, reservas, pagos).
  - **MINOR**: nuevas historias de usuario o features sin romper lo existente (ej.: nuevo módulo de dashboard).
  - **PATCH**: correcciones de bugs, ajustes de estilos, mejoras internas sin cambio funcional visible.

---

## ¿Cómo se crean los tags?

- Cada vez que se realiza un cambio relevante (feature completado, hotfix liberado, ajuste de infraestructura de la app),  
  se debe crear un nuevo tag siguiendo las convenciones arriba mencionadas.
- Los tags se crean sobre la rama `main` una vez que el PR desde `develop` (o `hotfix/*`) fue mergeado.
- El mensaje del tag debe referenciar la historia de usuario o issue asociado (ej.: `WEB-F11-HU07`).
- Los cambios deben reflejarse en el `CHANGELOG.md` de la app correspondiente.

### Ejemplo

```bash
git checkout main
git pull origin main
git tag -a travelhub-web-v1.2.0 -m "Release 1.2.0 — HU07 detalle de reserva"
git push origin travelhub-web-v1.2.0
```

---

## Despliegue con AWS Amplify

- La aplicación `travelhub-web` se despliega automáticamente a través de AWS Amplify Hosting.
- Amplify está conectado a este repositorio y usa `amplify.yml` como especificación de build (ubicado en la raíz, con `appRoot: travelhub-web`).
- **Ramas monitoreadas**:
  - `main` → entorno de **producción** (URL pública de Amplify, ej.: `https://main.d2e1uk4zhxzl45.amplifyapp.com`).
  - `develop` → entorno de **staging/preview** (opcional, si se habilita el branch en Amplify).
- Las variables de entorno (como `VITE_API_URL`) se configuran por entorno en la consola de Amplify y se inyectan en build time.
- Para promover una versión específica a producción:
  1. Mergear `develop` → `main` vía PR.
  2. Crear el tag `travelhub-web-vX.Y.Z` sobre el commit de merge.
  3. Amplify dispara el build automáticamente al detectar el push a `main`.

### Relación tag ↔ deploy

| Acción                            | Tag creado                   | Entorno que se actualiza |
|-----------------------------------|------------------------------|--------------------------|
| Merge feature a `develop`         | —                            | Staging (si está activo) |
| Merge `develop` → `main`          | `travelhub-web-vX.Y.Z`       | Producción               |
| Hotfix directo a `main`           | `travelhub-web-vX.Y.(Z+1)`   | Producción               |

---

## Ventajas del enfoque

- Permite **despliegues desacoplados** por aplicación cliente (web, móvil, etc.).
- Garantiza trazabilidad para saber exactamente qué versión del frontend está desplegada en cada entorno.
- Facilita rollback: basta con volver Amplify a un commit tageado anterior.
- Simplifica la auditoría de releases frente a historias de usuario del backlog (Jira/GitHub Issues).
- Alinea el ciclo del frontend con el versionamiento del backend sin acoplarlos.

---

## Tips adicionales

- Cada aplicación cliente debe mantener su propio `CHANGELOG.md` para dar transparencia al equipo y a stakeholders.
- Las variables sensibles (API URLs, tokens) nunca van en tags ni en el código — viven en la consola de Amplify.
- Todo tag de producción debe estar asociado a un PR mergeado y a commits firmados por el autor real (no se permiten commits directos sobre `main`).
- Si en el futuro aparecen recursos compartidos entre apps (CI común, scripts, configuración transversal), se evaluará introducir un tag `platform-vX.Y.Z`. Hoy no es necesario porque cada app es autónoma.

---

## Ejemplo de estructura de tags

| Componente          | Tag                        |
|---------------------|----------------------------|
| travelhub-web       | `travelhub-web-v2.0.1`     |
| travelhub-mobile    | `travelhub-mobile-v0.8.6`  |

---

## Flujo resumido

```
feature/* ──▶ develop ──▶ (PR) ──▶ main ──▶ tag travelhub-web-vX.Y.Z ──▶ Amplify deploy (prod)
                                    ▲
                                hotfix/* ──▶ (PR) ──▶ main ──▶ tag travelhub-web-vX.Y.(Z+1)
```
