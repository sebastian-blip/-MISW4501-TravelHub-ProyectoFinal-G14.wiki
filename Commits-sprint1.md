# Commits y Pull Requests por Persona

## Resumen de Actividad

- **Período Analizado:** 2026-03-23 al 2026-04-12  
- **Ramas Analizadas:** `main`, `development`  
- **Total de Commits Analizados:**  
  - development: 100 commits  
  - main: 100 commits  
- **Contribuidores principales:**
  - Sebastian Betancourth / Sebastian Betancourth Zapata
  - hvlopez / hvlopez-uniandes
  - apohies

---

## Desarrolladores

### 👨‍💻 Sebastian Betancourth / Sebastian Betancourth Zapata
- **Total de Commits:**  
  - development: 51  
  - main: 51  
- **Ramas Trabajadas:** `main`, `development`
- **Enfoque Principal:**  
  - DevOps/CI: `fix` en dependencias, puertos, imágenes, ajustes de configuración
  - Infrastructure: `feat` en infraestructura, soporte, workflows
  - Múltiples Pull/Merge Requests e integraciones desde feature/bugfix branches
  - Ajustes Terraform/K8s, workflows CI/CD

---

### 👨‍💻 hvlopez / hvlopez-uniandes
- **Total de Commits:**  
  - development: 14  
  - main: 14  
- **Ramas Trabajadas:** `main`, `development`, `WEB-F06-HU01-servicios-externos`  
- **Enfoque Principal:**  
  - Funcionalidades: `feat: update reservation flow`, `adding tests`, `adding routes`
  - Merges con ramas de features y development
  - Pruebas y soporte para servicios externos

---

### 👨‍💻 apohies
- **Total de Commits:**  
  - development: 19  
  - main: 19  
- **Ramas Trabajadas:** `development`, `main`
- **Enfoque Principal:**  
  - Infraestructura y modelos: `configuracion kafka`, pruebas de infraestructura, modelos
  - Feature: `creacion de reserva`, `test aws`
  - Pruebas personalizadas y mantenimiento

---

## 📝 Detalle de Ramas

### 🌿 Rama main
- **Autor principal:** Sebastian Betancourth Zapata
- **Actividad:** merges desde development, integración de features, fixes críticos, actualizaciones de infraestructura/K8s/Terraform, despliegues
- **Estado:** activa, principal en producción

---

### 🛣️ Rama development
- **Autor principal:** Sebastian Betancourth Zapata
- **Actividad:** testing, integración continua, multiples merges desde feature branches
- **Estado:** activa, rama de desarrollo constante

---

## 📊 Análisis de Commits por Categoría

- `fix`: Ajustes técnicos y de configuración, pruebas, infraestructura
- `feat`: Nuevas funcionalidades, reservas, infraestructura, pruebas
- `test`: Agregado y refactorización de pruebas, correcciones de tests
- `Merge/Integración`: Pull Requests y merges de features/infrastructure
- `infraestructura/CI`: Terraform, K8s, Docker, workflows

---

## 📈 Métricas de Commits

- **Pico de actividad:** 2026-04-12 (27 commits `main` + `development`)
- **Otra jornada relevante:** 2026-04-11 (~21 commits/rama)
- **Promedio actividad diaria:** 2-7 commits/día excepto los picos antes de releases
- **Patrón:** Intensidad en merges, fixes e integración previo a despliegue

---

## Resumen

- **Commits totales últimos 20 días:** 100 (por rama, muchos merges)
- **Contribuidores:** 3 principales
- **Branches clave:** main, development
- **Patrón de trabajo:**  
  - Dominancia de merges/fixes antes de nuevos releases
  - Foco en infraestructura, DevOps, features de reserva y testing


##  Factores a Mejorar

- **Flujo al Inicio del Sprint**:  
  Al inicio del sprint no se siguió de forma adecuada el flujo establecido de desarrollo. Esto resultó en la generación de commits irrelevantes que no aportan valor significativo al proyecto y dificultan la trazabilidad.
- **Commits Directos a Main**:  
  Se detectaron varios commits realizados directamente en la rama `main`, omitiendo el proceso estándar de integración a través de Pull Requests y revisión en `development`. Esta práctica debe evitarse para mantener la integridad y calidad del código en producción, asegurando siempre la revisión y pruebas en ramas de desarrollo antes de fusionar a main.

---

*
