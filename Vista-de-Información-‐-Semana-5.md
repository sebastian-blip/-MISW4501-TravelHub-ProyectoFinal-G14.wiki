# Vista de información (modelo de información)

Contenido basado en el **modelo de dominio** (diagrama ER) y en el **glosario de entidades** del proyecto TravelHub.

---

## Modelo de dominio

El modelo de dominio describe las entidades del sistema TravelHub y sus relaciones: catálogo y geografía, usuarios y autenticación, hoteles y propiedades, habitaciones e inventario, reservas y carritos, pagos, check-in, reseñas, seguridad y auditoría, notificaciones, configuración, búsqueda y analytics, e integración PMS.


```mermaid
%% TravelHub - Diagrama Entidad-Relación (Modelo de Dominio iterado)
%% Incluye entidades y relaciones por mejorar según modelo de contexto y de componentes.
%% Reemplazo del modelo de dominio en imagen por ER en Mermaid.
%% Ver MEJORAS_MODELO_DOMINIO.md para el detalle de la iteración.

erDiagram
    %% ========== CATÁLOGO Y GEOGRAFÍA ==========
    countries {
        int id PK
        varchar code
        varchar name
        varchar currency_code
        timestamp created_at
        timestamp updated_at
    }

    %% ========== USUARIOS Y ROLES ==========
    users {
        int id PK
        varchar email
        varchar password_hash
        varchar first_name
        varchar last_name
        varchar user_type
        int country_id FK
        boolean mfa_enabled
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    tour_operators {
        int id PK
        int user_id FK
        varchar company_name
        varchar tax_id
        int country_id FK
        varchar email
        varchar license_number
        numeric commission_rate
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    travel_agencies {
        int id PK
        int user_id FK
        varchar company_name
        varchar tax_id
        int country_id FK
        text address
        varchar phone
        numeric commission_rate
        boolean active
        date contract_start_date
        date contract_end_date
        timestamp created_at
        timestamp updated_at
    }

    %% ========== HOTELES Y ALOJAMIENTO ==========
    hotels {
        int id PK
        varchar name
        text description
        text address
        varchar city
        int country_id FK
        numeric latitude
        numeric longitude
        varchar phone
        varchar email
        varchar website
        int star_rating
        time check_in_time
        time check_out_time
        int owner_user_id FK
        varchar pms_property_id
        varchar pms_type
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    hotel_amenities {
        int id PK
        int hotel_id FK
        varchar amenity_type
        varchar description
        timestamp created_at
        timestamp updated_at
    }

    hotel_images {
        int id PK
        int hotel_id FK
        varchar image_url
        varchar image_type
        timestamp created_at
    }

    %% ========== TIPOS DE HABITACIÓN E INVENTARIO ==========
    room_types {
        int id PK
        int hotel_id FK
        varchar name
        text description
        int occupancy
        numeric base_price
        varchar currency_code
        jsonb amenities
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    room_images {
        int id PK
        int room_type_id FK
        varchar image_url
        varchar description
        timestamp created_at
    }

    room_amenities {
        int id PK
        int room_type_id FK
        varchar amenity_type
        varchar description
        timestamp created_at
    }

    rate_plans {
        int id PK
        int room_type_id FK
        varchar name
        text description
        varchar discount_type
        numeric discount_value
        date valid_from
        date valid_to
        int min_nights
        int advance_booking_days
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    inventory_calendar {
        int id PK
        int room_type_id FK
        date date
        int available_rooms
        numeric price
        varchar currency_code
        int min_nights
        int max_nights
        boolean blocked
        boolean closed_to_departure
        timestamp last_sync_at
        timestamp created_at
        timestamp updated_at
    }

    %% ========== RESERVAS Y CARritos (mejora por modelo de componentes) ==========
    booking_carts {
        int id PK
        int user_id FK
        int room_type_id FK
        date check_in_date
        date check_out_date
        int num_adults
        int num_children
        int num_rooms
        numeric total_amount
        varchar currency_code
        timestamp expires_at
        timestamp created_at
        timestamp updated_at
    }

    reservations {
        int id PK
        int user_id FK
        int room_type_id FK
        date check_in_date
        date check_out_date
        numeric total_amount
        varchar currency_code
        varchar status
        int num_adults
        int num_children
        int num_rooms
        varchar discount_type
        numeric discount_amount
        varchar coupon_code
        varchar cancellation_policy
        timestamp cancellation_deadline
        timestamp cancelled_at
        text cancellation_reason
        varchar guest_first_name
        varchar guest_last_name
        varchar guest_email
        varchar guest_phone
        varchar booking_source
        int agency_id FK
        numeric commission_percentage
        timestamp created_at
        timestamp updated_at
    }

    reservation_guests {
        int id PK
        int reservation_id FK
        varchar first_name
        varchar last_name
        varchar document_type
        varchar document_number
        date date_of_birth
        timestamp created_at
    }

    reservation_status_history {
        int id PK
        int reservation_id FK
        varchar from_status
        varchar to_status
        int changed_by_user_id FK
        timestamp timestamp
    }

    %% ========== PAGOS Y PROVEEDORES ==========
    payment_providers {
        int id PK
        varchar name
        varchar code
        int country_id FK
        jsonb api_config
        timestamp created_at
        timestamp updated_at
    }

    payments {
        int id PK
        int reservation_id FK
        int payment_provider_id FK
        numeric amount
        varchar currency_code
        varchar status
        varchar payment_method
        varchar transaction_id
        varchar payment_token
        varchar last_four_digits
        varchar card_brand
        varchar cardholder_name
        varchar authorization_code
        boolean three_d_secure_verified
        numeric processing_fee
        timestamp created_at
        timestamp updated_at
        timestamp refunded_at
        text refund_reason
        text failure_reason
    }

    currency_exchange_rates {
        int id PK
        varchar from_currency
        varchar to_currency
        numeric exchange_rate
        timestamp valid_from
        timestamp valid_to
        timestamp created_at
    }

    %% ========== CHECK-IN Y EXPERIENCIA ==========
    check_ins {
        int id PK
        int reservation_id FK
        timestamp checked_in_at
        timestamp checked_out_at
        int checked_by_user_id FK
        varchar qr_code
        varchar room_number
        timestamp created_at
    }

    hotel_reviews {
        int id PK
        int hotel_id FK
        int user_id FK
        int rating
        text review_text
        int cleanliness_rating
        int service_rating
        int value_rating
        boolean verified_stay
        timestamp created_at
        timestamp updated_at
    }

    %% ========== SEGURIDAD, AUDITORÍA Y ANOMALÍAS (mejora por modelo de contexto) ==========
    user_sessions {
        int id PK
        int user_id FK
        varchar token
        varchar ip_address
        text user_agent
        timestamp expires_at
        timestamp created_at
    }

    audit_logs {
        int id PK
        int user_id FK
        varchar action
        varchar entity_type
        int entity_id
        jsonb details
        timestamp created_at
    }

    anomaly_alerts {
        int id PK
        int user_id FK
        varchar event_type
        varchar severity
        text details
        varchar ip_address
        boolean resolved
        timestamp created_at
        timestamp resolved_at
    }

    %% ========== CONFIGURACIÓN Y NOTIFICACIONES ==========
    system_settings {
        int id PK
        varchar setting_key
        text setting_value
        varchar setting_type
        text description
        boolean is_sensitive
        int updated_by_user_id FK
        timestamp created_at
        timestamp updated_at
    }

    notifications {
        int id PK
        int user_id FK
        varchar type
        text message
        boolean is_read
        timestamp sent_at
        timestamp read_at
        timestamp created_at
        timestamp updated_at
    }

    email_templates {
        int id PK
        varchar code
        varchar name
        varchar subject
        text body_text
        text body_html
        jsonb variables
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    %% ========== BÚSQUEDA Y ANALYTICS ==========
    search_logs {
        int id PK
        int user_id FK
        int hotel_id FK
        date check_in_date
        date check_out_date
        int num_adults
        int num_children
        int num_rooms
        int search_duration_ms
        varchar location
        boolean booked
        timestamp created_at
    }

    revenue_reports {
        int id PK
        int hotel_id FK
        date report_date
        numeric total_revenue
        int total_reservations
        int total_room_nights
        numeric occupancy_rate
        jsonb room_types_revenue
        timestamp created_at
    }

    occupancy_reports {
        int id PK
        int hotel_id FK
        date report_date
        int room_type_id FK
        int occupied_rooms
        int total_rooms
        numeric occupancy_percentage
        timestamp created_at
    }

    ranking_factors {
        int id PK
        int hotel_id FK
        numeric popularity_score
        numeric conversion_rate
        numeric review_score
        int response_time_minutes
        numeric cancellation_rate
        date last_booking_date
        int total_bookings
        timestamp updated_at
    }

    payment_reconciliations {
        int id PK
        int hotel_id FK
        date period_start_date
        date period_end_date
        int total_bookings
        numeric total_revenue
        numeric commission_amount
        numeric net_payout
        varchar currency_code
        varchar status
        date payout_date
        text invoice_url
        text notes
        timestamp created_at
        timestamp updated_at
    }

    %% ========== PMS E INTEGRACIONES ==========
    pms_webhooks {
        int id PK
        int hotel_id FK
        text webhook_url
        varchar event_type
        varchar secret_key
        boolean active
        timestamp created_at
        timestamp updated_at
    }

    pms_sync_logs {
        int id PK
        int hotel_id FK
        varchar sync_type
        varchar status
        text message
        jsonb error_details
        timestamp created_at
        timestamp completed_at
    }

    %% ========== RELACIONES - Países ==========
    countries ||--o{ users : "tiene"
    countries ||--o{ tour_operators : "tiene"
    countries ||--o{ travel_agencies : "tiene"
    countries ||--o{ hotels : "tiene"
    countries ||--o{ payment_providers : "tiene"

    %% ========== RELACIONES - Usuarios ==========
    users ||--o| tour_operators : "es"
    users ||--o| travel_agencies : "es"
    users ||--o{ user_sessions : "tiene"
    users ||--o{ audit_logs : "genera"
    users ||--o{ anomaly_alerts : "relacionado"
    users ||--o{ notifications : "recibe"
    users ||--o{ search_logs : "realiza"
    users ||--o{ reservations : "realiza"
    users ||--o{ reservation_status_history : "cambia"
    users ||--o{ check_ins : "registra"
    users ||--o{ hotel_reviews : "escribe"
    users ||--o{ hotels : "posee"
    users ||--o{ system_settings : "actualiza"
    users ||--o{ booking_carts : "mantiene"

    %% ========== RELACIONES - Hoteles ==========
    hotels ||--o{ hotel_amenities : "tiene"
    hotels ||--o{ hotel_images : "tiene"
    hotels ||--o{ room_types : "tiene"
    hotels ||--o{ pms_webhooks : "configura"
    hotels ||--o{ pms_sync_logs : "registra"
    hotels ||--o{ revenue_reports : "genera"
    hotels ||--o{ ranking_factors : "tiene"
    hotels ||--o{ hotel_reviews : "recibe"
    hotels ||--o{ occupancy_reports : "genera"
    hotels ||--o{ payment_reconciliations : "tiene"
    hotels ||--o{ search_logs : "referenciado"

    %% ========== RELACIONES - Tipos de habitación ==========
    room_types ||--o{ room_images : "tiene"
    room_types ||--o{ room_amenities : "tiene"
    room_types ||--o{ rate_plans : "tiene"
    room_types ||--o{ inventory_calendar : "tiene"
    room_types ||--o{ reservations : "reservado_en"
    room_types ||--o{ occupancy_reports : "reporta"
    room_types ||--o{ booking_carts : "en_carrito"

    %% ========== RELACIONES - Agencias ==========
    travel_agencies ||--o{ reservations : "vende"

    %% ========== RELACIONES - Reservas ==========
    reservations ||--o{ reservation_guests : "incluye"
    reservations ||--o{ reservation_status_history : "historial"
    reservations ||--o{ payments : "pago"
    reservations ||--o| check_ins : "check_in"

    %% ========== RELACIONES - Pagos ==========
    payment_providers ||--o{ payments : "procesa"

```

---

## Glosario de entidades (modelo de datos)

Detalle de las entidades por módulo, con descripción de cada tabla y diagramas Mermaid que ilustran las relaciones dentro de cada ámbito: catálogo y geografía, gestión de usuarios y autenticación, hoteles y propiedades, habitaciones e inventario, reservas y carritos, pagos y transacciones, notificaciones y comunicaciones, configuración del sistema, búsqueda y analytics, e integración PMS.

[Glosario de Entidades](https://github.com/sebastian-blip/-MISW4501-TravelHub-ProyectoFinal-G14/wiki/Glosario-de-Entidades-%E2%80%90-Semana-5)

## Flujo de control

# Vista de Información – TravelHub
## Transformación Digital de la Plataforma de Reservas Hoteleras
**MISW4501 – Proyecto Final | Grupo 14 | Universidad de los Andes**

---



## 1. Flujos de Control

Los flujos de control describen cómo se mueven y transforman los datos a través de los microservicios durante la ejecución de los procesos de negocio. El objeto central es el `ReservationContext`, que viaja entre servicios a través de la máquina de estados de orquestación.

### 1 Flujo de Búsqueda y Disponibilidad
<img width="600" height="500" alt="flujo1" src="https://github.com/user-attachments/assets/a21fb686-a9ee-47a5-8966-0a1bf1b2793b" />


[imagen completa](https://drive.google.com/file/d/1ug8defATut1pf95i62Vj5yew7B5OUsoF/view?usp=drive_link)



**Actor inicial:** Usuario (viajero, agencia, operador turístico)
**Resultado final:** Lista de hospedajes disponibles ordenada por ranking
**SLA objetivo:** ≤ 800ms (p95) total | ≤ 200ms (p99) para disponibilidad

| Paso | Estado | Actor | Acción | Dato de entrada | Dato de salida |
|------|--------|-------|--------|-----------------|----------------|
| 1 | — | Usuario | Ingresa criterios de búsqueda | ciudad, fechas, capacidad, amenidades, precio | SearchRequest |
| 2 | — | API Gateway | Valida JWT y parámetros | SearchRequest | SearchRequest validado |
| 3 | — | Search Service | Consulta caché Redis | hash(criterios) | Lista candidata (HIT) o null (MISS) |
| 4 | — | Search Service | Si MISS: consulta base de datos | SearchRequest | Lista de propiedades candidatas |
| 5 | — | Inventory Service | Verifica disponibilidad en tiempo real | property_ids[] + fechas | AvailabilityMap |
| 6 | — | Search Service | Aplica algoritmo de ranking | propiedades + disponibilidad + reseñas | Lista ordenada |
| 7 | — | Usuario | Recibe resultados paginados | — | results[], total, response_time_ms |

**Condición de error — Timeout Inventory Service (> 200ms):** Se usa caché local de disponibilidad con timestamp visible al usuario indicando datos no en tiempo real.

**Condición de error — Sin resultados:** Se amplía el radio de búsqueda geográfica automáticamente en un 20% y se reintentan los pasos 3-6.

---

### 2 Flujo de Creación de Reserva (State Machine)

<img width="600" height="500" alt="flujo2" src="https://github.com/user-attachments/assets/d4eea77a-3be7-4576-aa45-8bbd3df40ca3" />

[imagen completa]([imagen completa](https://drive.google.com/file/d/1QTzTpKVGRDgVnuIKmu1tSp6wAek3-MYX/view?usp=drive_link))


**Actor inicial:** Usuario autenticado
**Resultado final:** Reserva confirmada + email de confirmación + QR de check-in
**SLA objetivo:** ≤ 1.5s (p95)

| Paso | Estado SM | Actor | Acción | Dato de entrada | Dato de salida |
|------|-----------|-------|--------|-----------------|----------------|
| 1 | User State | Usuario | Autentica y selecciona propiedad | credentials + property_id | JWT token + PropertyDetail |
| 2 | Query State | Search Service | Consulta detalle y precio final | property_id + fechas | RoomDetail + precio calculado |
| 3 | Create State | Reservation Service | Crea reserva provisional | ReservationContext | reservation_id + hold_expiry |
| 4 | Create State | Inventory Service | Bloquea habitación 15 minutos | room_id + hold_duration | HoldConfirmation |
| 5 | Payment State | Payment Service | Ejecuta detección de fraude | user_id + ip + monto + historial | FraudScore |
| 6 | Payment State | Payment Service | Tokeniza tarjeta vía Stripe | card_data → Stripe API | stripe_token |
| 7 | Payment State | Payment Service | Procesa cobro | stripe_token + amount + currency | PaymentResult |
| 8 | Confirmed State | Reservation Service | Confirma reserva definitiva | reservation_id + PaymentResult | ReservationConfirmed |
| 9 | Confirmed State | Reservation Service | Genera QR de check-in | reservation_id | qr_code |
| 10 | Confirmed State | Notification Service | Envía email de confirmación | user_email + ReservationConfirmed | EmailSent |

**Condición de error en paso 7 — Pago fallido:** Transición a `Cancelled State` → libera hold de inventario → notifica al usuario con razón del rechazo.

**Condición de expiración de hold:** Si el usuario no completa el pago en 15 minutos → hold expira automáticamente → habitación vuelve al inventario → se notifica al usuario.

**Condición de fraude detectado en paso 5:** FraudScore > umbral → transacción bloqueada → alerta generada en < 2 segundos → reserva no se crea.

---

### 3 Flujo de Procesamiento de Pago

<img width="600" height="500" alt="flujo3" src="https://github.com/user-attachments/assets/e6228d93-c230-4903-9e65-be257d24ce70" />

[imagen completa](https://drive.google.com/file/d/15vuZ717R9qQXvGvGUP8M6RapF1Ov8B4j/view?usp=drive_link)

**Actor inicial:** Reservation Service al alcanzar Payment State
**Resultado final:** Pago aprobado o rechazado con razón clara y registro de auditoría
**SLA objetivo:** ≤ 3s (p95)

| Paso | Actor | Acción | Dato de entrada | Dato de salida |
|------|-------|--------|-----------------|----------------|
| 1 | Reservation Service | Solicita procesamiento de pago | reservation_id + amount + currency | PaymentRequest |
| 2 | Payment Service | Valida monto y moneda | PaymentRequest | PaymentRequest validado |
| 3 | Payment Service | Calcula FraudScore (velocidad, duplicados, geolocalización) | user_id + ip + monto + historial | FraudScore (0-1) |
| 4 | Payment Service | Envía a proveedor principal (Stripe) | stripe_token + amount | StripeResponse |
| 5 | Stripe | Procesa cobro con 3D Secure si aplica | datos tokenizados | charge_id + status |
| 6 | Payment Service | Registra transacción completa | charge_id + status + fraud_score | TransactionRecord |
| 7 | Payment Service | Notifica resultado al Reservation Service | TransactionRecord | PaymentResult |

**Condición de falsa declinación (paso 5):** Si Stripe rechaza sin razón clara → Payment Service reintenta con proveedor alternativo (Mercado Pago) antes de notificar fallo definitivo.

**Condición de fraude confirmado (paso 3):** FraudScore > 0.85 → bloqueo inmediato → alerta al equipo de compliance en < 2 segundos → reserva cancelada.

**Condición de timeout Stripe (> 3s):** Se registra la transacción como `pending` → se reintenta en background → se notifica al usuario que el pago está siendo procesado.

---

### 4 Flujo de Cancelación con Reembolso

<img width="600" height="500" alt="flujo4" src="https://github.com/user-attachments/assets/74470bbf-ee17-41ae-aa22-bbc58d4b9926" />


[imagen complet](https://drive.google.com/file/d/1LZyyddiNYPae9cTbO6YnAk2Qyk9Moiuv/view?usp=drive_link)

**Actor inicial:** Usuario o agente de servicio al cliente
**Resultado final:** Reserva cancelada + reembolso procesado + registro de auditoría completo
**SLA objetivo:** Reembolso procesado en < 24 horas

| Paso | Actor | Acción | Dato de entrada | Dato de salida |
|------|-------|--------|-----------------|----------------|
| 1 | Usuario | Solicita cancelación | reservation_id + motivo | CancellationRequest |
| 2 | Reservation Service | Valida que la reserva existe y está activa | reservation_id | ReservationDetail |
| 3 | Reservation Service | Consulta política de cancelación del hotel | hotel_id + check_in_date | CancellationPolicy |
| 4 | Reservation Service | Calcula monto a reembolsar según política | CancellationPolicy + amount_paid + days_ahead | refund_amount |
| 5 | Reservation Service | Transición a Cancelled State | reservation_id | ReservationCancelled |
| 6 | Inventory Service | Libera habitación al inventario disponible | room_id + dates | InventoryUpdated |
| 7 | Payment Service | Procesa reembolso con proveedor original | charge_id + refund_amount | RefundResult |
| 8 | Notification Service | Envía confirmación de cancelación | user_email + RefundResult + policy_detail | EmailSent |
| 9 | Reservation Service | Registra en auditoría con trazabilidad completa | reservation_id + user_id + ip + timestamp | AuditLog |

**Lógica de cálculo de reembolso según política del hotel:**

| Días antes del check-in | Reembolso |
|-------------------------|-----------|
| > 7 días | 100% |
| 3 a 7 días | 50% |
| < 3 días | 0% (no reembolsable) |
| Política especial del hotel | Según configuración en CancellationPolicy |

**Condición de cancelación rechazada:** Si la reserva ya está en estado `check-in realizado` o `completed` → se rechaza la cancelación → se notifica al usuario con el motivo.

---

### 5 Flujo de Sincronización de Inventario (PMS Webhook)

<img width="600" height="500" alt="flujo5" src="https://github.com/user-attachments/assets/e606160e-ca04-4e19-9963-f5a16a28ae79" />

[imagen completa](https://drive.google.com/file/d/1wGgXdGClP3jsufKwIqNz34vAKGyUtLEJ/view?usp=drive_link)


**Actor inicial:** Sistema PMS del hotel (externo)
**Resultado final:** Disponibilidad actualizada en TravelHub en tiempo real (< 2 minutos)
**SLA objetivo:** Procesamiento del webhook en < 30 segundos

| Paso | Actor | Acción | Dato de entrada | Dato de salida |
|------|-------|--------|-----------------|----------------|
| 1 | PMS del hotel | Dispara webhook ante cambio de disponibilidad | room_id + new_status + timestamp | WebhookPayload |
| 2 | API Gateway | Autentica con API key y valida firma HMAC | WebhookPayload + API key | WebhookPayload validado |
| 3 | Inventory Service | Procesa el cambio de disponibilidad | WebhookPayload | InventoryUpdate |
| 4 | Inventory Service | Detecta si hay conflicto (habitación en hold activo) | room_id + hold_status | ConflictFlag |
| 5a | Inventory Service | Sin conflicto → actualiza disponibilidad | InventoryUpdate | AvailabilityUpdated |
| 5b | Inventory Service | Con conflicto → ejecuta estrategia de fallback | ConflictFlag + reservation_id | FallbackAction |
| 6 | Search Service | Invalida caché Redis para esa propiedad | property_id | CacheInvalidated |

**Estrategias de fallback ante conflicto (paso 5b):**
- Ofrecer habitación similar del mismo hotel al mismo precio
- Notificar al usuario que la disponibilidad cambió antes de confirmar el pago
- Cancelar el hold y liberar al usuario para nueva búsqueda sin penalización

**Condición de webhook duplicado:** El Inventory Service valida el timestamp y el `event_id` del payload. Si ya fue procesado, retorna `200 OK` sin reprocessar (idempotencia).

---

### 2.6 Flujo de Autenticación y Autorización (RBAC)

<img width="600" height="500" alt="flujo6" src="https://github.com/user-attachments/assets/8b0ada3b-f2ac-44bb-8007-d77d0d397f02" />


[imagen](https://drive.google.com/file/d/1kgtO8kNF7y1u7zTL275ASSwP7h-yFkiK/view?usp=drive_link)

**Actor inicial:** Cualquier usuario accediendo a un endpoint protegido
**Resultado final:** Acceso concedido con contexto de usuario, o denegado con log de auditoría

| Paso | Actor | Acción | Dato de entrada | Dato de salida |
|------|-------|--------|-----------------|----------------|
| 1 | Usuario | Envía credenciales de inicio de sesión | email + password | AuthRequest |
| 2 | User Service | Valida credenciales contra hash almacenado | AuthRequest | UserRecord o error |
| 3 | User Service | Si MFA activo → valida código TOTP | totp_code + mfa_secret | MFAResult |
| 4 | User Service | Genera JWT con claims | UserRecord + role + country + permissions | JWT token (exp: 24h) |
| 5 | API Gateway | Intercepta cada request posterior | JWT token en header Authorization | Claims decodificados |
| 6 | API Gateway | Valida rol contra recurso solicitado (RBAC) | claims.role + claims.country + endpoint | Permitido / Denegado |
| 7a | Acceso permitido | Request continúa al microservicio destino con user_context | request + user_context | Response del servicio |
| 7b | Acceso denegado | Retorna 403 Forbidden | request + user_id + ip + endpoint | AuditLog de intento fallido |

**Matriz de roles y permisos:**

| Rol | Puede ver | Puede modificar | Restricción de país |
|-----|-----------|-----------------|---------------------|
| traveler | Sus propias reservas | Sus propias reservas | No aplica |
| hotel_manager | Reservas de su hotel | Disponibilidad y tarifas de su hotel | Solo su país |
| agent | Reservas de sus clientes | Reservas de sus clientes | Solo su país |
| admin | Todo | Todo | Sin restricción |

**Regla clave RBAC:** El campo `country` en el JWT controla el filtro de datos en cada microservicio. Un `hotel_manager` de Colombia no puede ver ni modificar datos de Argentina, aunque use el mismo endpoint.

---

### 2.7 Flujo de Notificaciones

<img width="600" height="500" alt="flujo7" src="https://github.com/user-attachments/assets/8c425774-3220-499a-8cfa-88c4986c4274" />

[imagen](https://drive.google.com/file/d/1ejGGJhstJqGu_9stOvdlOG_Eeqitm62k/view?usp=drive_link)



**Actor inicial:** Cualquier microservicio que genere un evento de cambio de estado
**Resultado final:** Usuario notificado por email y/o push notification de forma asíncrona

| Paso | Actor | Acción | Dato de entrada | Dato de salida |
|------|-------|--------|-----------------|----------------|
| 1 | Servicio origen | Publica evento al Message Broker | DomainEvent {tipo, reservation_id, user_id, data} | Evento encolado |
| 2 | Message Broker | Enruta el evento según tipo | DomainEvent | DomainEvent entregado al Notification Service |
| 3 | Notification Service | Determina canales de notificación | DomainEvent + user_preferences | NotificationPlan |
| 4a | Notification Service | Envía email vía Azure Communication Services | template_id + user_email + template_data | EmailSent |
| 4b | Notification Service | Envía push notification vía FCM (Android) / APNs (iOS) | device_token + message | PushSent |
| 5 | Notification Service | Registra resultado del envío | NotificationPlan + status + timestamp | NotificationLog |

**Eventos que disparan notificaciones:**

| Evento | Canal Email | Canal Push | Plantilla |
|--------|-------------|------------|-----------|
| Reserva confirmada | Sí | Sí | confirmation |
| Reserva cancelada | Sí | Sí | cancellation |
| Pago procesado | Sí | No | payment_receipt |
| Pago fallido | Sí | Sí | payment_failed |
| Hold expirado | No | Sí | hold_expired |
| Check-in disponible (QR) | No | Sí | checkin_ready |
| Cambio de fechas aprobado | Sí | Sí | modification |
| Habitación liberada por conflicto | Sí | Sí | room_conflict |

**Condición de fallo de entrega:** Si el email o push falla → reintento con backoff exponencial (1s, 2s, 4s, 8s) → máximo 3 intentos → si persiste falla, se registra en NotificationLog con estado `failed` para revisión manual.

---


## Estrategia de replicación

Para garantizar **alta disponibilidad**, **integridad de datos** y **continuidad operativa**, TravelHub implementará una estrategia de replicación de base de datos bajo el modelo **Primary / Standby (Active / Passive)**.

---

### Enfoque general

La arquitectura de datos se compone de dos nodos principales:

- **Primary**
  - Atiende todas las operaciones de escritura (INSERT, UPDATE, DELETE).
  - Maneja transacciones críticas del dominio como:
    - Reservas
    - Pagos
    - Inventario
    - Check-in / check-out
  - Actúa como la **fuente única de verdad** del sistema.

- **Standby**
  - Mantiene una copia replicada del nodo Primary.
  - No acepta escrituras durante la operación normal.
  - Se encuentra preparado para ser promovido en caso de falla del Primary.
  - Puede habilitarse opcionalmente para consultas de solo lectura bajo escenarios controlados.

---

### Tipo de replicación

La replicación se realizará a nivel del motor de base de datos, utilizando:

- **Replicación síncrona** para entidades y operaciones críticas:
  - `reservations`
  - `payments`
  - `inventory_calendar`
  - `check_ins`
- Alternativamente, **replicación asíncrona con bajo RPO** cuando se priorice menor latencia.

La estrategia asegura la propagación continua de los cambios desde el Primary hacia el Standby mediante los logs de transacción del motor de base de datos.

---

### Relación con el modelo de información

El modelo de información de TravelHub incluye múltiples entidades altamente transaccionales y fuertemente relacionadas, por lo que la replicación Primary/Standby permite:

- Mantener consistencia referencial entre entidades.
- Evitar conflictos de escritura.
- Preservar la integridad de los datos en escenarios de alta concurrencia.
- Reducir el riesgo de pérdida de información en operaciones críticas.

---

### Proceso de failover

En caso de indisponibilidad del nodo Primary:

1. Se detecta la falla mediante mecanismos de monitoreo y health checks.
2. El nodo Standby es promovido automáticamente a Primary.
3. El tráfico de la aplicación se redirige al nuevo nodo activo.
4. Se inicia el aprovisionamiento de un nuevo nodo Standby para restablecer la topología.

Este proceso puede automatizarse utilizando servicios gestionados de base de datos o herramientas de orquestación e infraestructura como código.

---

### Consideraciones de consistencia y transaccionalidad

Dado que TravelHub gestiona procesos críticos como:

- Control de inventario en tiempo real.
- Procesamiento de pagos.
- Sincronización con sistemas PMS externos.
- Auditoría y trazabilidad de eventos.

La estrategia prioriza:

- Uso de transacciones ACID en el nodo Primary.
- Replicación continua de los cambios.
- Consistencia fuerte en operaciones críticas del dominio.
