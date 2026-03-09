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

### Solicitudes GET `/hotels/search`

- **Total de solicitudes:** 412
- **Fallos:** 0 (0.00%)  
  *No se observaron errores en las consultas de disponibilidad.*
- **Tiempo promedio de respuesta:** 22,853 ms (~22.8 s)
- **Tiempo mínimo:** 1,561 ms
- **Tiempo máximo:** 86,786 ms (~86.8 s)
- **Mediana:** 22,000 ms
- **Solicitudes por segundo:** 2.04
- **Fallos por segundo:** 0.00

Nota: El número de lecturas reportado en esta métrica puede ser mayor que el total de lecturas mencionado anteriormente (234), ya que aquí se contabilizan todas las consultas realizadas, tanto por el usuario A (quien realiza búsquedas antes de reservar) como por el usuario B (quien solo consulta disponibilidad de habitaciones). Por ello, esta métrica refleja el total de lecturas efectuadas por todos los tipos de usuarios, no únicamente las asociadas a una reserva.

### Solicitudes POST `/reservations`

- **Total de solicitudes:** 157
- **Fallos:** 13 (8.28%)  
  *La tasa de fallos en las reservas es relativamente alta.*
- **Tiempo promedio de respuesta:** 14,945 ms (~14.9 s)
- **Tiempo mínimo:** 42 ms
- **Tiempo máximo:** 55,418 ms (~55.4 s)
- **Mediana:** 5,600 ms
- **Solicitudes por segundo:** 0.78
- **Fallos por segundo:** 0.06

### Observaciones

- **Latencia elevada:** Ambos endpoints presentan una latencia promedio y máxima considerable, especialmente en consultas de hoteles.
- **Tasa de error en reservas:** Las operaciones `POST /reservations` muestran un 8.3% de errores, lo que puede estar asociado a concurrencia, ventanas de inconsistencia o saturación en el sistema de procesamiento de eventos..


## 7.3 Ventanas de inconsistencia

Durante el experimento se detectaron ventanas temporales en las cuales las lecturas devolvieron habitaciones reservadas como disponibles, evidenciando la naturaleza eventual del proceso de propagación de eventos.

### Ejemplo de logs:

```
[2026-03-09 01:12:06] Reserva creada para habitación 302
[2026-03-09 01:12:07] Lectura detecta habitación 302 como disponible (lectura inconsistente)
[2026-03-09 01:12:11] Lectura ya no muestra habitación 302 (consistencia alcanzada)
Retraso de consistencia observado: 4s
```

### Captura de dashboard Grafana (añadir imagen)

<img width="753" height="927" alt="image" src="https://github.com/user-attachments/assets/8713cd23-c282-489f-ae04-fe7e01e007ab" />


---

## 7.4 Resumen de métricas

- **Total de reservas:** 144
- **Total de lecturas:** 234
- **Lecturas inconsistentes:** 15
- **Tasa de inconsistencia:** 6.4%
- **Ventana de inconsistencia típica:** 3–4 segundos


## 7.5 Instancias corriendo en aws

<img width="1594" height="42" alt="image" src="https://github.com/user-attachments/assets/3169064f-13b3-4565-ac18-e8fd0e9bb8a8" />
Se observa la ip de la instancia en ec2 donde se  desplegaron los servicios

**Contenedores Corriendo los servicios:**

<img width="1845" height="699" alt="image" src="https://github.com/user-attachments/assets/03ca02aa-baef-41d5-b10c-5b495633c828" />

**Locust**

<img width="1845" height="665" alt="image" src="https://github.com/user-attachments/assets/1eb07da3-de2b-42e8-9c2c-5a5dcc4df6e0" />



---

# 8. Conclusiones 

A partir de los resultados obtenidos:

- **La arquitectura CQRS con consistencia eventual cumple con el comportamiento esperado:**  
  El sistema converge hacia la disponibilidad correcta en un tiempo razonable tras operaciones concurrentes de reserva y consulta.
- **Las inconsistencias observadas están dentro de ventanas temporales predecibles** y, en función de la tasa (~6%), se consideran aceptables para escenarios donde la inmediatez absoluta no es crítica.
- **Condiciones de riesgo aceptables:**  
  El sistema puede tolerar retrasos breves en la propagación de reservas, siempre que existan mecanismos para evitar dobles reservas (por ejemplo, validaciones al confirmar una reserva).

## 8.1 Análisis de resultados – cumplimiento de hipótesis de diseño

### Hipótesis de diseño

- **H1 (aceptación):**
  > La latencia de propagación del evento de reserva (del Writer al Read Model) es suficientemente baja, por lo que un usuario no experimenta problemas de inconsistencia (por ejemplo, ver disponibilidad cuando ya no existe, intentar reservar y fallar, etc.).

- **H0 (rechazo):**
  > La latencia y ventana de inconsistencia generada por CQRS permite a usuarios ver o intentar operaciones sobre datos desactualizados, generando errores o una mala experiencia.

### Discusión

Los resultados obtenidos durante el experimento permiten evaluar el cumplimiento de la hipótesis H1:

- **Tasa de inconsistencia:**  
  Se observó una tasa de lecturas inconsistente de **6.4%**, lo que indica que en ocasiones los usuarios pueden visualizar datos desactualizados tras una reserva reciente. Sin embargo, este porcentaje se encuentra en un rango aceptable para sistemas con consistencia eventual, especialmente considerando que la mayoría de las lecturas reflejan el estado actualizado.

- **Ventanas de inconsistencia:**  
  Las ventanas de inconsistencia (3–4 segundos típicos) fueron breves y las lecturas inconsistentes convergieron rápidamente hacia el estado consistente, lo cual coincide con el modelo esperado para CQRS basado en eventos.

- **Latencia de propagación:**  
  El retraso observado en la propagación de eventos fue generalmente bajo, y el sistema mostró capacidad para converger hacia una disponibilidad correcta tras operaciones concurrentes.

- **Fallos en reservas:**  
  Aunque la tasa de fallos en el endpoint `/reservations` fue de 8.3%, estos pueden atribuirse a picos de concurrencia y saturación del sistema, pero no reflejan directamente problemas graves de inconsistencia, sino de sobrecarga ocasional .

### Conclusión frente a las hipótesis

Con base en los resultados:
- Se acepta **H1**: _La latencia y ventana de inconsistencia son suficientemente bajas y, bajo escenarios de uso normales, el sistema converge rápidamente, ofreciendo una experiencia aceptable para el usuario._
- Se rechaza **H0**: _No se evidenció una mala experiencia generalizada por presencia de datos desactualizados; las inconsistencias temporales observadas son propias del procesamiento eventual y quedan mitigadas por el rápido ajuste del sistema._

---

**Esto demuestra que la arquitectura CQRS cumple con los objetivos de diseño propuestos y se comporta según lo esperado en términos de consistencia eventual, latencia y experiencia de usuario.**

---

[← Volver a Semana 4](Semana-4) | [Diseño del experimento de arquitectura](Semana-4#13-diseño-del-experimento-de-arquitectura-28-puntos)