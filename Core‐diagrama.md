

## Diagrama de Arquitectura


<img width="800" height="600" alt="componentescore drawio" src="https://github.com/user-attachments/assets/424ce26a-15c0-420d-9943-f5a27d9f7503" />

[Diagrama completo](https://drive.google.com/file/d/1Pl9_Zq7I12SrJYNpvIj0tlagUbPXAlWl/view?usp=sharing)

---



## Patrones Arquitectónicos Seleccionadosß

### 1. SAGA Pattern (Orchestration-based)

**Decisión**: Gestionar transacciones distribuidas mediante orquestación con compensaciones.

**Justificación Técnica**:
- **Problema**: Crear reserva requiere coordinación de 3+ servicios (Reservation, Inventory, Payment)
- **Solución**: Reservation Service actúa como orquestador
- **Flujo normal**: Create Reservation → Hold Inventory → Process Payment → Confirm All
- **Flujo compensatorio**: Payment Fails → Release Inventory → Cancel Reservation

**Alternativa descartada**: Two-Phase Commit (2PC) - rechazada por bloqueos distribuidos y bajo rendimiento

**Beneficio clave**: Consistencia eventual sin bloqueos, mejor performance que transacciones distribuidas tradicionales

---

### 2. CQRS (Command Query Responsibility Segregation)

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

### 3. Event-Driven Architecture

**Decisión**: Comunicación asíncrona vía Message Broker (RabbitMQ/Kafka) para operaciones no críticas.

**Justificación Técnica**:
- **Desacoplamiento temporal**: Notification Service puede estar caído sin bloquear reservas
- **Escalabilidad**: Procesar eventos en paralelo (múltiples consumers)
- **Auditabilidad**: Event log completo para compliance (PCI-DSS requirement)
- **Resiliencia**: Retry automático con Dead Letter Queue

**Eventos principales**:
- `ReservationCreated`, `PaymentProcessed`, `InventoryUpdated`, `BookingConfirmed`

---

### 4. API Gateway Pattern

**Decisión**: Punto de entrada único para todos los clientes (Web, Mobile, Hotel Portal, Agency Portal).

**Justificación Técnica**:
- **Routing centralizado**: `/api/search` → Search Service, `/api/reservations` → Reservation Service
- **Cross-cutting concerns**: Authentication, Rate Limiting, Logging en un solo punto
- **Response aggregation**: Combinar datos de Hotel + Inventory + Reviews en un solo response
- **Seguridad centralizada**: Un único punto para aplicar políticas de seguridad y validación

**Tecnología**: Kong/AWS API Gateway

---

### 5. State Pattern (Behavioral Design Pattern)

**Decisión**: Implementar máquina de estados para gestionar el ciclo de vida de las reservas.

**Justificación Técnica**:
- **Problema**: Una reserva puede estar en múltiples estados (SEARCHING, CART_CREATED, PAYMENT_PENDING, CONFIRMED, etc.) con transiciones complejas
- **Solución**: Cada estado es un objeto independiente que define comportamiento y transiciones válidas
- **Estados implementados**:
  - `SEARCHING` → Usuario buscando propiedades
  - `CART_CREATED` → Carrito temporal (hold 15 minutos)
  - `INVENTORY_CHECKED` → Disponibilidad verificada
  - `PAYMENT_PENDING` → Esperando procesamiento de pago
  - `PAYMENT_PROCESSING` → Pago en proceso
  - `CONFIRMED` → Reserva confirmada exitosamente
  - `CANCELLED` → Reserva cancelada
  - `MODIFIED` → Reserva modificada

**Beneficios**:
- **Validación de transiciones**: Previene cambios de estado inválidos (ej: de CANCELLED a CONFIRMED)
- **Código mantenible**: Agregar nuevo estado no afecta estados existentes
- **Trazabilidad**: Cada cambio de estado se registra para auditoría
- **Business rules centralizadas**: Lógica de negocio encapsulada en cada estado


## estructura Codigo.
```
travelhub-core/
│
├── requirements.txt
│
├── routes/
│   ├── __init__.py
│   ├── search_routes.py
│   ├── inventory_routes.py
│   ├── reservation_routes.py
│   ├── payment_routes.py
│   ├── user_routes.py
│   └── hotel_routes.py
│
├── search-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── search_indexer.py
│   │   │   ├── filter_engine.py
│   │   │   └── ranking_algorithm.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── elasticsearch_repo.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── search_schemas.py
│   └── tests/
│
├── inventory-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── inventory.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── pms_sync_manager.py
│   │   │   ├── availability_engine.py
│   │   │   └── pricing_engine.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── inventory_repository.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── inventory_schemas.py
│   └── tests/
│
├── reservation-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   ├── reservation.py
│   │   │   └── cart.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── cart_manager.py
│   │   │   ├── booking_engine.py
│   │   │   └── modification_handler.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── reservation_repository.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── reservation_schemas.py
│   └── tests/
│
├── payment-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── payment.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── gateway_adapter.py
│   │   │   ├── tokenization_service.py
│   │   │   └── fraud_detection.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── payment_repository.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── payment_schemas.py
│   └── tests/
│
├── user-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── user.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── auth_manager.py
│   │   │   └── profile_manager.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── user_repository.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── user_schemas.py
│   └── tests/
│
├── hotel-service/
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py
│   │   ├── config.py
│   │   ├── models/
│   │   │   ├── __init__.py
│   │   │   └── hotel.py
│   │   ├── services/
│   │   │   ├── __init__.py
│   │   │   ├── hotel_crud_manager.py
│   │   │   └── amenities_manager.py
│   │   ├── repositories/
│   │   │   ├── __init__.py
│   │   │   └── hotel_repository.py
│   │   └── schemas/
│   │       ├── __init__.py
│   │       └── hotel_schemas.py
│   └── tests/
│
└── state-machine-service/
    ├── app/
    │   ├── __init__.py
    │   ├── main.py
    │   ├── config.py
    │   ├── context.py
    │   ├── base_state.py
    │   ├── states/
    │   │   ├── __init__.py
    │   │   ├── searching_state.py
    │   │   ├── cart_created_state.py
    │   │   ├── inventory_checked_state.py
    │   │   ├── payment_pending_state.py
    │   │   ├── payment_processing_state.py
    │   │   ├── confirmed_state.py
    │   │   ├── cancelled_state.py
    │   │   └── modified_state.py
    │   └── clients/
    │       ├── __init__.py
    │       ├── inventory_client.py
    │       ├── payment_client.py
    │       ├── reservation_client.py
    │       └── user_client.py
    └── tests/
```



## Conclusión

La arquitectura propuesta combina **6 patrones arquitectónicos fundamentales** para resolver los requisitos específicos de TravelHub:

- **Performance**: CQRS = <800ms en búsquedas
- **Resiliencia**: Event-Driven Architecture = desacoplamiento y recuperación ante fallos
- **Consistencia**: SAGA = transacciones distribuidas confiables
- **Mantenibilidad**: API Gateway = punto único de entrada y control
- **Gestión de flujo**: State Pattern = control robusto del ciclo de vida de reservas
- **Observabilidad**: Distributed Tracing = debugging eficiente en sistema distribuido

Cada patrón fue seleccionado basado en justificación técnica específica con métricas medibles y beneficios concretos para el negocio.