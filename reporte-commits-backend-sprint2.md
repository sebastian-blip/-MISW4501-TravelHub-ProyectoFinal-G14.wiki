# Commits y Pull Requests por Persona

## Resumen de Actividad

- **Período Analizado:** 2026-04-13 al 2026-04-26  
- **Rama Analizada:** `main`  
- **Total de Commits Analizados:** 43  
- **Contribuidores principales:**
  - Sebastian Betancourth / Sebastian Betancourth Zapata
  - apohies
  - hvlopez

---

## Desarrolladores

### 👨‍💻 Sebastian Betancourth / Sebastian Betancourth Zapata
- **Total de Commits (`main`):** 28
- **Enfoque Principal:**
  - DevOps/CI: ajustes en test, fixes de infraestructura, mejora de flujos
  - Integración: merges de features e integración continua
  - Gestión de releases, flujo de merges desde `development` y ramas de feature
  - Ajustes y creación de workflows CI/CD, mejoras Terraform/K8s

---

### 👨‍💻 apohies
- **Total de Commits (`main`):** 13
- **Enfoque Principal:**
  - Desarrollo de features: reserva, usuarios, lista de rooms, bloqueos
  - Ajustes y mantenimiento de modelos e infraestructura
  - Pruebas personalizadas y configuraciones Kafka

---

### 👨‍💻 hvlopez
- **Total de Commits (`main`):** 2
- **Enfoque Principal:**
  - Integración y soporte de merges  
  - Ajustes puntuales de features relacionados con el flujo de reservas

---

## 📝 Detalle de Rama

### 🌿 Rama main
- **Autor principal:** Sebastian Betancourth Zapata
- **Actividad:** merges desde development, integración de features, fixes críticos, actualizaciones de infraestructura/K8s/Terraform, lanzamientos a producción
- **Estado:** activa, principal para despliegues

---

## 📊 Análisis de Commits por Categoría

- `fix`: Ajustes técnicos y de configuración (test, infraestructura, busquedas, protocolo Kafka)
- `feat`: Nuevas funcionalidades (filtros avanzados, servicio de analíticas, funciones de reserva, guest, currency conversion)
- `test`: Agregado y refactorización de pruebas, fixes de tests
- `Merge`: Pull Requests, integración de features, merges con ramas de soporte
- `infraestructura/CI`: Workflows, integración de Terraform/K8s, mejoras en CI/CD

---

## 📈 Métricas de Commits

- **Días con mayor actividad:**  
  - 2026-04-24: 8 commits  
  - 2026-04-22: 11 commits
  - 2026-04-19: ~10 commits
- **Promedio actividad diaria:** 2–5 commits/día, con picos cerca de releases  
- **Patrón:**  
  - Mayoría de commits relacionados a merges y fixes, impulso antes de despliegues o integración de features grandes.

---

## Resumen

- **Commits totales analizados (2026-04-13 a 2026-04-26):** 43
- **Contribuidores:** 3 principales
- **Rama clave:** main
- **Patrón de trabajo:**  
  - Integración intensiva de features y ajustes antes de releases  
  - Dominancia de merges y fixes, limpieza técnica y aseguramiento por test/CI

---

##  Factores a Mejorar

- **Estandarización de Mensajes de Commit:**  
  Asegurar consistencia y patrones claros en los mensajes (`feat:`, `fix:`, `test:`). Esto ayuda a la trazabilidad y revisión.
- **Evitar Commits Directos a Main:**  
  Mantener la práctica de integración por Pull Request y pruebas previas en ramas de desarrollo antes de fusionar en `main` para garantizar calidad y revisión por pares.
- **Agrupamiento de Hotfixes:**  
  Los fixes pequeños y frecuentes (especialmente en días con picos) deberían agruparse o planearse mejor para reducir ruido y mejorar la documentación del histórico.

---
