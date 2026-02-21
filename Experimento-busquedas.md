# PoC-1 de Arquitectura: CQRS y Consistencia Eventual en Búsquedas de Hospedaje

## 1. Objetivo del experimento

Validar el impacto para el usuario de la consistencia eventual al separar los modelos de escritura (writer) y lectura (reader) mediante CQRS en la búsqueda de hospedaje. Se busca cuantificar la ventana de inconsistencia (delay de propagación) y determinar si se generan errores o experiencias negativas para el usuario final bajo carga representativa.

---

## 2. Hipótesis

**H1 (aceptación):**  
La latencia de propagación del evento de reserva (del Writer al Read Model) es suficientemente baja , por lo que un usuario no experimenta problemas de inconsistencia (por ejemplo: ver disponibilidad cuando ya no existe, intentar reservar y fallar, etc.).

**H0 (rechazo):**  
La latencia y ventana de inconsistencia generada por CQRS permite a usuarios ver o intentar operaciones sobre datos desactualizados, generando errores o una mala experiencia.

---

## 3. Diseño del experimento

### Componentes involucrados

| Componente       | Rol                                                                             | Tecnología           |
|------------------|---------------------------------------------------------------------------------|----------------------|
| Writer Service   | Procesa comandos de reserva/actualización (inserta o elimina disponibilidad)    | Python/FastAPI, DB   |
| Bus de eventos   | Propaga los cambios hacia el modelo de lectura                                  | Kafka, RabbitMQ      |
| Read Model       | Expone la API de búsqueda de hospedajes, responde únicamente a consultas de lectura | Postgresql |
| Search Service   | API para los usuarios finales/funcional de búsqueda                             | Python/FastAPI       |

### Escenario experimental

1. Usuario A realiza una reserva (&rarr; Writer Service, se dispara evento de "Reserva Exitosa").
2. Captura el timestamp de este evento.
3. Usuario B (inmediatamente, o a intervalos muy cortos) consulta disponibilidad desde el Search Service (que consume del Read Model).
4. Capturar:
   - ¿Todavía aparece la opción disponible para Usuario B?
   - ¿Cuánto tiempo tardó el modelo de lectura (Read Model) en actualizarse?
   - ¿Qué porcentaje de las pruebas presenta inconsistencia observable?
   - ¿Genera errores y cómo afecta la experiencia de usuario?
5. Ejecutar este flujo bajo cargas crecientes y en ráfaga (simulación concurrente).
6. Mide latencia de propagación del Writer al Read Model.

### Métricas a recolectar

- **Latencia de propagación:** Tiempo entre el evento de escritura y su reflejo en el modelo de lectura.
- **Tasa de inconsistencia observable:** % de veces que Usuario B ve datos desactualizados inmediatamente después de la operación.
- **Ventana temporal de inconsistencia:** Tiempo promedio y máximo de “ventana” inconsistente.
- **Errores usuario:** Cuántas veces un usuario intenta reservar algo mostrado (pero en realidad ya no está disponible).

---

## 4. Tácticas y patrones

| Táctica/Patrón    | Objetivo              | Riesgo Validado                    |
|-------------------|----------------------|-------------------------------------|
| CQRS              | Escalabilidad/Desacople | ¿Hasta qué punto impacta la consistencia eventual la experiencia? |
| Eventual Consistency | Escalabilidad        | “Lag” ¿es manejable o produce problemas reales en producción?     |

---

## 5. Herramientas y Tecnologías

- **Orquestador de pruebas/concurrencia:** Python Locust, k6, custom scripts.
- **Instrumentación:** logs/timestamp en servicios, correlación con IDs.
- **Monitoreo:** Dashboards de latencia (Prometheus, Grafana).
- **Persistencia y bus:** PostgreSQL (modelo de lectura) + RabbitMQ/Kafka (bus de eventos).


---

## 6. Distribución de tareas

| Integrante                 | Tareas                                    | Esfuerzo estimado |
|----------------------------|-------------------------------------------|-------------------|
| Sebastián B. Zapata        | Orquestar entorno, instrumentar Writer/Read Model, scripts de monitoreo | 6 h               |
| Mayra Alejandra Pinzón     | Implementar Search Service, medición de métricas de consistencia         | 8 h               |
| Miguel Angel Moreno        | Diseñar y ejecutar pruebas concurrentes                              | 6 h               |
| Héctor López               | Validación de datos, análisis de logs                                 | 4 h               |
| Juan Jose Peña Delgado     | Documentar resultados y elaborar conclusiones                        | 4 h               |

---

## 7. Resultados (pendiente de ejecución)

(Espacio para llenar tras la ejecución: incluir tablas, ventanas de inconsistencia, métricas y evidencias —capturas/logs— de las pruebas.)

---

## 8. Conclusiones (pendiente)

(Espacio para determinar si la arquitectura CQRS cumple, condiciones de riesgo aceptable o mitigaciones requeridas.)
---

[← Volver a Semana 4](Semana-4) | [Diseño del experimento de arquitectura](Semana-4#13-diseño-del-experimento-de-arquitectura-28-puntos)
