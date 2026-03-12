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

# 7. Resultados 

Nota:
El código fuente utilizado para la ejecución de este experimento se encuentra disponible en el repositorio, en la carpeta poc1.

A continuación, se presentan los resultados obtenidos tras la ejecución del experimento de consistencia eventual en el sistema de reservas de hoteles. 

## 7.1 Tabla de Métricas

<img width="931" height="186" alt="image" src="https://github.com/user-attachments/assets/c639761a-e0aa-4156-87f8-f6cacfd74763" />


| Métrica                | Valor          |
|------------------------|---------------|
| Total de reservas      | **144**       |
| Total de lecturas      | **234**       |
| Lecturas inconsistentes| **15**        |
| Tasa de inconsistencia | **0.064**     |

> **Cálculo tasa de inconsistencia:**  
> tasa_inconsistencia = lecturas_inconsistentes / total_lecturas  
> tasa_inconsistencia = 15 / 234 ≈ **0.064** (6.4%)

## 7.2 Metricas de locust 

<img width="1479" height="265" alt="image" src="https://github.com/user-attachments/assets/5c9b8269-178d-4dd5-a610-2a47d2706bfd" />


A continuación se presenta el análisis de desempeño del sistema obtenido durante la ejecución del experimento, basado en los resultados reportados por **Locust**:


- **GET /hotels/search:**  
  - Tiempo promedio: **22,853 ms (~22.8 s)**
  - Mediana: 22,000 ms
  - Tiempo mínimo: 1,561 ms
  - Tiempo máximo: 86,786 ms (~86.8 s)
  - Solicitudes: 412
  - Fallos: 0

- **POST /reservations:**  
  - Tiempo promedio: **14,945 ms (~14.9 s)**
  - Mediana: 5,600 ms
  - Tiempo mínimo: 42 ms
  - Tiempo máximo: 55,418 ms (~55.4 s)
  - Total de solicitudes: 157
  - Fallos: 13 (8.28%)

### Meta de respuesta

El objetivo del proyecto establece un tiempo máximo de **800 ms por búsqueda**.

### Resultado

La latencia observada es **considerablemente superior** a lo esperado. Sin embargo, es importante aclarar que **este experimento no tenía como objetivo principal validar la métrica de rendimiento**, sino analizar el comportamiento del sistema frente a **posibles inconsistencias de datos** derivadas del uso de **CQRS** y **consistencia eventual**.

Por esta razón, los tiempos obtenidos no son representativos de un entorno optimizado. La latencia elevada puede explicarse principalmente por dos factores:

1. **Ausencia de paginación en el endpoint de búsqueda**  
   En el entorno de pruebas no se implementó paginación. Esto provoca que, a medida que aumenta el número de hoteles registrados, el endpoint de búsqueda deba procesar y retornar un mayor volumen de datos, incrementando el tiempo de respuesta.

2. **Infraestructura limitada para las pruebas**  
   Las pruebas se ejecutaron en una **instancia de tamaño reducido**, utilizada únicamente para facilitar la ejecución del experimento. Este tipo de infraestructura no está dimensionada para evaluar correctamente métricas de rendimiento.

En consecuencia, **la latencia observada no debe interpretarse como un indicador del rendimiento final del sistema**, ya que en un entorno productivo se contemplan optimizaciones como paginación, ajuste de recursos de infraestructura y optimización de consultas.


### 7.2.2 Latencia de propagación de reserva

Durante el experimento se detectaron **ventanas de inconsistencia** en las que una reserva reciente no se reflejó en el modelo de lectura (Read Model) por 3–4 segundos. Esto indica la latencia de propagación interna en la arquitectura CQRS.

**Ejemplo de logs:**
```
[2026-03-09 01:12:06] Reserva creada para habitación 302
[2026-03-09 01:12:07] Lectura detecta habitación 302 como disponible (lectura inconsistente)
[2026-03-09 01:12:11] Lectura ya no muestra habitación 302 (consistencia alcanzada)
```
**Retraso de consistencia observado:** 4 s

> **Análisis:** Esta latencia de propagación es la variable relevante para el riesgo de inconsistencia eventual. El sistema converge hacia la consistencia en un plazo razonable. Sin embargo, la latencia global de respuesta debe optimizarse para cumplir las metas del proyecto.
```

### Captura de dashboard Grafana 

<img width="753" height="927" alt="image" src="https://github.com/user-attachments/assets/8713cd23-c282-489f-ae04-fe7e01e007ab" />


---
## 7.3 Fallos en reservas

La tasa de fallo en el endpoint `/reservations` fue de **8.3%**. Para investigar la causa:
- Se analizaron registros de aplicación y de infraestructura.
- Los errores corresponden a dos escenarios principales:
  1. **Concurrencia alta:** Varios usuarios intentaron reservar la misma habitación casi simultáneamente, generando validaciones de integridad y rechazo de doble reserva.
  2. **Saturación del procesamiento:** Se observaron picos de latencia y timeout en el backend durante ventanas de carga máxima.
- No se encontraron evidencias de inconsistencia grave (doble reserva efectuada) gracias a validaciones finales en el modelo de escritura.

## 7.4 Manejo de inconsistencia y validación

Durante las ventanas de inconsistencia (~6.4% de lecturas), los usuarios pueden ver habitaciones como disponibles cuando ya se han reservado recientemente. Si un usuario intenta reservar en ese intervalo, el sistema realiza una validación al confirmar la reserva:
- Si la habitación ya está tomada, **la reserva es rechazada y el usuario recibe un mensaje de error** (“habitación no disponible”).
- **No se permite la doble reserva,** y la integridad de datos se preserva.

> **Justificación de tolerancia:**  
> La tasa de inconsistencia (~6.4%) se considera aceptable sólo si el negocio define explícitamente los rangos tolerables. Actualmente no se cuenta con un requisito documentado respecto a límites de inconsistencia, por lo que se recomienda resolver esto con los responsables funcionales del proyecto.


## 7.5 Instancias corriendo en aws

<img width="1594" height="42" alt="image" src="https://github.com/user-attachments/assets/3169064f-13b3-4565-ac18-e8fd0e9bb8a8" />
Se observa la ip de la instancia en ec2 donde se  desplegaron los servicios

**Contenedores Corriendo los servicios:**

<img width="1845" height="699" alt="image" src="https://github.com/user-attachments/assets/03ca02aa-baef-41d5-b10c-5b495633c828" />

**Locust**

<img width="1845" height="665" alt="image" src="https://github.com/user-attachments/assets/1eb07da3-de2b-42e8-9c2c-5a5dcc4df6e0" />



---

## 8. Conclusiones

### 8.1 Cumplimiento de hipótesis

**H1 (aceptación):**  
La latencia de propagación del evento de reserva (Writer a Read Model) fue de 3–4 segundos, suficiente para que la mayoría de los usuarios no experimenten inconsistencias graves. El sistema convergió rápidamente a consistencia tras reservas recientes.

**H0 (rechazo):**  
No se produjeron experiencias inaceptables por datos desactualizados; los mecanismos de validación en el modelo de escritura previenen dobles reservas y brindan al usuario feedback en caso de error.

### 8.2 Brechas identificadas

- **Latencia global de respuesta muy elevada** (22 s) comparada con la meta de proyecto (800 ms). Debe ser priorizada para mejora en ambiente de producción.

---

[← Volver a Semana 4](Semana-4) | [Diseño del experimento de arquitectura](Semana-4#13-diseño-del-experimento-de-arquitectura-28-puntos)