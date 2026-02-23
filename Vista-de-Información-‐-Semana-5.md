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
