# Justificación Técnica - Patrones de Arquitectura

## Diagrama de Arquitectura

<img width="800" height="600" alt="core" src="https://github.com/user-attachments/assets/10b019f0-bea1-4ef8-92c7-0c926e2b6bd4" />
[diagrama completo](https://drive.google.com/file/d/1wRTPy4z3iuG9tzW7DHMmJKL3Li9ohRqt/view?usp=drive_link)

## Patrones Arquitectónicos Seleccionados

### 1. Microservices Architecture

**Decisión**: Descomponer el sistema monolítico en 6 microservicios core independientes.

**Justificación Técnica**:
- **Escalabilidad independiente**: Search Service puede escalar a 10 instancias mientras Payment Service mantiene 3
- **Despliegues independientes**: Actualizar Payment Service sin afectar Search o Inventory
- **Aislamiento de fallos**: Fallo en Notification Service no impacta el flujo crítico de reservas
- **Stack tecnológico heterogéneo**: Elasticsearch para búsquedas, PostgreSQL para transacciones

**Tradeoff aceptado**: Mayor complejidad operacional vs beneficios de escalabilidad y mantenibilidad

---

### 2. Database per Service Pattern

**Decisión**: Cada microservicio tiene su propia base de datos, sin acceso directo entre servicios.

**Justificación Técnica**:
- **Autonomía de datos**: Inventory Service puede cambiar su esquema sin coordinar con otros servicios
- **Optimización específica**: Search usa Elasticsearch (full-text search), Payment usa PostgreSQL con encriptación
- **Aislamiento de carga**: Queries pesadas en Search DB no afectan performance de Reservation DB
- **Cumplimiento normativo**: Payment DB con cifrado AES-256 aislada de otros servicios

**Implementación**: Sincronización vía eventos asíncronos (Message Broker)

---

### 3. SAGA Pattern (Orchestration-based)

**Decisión**: Gestionar transacciones distribuidas mediante orquestación con compensaciones.

**Justificación Técnica**:
- **Problema**: Crear reserva requiere coordinación de 3+ servicios (Reservation, Inventory, Payment)
- **Solución**: Reservation Service actúa como orquestador
- **Flujo normal**: Create Reservation → Hold Inventory → Process Payment → Confirm All
- **Flujo compensatorio**: Payment Fails → Release Inventory → Cancel Reservation

**Alternativa descartada**: Two-Phase Commit (2PC) - rechazada por bloqueos distribuidos y bajo rendimiento

**Beneficio clave**: Consistencia eventual sin bloqueos, mejor performance que transacciones distribuidas tradicionales

---

### 4. CQRS (Command Query Responsibility Segregation)

**Decisión**: Separar modelos de escritura (Commands) y lectura (Queries).

**Justificación Técnica**:

**Write Model**:
- Reservation Service → PostgreSQL (ACID transactions)
- Inventory Service → PostgreSQL (consistency critical)

**Read Model**:
- Search Service → Elasticsearch (optimizado para queries complejas)
- Cache Layer → Redis (consultas frecuentes)

**Sincronización**: Write Model publica eventos → Read Model se actualiza asíncronamente

**Beneficio medible**: Búsquedas <800ms (vs 3-5s actuales) usando índices especializados

---

### 5. Event-Driven Architecture

**Decisión**: Comunicación asíncrona vía Message Broker (RabbitMQ/Kafka) para operaciones no críticas.

**Justificación Técnica**:
- **Desacoplamiento temporal**: Notification Service puede estar caído sin bloquear reservas
- **Escalabilidad**: Procesar eventos en paralelo (múltiples consumers)
- **Auditabilidad**: Event log completo para compliance (PCI-DSS requirement)
- **Resiliencia**: Retry automático con Dead Letter Queue

**Eventos principales**:
- `ReservationCreated`, `PaymentProcessed`, `InventoryUpdated`, `BookingConfirmed`

---

### 6. Event Sourcing

**Decisión**: Almacenar todos los eventos que modifican el estado de una reserva.

**Justificación Técnica**:
- **Compliance PCI-DSS**: Requiere audit trail completo de transacciones financieras
- **Debugging**: Reconstruir estado exacto en cualquier momento
- **Análisis de negocio**: ¿Cuántas reservas se cancelan después de payment failure?
- **Rollback quirúrgico**: Revertir estados específicos sin afectar otros datos

**Implementación**: Tabla `reservation_events` con event sourcing + snapshot cada 100 eventos

---

### 7. API Gateway Pattern

**Decisión**: Punto de entrada único para todos los clientes (Web, Mobile, Hotel Portal, Agency Portal).

**Justificación Técnica**:
- **Routing centralizado**: `/api/search` → Search Service, `/api/reservations` → Reservation Service
- **Cross-cutting concerns**: Authentication, Rate Limiting, Logging en un solo punto
- **Protocol translation**: REST (clientes) → gRPC (interno entre servicios)
- **Response aggregation**: Combinar datos de Hotel + Inventory + Reviews en un solo response

**Tecnología**: Kong/AWS API Gateway con circuit breaker integrado

---

### 8. Circuit Breaker Pattern

**Decisión**: Protección contra fallos en cascada en integraciones externas.

**Justificación Técnica**:
- **Problema**: 15+ PMS externos pueden fallar, no podemos esperar 30s timeout por cada uno
- **Solución**: Después de 5 fallos consecutivos, circuit se abre → fail fast (respuesta inmediata)
- **Estados**: CLOSED (normal) → OPEN (cortado) → HALF_OPEN (prueba) → CLOSED

**Beneficio medible**: Reducir timeout de 30s a respuesta instantánea cuando servicio externo está caído

**Implementación**: Resilience4j library con configuración por servicio

---

### 9. Retry Pattern with Exponential Backoff

**Decisión**: Reintentar operaciones fallidas con esperas exponenciales.

**Justificación Técnica**:
- **Problema**: PMS webhooks pueden fallar por red transitoria
- **Solución**: Reintentar con delays: 1s → 2s → 4s → 8s → 16s
- **Max retries**: 5 intentos antes de mover a Dead Letter Queue
- **Idempotency**: Cada retry usa mismo idempotency key para evitar duplicados

**Casos de uso**: Sincronización PMS, notificaciones email/SMS, actualizaciones de cache

---

### 10. Bulkhead Pattern

**Decisión**: Aislar recursos críticos con connection pools separados.

**Justificación Técnica**:
- **Problema**: Si Payment Service satura DB connections, no debe afectar Search Service
- **Solución**: Connection pools aislados por servicio
  - Search Service: 20 conexiones DB
  - Reservation Service: 15 conexiones DB
  - Payment Service: 10 conexiones DB

**Beneficio**: Fallo en un servicio no consume todos los recursos compartidos

---

### 11. Idempotency Pattern

**Decisión**: Todas las operaciones críticas son idempotentes usando idempotency keys.

**Justificación Técnica**:
- **Problema crítico**: Usuario hace doble-click en "Pagar" → 2 cargos a tarjeta
- **Solución**: Request incluye `idempotency_key` único
- **Implementación**: 
  - Primera request: Procesa y guarda key en cache (24h TTL)
  - Requests duplicadas: Retornan resultado cacheado sin re-procesar

**Servicios con idempotency**: Payment, Reservation, Inventory updates

---

### 12. Cache-Aside Pattern

**Decisión**: Redis como cache layer para datos de alta lectura.

**Justificación Técnica**:
- **Datos cacheados**: 
  - Hotel details (TTL: 1 hora)
  - Search results (TTL: 5 minutos)
  - User sessions (TTL: 24 horas)
- **Flujo**: 
  1. Check cache → HIT: return
  2. MISS: Query DB → Store in cache → return
- **Invalidación**: Eventos de actualización invalidan cache específico

**Beneficio medible**: Reducir carga en PostgreSQL 60-70% con hit ratio >85%

---

### 13. Strangler Fig Pattern

**Decisión**: Migración gradual del sistema legacy, no "big bang".

**Justificación Técnica**:
- **Riesgo de big bang**: Migrar todo de golpe = alto riesgo de fallo total
- **Estrategia**: 
  - Fase 1: Nuevo Search + API Gateway (rutas búsqueda)
  - Fase 2: Nuevo Reservation Service
  - Fase 3: Nuevo Payment Service
  - Legacy: Mantenido en paralelo hasta migración completa
- **Routing**: API Gateway decide qué requests van a nuevo sistema vs legacy

**Beneficio**: Zero downtime migration, rollback granular por feature

---

### 14. Health Check Pattern

**Decisión**: Cada servicio expone endpoint `/health` con métricas detalladas.

**Justificación Técnica**:
- **Liveness probe**: ¿Servicio está vivo? (HTTP 200 en `/health/live`)
- **Readiness probe**: ¿Servicio está listo para tráfico? (DB connected, cache ready)
- **Detailed metrics**: 
  - DB connection pool usage
  - Cache hit ratio
  - Queue depth
  - Response time p95/p99

**Uso**: Kubernetes usa health checks para auto-restart y routing

---

### 15. Observability Pattern (Distributed Tracing)

**Decisión**: Implementar distributed tracing con correlation IDs.

**Justificación Técnica**:
- **Problema**: Request atraviesa 5 servicios, ¿dónde está el bottleneck?
- **Solución**: 
  - Cada request tiene `trace_id` único
  - Cada hop agrega `span_id`
  - Logs centralizados correlacionan por `trace_id`

**Stack**: OpenTelemetry + Jaeger/Zipkin

**Beneficio**: Debug de latencia end-to-end, identificar servicios lentos

---

## Matriz de Decisión: Patrones vs Requisitos

| Requisito No Funcional | Patrón Aplicado | Métrica Objetivo |
|------------------------|-----------------|------------------|
| Performance <800ms | CQRS + Cache-Aside | Search p95 <800ms |
| Disponibilidad 99.95% | Circuit Breaker + Health Checks | <21.6 min downtime/mes |
| Escalabilidad 800 TPM | Microservices + Bulkhead | Auto-scaling horizontal |
| Cumplimiento PCI-DSS | Event Sourcing + Tokenization | 100% audit trail |
| Zero-downtime deploys | Strangler Fig + Blue-Green | 0 min downtime |
| Consistencia transaccional | SAGA Pattern | Eventual consistency <5s |

---

## Decisiones Técnicas Rechazadas

### ❌ Two-Phase Commit (2PC)
**Razón**: Bloqueos distribuidos, bajo rendimiento, no escala horizontalmente

### ❌ Shared Database
**Razón**: Acoplamiento fuerte, no permite escalabilidad independiente

### ❌ Choreography-based SAGA
**Razón**: Difícil debuggear, complejidad crece exponencialmente con servicios

### ❌ Serverless Functions
**Razón**: Cold starts incompatibles con requisito <800ms, vendor lock-in

---

## Conclusión

La arquitectura propuesta combina **15 patrones arquitectónicos** probados en la industria para resolver los requisitos específicos de TravelHub:

- **Performance**: CQRS + Cache = <800ms
- **Escalabilidad**: Microservices + Database per Service = 800 TPM
- **Resiliencia**: Circuit Breaker + Retry + Bulkhead = 99.95% uptime
- **Consistencia**: SAGA + Event Sourcing = transacciones distribuidas confiables
- **Seguridad**: Idempotency + Tokenization = PCI-DSS compliance

Cada patrón fue seleccionado basado en **justificación técnica específica** con métricas medibles, no por moda tecnológica.