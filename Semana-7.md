# Entregable Semana 7 - Proyecto TravelHub

## Instrucciones

Realizar la entrega de la semana de acuerdo a las indicaciones del video y teniendo en cuenta los elementos que serán evaluados a partir de los criterios a continuación.

---

## Criterios de revisión (total 100 puntos)

| # | Criterio | Puntos |
|---|----------|--------|
| **1** | **Versión final del prototipo** | **20** |
| 1.1 | Versión web que incluye navegación a la funcionalidad definida | 10 |
| 1.2 | Versión móvil que incluye navegación sobre la funcionalidad definida | 10 |
| **2** | **Resultados finales de experimentación** | **20** |
| 2.1 | Evidencias de la experimentación | 10 |
| 2.2 | Análisis de resultados indicando si se cumplieron o no las hipótesis de diseño | 10 |
| **3** | **Documento de arquitectura ajustado** | **20** |
| 3.1 | Modelos de arquitectura y diseño ajustados conforme a los resultados de experimentación | 20 |
| **4** | **Versión inicial del plan de trabajo Proyecto Final 2** | **40** |
| 4.1 | Versión inicial del plan de trabajo para los sprints 1, 2 y 3 de Proyecto Final 2 | 10 |
| 4.2 | Versión inicial del detalle de historias de usuario (funcional y arquitectura) refinadas para el Sprint 1 del Proyecto II | 10 |
| 4.3 | Plan de trabajo y tablero semanal | 10 |
| 4.4 | Video con evidencias | 10 |

---

## 1. Versión final del prototipo (20 puntos)

### 1.1 Versión web (10 puntos)

Versión web que incluye **navegación a la funcionalidad definida**.

| Elemento | Contenido / Enlace |
|----------|--------------------|
| Prototipo web | [TravelHub MVP Web (Figma)](https://www.figma.com/proto/nm4lDG0Wmy5KjBFvWGKGY2/TravelHub-MVP-Web?node-id=1-3&p=f&t=CtzpwpMRHMj6aYCk-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A3) |

---

### 1.2 Versión móvil (10 puntos)

Versión móvil que incluye **navegación sobre la funcionalidad definida**.

| Elemento | Contenido / Enlace |
|----------|--------------------|
| Prototipo móvil | [Prototipo 1.0 Mobile (Figma)](https://www.figma.com/proto/dW0hI7SB01HX9bbKPcLV8k/Prototipo-1.0?page-id=0%3A1&node-id=2-2&viewport=140%2C290%2C0.54&t=9awTHbwBXCULI2fu-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2%3A2&show-proto-sidebar=1) |

---

## 2. Resultados finales de experimentación (20 puntos)

### 2.1 Evidencias de la experimentación (10 puntos)

Evidencias de la ejecución de los experimentos (PoC-1, PoC-5 y los que apliquen).

| Experimento | Evidencias / Enlace |
|-------------|---------------------|
| PoC-1 Búsquedas (CQRS / consistencia eventual) | [Experimento búsquedas](Experimento-busquedas) — *(evidencias de corrida, métricas)* |
| PoC-5 Derecho al olvido (GDPR/LGPD) | [Informe ejecución PoC-5](Informe-ejecución-PoC5-derecho-olvido) — *(TFO, auditoría, antes/después)* |

---

### 2.2 Análisis de resultados – hipótesis de diseño (10 puntos)

Análisis indicando si se **cumplieron o no** las hipótesis de diseño de cada experimento.

| Experimento | Hipótesis | ¿Cumplida? | Análisis breve |
|-------------|-----------|------------|----------------|
| PoC-1 | *(ej. búsqueda ≤800 ms, consistencia eventual acotada)* | *(Sí / No)* | *(Referencia al documento de resultados)* |
| PoC-5 | TFO &lt; 3 min; ausencia de PII en todos los sistemas; auditoría completa | *(Sí / No)* | *(Ver [informe PoC-5](Informe-ejecución-PoC5-derecho-olvido))* |

---

## 3. Documento de arquitectura ajustado (20 puntos)

Modelos de arquitectura y diseño **ajustados conforme a los resultados de experimentación**.

| Elemento | Contenido / Enlace |
|----------|--------------------|
| Vista funcional | [Vista funcional](Vista-Funcional-TravelHub) *(actualizada si aplica)* |
| Vista de información | [Vista de información](vista-información) *(actualizada si aplica)* |
| Vista de despliegue | [Vista de despliegue](vista-despliegue) *(actualizada si aplica)* |
| Patrones / integraciones / experimentos | [Hoja de trabajo](Hoja-de-trabajo), [Core](Core‐diagrama), [integraciones](integraciones), [PoC-5](Experimento-busquedas), [PoC-5](Experimento-derecho-olvido) |

*(Indicar en esta sección o en los documentos enlazados qué ajustes se realizaron a los modelos o al diseño a partir de los resultados de la experimentación.)*

---

## 4. Versión inicial del plan de trabajo Proyecto Final 2 (40 puntos)

### 4.1 Plan de trabajo sprints 1, 2 y 3 (10 puntos)

Versión inicial del **plan de trabajo** para los sprints 1, 2 y 3 de Proyecto Final 2.

*(Enlace al documento EDT o plan: Google Docs, Notion, etc.)*

---

### 4.2 Historias de usuario refinadas – Sprint 1 (10 puntos)

Versión inicial del **detalle de historias de usuario** (funcional y arquitectura) refinadas para el **Sprint 1** del Proyecto II.



| Tipo | Enlace |
|------|--------|
| HUs Sprint 1 | [Historias de usuario priorizadas](https://github.com/users/sebastian-blip/projects/13/views/7)| 
| Historias funcionales (Web) | [Historias de usuario Web](Historias-de-usuario-Web) *(o documento refinado Sprint 1)* |
| Historias funcionales (Mobile) | [Historias de usuario Mobile](Historias-de-usuario-mobile) *(o documento refinado Sprint 1)* |
| Historias de arquitectura | [Backlog de Arquitectura](Backlog-de-Arquitectura) *(o detalle Sprint 1)* |

---

### 4.3 Plan de trabajo y tablero semanal (10 puntos)

Se evidencia **actualización del plan de trabajo y tablero** en la plataforma seleccionada por el equipo (Azure DevOps, Jira, GitHub Projects, u otra).

- **Plan de trabajo (EDT u otro):** [EDT Actualizado - Semana 7](https://drive.google.com/file/d/1-ae82x6znorkeMlsSvOIwsytA9FHqrQr/view?usp=sharing).
- **Tablero de actividades:** [Tablero actualizado Semana 7](https://github.com/users/sebastian-blip/projects/10)

---

### 4.4 Video con evidencias (10 puntos)

**Video con evidencias** de la entrega Semana 7.

*(Enlace Voicethread, YouTube u otro)*

---

## Checklist de entrega

- [ ] Versión web del prototipo con navegación (10 pts)
- [ ] Versión móvil del prototipo con navegación (10 pts)
- [ ] Evidencias de la experimentación (10 pts)
- [ ] Análisis de resultados – cumplimiento de hipótesis de diseño (10 pts)
- [ ] Documento de arquitectura ajustado según experimentación (20 pts)
- [ ] Plan de trabajo sprints 1, 2 y 3 – Proyecto Final 2 (10 pts)
- [ ] Historias de usuario (funcional y arquitectura) refinadas Sprint 1 (10 pts)
- [ ] Plan de trabajo y tablero semanal (10 pts)
- [ ] Video con evidencias (10 pts)

---

[← Semana 6](Semana-6) | [Home](Home)
