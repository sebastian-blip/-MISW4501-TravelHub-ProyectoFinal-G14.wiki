## Diagrama de Arquitectura


[Diagrama completo](https://drive.google.com/file/d/1_M-HFRHQdSLFVsxvCLuBl6d82EyZiUm4/view?usp=sharing)


## Patrones seleccionados
---------------------
### 1. SAGA Pattern (Orchestration‑based)

**Decisión**
- Gestionar flujos compuestos y de larga duración mediante orquestación centralizada en servicios orquestadores cuando hay pasos coordinados y compensaciones (ej. pipelines de media, publish+notify, flujo de jobs compuestos).

**Justificación técnica**
    - Problema: operaciones compuestas tocan Storage, Processing, Notification y Audit; un fallo en un paso debe revertir o compensar efectos          previos.
    - Solución: un orquestador (ej. `MediaOrchestrator` o `JobOrchestrator`) coordina los pasos y publica comandos/ eventos; implementa          compensaciones cuando u - Flujo ejemplo (Media Publish): Upload → Enqueue Processing → Process → Persist Metadata → Emit `MediaPublished` → Notify

**Alternativas descartadas**
  - Two‑Phase Commit (2PC): rechazado por bloqueo distribuido, baja disponibilidad y penalización de latencia.

**Beneficio clave**
   - Consistencia eventual con compensaciones controladas; evita bloqueos distribuidos y facilita el manejo explícito de fallos.

### 2. CQRS (Command / Query Responsibility Segregation)

**Decisión**
- Separar modelos de escritura y lectura para componentes analíticos y de consulta intensiva (Analytics/BI, vistas de lectura optimizadas).

**Justificación** **técnica**
   - Write model: los servicios mantienen escrituras transaccionales cuando hay estado crítico (AuditStore, JobStore).
   - Read model: proyecciones y vistas optimizadas (OLAP, índices, caches) para consultas complejas y dashboards.
   - Sincronización: eventos del write model actualizan las proyecciones en segundo plano.

**Ejemplo de mapeo**
   - Write: Audit Service → Audit Store (transaccional)
   - Read: Analytics → OLAP / proyecciones para reportes

**Beneficio medible**
   - Lecturas y dashboards con latencias predecibles y escalables; separación de cargas de lectura y escritura.

3. Event‑Driven Architecture

**Decisión**
   - Usar un Message Broker como backbone para la mayoría de las integraciones entre core y servicios de apoyo; eventos como fuente de integración asíncrona.

**Justificación técnica**
   - Desacoplamiento temporal: core prosigue aunque servicios de apoyo estén degradados.
   - Escalabilidad horizontal: múltiples consumidores procesan eventos en paralelo.
   - Auditabilidad y reconstructibilidad: event log permite rehacer proyecciones o investigar incidentes.
   - Resiliencia operacional: retries, backoff y Dead Letter Queues (DLQ) para mensajes fallidos.

**Eventos principales (ejemplos)**
    - reservation.created
    - payment.processed
    - inventory.updated
    - NotificationRequested

**Alternativa descartada**
   - Integración síncrona punto a punto para todo: rechazada por acoplamiento y baja tolerancia a fallos.


### 4. State Pattern (Behavioral) para procesos con ciclo de vida complejo

**Decisión**
   - Modelar ciclos de vida complejos (por ejemplo, procesos de checkin con múltiples pasos o pipelines multi‑paso en media) como máquinas de estados explícitas.

**Justificación técnica**
   - Problema: procesos con múltiples estados y reglas de transición tienden a dispersar la lógica (ej. CHECKIN flow, media processing pipelines con retries y compensaciones).
   - Solución: encapsular comportamiento y transiciones válidas en objetos/estados; triggers y eventos provocan transiciones claras y auditables.

**Beneficio**
   - Validación de transiciones, trazabilidad y código más mantenible para procesos de larga duración.


**Estructura de código sugerida**
---------------------------------------
```
support-services/
├── notification-service/
│   ├── app/
│   │   ├── domain/
│   │   ├── application/
│   │   ├── ports/
│   │   └── adapters/
│   └── tests/
├── audit-service/
├── currency-service/
├── analytics-service/
├── tour-service/
├── storage-service/
├── checkin-service/
└── shared/
    ├── messaging-contracts/
    └── observability/
```

# Conclusión — (Microservicios de Apoyo)

La arquitectura propuesta para la capa de apoyo combina patrones probados para cumplir los requisitos funcionales y no funcionales de TravelHub. Cada patrón se seleccionó por ventajas técnicas concretas y con objetivos medibles para el negocio y la operación.

- Performance — CQRS (Analytics / Read Models): separar modelos de escritura y lectura para proyecciones y consultas analíticas; objetivo operativo: consultas analíticas y dashboards < 800 ms mediante proyecciones optimizadas y caches.
- Resiliencia — Event‑Driven Architecture (Message Broker): desacopla core y servicios de apoyo, permite reintentos, DLQ y escalado independiente; reduce riesgo de cascadas por fallos en servicios morados.
- Consistencia — SAGA (Orchestration): coordina pipelines multi‑paso (p. ej. Storage/Media) y define compensaciones cuando un paso falla, ofreciendo consistencia eventual sin bloqueos distribuidos.
- Mantenibilidad — Hexagonal (Ports & Adapters) + API Gateway: aisla lógica de dominio, facilita tests y sustitución de proveedores
- Gestión de flujo — State Pattern para procesos con ciclo de vida complejo (Checkin, pipelines de media): máquinas de estado explícitas validan transiciones, simplifican retries y mejoran trazabilidad.

Beneficio global
----------------
La combinación de estos patrones dota a la capa de apoyo: escalabilidad independiente por servicio, tolerancia a fallos, capacidad de recuperación ante errores, y claridad para realizar pruebas y cambios. Las decisiones priorizan la resiliencia operacional y la separación de responsabilidades, manteniendo la flexibilidad para sustituir adaptadores infra sin tocar la lógica de negocio.


