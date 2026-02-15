## Diagrama de Arquitectura




Contexto
--------
La capa morada agrupa microservicios de apoyo: notificaciones, auditoría/tracing, analytics/BI, almacenamiento de medios, batch/scheduler y cache. Estos servicios integran con el núcleo (core) del dominio mediante eventos y, en algunos casos, llamadas síncronas. Se requiere seleccionar patrones arquitectónicos que garanticen escalabilidad, resiliencia, consistencia eventual cuando corresponda y mantenibilidad.

Patrones seleccionados
---------------------
1. SAGA Pattern (Orchestration‑based)

   Decisión
   - Gestionar flujos compuestos y de larga duración mediante orquestación centralizada en servicios orquestadores cuando hay pasos coordinados y compensaciones (ej. pipelines de media, publish+notify, flujo de jobs compuestos).

   Justificación técnica
   - Problema: operaciones compuestas tocan Storage, Processing, Notification y Audit; un fallo en un paso debe revertir o compensar efectos previos.
   - Solución: un orquestador (ej. `MediaOrchestrator` o `JobOrchestrator`) coordina los pasos y publica comandos/ eventos; implementa compensaciones cuando un paso falla.
   - Flujo ejemplo (Media Publish): Upload → Enqueue Processing → Process → Persist Metadata → Emit `MediaPublished` → Notify
   - Flujo compensatorio: Process Fails → Orchestrator ejecuta ReleaseResources → Persist failure → Emit `MediaFailed` → Notify failure

   Alternativas descartadas
   - Two‑Phase Commit (2PC): rechazado por bloqueo distribuido, baja disponibilidad y penalización de latencia.

   Beneficio clave
   - Consistencia eventual con compensaciones controladas; evita bloqueos distribuidos y facilita el manejo explícito de fallos.

2. CQRS (Command / Query Responsibility Segregation)

   Decisión
   - Separar modelos de escritura y lectura para componentes analíticos y de consulta intensiva (Analytics/BI, vistas de lectura optimizadas).

   Justificación técnica
   - Write model: servicios morados mantienen escrituras transaccionales cuando hay estado crítico (AuditStore, JobStore).
   - Read model: proyecciones y vistas optimizadas (OLAP, índices, caches) para consultas complejas y dashboards.
   - Sincronización: eventos del write model actualizan las proyecciones en segundo plano.

   Ejemplo de mapeo
   - Write: Audit Service → Audit Store (transaccional)
   - Read: Analytics → OLAP / proyecciones para reportes

   Beneficio medible
   - Lecturas y dashboards con latencias predecibles y escalables; separación de cargas de lectura y escritura.

3. Event‑Driven Architecture

   Decisión
   - Usar un Message Broker como backbone para la mayoría de las integraciones entre core y servicios de apoyo; eventos como fuente de integración asíncrona.

   Justificación técnica
   - Desacoplamiento temporal: core prosigue aunque servicios de apoyo estén degradados.
   - Escalabilidad horizontal: múltiples consumidores procesan eventos en paralelo.
   - Auditabilidad y reconstructibilidad: event log permite rehacer proyecciones o investigar incidentes.
   - Resiliencia operacional: retries, backoff y Dead Letter Queues (DLQ) para mensajes fallidos.

   Eventos principales (ejemplos)
   - NotificationRequested
   - MediaUploaded
   - MediaProcessed
   - JobScheduled
   - JobCompleted
   - AuditRecorded
   - MetricCollected
   - CacheInvalidation

   Alternativa descartada
   - Integración síncrona punto a punto para todo: rechazada por acoplamiento y baja tolerancia a fallos.

4. API Gateway Pattern

   Decisión
   - Mantener un punto de entrada único para clientes (cuando los servicios de apoyo exponen APIs públicas) que centralice routing y cross‑cutting concerns (auth, rate limiting, logging).

   Justificación técnica
   - Centraliza políticas de seguridad y operacionales, simplifica clientes y permite response aggregation cuando se requiere.

   Nota
   - El ADR asume que la capa morada usa el gateway ya existente en la arquitectura general para exposición externa.

5. State Pattern (Behavioral) para Batch / Scheduler

   Decisión
   - Modelar ciclo de vida de jobs y tareas como una máquina de estados explícita.

   Justificación técnica
   - Problema: jobs con múltiples estados y reglas de transición (PENDING, RUNNING, RETRYING, FAILED, COMPLETED) tienden a tener lógica dispersa.
   - Solución: cada estado encapsula comportamiento y transiciones válidas; triggers y eventos provocan transiciones.

   Beneficio
   - Validación de transiciones, trazabilidad y menor complejidad en workers y orquestadores.

Tácticas transversales aplicadas
--------------------------------
- Retry & Idempotency: consumidores asíncronos deben ser idempotentes; definir claves de idempotencia y políticas de retry/backoff.
- Dead Letter Queue: mensajes que exceden reintentos quedan en DLQ para análisis y reconciliación manual/automática.
- Circuit Breaker y Bulkheads: proteger adaptadores que llaman a proveedores externos (notificación, procesamiento de imágenes, transformaciones).
- Batching / ETL: en Analytics para eficiencia de ingest y procesamiento de grandes volúmenes.
- Cache invalidation via events: coherencia eventual mediante eventos de invalidación y TTL.
- Observabilidad: tracing distribuido, métricas y logs centralizados; knobs para muestreo y alertas sobre DLQ y latencias.
Eventos y contratos (resumen)
----------------------------
- NotificationRequested { id, recipient, templateId, payload, traceId }
- MediaUploaded { id, ownerId, objectKey, metadata, traceId }
- MediaProcessed { id, status, artifacts, traceId }
- JobScheduled { jobId, type, payload, scheduledAt }
- AuditRecorded { source, action, actor, timestamp, details }
- MetricCollected { name, value, tags, timestamp }
- CacheInvalidation { key, reason, traceId }

Estructura de código sugerida (agnóstica)
---------------------------------------
support-services/
├── notification-service/
│   ├── app/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── ports/
│   │   └── adapters/
│   └── tests/
├── audit-service/
├── analytics-service/
├── storage-service/
├── batch-scheduler-service/
├── cache-service/
└── shared/
    ├── messaging-contracts/
    └── observability/
