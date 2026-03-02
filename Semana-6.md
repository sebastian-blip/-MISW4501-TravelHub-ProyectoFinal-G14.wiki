# Entregable Semana 6 - Proyecto TravelHub

## Informe de ejecución y cierre del experimento PoC-5 (Derecho al olvido)

En esta semana se documenta la **ejecución y cierre** del experimento PoC-5 (cumplimiento GDPR/LGPD – derecho al olvido en red distribuida): cómo correr el experimento, recolectar evidencias, medir el TFO y completar el informe con resultados y conclusiones.

---

## Contenido

| Documento | Descripción |
|-----------|-------------|
| **[Informe: Ejecución y cierre PoC-5 (Derecho al olvido)](Informe-ejecución-PoC5-derecho-olvido)** | Guía para ejecutar el experimento desde cero, casos Happy/Unhappy, métrica TFO, evidencias antes/después, registro de auditoría, resultados y conclusiones. Incluye checklist de cierre y referencia rápida de comandos. |

---

## Prototipos

- [Mobile](https://www.figma.com/proto/dW0hI7SB01HX9bbKPcLV8k/Prototipo-1.0?page-id=0%3A1&node-id=2-2&viewport=140%2C290%2C0.54&t=9awTHbwBXCULI2fu-1&scaling=min-zoom&content-scaling=fixed&starting-point-node-id=2%3A2&show-proto-sidebar=1)


- [Web](https://www.figma.com/proto/nm4lDG0Wmy5KjBFvWGKGY2/TravelHub-MVP-Web?node-id=1-3&p=f&t=CtzpwpMRHMj6aYCk-1&scaling=min-zoom&content-scaling=fixed&page-id=0%3A1&starting-point-node-id=1%3A3)

---
# Avance PoC-1 CQRS y Consistencia Eventual

## Objetivo del avance

Dejar implementada la base técnica del experimento para poder medir la ventana de inconsistencia entre escritura y lectura bajo el enfoque CQRS.

---

##  Avances realizados

### Servicio modular unificado

Se implementó un único servicio modular en `Python + FastAPI` que expone tanto la lógica de escritura (Writer) como la de lectura (Read Model), manteniendo la separación conceptual de CQRS.

Se decidió unificarlo en un solo servicio para:

- Simplificar el entorno del experimento.
- Facilitar pruebas.
- Permitir control del delay de propagación.
- Preparar la instrumentación de métricas.

---

## Endpoints implementados

### Crear reserva (Comando)
POST /reservations

- Simula la persistencia de la reserva.
- Genera el evento de reserva exitosa.
- Permite capturar timestamp de escritura.

### Obtener reservas (Consulta)
GET /reservations

- Consulta el modelo de lectura.
- Permite validar si el cambio ya fue propagado.
- Se usará para medir la ventana de inconsistencia.

---

## Estado actual

- Implementación base del servicio: 
- Separación conceptual CQRS: ✅
- Dockerfile listo para despliegue: ✅
- Bus de eventos real: Pendiente
- Scripts de pruebas concurrentes: Pendiente
- Instrumentación y monitoreo: Pendiente

---

## Próximo paso

- Integrar bus de eventos (Kafka o RabbitMQ).
- Crear scripts de pruebas bajo carga.
- Medir latencia de propagación y tasa de inconsistencia.


## Resumen del experimento PoC-5

- **Objetivo:** Validar que la arquitectura cumple el derecho al olvido (anonimización) en toda la red distribuida (User Service, Reader, Reservations, Analytics) y que el **TFO** (tiempo hasta olvido completo) es medible y acotado (**meta TFO < 3 min**).
- **Implementación:** Anonimización (no eliminación de filas) para preservar integridad referencial en reservas; propagación por eventos (RabbitMQ); auditoría con T0 y completado por cada consumidor.
- **Casos:** Happy path (flujo normal) y Unhappy paths (evento perdido / consumidor caído; Analytics lento). Ver diseño en [Experimento-derecho-olvido](Experimento-derecho-olvido).

---

[← Semana 5](Semana-5) | [Diseño PoC-5](Experimento-derecho-olvido) | [Home](Home)
