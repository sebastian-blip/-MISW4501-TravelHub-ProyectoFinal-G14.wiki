

## Diagrama de Arquitectura

<img width="1243" height="651" alt="fainal drawio" src="https://github.com/user-attachments/assets/6425f205-c3de-4a2a-bcf1-436e7f60aa60" />





### Maquina de estados.


<img width="512" height="442" alt="maquina drawio" src="https://github.com/user-attachments/assets/26c36eae-0f0c-4470-817d-b57e775d1fad" />

<img width="999" height="931" alt="maquina2 drawio" src="https://github.com/user-attachments/assets/87b852df-5b79-4558-919c-4ec1ee659de3" />


Se determina el manejo diferenciado entre máquina de estados y consultas directas basándose en la naturaleza de las operaciones. Las consultas de inventarios y hoteles desde la capa de presentación van directamente a los servicios sin pasar por la máquina de estados, ya que esta información es predominantemente fija (descripciones, amenidades, ubicaciones, políticas) y no requiere coordinación entre múltiples servicios ni validaciones complejas, permitiendo tiempos de respuesta óptimos para las operaciones de solo lectura que representan el 85% del tráfico total. Por otro lado, toda acción transaccional que requiere verificación previa de inventario, procesamiento de pagos y creación de reservaciones debe pasar obligatoriamente por las etapas definidas en la máquina de estados, ya que estas operaciones necesitan coordinar múltiples servicios en secuencia específica (validar disponibilidad en inventario, retener habitación temporalmente, procesar pago, confirmar reservación), garantizar consistencia transaccional mediante rollbacks automáticos ante fallos en cualquier etapa, y mantener trazabilidad completa para cumplimiento regulatorio (PCI-DSS). Esta separación evita que consultas simples de información estática sufran el overhead de orquestación innecesaria, mientras asegura que operaciones críticas que modifican el estado del sistema (crear, modificar, cancelar reservas) pasen por un flujo controlado que garantiza integridad de datos y manejo adecuado de errores.

## Ejemplos de Operaciones

| **Flujo Directo (sin State Machine)** | **Flujo vía State Machine** |
|----------------------------------------|-----------------------------|
| **GET /hotels** | **POST /reservations** |
| Consultar listado de hoteles disponibles | Crear nueva reservación |
| API → Handler → Hotel Service → Repository → DB | API → Handler → **State Machine** → User/Inventory/Payment/Reservation Services |
| Retorna: Lista de hoteles con información estática | Ejecuta: User State → Query State → Create State → Payment State → Confirmed State |
| Tiempo: ~200-300ms | Tiempo: ~2-3s |
| | |
| **GET /hotels/{id}** | **PUT /reservations/{id}** |
| Ver detalles de un hotel específico | Modificar reservación existente |
| API → Handler → Hotel Service → Repository → DB | API → Handler → **State Machine** → Inventory/Reservation Services |
| Retorna: Nombre, ubicación, amenidades, fotos, políticas | Ejecuta: Query State → Modified State → Confirmed State |
| Tiempo: ~150-250ms | Tiempo: ~1.5-2s |
| | |
| **GET /inventory?hotel_id=123&dates=...** | **DELETE /reservations/{id}** |
| Consultar disponibilidad de habitaciones | Cancelar reservación |
| API → Handler → Inventory Service → Repository → DB | API → Handler → **State Machine** → Payment/Inventory/Reservation Services |
| Retorna: Habitaciones disponibles, precios, restricciones | Ejecuta: Cancelled State (procesa reembolso, libera inventario) |
| Tiempo: ~300-400ms | Tiempo: ~1-2s |

---


# Patrones Arquitectónicos Seleccionados - TravelHub

## 1. State Pattern con Orquestación de Servicios

**Decisión**: Implementar máquina de estados que orquesta llamadas a microservicios según el estado actual.

### Justificación Técnica

- **Problema**: El flujo de reserva requiere coordinar múltiples servicios (User, Search, Inventory, Hotel, Reservation, Payment) en secuencia específica
- **Solución**: State Machine con contexto compartido que orquesta servicios

### Arquitectura

- **User State** → Valida usuario vía User Service
- **Query State** → Consulta Search, Inventory, Hotel, Reservation Services en paralelo
- **Create State** → Crea reserva vía Reservation Service
- **Payment State** → Procesa pago vía Payment Service
- **Confirmed/Cancelled States** → Estados finales

### Flujo de datos

```
Context (ReservationContext)
├─ user (desde User State)
├─ selected_hotel (desde Query State) 
├─ reservation (desde Create State)
└─ payment_result (desde Payment State)
```

### Beneficios clave

- **No re-consultas**: Context acumula información, evita llamadas redundantes
- **Transiciones explícitas**: Cada estado define qué servicios invocar
- **Desacoplamiento**: Servicios independientes, orquestados por la máquina de estados
- **Trazabilidad**: Historial completo de transiciones para auditoría

### Alternativa descartada

SAGA Pattern tradicional - innecesariamente complejo para flujo lineal

---

## 2. CQRS (Command Query Responsibility Segregation)

**Decisión**: Separar modelos de escritura (Commands) y lectura (Queries).

### Justificación Técnica

**Write Model**:
- Reservation Service → PostgreSQL (ACID transactions)
- Inventory Service → PostgreSQL (consistency critical)

**Read Model**:
- Search Service → Elasticsearch (optimizado para queries complejas)
- Cache Layer → Redis (consultas frecuentes)

### Integración con State Machine

- **Query State** consulta Read Model (Elasticsearch/Redis) para búsquedas rápidas
- **Create/Payment States** escriben en Write Model (PostgreSQL) para consistencia

**Sincronización**: Write Model publica eventos → Read Model se actualiza asíncronamente

### Beneficio medible

Búsquedas <800ms (vs 3-5s actuales) usando índices especializados

---

## 3. Event-Driven Architecture

**Decisión**: Comunicación asíncrona vía Message Broker para operaciones no críticas.

### Justificación Técnica

- **Desacoplamiento temporal**: Notification Service puede estar caído sin bloquear reservas
- **Escalabilidad**: Procesar eventos en paralelo (múltiples consumers)
- **Auditabilidad**: Event log completo para compliance (PCI-DSS requirement)

### Integración con State Machine

Cada transición de estado publica evento:
- `user → query`: Publica `UserValidated`
- `query → create`: Publica `HotelSelected`
- `create → payment`: Publica `ReservationCreated`
- `payment → confirmed`: Publica `PaymentProcessed`

### Eventos principales

`UserValidated`, `HotelSelected`, `ReservationCreated`, `PaymentProcessed`, `BookingConfirmed`, `BookingCancelled`

### Beneficio

Observabilidad completa del flujo sin acoplar servicios

---

## 4. API Gateway Pattern

**Decisión**: Punto de entrada único para todos los clientes.

### Justificación Técnica

- **Routing**: `/api/reservations/state-machine` → Inicia flujo de máquina de estados
- **Cross-cutting concerns**: Authentication, Rate Limiting, Logging
- **Response aggregation**: Retorna estado actual + contexto acumulado

### Flujo típico

```
Client → API Gateway → State Machine Service
                           ├─ User Service
                           ├─ Search Service
                           ├─ Inventory Service
                           ├─ Hotel Service
                           ├─ Reservation Service
                           └─ Payment Service
```


## 5. Context Object Pattern

**Decisión**: Objeto compartido (ReservationContext) que viaja entre estados acumulando información.

### Justificación Técnica

- **Problema**: Sin contexto compartido, cada estado debe re-consultar servicios
- **Solución**: Context Object que persiste datos entre transiciones

### Estructura

```python
ReservationContext:
  ├─ user (User State)
  ├─ search_criteria (Query State)
  ├─ selected_hotel (Query State)
  ├─ selected_room (Query State)
  ├─ reservation (Create State)
  └─ payment_result (Payment State)
```

### Beneficios

- **Performance**: Elimina consultas redundantes
- **Consistencia**: Mismos datos a través de todo el flujo
- **Simplicidad**: Estados no necesitan conocer estados anteriores

### Alternativa descartada

Base de datos compartida - introduce acoplamiento y latencia

---

## Cambios Principales vs Propuesta Original

| Aspecto | Original | Actualizado |
|---------|----------|-------------|
| **Orquestación** | SAGA Pattern separado | State Machine orquesta directamente |
| **Coordinación** | Reservation Service orquesta | State Machine Service orquesta |
| **Compensaciones** | Flujo compensatorio SAGA | Transiciones a Cancelled State |
| **Contexto** | Implícito en SAGA | Explícito en ReservationContext |
| **Servicios** | Llamadas punto-a-punto | Orquestadas por estado actual |

---

## Atributos de Calidad Favorecidos

| Atributo de Calidad | Flujo Directo (READ) | Flujo State Machine (WRITE) | Justificación |
|---------------------|----------------------|------------------------------|---------------|
| **Disponibilidad** | ✓✓✓ Alto | ✓✓ Medio | **Flujo Directo**: Al no depender de orquestación compleja, las consultas tienen menos puntos de fallo. Si un servicio cae, solo afecta ese tipo de consulta específica. Permite réplicas de lectura y cachés que aumentan disponibilidad. **State Machine**: Requiere coordinación de múltiples servicios, pero fallas en un servicio pueden ser manejadas mediante transiciones a estados de compensación (Cancelled State). |
| **Seguridad** | ✓✓ Medio | ✓✓✓ Alto | **Flujo Directo**: Autenticación y autorización básica suficiente para operaciones de solo lectura. Sin riesgo de modificación de datos. **State Machine**: Validaciones de seguridad en cada transición de estado, auditoría completa de operaciones, cumplimiento PCI-DSS para manejo de pagos, tokenización de datos sensibles, detección de fraude integrada en estados críticos. |
| **Performance** | ✓✓✓ Alto | ✓✓ Medio | **Flujo Directo**: Latencia mínima (200-500ms) al eliminar overhead de orquestación. **State Machine**: Latencia mayor (1.5-3s) pero aceptable para operaciones transaccionales que requieren múltiples validaciones. |
| **Integridad de Datos** | ✓ Bajo | ✓✓✓ Alto | **Flujo Directo**: Solo lectura, no modifica datos. **State Machine**: Garantiza consistencia mediante transacciones ACID, rollbacks automáticos, y validación en cada estado antes de proceder. |
| **Auditabilidad** | ✓ Bajo | ✓✓✓ Alto | **Flujo Directo**: Logs simples de acceso suficientes. **State Machine**: Trazabilidad completa de cada transición, registro de todos los cambios de estado con timestamp, usuario y razón, cumplimiento regulatorio (PCI-DSS, GDPR). |
| **Escalabilidad** | ✓✓✓ Alto | ✓✓ Medio | **Flujo Directo**: Escala horizontalmente sin límites, cachés distribuidos, réplicas de lectura. **State Machine**: Escala pero requiere coordinación de estado entre instancias. |

**Leyenda**: ✓ = Bajo, ✓✓ = Medio, ✓✓✓ = Alto

---

## Priorización de Atributos para TravelHub

**Disponibilidad** y **Seguridad** son los atributos priorizados en esta arquitectura:

- **Disponibilidad**: El 85% del tráfico (consultas) mantiene alta disponibilidad mediante flujo directo, permitiendo que el sistema siga respondiendo incluso si la State Machine o servicios transaccionales tienen problemas. Meta: ≥99.95% uptime.

- **Seguridad**: Las operaciones críticas (15% del tráfico) que involucran pagos, datos personales y transacciones financieras pasan por la State Machine donde se implementan controles estrictos, auditoría completa y cumplimiento de PCI-DSS 3.2.1. Meta: 100% cumplimiento regulatorio, $0 pérdidas por fraude.

---




## estructura Codigo.

# TravelHub - Estructura de Carpetas Core Services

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